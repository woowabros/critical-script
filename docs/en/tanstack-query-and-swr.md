---
title: TanStack Query and SWR
description: Pass a request started by a critical script to TanStack Query or SWR.
sidebar:
  order: 4
---

[API Prefetching](./use-cases.md#api-prefetching) starts a request in a critical script and reads the response in `useEffect`. With TanStack Query or SWR, the response should go into the library's cache instead, so the first fetch reuses that request.

## Sharing the Request

Define the request and its `window` property in one module, and import it from both the critical script and the main JS bundle:

```ts
// home.contract.ts
export function requestHome(): Promise<Response> {
  return fetch('/api/home')
}

declare global {
  interface Window {
    __homeRequest?: Promise<Response>
  }
}
```

This module is compiled into the inline script, so keep it free of runtime imports. The property is optional because it is missing whenever the critical script did not run, such as after a client-side navigation.

## Starting the Request

Send the request and keep the promise on `window`:

```ts
// home.critical.ts
import { requestHome } from './home.contract'

const request = requestHome()
request.catch(() => {})
window.__homeRequest = request
```

Keep the `Response` promise rather than the parsed JSON. If the critical script called `response.json()` itself, the JSON body of a 500 response would reach the app as data.

`request.catch(() => {})` keeps the browser from reporting an unhandled rejection when the network fails before the main JS bundle takes the promise. The rejection still reaches whoever takes the promise.

## Taking the Request

In the main JS bundle, read the request from `window` and delete it in the same step. The library then uses it only for its first fetch, and retries and refetches send a new request:

```ts
// home.api.ts
export interface Home {
  heroImageUrl: string
  title: string
}

export async function readHome(response: Response): Promise<Home> {
  if (!response.ok) throw new Error(`HTTP ${response.status}`)
  return response.json()
}

export function takeHomeRequest(): Promise<Response> | undefined {
  if (typeof window === 'undefined') return undefined
  const request = window.__homeRequest
  delete window.__homeRequest
  return request
}
```

Use this only for data that is fetched as soon as the page loads. The request stays on `window` until a fetch takes it. If nothing is fetched at load, such as when a persisted cache is still fresh, the first refetch takes the response from page load instead of sending a new request.

## TanStack Query

Take the request in `queryFn`:

```ts
// home.query.ts
import { queryOptions } from '@tanstack/react-query'

import { readHome, takeHomeRequest } from './home.api'
import { requestHome } from './home.contract'

export const homeQuery = queryOptions({
  queryKey: ['home'],
  queryFn: async () => readHome(await (takeHomeRequest() ?? requestHome())),
})
```

Which APIs you can use depends on where the component renders. Rendered only on the client means that the build or the server renders a fallback, and the component itself renders after hydration:

| API | Rendered at build time or on the server | Rendered only on the client |
|-----|-----------------------------------------|-----------------------------|
| `useQuery` | Use | Use |
| `useSuspenseQuery` | Avoid | Use |
| `queryClient.query` at startup | Avoid | Use, with `staleTime` set |

- **`useSuspenseQuery`**: On a component rendered at build time or on the server, it causes an error. Unlike `useQuery`, it runs `queryFn` during that render, where there is no request to take and a relative URL such as `/api/home` cannot be requested. React reports the error and renders the component on the client instead.
- **`queryClient.query` at startup**: On a component rendered at build time or on the server, it can cause a hydration mismatch. If the cache is filled before React hydrates, the first client render differs from the server HTML. A component rendered only on the client sends a second request when it mounts if the data is older than the hook's `staleTime`. The default for `useQuery` is 0. `queryClient.query` was added in TanStack Query 5.102. On earlier versions, use `prefetchQuery`.
- **`useSuspenseQuery` on React 19**: React 19 can hold the content back for 300 ms after it shows a [`<Suspense>`](https://react.dev/reference/react/Suspense#caveats) fallback. A response that has already arrived can therefore appear later than it would with `useQuery`.

## SWR

Take the request in the fetcher:

```ts
// home.swr.ts
import useSWR from 'swr'

import { readHome, takeHomeRequest } from './home.api'
import { requestHome } from './home.contract'

export async function fetchHome() {
  return readHome(await (takeHomeRequest() ?? requestHome()))
}

export function useHome() {
  return useSWR('/api/home', fetchHome)
}
```

## Requests with Parameters

If the request depends on a URL parameter, such as a product ID, declare the property as `{ id: string; request: Promise<Response> }` to keep the ID with the promise, and take the request only for that ID. Otherwise, a query for another product could take this response:

```ts
// product.api.ts
export function takeProductRequest(id: string): Promise<Response> | undefined {
  if (typeof window === 'undefined') return undefined
  const stored = window.__productRequest
  if (stored?.id !== id) return undefined
  delete window.__productRequest
  return stored.request
}
```

## Reading the Body in the Critical Script

To preload the LCP image as in [Preloading Resources Resolved at Runtime](./use-cases.md#preloading-resources-resolved-at-runtime), read a clone of the response. A body can be read only once, and the main JS bundle still has to read the original:

```ts
// home.critical.ts
import type { Home } from './home.api'
import { requestHome } from './home.contract'

const request = requestHome()
request.catch(() => {})
window.__homeRequest = request

request
  .then((response) => response.clone().json())
  .then((home: Partial<Home>) => {
    if (!home.heroImageUrl) return
    const link = document.createElement('link')
    link.rel = 'preload'
    link.as = 'image'
    link.href = home.heroImageUrl
    document.head.appendChild(link)
  })
  .catch(() => {})
```

The critical script attaches this callback before the main JS bundle loads, so the clone is always made before the original body is read.
