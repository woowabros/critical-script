---
title: TanStack Query와 SWR
description: 인라인 스크립트에서 시작한 요청을 TanStack Query나 SWR에서 이어서 사용하는 방법을 설명합니다.
sidebar:
  order: 4
---

[API 프리페치](./use-cases.md#api-프리페치)에서는 인라인 스크립트가 요청을 시작하고 `useEffect`에서 응답을 사용합니다. TanStack Query나 SWR을 쓴다면 응답이 라이브러리의 캐시에 들어가야 하므로, 라이브러리가 처음 데이터를 가져올 때 이 요청을 이어받게 합니다.

## 요청 정의 공유하기

요청을 보내는 함수와 요청을 담을 `window` 속성을 한 모듈에 정의하고 인라인 스크립트와 메인 JS 번들에서 모두 import하세요.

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

이 모듈은 인라인 스크립트에 함께 컴파일되므로 런타임 import를 두지 마세요. 속성은 선택적(optional)으로 선언합니다. 클라이언트 사이드 내비게이션 이후처럼 인라인 스크립트가 실행되지 않았을 때는 값이 없습니다.

## 요청 시작하기

요청을 보내고 Promise를 `window`에 보관하세요.

```ts
// home.critical.ts
import { requestHome } from './home.contract'

const request = requestHome()
request.catch(() => {})
window.__homeRequest = request
```

파싱한 JSON 대신 `Promise<Response>`를 보관하세요. 인라인 스크립트에서 `response.json()`을 호출하면 500 응답의 JSON 본문이 데이터처럼 앱에 전달됩니다.

`request.catch(() => {})`가 없으면 메인 JS 번들이 Promise를 꺼내기 전에 네트워크 오류가 났을 때 브라우저에서 처리되지 않은 거부(unhandled rejection)가 발생합니다. 거부된 결과는 Promise를 꺼낸 쪽에 그대로 전달됩니다.

## 요청 꺼내기

메인 JS 번들에서는 `window`에 보관한 요청을 읽으면서 바로 삭제하세요. 라이브러리는 처음 데이터를 가져올 때만 이 요청을 사용하고 재시도와 refetch 때는 새 요청을 보냅니다.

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

이 방법은 페이지가 로드되자마자 가져오는 데이터에만 사용하세요. 요청은 꺼낼 때까지 `window`에 남아 있습니다. 예를 들어 저장된 캐시(persisted cache)가 아직 유효해서 로드 시점에 데이터를 가져오지 않으면 첫 refetch가 새 요청을 보내지 않고 페이지 로드 때의 응답을 가져갑니다.

## TanStack Query

`queryFn`에서 요청을 꺼내세요.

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

컴포넌트가 어디에서 렌더링되는지에 따라 사용할 수 있는 API가 다릅니다. 여기서 클라이언트 사이드에서만 렌더링한다는 것은, 빌드 시점이나 서버에서는 폴백(fallback)을 렌더링하고 컴포넌트는 하이드레이션 이후에 렌더링한다는 뜻입니다.

| API | 빌드 시점이나 서버에서 렌더링 | 클라이언트 사이드에서만 렌더링 |
|-----|-------------------------------|--------------------------------|
| `useQuery` | 사용 | 사용 |
| `useSuspenseQuery` | 사용하지 않음 | 사용 |
| 앱 시작 시점의 `queryClient.query` | 사용하지 않음 | `staleTime`을 설정해 사용 |

- **`useSuspenseQuery`**: 빌드 시점이나 서버에서 렌더링하는 컴포넌트에 쓰면 오류가 발생합니다. `useQuery`와 달리 렌더링하는 동안 `queryFn`을 실행하는데, 그곳에는 넘겨받을 요청이 없고 `/api/home`과 같은 상대 URL은 요청할 수 없기 때문입니다. React는 오류를 보고한 뒤 해당 컴포넌트를 클라이언트 사이드에서 대신 렌더링합니다.
- **앱 시작 시점의 `queryClient.query`**: 빌드 시점이나 서버에서 렌더링한 컴포넌트에 쓰면 하이드레이션 불일치 오류가 발생할 수 있습니다. React가 하이드레이션하기 전에 캐시가 채워지면 첫 클라이언트 렌더링이 서버 HTML과 달라지기 때문입니다. 클라이언트 사이드에서만 렌더링하는 컴포넌트는 마운트될 때 데이터가 훅의 `staleTime`보다 오래됐으면 요청을 한 번 더 보냅니다. `useQuery`의 기본값은 0입니다. `queryClient.query`는 TanStack Query 5.102에서 추가됐습니다. 이전 버전에서는 `prefetchQuery`를 사용하세요.
- **React 19의 `useSuspenseQuery`**: React 19는 [`<Suspense>`](https://react.dev/reference/react/Suspense#caveats)의 폴백을 표시한 뒤 300ms 동안 내용 표시를 미룰 수 있습니다. 그래서 응답이 이미 도착해 있어도 `useQuery`보다 늦게 표시될 수 있습니다.

## SWR

fetcher에서 요청을 꺼내세요.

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

## 파라미터가 있는 요청

상품 ID와 같은 URL 파라미터에 따라 요청이 달라진다면 속성을 `{ id: string; request: Promise<Response> }`로 선언해 ID를 Promise와 함께 보관하고 같은 ID일 때만 꺼내세요. ID를 확인하지 않으면 다른 상품의 쿼리가 이 응답을 가져갈 수 있습니다.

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

## 인라인 스크립트에서 응답 본문 읽기

[런타임에 결정되는 리소스 프리로드](./use-cases.md#런타임에-결정되는-리소스-프리로드)처럼 LCP 이미지를 프리로드하려면 응답의 복제본을 읽으세요. 본문은 한 번만 읽을 수 있고 메인 JS 번들도 원본을 읽어야 합니다.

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

인라인 스크립트는 메인 JS 번들이 로드되기 전에 이 콜백을 연결하므로 원본 본문을 읽기 전에 항상 복제본이 만들어집니다.
