## ✅ ApiResponse<T> 타입

모든 API는 아래와 같은 공통 형태의 응답을 반환합니다:

```ts
type ApiResponse<T> =
  | {
      success: true;
      data: T;
      meta?: {
        pagination?: {
          currentPage: number;
          pageSize: number;
          totalPages: number;
          totalItems: number;
          sort?: 'popular' | 'latest'; // 정렬 기준
        };
        httpStatus?: number; // HTTP 상태 코드
      };
    }
  | {
      success: false;
      msg?: string;         // 에러 메시지
      errorCode?: string;   // 에러 코드 (예: LOG.NOT_FOUND)
    };
```

<br/>

## 📦 응답 예시

### ✅ 성공 응답 (리스트)

```json
{
  "success": true,
  "data": [
    {
      "log_id": "abc-123",
      "title": "강릉 여행기"
    }
  ],
  "meta": {
    "pagination": {
      "currentPage": 1,
      "pageSize": 12,
      "totalPages": 5,
      "totalItems": 60,
      "sort": "latest"
    },
    "httpStatus": 200
  }
}
```

### ❌ 실패 응답

```json
{
  "success": false,
  "msg": "로그를 찾을 수 없습니다.",
  "errorCode": "LOG.NOT_FOUND"
}
```

<br/>

## 🧾 실제 응답 예시: 단일 로그 조회
`fetchLog(logId: string): Promise<ApiResponse<DetailLog>>`

### ✅ 성공

```json
{
  "success": true,
  "data": {
    "log_id": "abc-123",
    "title": "강릉 여행기",
    "users": {
      "nickname": "홍길동",
      "image_url": "https://example.com/image.jpg"
    },
    "place": [...],
    "log_tag": [...],
    "address": {...}
  }
}
```

### ❌ 실패

```json
{
  "success": false,
  "msg": "해당 로그를 찾을 수 없습니다.",
  "errorCode": "LOG.NOT_FOUND"
}
```

<br/>

## ⚙️ 응답 규칙 요약

* 모든 응답은 `success: true` 또는 `success: false`로 분기합니다.
* 실패 응답에는 항상 `msg`와 `errorCode`가 포함됩니다.
* 페이징이 필요한 경우 `meta.pagination` 필드가 포함됩니다.
* 정렬 기준은 `meta.pagination.sort`에 명시되며 다음 중 하나입니다:

  * `"latest"`: 최신순
  * `"popular"`: 인기순

<br/>

## 🧩 예외 응답: 단순 상태 응답 (예: 북마크 상태)

복잡한 데이터를 포함하지 않고, 특정 상태를 단순히 반환할 때는 별도의 응답 타입을 사용할 수 있습니다.

```ts
type BookmarkResponse = {
  success: boolean;
  isBookmark: boolean;
  msg?: string;
};
```

### 예시

```json
{
  "success": true,
  "isBookmark": false
}
```

<br/>

## 📎 활용 팁

* `success`만으로 클라이언트의 흐름 제어 가능
* 프론트엔드는 `msg` 또는 `errorCode`를 통해 에러 메시지 처리
* 페이지네이션, 정렬이 필요한 목록형 API는 `meta.pagination` 기준 활용
