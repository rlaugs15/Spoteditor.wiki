# 📘 장소 API 명세서

## [GET] /api/places/bookmark

 - **설명**: 사용자가 북마크한 장소 리스트 조회
 - **Method**: GET
 - **인증**: 필요

### 캐싱 정보

 - **SSR**: `getBookmarkedPlaces(params)`
   - 태그: `cacheTags.placeBookmarkList(params)` 또는 `place:bookmark:all`
 - **CSR**: `usePlacesBookmark(params)`
   - 쿼리 키: `placeKeys.bookmarkList(params)`

### Request Query

| Name          | Type   | Required | Description   |
| ------------- | ------ | -------- | ------------- |
| `userId`      | string | Yes    | 현재 로그인한 유저 ID |
| `currentPage` | number | No       | 기본값: 1        |
| `pageSize`    | number | No       | 기본값: 12       |


## [GET] /api/place/bookmark/check?placeId={placeId}

 - **설명**: 특정 장소가 북마크되어 있는지 확인
 - **Method**: GET
 - **인증**: 필요

### 캐싱 정보

 - **SSR**: 없음
 - **CSR**: `usePlaceBookmarkCheck()`
   - 쿼리 키: `placeKeys.bookmarkStatus(placeId, userId)`

## [POST] /api/place/bookmark/check?placeId={placeId}

 - **설명**: 장소 북마크 등록
 - **Method**: POST
 - **인증**: 필요

### 캐시 무효화

 - **SSR**
```ts
globalTags.placeBookmarkAll
```

 - **CSR**
```ts
placeKeys.bookmarkStatus(placeId, userId)
```

## [DELETE] /api/place/bookmark/check?placeId={placeId}

 - **설명**: 특정 장소가 북마크되어 있는지 확인
 - **Method**: GET
 - **인증**: 필요

### 캐싱 정보

 - **SSR**: 없음
 - **CSR**: `usePlaceBookmarkCheck()`
   - 쿼리 키: `placeKeys.bookmarkStatus(placeId, userId)`

## [POST] /api/place/bookmark/check?placeId={placeId}

 - **설명**: 장소 북마크 해제
 - **Method**: DELETE
 - **인증**: 필요

### 캐시 무효화

 - **SSR**
```ts
globalTags.placeBookmarkAll
```

 - **CSR**
```ts
placeKeys.bookmarkStatus(placeId, userId)
```

## 관련 TanStack Query 훅

| 훅 이름                         | 설명               |
| ---------------------------- | ---------------- |
| `usePlacesBookmark()`        | 북마크한 장소 리스트 조회   |
| `usePlaceBookmarkCheck()`    | 특정 장소의 북마크 상태 확인 |
| `usePlaceBookmarkMutation()` | 북마크 등록/해제 (토글)   |