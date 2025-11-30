# Cash PRD — 캐쉬 (금융 포트폴리오, 월 수익, 월 지출, 세계주식, 환율)

## 1. 개요
캐쉬 섹션은 개인 재무 관리 기능을 제공하며, 금융 포트폴리오, 수익/지출 추적, 주식 투자 현황, 환율 정보를 통합적으로 관리합니다.

## 2. 핵심 기능

### 2.1 금융 포트폴리오 (Financial Portfolio)
- **목적**: 전체 자산을 한눈에 파악
- **구성 요소**
  - 총 자산 (현금, 예금, 투자)
  - 자산 분포 (현금/예금/주식/암호화폐/기타)
  - 자산 성장 추이 (그래프)
  - 순자산 (자산 - 부채)
  - 월별/연도별 비교
- **데이터 모델**
  ```typescript
  interface Portfolio {
    id: string
    userId: string
    totalAssets: number
    totalLiabilities: number
    netWorth: number
    assetBreakdown: {
      cash: number
      savings: number
      stocks: number
      crypto: number
      other: number
    }
    currency: string
    updatedAt: string
  }
  ```

### 2.2 월 수익 (Monthly Income)
- **목적**: 월별 수익 추적 및 분석
- **구성 요소**
  - 수익 항목 (급여, 부업, 투자 수익, 기타)
  - 카테고리별 분류
  - 월별 비교
  - 연간 총 수익
  - 수익 추세 그래프
- **데이터 모델**
  ```typescript
  interface Income {
    id: string
    userId: string
    amount: number
    currency: string
    category: 'salary' | 'freelance' | 'investment' | 'other'
    description?: string
    date: string
    isRecurring: boolean
    source?: string
  }

  interface MonthlyIncome {
    month: string
    totalIncome: number
    byCategory: Record<string, number>
    items: Income[]
  }
  ```

### 2.3 월 지출 (Monthly Expenses)
- **목적**: 월별 지출 추적 및 예산 관리
- **구성 요소**
  - **고정 지출** (Fixed Expenses): 매월 정기적으로 발생하는 지출
    - 월세/대출
    - 구독 서비스 (Netflix, Spotify 등)
    - 보험료
    - 통신비
    - 헬스장 회원권
  - **비고정 지출** (Variable Expenses): 월마다 변동하는 지출
    - 식비
    - 교통비
    - 유흥비
    - 쇼핑
    - 기타
  - 카테고리별 분류
  - 사용자 정의 카테고리 추가 가능
  - 월별 예산 설정
  - 예산 대비 실제 지출
  - 지출 패턴 분석
- **데이터 모델**
  ```typescript
  interface ExpenseCategory {
    id: string
    userId: string
    name: string
    type: 'fixed' | 'variable'
    icon?: string
    color?: string
    isDefault: boolean
    order: number
    createdAt: string
  }

  interface Expense {
    id: string
    userId: string
    amount: number
    currency: string
    categoryId: string
    category?: ExpenseCategory
    description?: string
    date: string
    isRecurring: boolean
    recurringDay?: number
    paymentMethod?: 'cash' | 'card' | 'transfer' | 'other'
    tags?: string[]
  }

  interface MonthlyExpense {
    month: string
    totalExpense: number
    fixedExpense: number
    variableExpense: number
    budget?: number
    byCategory: Record<string, number>
    items: Expense[]
    fixedItems: Expense[]
    variableItems: Expense[]
  }

  interface Budget {
    id: string
    userId: string
    month: string
    categoryBudgets: Record<string, number>
    totalBudget: number
    fixedBudget: number
    variableBudget: number
  }
  ```

#### 2.3.1 지출 카테고리 관리
- **목적**: 사용자 맞춤형 지출 카테고리 생성 및 관리
- **기본 고정 지출 카테고리**
  - 주거비 (월세/대출)
  - 구독 서비스
  - 보험료
  - 통신비
  - 헬스/피트니스
  - 교육비
- **기본 비고정 지출 카테고리**
  - 식비 (외식/배달)
  - 생활비 (마트/편의점)
  - 교통비
  - 유흥/문화
  - 쇼핑
  - 의료비
  - 기타
- **기능**
  - 카테고리 생성/편집/삭제
  - 고정/비고정 타입 설정
  - 아이콘 및 색상 지정
  - 순서 변경 (드래그 앤 드롭)
  - 카테고리별 예산 설정
- **UI 요소**
  - 카테고리 목록 (고정/비고정 탭)
  - "+ 카테고리 추가" 버튼
  - 카테고리 편집 모달
  - 아이콘 선택기
  - 색상 피커

### 2.4 세계주식 (Global Stocks)
- **목적**: 주식 투자 포트폴리오 관리
- **구성 요소**
  - 보유 주식 목록
  - 매수/매도 기록
  - 실시간 가격 (API 연동)
  - 손익 계산
  - 배당 기록
  - 포트폴리오 비중
  - 성과 분석
- **데이터 모델**
  ```typescript
  interface Stock {
    symbol: string
    name: string
    market: string
    currentPrice: number
    currency: string
    lastUpdated: string
  }

  interface StockHolding {
    id: string
    userId: string
    symbol: string
    shares: number
    averagePrice: number
    currentPrice: number
    totalCost: number
    currentValue: number
    profitLoss: number
    profitLossPercent: number
    currency: string
  }

  interface StockTransaction {
    id: string
    userId: string
    symbol: string
    type: 'buy' | 'sell'
    shares: number
    price: number
    total: number
    fee?: number
    date: string
    notes?: string
  }

  interface Dividend {
    id: string
    userId: string
    symbol: string
    amount: number
    currency: string
    exDate: string
    payDate: string
  }
  ```

### 2.5 환율 (Exchange Rates)
- **목적**: 다중 통화 관리 및 환율 정보 제공
- **구성 요소**
  - 실시간 환율 (API 연동)
  - 환율 계산기
  - 환율 추이 그래프
  - 즐겨찾는 통화 쌍
  - 환전 기록
- **데이터 모델**
  ```typescript
  interface ExchangeRate {
    from: string
    to: string
    rate: number
    lastUpdated: string
  }

  interface ExchangeHistory {
    id: string
    userId: string
    fromCurrency: string
    toCurrency: string
    fromAmount: number
    toAmount: number
    rate: number
    date: string
    fee?: number
  }

  interface CurrencyPreference {
    userId: string
    baseCurrency: string
    favoritePairs: string[][]
  }
  ```

## 3. 페이지 구조
- `/cash` (Cash Home): 재무 대시보드
- `/cash/portfolio` (Portfolio): 금융 포트폴리오 상세
- `/cash/income` (Income): 수익 관리
- `/cash/expenses` (Expenses): 지출 관리 (고정/비고정 탭)
- `/cash/expenses/fixed` (Fixed Expenses): 고정 지출 목록
- `/cash/expenses/variable` (Variable Expenses): 비고정 지출 목록
- `/cash/expenses/categories` (Categories): 카테고리 관리
- `/cash/stocks` (Stocks): 주식 포트폴리오
- `/cash/stocks/:symbol` (Stock Detail): 주식 상세
- `/cash/exchange` (Exchange Rates): 환율 정보

## 4. UI/UX 가이드라인
- **톤**: 전문적이고 신뢰할 수 있는; 재무 데이터의 명확한 시각화
- **시각적 모티프**: 차트, 그래프, 대시보드
- **색상**: 수익(녹색), 지출(빨강), 중립(회색/파랑)
- **레이아웃**: 대시보드 그리드, 반응형 차트
- **데이터 시각화**:
  - 파이 차트 (자산/지출 분포)
  - 선 그래프 (추세)
  - 막대 그래프 (월별 비교)
  - 테이블 (상세 항목)

## 5. 컴포넌트 목록
- `CashDashboard.vue`: 재무 대시보드
- `PortfolioOverview.vue`: 포트폴리오 개요
- `IncomeList.vue`: 수익 목록
- `IncomeForm.vue`: 수익 입력 폼
- `ExpenseList.vue`: 지출 목록 (고정/비고정 탭)
- `FixedExpenseList.vue`: 고정 지출 목록
- `VariableExpenseList.vue`: 비고정 지출 목록
- `ExpenseForm.vue`: 지출 입력 폼
- `ExpenseCategoryManager.vue`: 카테고리 관리
- `ExpenseCategoryForm.vue`: 카테고리 생성/편집 폼
- `CategoryIconPicker.vue`: 아이콘 선택기
- `CategoryColorPicker.vue`: 색상 피커
- `BudgetTracker.vue`: 예산 추적기
- `StockList.vue`: 주식 목록
- `StockChart.vue`: 주식 차트
- `StockTransaction.vue`: 매매 기록
- `ExchangeRateWidget.vue`: 환율 위젯
- `ExchangeCalculator.vue`: 환율 계산기
- `FinancialChart.vue`: 재무 차트 (재사용 가능)

## 6. API 엔드포인트
### Portfolio
- `GET /api/cash/portfolio`: 포트폴리오 조회
- `PUT /api/cash/portfolio`: 포트폴리오 업데이트

### Income
- `GET /api/cash/income`: 수익 목록 조회
- `POST /api/cash/income`: 수익 추가
- `PUT /api/cash/income/:id`: 수익 수정
- `DELETE /api/cash/income/:id`: 수익 삭제

### Expenses
- `GET /api/cash/expenses`: 지출 목록 조회 (쿼리: type=fixed|variable)
- `GET /api/cash/expenses/fixed`: 고정 지출 목록
- `GET /api/cash/expenses/variable`: 비고정 지출 목록
- `POST /api/cash/expenses`: 지출 추가
- `PUT /api/cash/expenses/:id`: 지출 수정
- `DELETE /api/cash/expenses/:id`: 지출 삭제
- `GET /api/cash/budget`: 예산 조회
- `POST /api/cash/budget`: 예산 설정
- `PUT /api/cash/budget/:id`: 예산 수정

### Expense Categories
- `GET /api/cash/categories`: 카테고리 목록 조회
- `GET /api/cash/categories/fixed`: 고정 지출 카테고리 목록
- `GET /api/cash/categories/variable`: 비고정 지출 카테고리 목록
- `POST /api/cash/categories`: 카테고리 생성
- `PUT /api/cash/categories/:id`: 카테고리 수정
- `DELETE /api/cash/categories/:id`: 카테고리 삭제
- `PUT /api/cash/categories/reorder`: 카테고리 순서 변경

### Stocks
- `GET /api/cash/stocks`: 보유 주식 조회
- `GET /api/cash/stocks/:symbol`: 주식 상세 조회
- `POST /api/cash/stocks/transaction`: 거래 기록
- `GET /api/cash/stocks/dividends`: 배당 내역
- `GET /api/cash/stocks/price/:symbol`: 실시간 가격

### Exchange
- `GET /api/cash/exchange/rates`: 환율 조회
- `GET /api/cash/exchange/history`: 환전 기록
- `POST /api/cash/exchange/history`: 환전 기록 추가

## 7. 외부 API 연동
- **주식 가격**: Alpha Vantage, Yahoo Finance API, IEX Cloud
- **환율**: Open Exchange Rates, Fixer.io, ExchangeRate-API
- **뉴스**: NewsAPI (금융 뉴스)

## 8. 데이터 보안
- **암호화**: 민감한 재무 데이터 암호화
- **인증**: JWT 토큰 기반 인증
- **권한**: 사용자별 데이터 격리
- **백업**: 정기적인 데이터 백업

## 9. 통화 처리
- 다중 통화 지원
- 기본 통화 설정
- 자동 환율 변환
- 통화별 포맷팅

## 10. 통계 및 분석
- 월별/연도별 재무 요약
- 수익-지출 비율
- 저축률 계산
- 투자 수익률 (ROI)
- 자산 성장률
- 카테고리별 지출 분석
- 고정 지출 vs 비고정 지출 비율
- 고정 지출 추세 분석
- 비고정 지출 패턴 분석
- 예산 준수율
- 카테고리별 예산 대비 실제 지출

## 11. 알림 기능
- 예산 초과 경고
- 고정 지출 납부일 알림 (월세, 구독료 등)
- 반복 수익/지출 알림
- 배당 지급일 알림
- 환율 변동 알림
- 카테고리별 지출 임계값 알림

## 12. 내보내기/가져오기
- CSV/Excel 내보내기
- 데이터 가져오기 (은행 명세서)
- PDF 보고서 생성

## 13. 향후 개선 사항
- 은행 API 연동 (오픈뱅킹)
- 자동 카테고리 분류 (ML)
- 재무 목표 설정 및 추적
- 투자 추천
- 세금 계산 도구
- 암호화폐 포트폴리오
- 부동산 자산 관리
- 가계부 공유 (가족)
- 영수증 OCR 스캔
