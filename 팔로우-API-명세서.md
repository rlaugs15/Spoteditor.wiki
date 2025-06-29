# 📘 팔로우 API 명세서

## [GET] /api/follow

* **설명**: 내가 특정 유저를 팔로우 중인지 여부 확인
* **Method**: GET
* **인증**: 필요

### Request Query

| Name     | Type   | Required | Description |
| -------- | ------ | :--------: | ----------- |
| `userId` | string | Yes      | 대상 유저의 ID   |

### Response

```ts
interface FollowResponse {
  success: boolean;
  isFollowing: boolean;
}
```

### CSR

* **Hook**: `useIsFollowing(userId)`
* **Query Key**: `followKeys.status(userId)`

## [POST] /api/follow

* **설명**: 특정 유저를 팔로우
* **Method**: POST
* **인증**: 필요

### Request Query

| Name     | Type   | Required | Description  |
| -------- | ------ | :--------: | ------------ |
| `userId` | string | Yes      | 팔로우 대상 유저 ID |

### 캐시 무효화

```ts
followKeys.status(userId)
userKeys.publicUser(userId)
userKeys.me()
```

### CSR

* **Hook**: `useFollowMutation()`


## [DELETE] /api/follow

* **설명**: 특정 유저 언팔로우
* **Method**: DELETE
* **인증**: 필요

### Request Query

| Name     | Type   | Required | Description   |
| -------- | ------ | :--------: | ------------- |
| `userId` | string | Yes      | 언팔로우 대상 유저 ID |

### 캐시 무효화

```ts
followKeys.status(userId)
userKeys.publicUser(userId)
userKeys.me()
```

### CSR

* **Hook**: `useFollowMutation()`

## [GET] /api/followers

* **설명**: 특정 유저를 팔로우하는 사람 목록 (팔로워)
* **Method**: GET
* **인증**: 불필요

### Request Query

| Name          | Type   | Required | Default | Description |
| :-------------: | ------ | :--------: | :-------: | ----------- |
| `userId`      | string | Yes      |         | 대상 유저 ID    |
| `currentPage` | number | No       | 1       | 현재 페이지 번호   |
| `pageSize`    | number | No       | 10      | 페이지 당 항목 수  |

### Response

```ts
type Follower = {
  user_id: string;
  nickname: string;
  image_url: string;
};

type FollowersResponse = ApiResponse<Follower[]>;
```

### CSR

* **Hook**: `useFollowers({ userId })`
* **Query Key**: `followKeys.followerList({ ...params })`
* **Pagination**: `useInfiniteQuery` 사용

## [GET] `/api/followings`

* **설명**: 특정 유저가 팔로우한 사람 목록 (팔로잉)
* **Method**: GET
* **인증**: 불필요

### Request Query

| Name          | Type   | Required | Default | Description |
| :-------------: | ------ | :--------: | :-------: | ----------- |
| `userId`      | string | Yes      |         | 대상 유저 ID    |
| `currentPage` | number | No       | 1       | 현재 페이지 번호   |
| `pageSize`    | number | No       | 10      | 페이지 당 항목 수  |

### Response

```ts
type Following = {
  user_id: string;
  nickname: string;
  image_url: string;
};

type FollowingsResponse = ApiResponse<Following[]>;
```

### CSR

* **Hook**: `useFollowings({ userId })`
* **Query Key**: `followKeys.followingList({ ...params })`
* **Pagination**: `useInfiniteQuery` 사용

## 관련 React Query 훅 요약

| 훅 이름                        | 설명                |
| --------------------------- | ----------------- |
| `useIsFollowing(userId)`    | 팔로우 상태 조회         |
| `useFollowMutation()`       | 팔로우/언팔로우 처리       |
| `useFollowers({ userId })`  | 나를 팔로우한 사람 리스트 조회 |
| `useFollowings({ userId })` | 내가 팔로우한 사람 리스트 조회 |
