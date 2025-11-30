# Project CRUD PRD — 프로젝트 CRUD 기능

## 1. 개요
관리자가 포트폴리오 프로젝트를 생성, 조회, 수정, 삭제할 수 있는 CRUD 기능을 제공합니다. 이를 통해 프로젝트 정보, 블로그 문서, Velog 연동 정보를 관리할 수 있습니다.

## 2. 핵심 기능

### 2.1 프로젝트 생성 (Create)
- **목적**: 새로운 포트폴리오 프로젝트를 추가
- **필수 필드**
  - 제목 (title)
  - 간단한 설명 (description): 프로젝트 카드에 표시될 요약 설명
  - 기술 스택 (stack)
- **선택 필드**
  - 주요 기능 목록 (itinerary)
  - 이미지/스크린샷 (souvenirs)
  - 데모 링크 (links.demo)
  - 레포지토리 링크 (links.repo)
  - 프로젝트 기간 (start_date, end_date)
  - 진행중 여부 (is_ongoing): true일 경우 end_date 무시
- **블로그 문서 자동 생성**
  - 프로젝트 생성 시 기본 overview 문서 자동 생성
  - overview 문서는 프로젝트의 상세 설명 역할
  - 프로젝트 카드의 "Read More" 버튼은 overview 문서로 연결
- **처리 흐름**
  1. 폼 유효성 검사 (제목, 간단한 설명, 기술 스택 필수)
  2. POST `/api/projects`
  3. slug 자동 생성 (제목 기반)
  4. 기본 overview 문서 자동 생성 (category: 'overview', title: 프로젝트 제목)
  5. 성공 시 프로젝트 상세 페이지로 리다이렉트

### 2.2 프로젝트 조회 (Read)
- **목적**: 프로젝트 목록 및 상세 정보 조회
- **엔드포인트**
  - `GET /api/projects`: 전체 프로젝트 목록 (페이지네이션 지원)
  - `GET /api/projects/:slug`: 특정 프로젝트 상세 정보
- **쿼리 파라미터**
  - `page`: 페이지 번호 (기본값: 1)
  - `limit`: 페이지당 항목 수 (기본값: 10)
  - `sort`: 정렬 기준 (start_date, title, updatedAt)
  - `order`: 정렬 순서 (asc, desc)
  - `search`: 제목/설명 검색
- **응답 형식**
  ```json
  {
    "data": [
      {
        "id": "uuid",
        "title": "프로젝트 제목",
        "slug": "project-slug",
        "description": "프로젝트 카드에 표시될 간단한 설명",
        "stack": ["React", "TypeScript"],
        "itinerary": ["기능 1", "기능 2"],
        "souvenirs": ["image1.jpg"],
        "links": {
          "demo": "https://demo.com",
          "repo": "https://github.com/user/repo"
        },
        "overviewDoc": {
          "slug": "overview",
          "title": "프로젝트 제목",
          "excerpt": "상세 설명 일부..."
        },
        "start_date": "2024-01-01",
        "end_date": "2024-06-30",
        "is_ongoing": false,
        "createdAt": "2024-01-01T00:00:00Z",
        "updatedAt": "2024-01-01T00:00:00Z"
      }
    ],
    "meta": {
      "total": 10,
      "page": 1,
      "limit": 10,
      "totalPages": 1
    }
  }
  ```
- **주요 변경사항**
  - `description`: 카드 요약용 간단한 설명
  - `overviewDoc`: 상세 설명이 담긴 overview 문서 정보 포함
  - `start_date`, `end_date`: 프로젝트 기간 (date 필드 대체)
  - `is_ongoing`: 진행중 여부 (true이면 end_date 무시)

### 2.3 프로젝트 수정 (Update)
- **목적**: 기존 프로젝트 정보 수정
- **엔드포인트**: `PATCH /api/projects/:slug`
- **수정 가능 필드**
  - 제목 (title)
  - 간단한 설명 (description)
  - 기술 스택 (stack)
  - 주요 기능 (itinerary)
  - 이미지 (souvenirs)
  - 링크 (links)
  - 시작일 (start_date)
  - 종료일 (end_date)
  - 진행중 여부 (is_ongoing)
- **주의사항**
  - 상세 설명은 overview 블로그 문서를 직접 수정
  - is_ongoing이 true이면 end_date는 무시됨
- **처리 흐름**
  1. 프로젝트 존재 여부 확인
  2. 수정할 필드만 업데이트 (Partial Update)
  3. updatedAt 자동 갱신
  4. 제목 변경 시 slug 재생성 (옵션)
  5. 성공 시 수정된 프로젝트 정보 반환
- **유효성 검사**
  - 제목: 1-100자
  - 설명: 1-1000자
  - 기술 스택: 최소 1개
  - URL 형식 검증 (links.demo, links.repo)
  - end_date는 start_date 이후여야 함 (is_ongoing이 false인 경우)

### 2.4 프로젝트 삭제 (Delete)
- **목적**: 프로젝트 및 관련 데이터 삭제
- **엔드포인트**: `DELETE /api/projects/:slug`
- **삭제 범위**
  - 프로젝트 기본 정보
  - 관련 블로그 문서 (cascade delete)
  - Velog 통계 데이터
  - 업로드된 이미지 파일
- **처리 흐름**
  1. 프로젝트 존재 여부 확인
  2. 관련 블로그 문서 삭제
  3. 이미지 파일 삭제
  4. 프로젝트 삭제
  5. 성공 시 204 No Content 반환
- **안전 장치**
  - 소프트 삭제 (deleted_at 컬럼 사용, 옵션)
  - 삭제 확인 다이얼로그
  - 관리자 권한 확인

## 3. 블로그 문서 CRUD

### 3.1 문서 생성
- **엔드포인트**: `POST /api/projects/:slug/docs`
- **필수 필드**
  - 카테고리 (category: overview | troubleshooting | technical | devlog | references)
  - 제목 (title)
  - 내용 (content)
- **선택 필드**
  - 순서 (order)
  - Velog URL (velogUrl)
  - Velog Post ID (velogPostId)

### 3.2 문서 조회
- **엔드포인트**
  - `GET /api/projects/:slug/docs`: 프로젝트의 모든 문서
  - `GET /api/projects/:slug/docs/:category`: 카테고리별 문서
  - `GET /api/projects/:slug/docs/:category/:docSlug`: 특정 문서

### 3.3 문서 수정
- **엔드포인트**: `PATCH /api/projects/:slug/docs/:category/:docSlug`
- **수정 가능 필드**: 제목, 내용, 순서, Velog URL/ID

### 3.4 문서 삭제
- **엔드포인트**: `DELETE /api/projects/:slug/docs/:category/:docSlug`
- **처리**: 문서 및 관련 Velog 통계 삭제

## 4. 이미지 관리

### 4.1 이미지 업로드
- **엔드포인트**: `POST /api/projects/:slug/images`
- **파일 형식**: JPEG, PNG, WebP, AVIF
- **최대 크기**: 5MB
- **처리 흐름**
  1. 파일 유효성 검사
  2. 이미지 최적화 (리사이징, 압축)
  3. Active Storage에 저장
  4. URL 반환

### 4.2 이미지 삭제
- **엔드포인트**: `DELETE /api/projects/:slug/images/:imageId`
- **처리**: 파일 삭제 및 프로젝트의 souvenirs 배열에서 제거

## 5. 데이터 모델

### 5.1 프로젝트 (Project)
```ruby
# == Schema Information
#
# Table name: projects
#
#  id           :uuid             not null, primary key
#  title        :string           not null
#  slug         :string           not null, unique
#  description  :text             not null (카드에 표시될 간단한 설명)
#  itinerary    :text             array
#  souvenirs    :string           array
#  stack        :string           array, not null
#  demo_url     :string
#  repo_url     :string
#  start_date   :date
#  end_date     :date
#  is_ongoing   :boolean          default(false), not null
#  created_at   :datetime         not null
#  updated_at   :datetime         not null
#  deleted_at   :datetime
#
# Notes:
# - description: 프로젝트 카드에 표시될 간단한 요약 (1-2줄)
# - 상세 설명은 overview 블로그 문서에 작성
# - start_date: 프로젝트 시작일
# - end_date: 프로젝트 종료일 (is_ongoing이 true이면 null)
# - is_ongoing: 현재 진행중인 프로젝트 여부
```

### 5.2 프로젝트 블로그 문서 (ProjectBlogPost)
```ruby
# == Schema Information
#
# Table name: project_blog_posts
#
#  id               :uuid             not null, primary key
#  project_id       :uuid             not null
#  category         :string           not null
#  title            :string           not null
#  slug             :string           not null
#  content          :text             not null
#  order            :integer          default(0)
#  velog_url        :string
#  velog_post_id    :string
#  velog_likes      :integer          default(0)
#  velog_comments   :integer          default(0)
#  velog_views      :integer          default(0)
#  velog_synced_at  :datetime
#  created_at       :datetime         not null
#  updated_at       :datetime         not null
#
# Indexes
#
#  index_project_blog_posts_on_project_id  (project_id)
#  index_project_blog_posts_on_slug        (project_id, category, slug) UNIQUE
```

## 6. API 엔드포인트 요약

### 6.1 프로젝트
| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/api/projects` | 프로젝트 목록 조회 |
| GET | `/api/projects/:slug` | 프로젝트 상세 조회 |
| POST | `/api/projects` | 프로젝트 생성 |
| PATCH | `/api/projects/:slug` | 프로젝트 수정 |
| DELETE | `/api/projects/:slug` | 프로젝트 삭제 |

### 6.2 블로그 문서
| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/api/projects/:slug/docs` | 문서 전체 목록 |
| GET | `/api/projects/:slug/docs/:category` | 카테고리별 문서 목록 |
| GET | `/api/projects/:slug/docs/:category/:docSlug` | 특정 문서 조회 |
| POST | `/api/projects/:slug/docs` | 문서 생성 |
| PATCH | `/api/projects/:slug/docs/:category/:docSlug` | 문서 수정 |
| DELETE | `/api/projects/:slug/docs/:category/:docSlug` | 문서 삭제 |

### 6.3 이미지
| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/api/projects/:slug/images` | 이미지 업로드 |
| DELETE | `/api/projects/:slug/images/:imageId` | 이미지 삭제 |

## 7. 권한 관리
- **인증**: Devise + JWT
- **권한**
  - 조회 (Read): 공개 (인증 불필요)
  - 생성/수정/삭제 (Create/Update/Delete): 관리자만 가능
- **검증**
  - 요청 헤더에 JWT 토큰 포함
  - `before_action :authenticate_admin!`

## 8. 에러 처리

### 8.1 HTTP 상태 코드
- `200 OK`: 성공 (조회, 수정)
- `201 Created`: 생성 성공
- `204 No Content`: 삭제 성공
- `400 Bad Request`: 잘못된 요청 (유효성 검사 실패)
- `401 Unauthorized`: 인증 실패
- `403 Forbidden`: 권한 없음
- `404 Not Found`: 리소스 없음
- `422 Unprocessable Entity`: 처리할 수 없는 엔티티
- `500 Internal Server Error`: 서버 오류

### 8.2 에러 응답 형식
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "유효성 검사 실패",
    "details": [
      {
        "field": "title",
        "message": "제목은 필수 항목입니다"
      }
    ]
  }
}
```

## 9. 유효성 검사

### 9.1 프로젝트
- **title**: 필수, 1-100자
- **description**: 필수, 1-1000자
- **stack**: 필수, 최소 1개
- **slug**: 자동 생성, 고유값
- **demo_url, repo_url**: URL 형식
- **start_date**: 날짜 형식 (YYYY-MM-DD)
- **end_date**: 날짜 형식 (YYYY-MM-DD), start_date 이후여야 함
- **is_ongoing**: boolean (true이면 end_date 무시)

### 9.2 블로그 문서
- **title**: 필수, 1-200자
- **content**: 필수, 1자 이상
- **category**: 필수, enum 값
- **order**: 0 이상 정수
- **velogUrl**: URL 형식

## 10. 성능 최적화
- **인덱싱**: slug, project_id, category 컬럼
- **페이지네이션**: 기본 10개 항목, 최대 100개
- **캐싱**: 프로젝트 목록 및 상세 정보 (Redis)
- **Eager Loading**: 관련 문서 조회 시 N+1 방지
- **이미지 최적화**: WebP/AVIF 변환, lazy loading

## 11. 보안
- **CSRF 보호**: Rails CSRF 토큰
- **XSS 방지**: 입력 데이터 sanitize
- **SQL Injection 방지**: ActiveRecord parameterized queries
- **파일 업로드**: 파일 타입/크기 검증, 바이러스 스캔 (옵션)
- **Rate Limiting**: 1분당 60 요청 (API 전체)

## 12. 테스트
- **단위 테스트**: 모델 유효성 검사, 메서드
- **통합 테스트**: API 엔드포인트
- **E2E 테스트**: 프로젝트 생성부터 삭제까지
- **커버리지**: 최소 80%

## 13. 향후 개선 사항
- 프로젝트 버전 관리 (Versioning)
- 프로젝트 복제 기능
- 대량 작업 (Bulk Operations)
- 프로젝트 템플릿
- 변경 이력 (Audit Log)
- 프로젝트 태그 시스템
- 프로젝트 공개/비공개 설정
