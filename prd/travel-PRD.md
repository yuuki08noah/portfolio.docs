# Travel PRD — 여행 (일기, 계획)

## 1. 개요
여행 섹션은 사용자의 여행 경험을 기록하고, 앞으로의 여행을 계획하는 기능을 제공합니다. "A Journey to Myself" 테마의 핵심으로, 실제 여행과 포트폴리오 여행을 연결합니다.

## 2. 핵심 기능

### 2.1 여행 일기 (Travel Diary)
- **목적**: 여행 경험을 일기 형식으로 기록
- **구성 요소**
  - 여행지 (국가, 도시)
  - 여행 기간 (시작일/종료일)
  - 일별 일기
  - 사진 갤러리
  - 방문 장소 (위치 태그)
  - 여행 경비
  - 여행 동반자
  - 평점 및 후기
- **데이터 모델**
  ```typescript
  interface TravelDiary {
    id: string
    destination: {
      country: string
      city: string
      countryCode: string
    }
    startDate: string
    endDate: string
    title: string
    description?: string
    days: TravelDay[]
    photos: string[]
    rating?: number
    expenses?: TravelExpense
    companions?: string[]
    tags?: string[]
    isPublic: boolean
  }

  interface TravelDay {
    id: string
    date: string
    title: string
    content: string
    photos?: string[]
    locations?: Location[]
    activities?: string[]
  }

  interface Location {
    name: string
    lat?: number
    lng?: number
    address?: string
    category?: string
  }

  interface TravelExpense {
    total: number
    currency: string
    breakdown?: {
      accommodation?: number
      food?: number
      transportation?: number
      activities?: number
      shopping?: number
      other?: number
    }
  }
  ```

### 2.2 여행 계획 (Travel Plan)
- **목적**: 앞으로의 여행을 계획하고 준비
- **구성 요소**
  - 목적지 (국가, 도시)
  - 희망 여행 기간
  - 예산
  - 체크리스트 (비자, 항공권, 숙소, 짐 등)
  - 버킷리스트 (하고 싶은 것들)
  - **시간 단위 일정표** (타임라인 뷰)
  - 메모
- **데이터 모델**
  ```typescript
  interface TravelPlan {
    id: string
    destination: {
      country: string
      city: string
      countryCode: string
    }
    targetDate?: string
    duration?: number
    budget?: {
      amount: number
      currency: string
    }
    status: 'planning' | 'booked' | 'completed' | 'cancelled'
    checklist: ChecklistItem[]
    bucketList: string[]
    itinerary?: ItineraryDay[]
    timeSlotDuration: number  // 시간 섹션 크기 (분 단위: 15, 30, 60)
    notes?: string
  }

  interface ChecklistItem {
    id: string
    task: string
    completed: boolean
    dueDate?: string
    category: 'document' | 'booking' | 'packing' | 'other'
  }

  interface ItineraryDay {
    day: number
    date?: string
    activities: ItineraryActivity[]
  }

  interface ItineraryActivity {
    id: string
    startTime: string         // HH:mm 형식 (예: "09:00")
    endTime: string           // HH:mm 형식 (예: "11:30")
    activity: string
    location?: string
    description?: string
    category?: 'transportation' | 'meal' | 'sightseeing' | 'accommodation' | 'other'
    color?: string           // 카테고리별 색상
    cost?: number
  }
  ```

#### 2.2.1 시간 단위 일정 작성
- **목적**: 세밀한 시간 단위로 여행 일정 계획
- **특징**
  - 시간 단위 타임라인 뷰
  - 드래그 앤 드롭으로 일정 배치/수정
  - 시간 섹션 크기 조절 가능 (15분, 30분, 1시간 단위)
  - 일정 충돌 방지
  - 시간대별 자동 색상 구분
- **시간 섹션 크기 옵션**
  - **15분 단위**: 세밀한 일정 (도시 투어, 박물관 방문 등)
  - **30분 단위**: 일반적인 일정 (기본값)
  - **1시간 단위**: 간략한 일정 (장거리 이동, 자유 시간 등)
- **UI 요소**
  - 타임라인 그리드 (세로: 시간, 가로: 일자)
  - 시간 슬롯 (드래그 가능)
  - 줌 인/아웃 (시간 섹션 크기 조절)
  - 일정 카드 (시작/종료 시간 표시)
  - 카테고리별 색상 레전드
- **기능**
  - 일정 추가: 시간 범위 선택 후 입력
  - 일정 편집: 드래그로 시간 조절, 클릭으로 상세 편집
  - 일정 복사/붙여넣기
  - 일정 템플릿 저장
  - 시간 충돌 경고
- **카테고리별 색상**
  - 🚗 이동: 블루
  - 🍽️ 식사: 오렌지
  - 🏛️ 관광: 그린
  - 🏨 숙박: 퍼플
  - 기타: 그레이

### 2.3 여행 지도 (Travel Map)
- **목적**: 방문한 곳과 가고 싶은 곳을 지도에 시각화
- **기능**
  - 인터랙티브 세계 지도
  - 방문한 국가/도시 마커
  - 계획 중인 목적지 마커
  - 마커 클릭 시 여행 정보 표시
  - 여행 경로 시각화
- **시각화**: Leaflet, Mapbox 등 지도 라이브러리 활용

### 2.4 여행 통계 (Travel Statistics)
- **목적**: 여행 패턴과 통계를 시각화
- **표시 항목**
  - 방문한 국가/도시 수
  - 총 여행 일수
  - 총 여행 경비
  - 대륙별 방문 분포
  - 연도별 여행 횟수
  - 가장 많이 방문한 국가/도시
  - 평균 여행 기간
  - 여행 스타일 분석

### 2.5 여행 타임라인 (Travel Timeline)
- **목적**: 시간순으로 여행 이력을 표시
- **기능**
  - 연도별 타임라인
  - 여행 카드 표시
  - 필터링 (국가, 년도)

## 3. 페이지 구조
- `/travel` (Travel Home): 여행 대시보드
- `/travel/diary` (Travel Diary): 여행 일기 목록
- `/travel/diary/:id` (Diary Detail): 일기 상세 및 편집
- `/travel/plan` (Travel Plan): 여행 계획 목록
- `/travel/plan/:id` (Plan Detail): 계획 상세 및 편집
- `/travel/map` (Travel Map): 여행 지도
- `/travel/stats` (Travel Statistics): 여행 통계

## 4. UI/UX 가이드라인
- **톤**: 모험적이고 성찰적; 여행의 즐거움과 배움을 강조
- **시각적 모티프**: 지도, 나침반, 여권 스탬프, 항공권, 여행 가방
- **레이아웃**: 카드 그리드, 타임라인, 인터랙티브 지도
- **색상**: 국가/도시 테마와 연동
- **이미지**: 여행 사진 갤러리, 반응형 이미지 그리드

## 5. 컴포넌트 목록
- `TravelDashboard.vue`: 여행 대시보드
- `DiaryCard.vue`: 일기 카드
- `DiaryEditor.vue`: 일기 작성/편집
- `PlanCard.vue`: 계획 카드
- `PlanEditor.vue`: 계획 작성/편집
- `ItineraryTimeline.vue`: 시간 단위 일정 타임라인
- `TimeSlotGrid.vue`: 시간 슬롯 그리드
- `ActivityCard.vue`: 일정 활동 카드 (드래그 가능)
- `TimeSlotSelector.vue`: 시간 섹션 크기 선택기 (15/30/60분)
- `ActivityCategoryPicker.vue`: 활동 카테고리 선택
- `TimeConflictAlert.vue`: 시간 충돌 경고
- `TravelMap.vue`: 인터랙티브 지도
- `TravelTimeline.vue`: 여행 타임라인
- `TravelStats.vue`: 통계 차트
- `PhotoGallery.vue`: 사진 갤러리
- `ChecklistManager.vue`: 체크리스트 관리

## 6. API 엔드포인트
### Diaries
- `GET /api/travel/diaries`: 일기 목록 조회
- `POST /api/travel/diaries`: 새 일기 작성
- `PUT /api/travel/diaries/:id`: 일기 수정
- `DELETE /api/travel/diaries/:id`: 일기 삭제

### Plans
- `GET /api/travel/plans`: 계획 목록 조회
- `POST /api/travel/plans`: 새 계획 작성
- `PUT /api/travel/plans/:id`: 계획 수정
- `DELETE /api/travel/plans/:id`: 계획 삭제
- `PUT /api/travel/plans/:id/timeslot`: 시간 섹션 크기 변경

### Itinerary Activities
- `GET /api/travel/plans/:planId/activities`: 일정 활동 목록
- `POST /api/travel/plans/:planId/activities`: 활동 추가
- `PUT /api/travel/plans/:planId/activities/:activityId`: 활동 수정 (시간 변경 포함)
- `DELETE /api/travel/plans/:planId/activities/:activityId`: 활동 삭제
- `POST /api/travel/plans/:planId/activities/check-conflict`: 시간 충돌 체크
- `POST /api/travel/plans/:planId/activities/:activityId/duplicate`: 활동 복사

### Stats & Map
- `GET /api/travel/stats`: 여행 통계 조회
- `GET /api/travel/map`: 지도 데이터 조회

## 7. Composables
- `useTravelPlan.ts`: 여행 계획 관리
  - `fetchPlans()`
  - `createPlan()`
  - `updatePlan()`
  - `deletePlan()`
- `useItinerary.ts`: 일정 관리
  - `fetchActivities(planId)`
  - `createActivity(planId, activity)`
  - `updateActivity(planId, activityId, updates)`
  - `deleteActivity(planId, activityId)`
  - `checkTimeConflict(planId, startTime, endTime)`
  - `duplicateActivity(planId, activityId)`
- `useTimeSlot.ts`: 시간 슬롯 관리
  - `setTimeSlotDuration(duration)` // 15, 30, 60
  - `getTimeSlots(startHour, endHour)` // 시간 슬롯 배열 생성
  - `calculateDuration(startTime, endTime)` // 활동 소요 시간 계산
- `useTravelDiary.ts`: 여행 일기 관리

## 8. 데이터 저장
- 사진: 클라우드 스토리지 (S3, Cloudinary 등)
- 메타데이터: 백엔드 DB 연동
- 캐시: LocalStorage/IndexedDB

## 9. 이미지 관리
- 업로드: 드래그 앤 드롭, 파일 선택
- 최적화: 자동 리사이징, WebP 변환
- 갤러리: 라이트박스, 슬라이드쇼
- 위치 정보: EXIF 데이터 추출

## 10. 프라이버시 설정
- 공개/비공개 설정
- 선택적 정보 공개 (경비 정보 숨김 등)

## 11. 검색 및 필터
- 국가, 도시 검색
- 날짜 범위 필터
- 태그 필터
- 평점 필터

## 12. 연동 기능
- 국가/도시 테마와 연동: 여행한 곳의 테마 자동 적용 옵션
- 포트폴리오와 연동: 여행 중 완성한 프로젝트 링크
- 독서와 연동: 여행 중 읽은 책 링크

## 13. 향후 개선 사항
- 소셜 공유 기능
- 여행 추천 알고리즘
- 날씨 정보 통합
- 항공권/숙소 예약 링크
- 환율 계산기 통합
- 여행 동반자 초대 기능
- GPX 트랙 업로드 및 시각화
- 여행 블로그 퍼블리싱
