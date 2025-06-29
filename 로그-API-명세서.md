# 📘 로그 API 명세서

## [GET] `/api/logs`

- **설명**: 전체 로그 또는 특정 유저의 로그 리스트 조회  
- **Method**: GET
- **인증**: 불필요

### 캐싱 정보

- SSR: `getLogs(params)`  
  - 태그: `cacheTags.logList(params)` 또는 `cacheTags.logListByUser(params)`
- CSR: `useLogs(params)`  
  - 쿼리 키: `logKeys.list(params)` 또는 `logKeys.listByUser(params)`

### Request Query

| Name        | Type   | Required | Description                     |
|-------------|--------|----------|---------------------------------|
| `userId`    | string | No       | 특정 유저의 로그만 조회         |
| `currentPage` | number | No     | 기본값: 1                       |
| `pageSize`  | number | No       | 기본값: 12                      |
| `sort`      | string | No       | `'latest'` 또는 `'popular'`     |


## [GET] `/api/logs/bookmark`

- **설명**: 특정 유저가 북마크한 로그 리스트 조회  
- **Method**: GET
- **인증**: 필요

### 캐싱 정보

- SSR: `getBookmarkLogs(params)`  
  - 태그: `cacheTags.logBookmarkList(params)`
- CSR: `useLogsBookmark(params)`  
  - 쿼리 키: `logKeys.bookmarkList(params)`

### Request Query

| Name        | Type   | Required | Description                     |
|-------------|--------|----------|---------------------------------|
| `userId`    | string | Yes       | 현재 로그인한 유저 ID           |
| `currentPage` | number | No     | 기본값: 1                       |
| `pageSize`  | number | No       | 기본값: 12                      |

## [GET] `/api/logs/search`

- **설명**: 키워드, 지역 기반 검색  
- **Method**: GET
- **인증**: 불필요

### 캐싱 정보

- **SSR**: `getSearchLogs(params)`  
  - 태그: `cacheTags.searchList(params)`
- **CSR**: `useSearchLogs(params)`  
  - 쿼리 키: `searchKeys.list(params)`

### Request Query

| Name        | Type   | Required | Description                  |
|-------------|--------|----------|------------------------------|
| `keyword`   | string | No       | 제목/장소명/주소 검색        |
| `city`      | string | No       | 예: "서울"                   |
| `sigungu`   | string | No       | 예: "강남구"                 |
| `currentPage` | number | No     | 기본값: 1                    |
| `pageSize`  | number | No       | 기본값: 12                   |

## [GET] /api/log/:id

- **설명**: 단일 로그 상세 조회  
- **Method**: GET
- **인증**: 불필요

### 캐싱 정보

- **SSR**: `getLogById(logId)`  
  - 태그: `cacheTags.logDetail(logId)`
- **CSR**: `useLogDetail(logId)`  
  - 쿼리 키: `logKeys.detail(logId)`

## [GET] `/api/log/bookmark/check?logId={logId}`

- **설명**: 특정 로그가 북마크 상태인지 확인  
- **Method**: GET
- **인증**: 필요

### 캐싱 정보

- **SSR**: 없음
- **CSR**: `useLogBookmarkCheck()`  
  - 쿼리 키: `logKeys.bookmarkStatus(logId, userId)`


## [POST] `/api/log/bookmark/check?logId={logId}`

- **설명**: 로그 북마크 등록  
- **Method**: POST
- **인증**: 필요

### 캐시 무효화

- **SSR**
```ts
globalTags.logBookmarkAll
```

- **CSR**
```ts
logKeys.bookmarkStatus(...)
```


## [DELETE] `/api/log/bookmark/check?logId={logId}`

- **설명**: 로그 북마크 제거  
- **Method**: DELETE
- **인증**: 필요

### 캐시 무효화

- **SSR**
```ts
globalTags.logBookmarkAll
```

- **CSR**
```ts
logKeys.bookmarkStatus(...)
```

## [POST] `/api/log`

- **설명**: 로그 생성 (썸네일/장소 이미지 업로드 포함)
- **Method**: POST (클라이언트 → 서버 액션)
- **인증**: 필요
- **Request**: `FormData`

### 캐시 무효화

- **SSR**
```ts
globalTags.logAll,
globalTags.logListAll,
globalTags.searchAll
```

- **CSR**
```ts
logKeys.all,
searchKeys.all
```

## [DELETE] `/api/log/:id`

- **설명**: 로그 삭제 및 스토리지/캐시 제거  
- **Method**: DELETE (서버 액션 내부에서 실행됨)
- **인증**: 필요

### 캐시 무효화

- **SSR**
```ts
globalTags.logAll,
globalTags.logListAll,
globalTags.logBookmarkAll,
globalTags.placeListAll,
globalTags.searchAll
```

 - **CSR**
```ts
logKeys.all,
placeKeys.all,
searchKeys.all
```

## [PUT] `/api/log/:id`

- **설명**: 로그 수정  
- **Method**: PUT
- **인증**: 필요
- **Request**: `FormData`

### 캐시 무효화

 - **SSR**
```ts
globalTags.logAll,
globalTags.logBookmarkAll,
globalTags.logListAll,
globalTags.placeAll,
globalTags.placeBookmarkAll,
globalTags.placeListAll,
globalTags.searchAll,
```

- **CSR**
```ts
logKeys.all,
placeKeys.all,
searchKeys.all
```

## 관련 탠스택 쿼리 훅

| 훅 이름                   | 설명                          |
|---------------------------|-------------------------------|
| `useLogs()`               | 전체/유저 로그 리스트 조회     |
| `useLogsBookmark()`       | 북마크한 로그 리스트 조회      |
| `useLogBookmarkCheck()`   | 북마크 상태 확인              |
| `useLogBookmarkMutation()`| 북마크 토글                   |
| `useLogCreateMutation()`  | 로그 생성                    |
| `useLogDeleteMutation()`  | 로그 삭제                    |
| `useLogEditMutation()`    | 로그 수정                    |
