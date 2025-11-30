# Reading PRD — 독서

## 1. 개요
독서 섹션은 사용자가 읽은 책들을 기록하고 관리하며, 독서 여정을 시각화하는 기능을 제공합니다. 여행 테마와 연계하여 책을 "독서 여행지"로 표현합니다.

## 2. 핵심 기능

### 2.1 독서 목록 (Reading List)
- **목적**: 읽은 책, 읽고 있는 책, 읽을 책을 관리
- **구성 요소**
  - 책 제목
  - 저자
  - 출판사
  - 독서 상태 (읽음/읽는 중/읽을 예정)
  - 독서 시작일/완료일
  - 평점 (1-5점)
  - 간단한 리뷰/메모
  - 책 커버 이미지
- **데이터 모델**
  ```typescript
  interface Book {
    id: string
    title: string
    author: string
    publisher?: string
    status: 'completed' | 'reading' | 'to-read'
    startDate?: string
    endDate?: string
    rating?: number
    review?: string
    coverImage?: string
    category?: string[]
    pages?: number
  }
  ```

### 2.2 독서 통계 (Reading Statistics)
- **목적**: 독서 습관과 패턴을 시각화
- **표시 항목**
  - 총 읽은 책 수
  - 올해 읽은 책 수
  - 평균 독서 시간/속도
  - 카테고리별 분포 (차트)
  - 월별 독서량 (그래프)
  - 최다 독서 저자
- **시각화**: 차트, 그래프, 히트맵

### 2.3 독서 노트 (Reading Notes)
- **목적**: 책별 상세한 독서 노트 작성
- **기능**
  - 마크다운 지원
  - 인용구 하이라이트
  - 챕터별 메모
  - 태그 시스템
- **데이터 모델**
  ```typescript
  interface ReadingNote {
    id: string
    bookId: string
    content: string
    quotes?: string[]
    tags?: string[]
    createdAt: string
    updatedAt: string
  }
  ```

### 2.4 독서 목표 (Reading Goals)
- **목적**: 연간/월간 독서 목표 설정 및 추적
- **기능**
  - 목표 권수 설정
  - 진행률 표시
  - 달성 배지
- **데이터 모델**
  ```typescript
  interface ReadingGoal {
    id: string
    year: number
    targetBooks: number
    currentBooks: number
    progress: number
  }
  ```

## 3. 페이지 구조
- `/reading` (Reading Home): 독서 대시보드
- `/reading/list` (Reading List): 전체 독서 목록
- `/reading/book/:id` (Book Detail): 책 상세 페이지
- `/reading/stats` (Reading Statistics): 독서 통계
- `/reading/goals` (Reading Goals): 독서 목표

## 4. UI/UX 가이드라인
- **톤**: 지적이고 성찰적인 여행; 책을 여행지로 표현
- **시각적 모티프**: 책갈피, 도서관, 독서 여정 지도
- **레이아웃**: 그리드 레이아웃 (책 커버), 리스트 뷰 옵션
- **필터링**: 상태별, 카테고리별, 평점별, 날짜별
- **정렬**: 최신순, 평점순, 제목순, 저자순

## 5. 컴포넌트 목록
- `ReadingDashboard.vue`: 독서 대시보드
- `BookCard.vue`: 책 카드 컴포넌트
- `BookDetail.vue`: 책 상세 정보
- `ReadingStats.vue`: 독서 통계 차트
- `ReadingGoalTracker.vue`: 목표 추적기
- `ReadingNoteEditor.vue`: 독서 노트 에디터

## 6. API 엔드포인트
- `GET /api/reading/books`: 독서 목록 조회
- `POST /api/reading/books`: 새 책 추가
- `PUT /api/reading/books/:id`: 책 정보 수정
- `DELETE /api/reading/books/:id`: 책 삭제
- `GET /api/reading/stats`: 독서 통계 조회
- `GET /api/reading/goals`: 독서 목표 조회
- `POST /api/reading/goals`: 독서 목표 설정

## 7. 데이터 저장
- LocalStorage/IndexedDB (클라이언트 측)
- 향후 백엔드 연동 시 DB 저장

## 8. 검색 및 필터
- 제목, 저자, 출판사 검색
- 상태, 카테고리, 평점 필터
- 날짜 범위 필터

## 9. 향후 개선 사항
- 외부 API 연동 (Google Books, Open Library)
- ISBN 스캔 기능
- 독서 클럽/소셜 기능
- 독서 챌린지
- 추천 도서 알고리즘
- 독서 타임라인 시각화
- 독서 일기 통합
