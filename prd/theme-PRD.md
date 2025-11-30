# Theme PRD — 테마

## 1. 개요
테마 시스템은 "A Journey to Myself"의 핵심으로, 사용자가 국가와 도시를 선택하여 포트폴리오 사이트의 시각적 스타일을 개인화할 수 있게 합니다. 각 테마는 고유한 색상 팔레트, 이미지, 타이포그래피를 제공하며, 콘텐츠의 의미는 동일하게 유지됩니다.

**핵심 디자인 철학**:
- **모던 디자인 우선**: 모든 테마는 현대적이고 세련된 디자인을 기반으로 함
- **미니멀리즘**: 깔끔하고 불필요한 요소 제거
- **일관성**: 국가/도시별 특색은 유지하되 모던한 느낌은 일관되게 유지

## 2. 핵심 개념

### 2.1 테마 계층 구조
```
Country Theme (국가 테마)
  └─ City Overlay (도시 오버레이)
      └─ Dark Mode (다크 모드)
```

- **Country Theme**: 기본 테마 레이어 (색상, 폰트, 이미지)
- **City Overlay**: 국가 테마 위에 적용되는 도시별 변형
- **Dark Mode**: 밝기 모드 (라이트/다크)

### 2.2 지원 국가 및 도시
아래 목록은 `requirements-PRD.md`와 `technical-requirements-PRD.md`에서 정의된 것과 동일합니다:

- **일본 (Japan, `jp`)**
  - 도쿄, 삿포로, 나고야, 오사카, 교토, 요코하마, 카마쿠라, 마쓰야마, 후쿠오카, 나가사키
- **한국 (Korea, `kr`)**
  - 서울, 부산
- **미국 (USA, `us`)**
  - 샌프란시스코, 로스앤젤레스, 시애틀, 뉴욕, 보스턴, 시카고, 올랜도, 마이애미, 댈러스, 라스베가스, 워싱턴DC
- **스페인 (Spain, `es`)**
  - 바르셀로나
- **포르투갈 (Portugal, `pt`)**
  - 포르투, 리스본
- **이탈리아 (Italy, `it`)**
  - 로마, 플로렌스, 베니스, 밀라노
- **스위스 (Switzerland, `ch`)**
  - 베른, 취리히, 제네바
- **오스트리아 (Austria, `at`)**
  - 빈, 인스부르크
- **러시아 (Russia, `ru`)**
  - 모스크바
- **스칸디나비아 (Scandinavia, `sca`)**
- **독일 (Germany, `de`)**
  - 함부르크, 라이프치히, 베를린, 프랑크푸르트, 뮌헨, 뉘른부르크
- **영국 (United Kingdom, `uk`)**
  - 런던, 리버풀, 체스터, 글래스고, 에든버러, 카디프
- **네덜란드 (Netherlands, `nl`)**
  - 암스테르담
- **프랑스 (France, `fr`)**
  - 파리, 낭트, 니스, 몽펠리에
- **터키 (Turkey, `tr`)**
  - 이스탄불
- **호주 (Australia, `au`)**
  - 멜버른, 시드니, 퍼스
- **뉴질랜드 (New Zealand, `nz`)**
  - 오클랜드, 크라이스트처치, 대자연

## 3. 테마 구성 요소

### 3.1 색상 팔레트 (Color Palette)
각 국가/도시 테마는 고유한 색상 팔레트를 가집니다:

```typescript
interface ColorPalette {
  primary: string        // 주요 색상 (브랜드 색상)
  secondary: string      // 보조 색상
  accent: string         // 강조 색상
  background: string     // 배경 색상
  surface: string        // 카드/패널 배경
  text: string           // 본문 텍스트
  textSecondary: string  // 보조 텍스트
  border: string         // 테두리
  success: string        // 성공 (녹색 계열)
  warning: string        // 경고 (황색 계열)
  error: string          // 에러 (빨강 계열)
  info: string           // 정보 (파랑 계열)
}
```

**예시** (모던 디자인 기반):
- **한국 (서울)**: 모던 화이트 베이스, 세련된 네이비, 앤틱 골드 포인트 (전통과 현대의 조화)
- **일본 (교토)**: 미니멀 화이트, 소프트 그레이, 절제된 로즈 골드 (일본 미학의 현대적 해석)
- **미국 (뉴욕)**: 다크 차콜, 크리스프 화이트, 비브런트 블루 (도시적 세련미)

### 3.2 타이포그래피 (Typography)
```typescript
interface Typography {
  fontFamily: {
    heading: string      // 제목 폰트
    body: string         // 본문 폰트
    mono: string         // 모노스페이스 (코드)
  }
  fontSize: {
    xs: string
    sm: string
    base: string
    lg: string
    xl: string
    '2xl': string
    '3xl': string
    '4xl': string
  }
  fontWeight: {
    normal: number
    medium: number
    semibold: number
    bold: number
  }
  lineHeight: {
    tight: number
    normal: number
    relaxed: number
  }
}
```

### 3.3 간격 (Spacing)
```typescript
interface Spacing {
  xs: string    // 0.25rem
  sm: string    // 0.5rem
  md: string    // 1rem
  lg: string    // 1.5rem
  xl: string    // 2rem
  '2xl': string // 3rem
  '3xl': string // 4rem
}
```

### 3.4 에셋 (Assets)
```typescript
interface ThemeAssets {
  hero?: string           // 히어로 섹션 배경 이미지
  stamps?: string[]       // 여행 스탬프 이미지
  icons?: {
    [key: string]: string
  }
  patterns?: string[]     // 배경 패턴
}
```

### 3.5 카피 액센트 (Copy Accents)
국가/도시별 특색 있는 단어나 문구:
```typescript
interface CopyAccents {
  welcome?: string        // 환영 인사
  greeting?: string       // 인사말
  farewell?: string       // 작별 인사
  [key: string]: string | undefined
}
```

**예시**:
- **한국**: "안녕하세요", "감사합니다"
- **일본**: "こんにちは", "ありがとう"
- **프랑스**: "Bonjour", "Merci"

## 4. 데이터 모델

### 4.1 ThemeConfig
```typescript
interface ThemeConfig {
  id: string                  // 테마 ID (예: 'kr', 'jp')
  name: string                // 테마 이름 (예: 'Korea', 'Japan')
  palette: ColorPalette
  typography: Typography
  spacing: Spacing
  assets?: ThemeAssets
  copyAccents?: CopyAccents
  darkMode?: {
    palette: Partial<ColorPalette>
  }
}
```

### 4.2 CityConfig
```typescript
interface CityConfig {
  id: string                  // 도시 ID (예: 'seoul', 'busan')
  name: string                // 도시 이름
  countryId: string           // 소속 국가 ID
  paletteOverlay?: Partial<ColorPalette>
  assets?: Partial<ThemeAssets>
  copyAccents?: Partial<CopyAccents>
}
```

### 4.3 UserThemePreference
```typescript
interface UserThemePreference {
  userId?: string
  countryTheme: string        // 선택한 국가 테마 ID
  cityTheme?: string          // 선택한 도시 테마 ID (선택적)
  darkMode: boolean           // 다크 모드 활성화 여부
  customizations?: {
    // 향후 커스텀 색상 등 지원
  }
}
```

## 5. 테마 적용 방식

### 5.1 CSS 변수
테마는 CSS 변수로 정의되어 런타임에 동적으로 변경됩니다:

```css
:root[data-theme="kr"] {
  --color-primary: #1E3A8A;
  --color-accent: #F59E0B;
  --color-background: #FFFFFF;
  --color-text: #1F2937;
  /* ... */
}

:root[data-theme="kr"][data-city="seoul"] {
  --color-accent: #DC2626; /* 서울 특화 오버레이 */
}

:root[data-theme="kr"][data-mode="dark"] {
  --color-background: #111827;
  --color-text: #F9FAFB;
  /* ... */
}
```

### 5.2 HTML 속성
```html
<html data-theme="kr" data-city="seoul" data-mode="light">
  <!-- ... -->
</html>
```

### 5.3 Composable: useTheme
```typescript
// composables/useTheme.ts
export const useTheme = () => {
  const countryTheme = ref('kr')
  const cityTheme = ref('seoul')
  const darkMode = ref(false)

  const setCountryTheme = (theme: string) => {
    countryTheme.value = theme
    document.documentElement.setAttribute('data-theme', theme)
    // LocalStorage에 저장
  }

  const setCityTheme = (city: string) => {
    cityTheme.value = city
    document.documentElement.setAttribute('data-city', city)
    // LocalStorage에 저장
  }

  const toggleDarkMode = () => {
    darkMode.value = !darkMode.value
    document.documentElement.setAttribute('data-mode', darkMode.value ? 'dark' : 'light')
    // LocalStorage에 저장
  }

  return {
    countryTheme,
    cityTheme,
    darkMode,
    setCountryTheme,
    setCityTheme,
    toggleDarkMode,
  }
}
```

## 6. 테마 선택 UI

### 6.1 테마 선택기 (Theme Selector)
- **위치**: 헤더 또는 설정 페이지
- **UI 형태**:
  - 드롭다운 (국가 선택)
  - 2차 드롭다운 (도시 선택)
  - 다크 모드 토글
- **시각적 표현**:
  - 국가 플래그 아이콘
  - 도시 랜드마크 아이콘
  - 색상 프리뷰

### 6.2 테마 프리뷰
- 선택 전 미리보기
- 실시간 적용
- 애니메이션 전환

## 7. 파일 구조
```
config/
  themes/
    countries/
      kr.ts          # 한국 테마 설정
      jp.ts          # 일본 테마 설정
      us.ts          # 미국 테마 설정
      ...
    cities/
      kr/
        seoul.ts     # 서울 도시 오버레이
        busan.ts     # 부산 도시 오버레이
      jp/
        tokyo.ts
        kyoto.ts
      ...
    index.ts         # 모든 테마 export
    types.ts         # TypeScript 타입 정의

assets/
  themes/
    kr/
      hero-kr.jpg
      stamp-kr-01.svg
      ...
    kr-seoul/
      hero-seoul.jpg
      stamp-seoul-01.svg
      ...
```

## 8. 성능 최적화

### 8.1 지연 로딩
- 기본 테마만 먼저 로드
- 선택된 테마의 에셋만 다운로드
- 도시 오버레이는 선택 시에만 로드

### 8.2 캐싱
- 테마 설정 LocalStorage 캐싱
- 이미지 CDN 캐싱
- 브라우저 캐시 활용

### 8.3 CSS 최적화
- CSS 변수 사용으로 JavaScript 연산 최소화
- 중복 스타일 제거
- Critical CSS 인라인

## 9. 모던 디자인 가이드라인

### 9.0 디자인 원칙
- **모던 타이포그래피**:
  - 산세리프 폰트 우선 (Inter, Poppins, Pretendard, SF Pro 등)
  - 충분한 여백과 가독성
  - 타이트한 Letter-spacing

- **미니멀 레이아웃**:
  - 깔끔한 그리드 시스템
  - 불필요한 장식 제거
  - Generous 여백 (ample whitespace)
  - 카드 기반 디자인 (subtle shadows)

- **현대적 컬러 팔레트**:
  - 고채도 색상 지양 (soft, muted tones 선호)
  - 그레이 스케일 적극 활용
  - 포인트 컬러는 절제되게 사용

- **마이크로 인터랙션**:
  - 부드러운 호버 효과
  - 자연스러운 애니메이션 (ease-in-out)
  - 피드백이 명확한 버튼/링크

- **글래스모피즘 & 뉴모피즘** (선택적):
  - Frosted glass 효과
  - Subtle gradients
  - Soft shadows

- **다크 모드**:
  - OLED 친화적 진한 블랙 (#0a0a0a)
  - 부드러운 콘트라스트
  - 피로감 최소화

### 9.1 색상 대비
- WCAG AA 기준 준수 (4.5:1 이상)
- 다크 모드에서도 충분한 대비
- 색맹 고려 (색상만으로 정보 전달 금지)

### 9.2 애니메이션
- `prefers-reduced-motion` 존중
- 전환 애니메이션 제공 (부드러운 경험)
- 60fps 유지
- GPU 가속 활용 (transform, opacity)

### 9.3 폰트 크기
- 충분한 기본 폰트 크기 (16px)
- 사용자 브라우저 폰트 크기 설정 존중
- 반응형 타이포그래피 (clamp 활용)

## 10. 컴포넌트 목록
- `ThemeSelector.vue`: 테마 선택기
- `CountryThemeDropdown.vue`: 국가 선택 드롭다운
- `CityThemeDropdown.vue`: 도시 선택 드롭다운
- `DarkModeToggle.vue`: 다크 모드 토글
- `ThemePreview.vue`: 테마 미리보기

## 11. API 엔드포인트
- `GET /api/themes/countries`: 국가 테마 목록
- `GET /api/themes/cities/:countryId`: 특정 국가의 도시 목록
- `GET /api/themes/user`: 사용자 테마 설정 조회
- `PUT /api/themes/user`: 사용자 테마 설정 저장

## 12. 저장소
- **클라이언트**: LocalStorage 또는 쿠키
- **서버**: 사용자 프로필 DB (로그인 시)

## 13. 기본값
- `DEFAULT_COUNTRY_THEME`: `kr` (한국)
- `DEFAULT_CITY`: `seoul` (서울)
- `DEFAULT_DARK_MODE`: `false` (라이트 모드)

## 14. 향후 개선 사항
- 커스텀 테마 생성 (사용자 정의 색상)
- 테마 갤러리 (커뮤니티 공유)
- 시간대별 자동 테마 (낮/밤)
- 계절별 테마 변형
- 애니메이션 테마 (파티클, 배경 효과)
- 테마 즐겨찾기
- A/B 테스팅 (인기 테마 분석)
- 테마 추천 알고리즘
- 테마 내보내기/가져오기
- 다중 테마 동시 적용 (믹스)
