## 문제 배경

 - SSR과 SEO는 챙기고 싶지만, 클라이언트에서의 실시간 상태 관리도 필요
 - Supabase/Prisma 기반 데이터는 보안상 클라이언트에서 직접 다루기 어려움
 - 캐시된 데이터를 효율적으로 재사용하면서도 새로운 데이터가 반영되지 않는 문제가 발생
 - SSR과 CSR 캐시가 따로 놀아 동기화가 깨지는 문제도 종종 있었음

## 목표
 - 민감 정보는 안전하게 보호
 - 초기 렌더링은 빠르고 깔끔하게
 - 상태 관리는 클라이언트에서 유지
 - SSR/CSR 모두 동기화된 캐싱 전략 확보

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
   - 서버에서 데이터를 가져와도 클라이언트에서 상태 관리가 안 되어 불편
   - 클라이언트에서 다시 fetch하면 **중복 요청** 발생

 - **해결 방식**
   - 서버 컴포넌트에서 `queryClient.prefetchQuery()`로 쿼리 수행
   - `dehydrate()`로 서버 상태를 클라이언트로 전달
   - 클라이언트에서 useQuery()로 그대로 재사용

```ts
// 서버 컴포넌트
await queryClient.prefetchQuery({
  queryKey: ['logs'],
  queryFn: () => getLogs(), // 서버 캐시 함수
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

## 캐시 무효화 전략

### 캐시 계층 및 동기화 방식

| 계층               | 캐시 방식                            | 무효화 방법                       | 위치    |
| ---------------- | -------------------------------- | ---------------------------- | ----- |
| 클라이언트 (TanStack) | useQuery 내부 캐시                   | `removeQueries(['key'])` | CSR   |
| 서버 (fetch 캐시)    | `fetch(..., { next: { tags } })` | `revalidateTag('tag')`       | SSR   |
| DB 쿼리 결과         | Prisma/Supabase 쿼리               | 직접 갱신                        | 서버/DB |

 - CSR + SSR 동기화 필요 시 removeQueries와 revalidateTag를 동시에 사용

## 예시
```ts
// 글 작성 후 SSR + CSR 동기화
await createLogs();
revalidateTag('logs'); // SSR 무효화
queryClient.removeQueries({ queryKey: ['logs'] }); // CSR 무효화
```
```tsx
// 클라이언트에선 캐시된 쿼리 자동 리패치
useQuery({
  queryKey: ['logs'],
  queryFn: fetchLogs,
});
```

