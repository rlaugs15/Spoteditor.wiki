## 문제 배경

 - SSR과 SEO는 챙기고 싶지만, 클라이언트에서의 실시간 상태 관리도 필요
 - Supabase/Prisma 기반 데이터는 보안상 클라이언트에서 직접 다루기 어려움
 - 캐시된 데이터를 효율적으로 재사용하면서도 새로운 데이터가 반영되지 않는 문제가 발생
 - SSR과 CSR 캐시가 따로 놀아 동기화가 깨지는 문제도 종종 있었음

## 목표
 - 민감 정보는 안전하게 보호
 - 초기 렌더링은 빠르고 깔끔하게
 - 상태 관리는 클라이언트에서 유지
 - 같은 데이터에 대해 SSR/CSR 모두 따로 fetch하지 않고 동기화된 캐싱 전략 확보

## 선택한 전략 요약

| 전략                                        | 사용 이유                               | 활용 시점                |
| ----------------------------------------- | ----------------------------------- | -------------------- |
| **`/api` + useQuery**               | 보안이 중요한 로그인 유저 정보는 CSR에서 안전하게 fetch | `/api/me`, 마이페이지     |
| **`dehydrate + HydrationBoundary`** | SSR + CSR + 상태 관리까지 모두 만족, SEO 가능   | 공개 게시판, 피드 등 대부분 페이지 |

## 전략 상세 설명

### 전략1: /api + 클라이언트 fetch

 - **문제**
   - 로그인 유저 정보는 Supabase 세션 기반이라 SSR에서 직접 사용하면 민감 데이터가 노출될 수 있음

 - **해결 방식**
   - `/api/me` API 라우트에서 Supabase를 통해 유저 정보 조회
   - 클라이언트에서는 TanStack Query로 안전하게 상태 관리

```ts
// /api/me
export async function GET() {
  const user = await getUser(); // 서버 캐시 함수
  return NextResponse.json({ user });
}
```

```ts
// useUser 훅
const useUser = () =>
  useQuery({
    queryKey: ['user'],
    queryFn: async () => (await fetch('/api/me')).json().then((res) => res.user),
  });
```

 - 민감 정보 보호 + 클라이언트 상태관리 가능

### 전략 2: dehydrate + HydrationBoundary

 - **문제**
   - 같은 데이터를 사용하더라도 SSR과 CSR로 따로 캐시하여 불편
   - 그로인해 SSR과 CSR 캐시가 따로 놀아 동기화가 깨지는 문제
   - 동일 데이터를 각각 다시 fetch하면서 불필요한 **중복 요청** 발생

 - **해결 방식**
   - 서버 컴포넌트에서 `queryClient.prefetchQuery()`로 쿼리 수행
   - `dehydrate()`로 서버 상태를 클라이언트로 전달
   - 클라이언트에서 useQuery()로 그대로 재사용

```ts
// 서버 컴포넌트
await queryClient.prefetchQuery({
  queryKey: ['logs'],
  queryFn: () => fetchLogs(), // 데이터를 fetch하는 서버 모듈 함수
});

return (
  <HydrationBoundary state={dehydrate(queryClient)}>
    <ClientLogList /> //서버 데이터를 공유받을 클라이언트 컴포넌트
  </HydrationBoundary>
);
```

```ts
// 클라이언트 컴포넌트 (ClientLogList)
const { data } = useQuery({
  queryKey: ['logs'],
  queryFn: () => fetch('/api/logs').then((res) => res.json()), // fallback
});
```

 - 빠른 렌더링 + 상태관리 + 캐시 재사용 + SEO 확보

> **오해 주의**  
>HydrationBoundary의 children에는 반드시 클라이언트 컴포넌트만 들어가야 하는 것은 아니다.  
>`useQuery()`를 사용하는 컴포넌트만 클라이언트 컴포넌트이면 충분하다.  
>즉, HydrationBoundary 내부에 **서버 컴포넌트도 포함 가능**하며, 필요한 부분만 클라이언트 컴포넌트로 분리해서 사용하면 된다.  

## 캐시 무효화 전략

### 캐시 계층 및 동기화 방식

| 계층               | 캐시 방식                            | 무효화 방법                       | 위치    |
| ---------------- | -------------------------------- | ---------------------------- | ----- |
| 클라이언트 (TanStack) | useQuery 내부 캐시                   | `removeQueries(['key'])` | CSR   |
| 서버 (fetch 캐시)    | `fetch(..., { next: { tags } })` | `revalidateTag('tag')`       | SSR   |
| DB 쿼리 결과         | Prisma/Supabase 쿼리               | 직접 갱신                        | 서버/DB |

 - CSR + SSR 캐시 동기화가 필요한 경우, 클라이언트와 서버 각각에서 명시적으로 캐시 무효화가 필요

### 예시

#### 서버 라우트 핸들러 (SSR 무효화)
```ts
// app/api/posts/[id]/route.ts
import { revalidateTag } from 'next/cache';

export async function PUT(req: Request, { params }) {
  const updated = await updatePost(params.id, await req.json());
  await revalidateTag(`post:${params.id}`); // SSR 캐시 무효화
  return NextResponse.json(updated);
}
```

#### 클라이언트 훅 (CSR 무효화)
```ts
// hooks/useUpdatePost.ts
import { useMutation, useQueryClient } from '@tanstack/react-query';

const useUpdatePost = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (data) =>
      fetch(`/api/posts/${data.id}`, {
        method: 'PUT',
        body: JSON.stringify(data),
      }),
    onSuccess: (_, data) => {
      queryClient.removeQueries({ queryKey: ['post', data.id] }); // CSR 무효화
    },
  });
};
```

### 무효화 전략 요약표
| 항목               | 적용 위치          | 예시 함수                             |
| ---------------- | -------------- | --------------------------------- |
| **SSR 캐시 무효화**   | Route Handler  | `revalidateTag('post:123')`       |
| **CSR 캐시 무효화**   | useMutation 내부 | `queryClient.removeQueries()` |
| **쿼리 키 → 태그 통일** | queryKeys.ts   | `['post', id]` ↔ `'post:id'`      |
