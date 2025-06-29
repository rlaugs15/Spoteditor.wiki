## 개요

이 문서는 **Spoteditor 프로젝트의 데이터베이스 구조**를 보여주는 ERD입니다.  
- 인증 데이터: `auth` 스키마 (예: `auth_users`)
- 실제 앱 데이터: `public` 스키마 (예: `log`, `place`, `public_users` 등)

## ERD 전체 구조

<img width="700" alt="ERD" src="https://github.com/user-attachments/assets/dd1a5429-3bce-445c-b0d8-6074385b77cb" />

## 주요 테이블 설명

| 테이블명 | 설명 |
|----------|------|
| `public_users` | 사용자 공개 프로필 정보 (닉네임, 프로필 이미지 등) |
| `auth_users` | Supabase 인증 계정 정보 (이메일, 로그인 관련 필드) |
| `log` | 사용자 여행 로그 (제목, 설명, 썸네일 포함) |
| `place` | 로그에 포함된 장소 정보 (주소, 이름, 설명) |
| `place_images` | 장소에 첨부된 이미지 리스트 |
| `log_tag` | 로그에 연결된 태그 및 카테고리 |
| `address` | 로그에 연결된 주소 정보 (시, 군, 구 등) |
| `log_bookmark`, `place_bookmark` | 유저의 북마크 기록 |
| `follow` | 유저 간 팔로우 관계 (N:M) |

## 테이블 관계 요약

| 관계 종류       | 출발 테이블         | 관계 타입 | 도착 테이블           | 설명                           |
| ----------- | -------------- | ----- | ---------------- | ---------------------------- |
| 1\:N        | `public_users` | 1\:N  | `log`            | 한 유저가 여러 개의 로그를 등록할 수 있음     |
| 1\:N        | `public_users` | 1\:N  | `log_bookmark`   | 유저가 여러 로그를 북마크할 수 있음         |
| 1\:N        | `public_users` | 1\:N  | `place_bookmark` | 유저가 여러 장소를 북마크할 수 있음         |
| 1\:N        | `log`          | 1\:N  | `place`          | 하나의 로그에 여러 장소가 포함될 수 있음      |
| 1\:N        | `log`          | 1\:N  | `address`        | 로그에 여러 주소 정보가 연결될 수 있음       |
| 1\:N        | `log`          | 1\:N  | `log_tag`        | 로그에 여러 태그가 연결될 수 있음          |
| 1\:N        | `place`        | 1\:N  | `place_images`   | 장소에 여러 이미지가 첨부될 수 있음         |
| N\:M (Self) | `public_users` | N\:M  | `public_users`   | 유저 간 팔로우 관계 (자기 자신과의 다대다 관계) |
| 1:1         | `auth_users`   | 1:1   | `public_users`   | 인증 계정 ↔ 공개 프로필 매핑 관계         |





