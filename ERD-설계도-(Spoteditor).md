## 개요

이 문서는 **Spoteditor 프로젝트의 데이터베이스 구조**를 보여주는 ERD입니다.

* 인증 데이터: `auth` 스키마 (예: `auth_users`)
* 실제 앱 데이터(한국어): `public` 스키마
* 실제 앱 데이터(영문): `en` 스키마 (다국어 지원용)

## ERD 전체 구조

### public 스키마 (기본 데이터)

<img width="700" alt="ERD" src="https://github.com/user-attachments/assets/fd9f7002-cfb6-4aea-a444-a101dd20d098" />


### en 스키마 (영문 데이터)

<img width="700" alt="ERD" src="https://github.com/user-attachments/assets/9669367c-f033-4765-b33a-a0f23b1925a7" />


## 주요 테이블 설명

### public 스키마

| 테이블명             | 설명                             |
| ---------------- | ------------------------------ |
| `public_users`   | 사용자 공개 프로필 정보 (닉네임, 프로필 이미지 등) |
| `log`            | 사용자 여행 로그 (제목, 설명, 썸네일 포함)     |
| `place`          | 로그에 포함된 장소 정보 (주소, 이름, 설명)     |
| `place_images`   | 장소에 첨부된 이미지 리스트                |
| `log_tag`        | 로그에 연결된 태그 및 카테고리              |
| `address`        | 로그에 연결된 주소 정보 (시, 군, 구 등)      |
| `log_bookmark`   | 유저의 로그 북마크 기록                  |
| `place_bookmark` | 유저의 장소 북마크 기록                  |
| `follow`         | 유저 간 팔로우 관계 (N\:M)             |


### en 스키마

| 테이블명                | 설명               |
| ------------------- | ---------------- |
| `log_en`            | 영어 버전 여행 로그      |
| `place_en`          | 영어 버전 장소 정보      |
| `place_images_en`   | 영어 버전 장소 이미지 리스트 |
| `log_tag_en`        | 영어 버전 태그 및 카테고리  |
| `address_en`        | 영어 버전 주소 정보      |
| `log_bookmark_en`   | 영어 버전 로그 북마크 기록  |
| `place_bookmark_en` | 영어 버전 장소 북마크 기록  |


## 테이블 관계 요약

### public 스키마 관계

| 관계 종류      | 출발 테이블         | 관계 타입 | 도착 테이블           | 설명                 |
| ---------- | -------------- | ----- | ---------------- | ------------------ |
| 1\:N       | `public_users` | 1\:N  | `log`            | 한 유저가 여러 개의 로그를 등록 |
| 1\:N       | `public_users` | 1\:N  | `log_bookmark`   | 유저가 여러 로그를 북마크     |
| 1\:N       | `public_users` | 1\:N  | `place_bookmark` | 유저가 여러 장소를 북마크     |
| 1\:N       | `log`          | 1\:N  | `place`          | 하나의 로그에 여러 장소 포함   |
| 1\:N       | `log`          | 1\:N  | `address`        | 로그에 여러 주소 연결       |
| 1\:N       | `log`          | 1\:N  | `log_tag`        | 로그에 여러 태그 연결       |
| 1\:N       | `place`        | 1\:N  | `place_images`   | 장소에 여러 이미지 첨부      |
| N\:M(Self) | `public_users` | N\:M  | `public_users`   | 유저 간 팔로우 관계        |
| 1:1        | `auth_users`   | 1:1   | `public_users`   | 인증 계정 ↔ 공개 프로필 매핑  |


### en 스키마 관계

| 관계 종류 | 출발 테이블         | 관계 타입 | 도착 테이블              | 설명                   |
| ----- | -------------- | ----- | ------------------- | -------------------- |
| 1\:N  | `public_users` | 1\:N  | `log_en`            | 한 유저가 여러 개의 영어 로그 등록 |
| 1\:N  | `public_users` | 1\:N  | `log_bookmark_en`   | 유저가 여러 영어 로그 북마크     |
| 1\:N  | `public_users` | 1\:N  | `place_bookmark_en` | 유저가 여러 영어 장소 북마크     |
| 1\:N  | `log_en`       | 1\:N  | `place_en`          | 영어 로그에 여러 장소 포함      |
| 1\:N  | `log_en`       | 1\:N  | `address_en`        | 영어 로그에 여러 주소 연결      |
| 1\:N  | `log_en`       | 1\:N  | `log_tag_en`        | 영어 로그에 여러 태그 연결      |
| 1\:N  | `place_en`     | 1\:N  | `place_images_en`   | 영어 장소에 여러 이미지 첨부     |


