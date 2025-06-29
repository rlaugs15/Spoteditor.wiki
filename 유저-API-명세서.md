# 유저 API 명세서

## [GET] /api/user

- **설명**: 현재 로그인한 유저 정보 조회
- **Method**: GET
- **인증**: 필요

### 캐싱 정보

- **SSR**: `unstable_cache`
  - 태그: `cacheTags.me()`, `globalTags.userAll`
- **CSR**: `useUser()`
  - 쿼리 키: `userKeys.me()`
  - staleTime: `Infinity`

### Response

```json
{
  "success": true,
  "user": {
    "user_id": "user-123",
    "nickname": "홍길동",
    "image_url": "https://...",
    "description": "소개글",
    "insta_id": "@hong",
    "followerCount": 12,
    "followingCount": 5
  }
}
```

## [GET] /api/public-user?userId={userId}

- **설명**: 특정 유저의 공개 프로필 정보 조회
- **Method**: GET
- **인증**: 불필요

### 캐싱 정보

- **SSR**: `unstable_cache`
  - 태그: `cacheTags.publicUser(userId)`, `globalTags.userAll`
- **CSR**: `usePublicUser(userId)`
  - 쿼리 키: `userKeys.publicUser(userId)`
  - staleTime: `5분`

### Response

```json
{
  "success": true,
  "user": {
    "user_id": "user-456",
    "nickname": "공개유저",
    "image_url": null,
    "description": "공개 프로필입니다",
    "insta_id": null,
    "followerCount": 20,
    "followingCount": 8
  }
}
```

## [PATCH] (서버 액션) patchUser()

- **설명**: 현재 유저의 프로필 정보 수정
- **Method**: PATCH
- **인증**: 필요

### Response

```ts
{
  userId: string;
  nickname?: string | null;
  image_url?: string | null;
  insta_id?: string | null;
  description?: string | null;
}
```

### 캐시 무효화

- **SSR**
```ts
globalTags.userAll
globalTags.logAll
globalTags.logListAll
globalTags.logBookmarkAll
globalTags.searchAll
```

- **CSR**
```ts
userKeys.me()
userKeys.publicUser()
logKeys.all
searchKeys.all
```

## [POST] `/api/user` - 계정 삭제

### 요청 정보

- **Method**: POST
- **Endpoint**: `/api/user`
- **인증**: 필요
- **Request Body**: 없음

### 캐시 무효화

- **SSR**
```ts
globalTags.userAll,
globalTags.followAll,
globalTags.logAll,
globalTags.logListAll,
globalTags.logBookmarkAll,
globalTags.placeAll,
globalTags.placeListAll,
globalTags.placeBookmarkAll,
globalTags.searchAll
```

 - **CSR**
```ts
userKeys.all,
followKeys.all,
logKeys.all,
placeKeys.place,
searchKeys.all
```

## [POST] (서버 액션) logout()

- **설명**: 로그아웃 처리
- **Method**: POST
- **인증**: 필요

### 캐시 무효화
```ts
cacheTags.me()
```

> **왜 DELETE가 아닌 POST인가?**
>  - **Route Handler 제한**
>    - route.ts는 DELETE를 정의할 수 있지만, 클라이언트에서 fetch('/api/user', { method: 'DELETE' })를 호출하면 CORS preflight 문제 또는 CSRF 보호 때문에 브라우저가 더 민감하게 반응할 수 있음
>  - **Form Action 호환성**
>    - HTML의 `<form method="POST">`는 기본적으로 POST만 지원 -> 서버 액션과의 통합을 고려할 때 POST가 범용적