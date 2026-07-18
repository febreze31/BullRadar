# REQUIREMENTS — 주식불장레이더

상세 → [PRODUCT.md](PRODUCT.md) · 신호 → [SIGNALS.md](SIGNALS.md)

## 1. 목적

한국 주식 시장 조건을 **감지·표시**. 투자 지시·예언·종목 추천 아님.

## 2. 제품 원칙

| ID | 원칙 |
|----|------|
| P1 | Detection only |
| P2 | No advice language ([SAFE_LANGUAGE.md](SAFE_LANGUAGE.md)) |
| P3 | Source attribution + 갱신 시각 |
| P4 | Server-mediated data (앱에 API 키 금지) |
| P5 | Official / licensed APIs only (스크래핑 금지) |
| P6 | 알림은 국면·전환 조건 묶음 변경 시만 |
| P7 | 웹앱 본진 |
| P8 | 시총 계층 관측 (대형 vs 중·소형) — 추천 유니버스 아님 |

## 3. 기능 체크리스트

### 3.1 시장 홈 ([SIMPLE_HOME.md](SIMPLE_HOME.md))

- [ ] 국면 한 줄 + 온도 N/M + **근거 한 줄** + 면책 (홈에 지표 잔치 금지)
- [ ] 상승 6 / 약세 5 / 과열 3 ([SIGNALS.md](SIGNALS.md) MVP)
- [ ] 국면: 상승 중 조정 · 하락 중 반등 · 약세 전환 후보 · 구조 회복 후보
- [ ] 큰애 60선 · 중소형 잘탐/20만/급락 집계
- [ ] 위험도 low/med/high
- [ ] 출처·관측 유니버스 고지 (“추천 아님”)

### 3.2 내 상태 (선택)

- [ ] 평단·수량 입력 · 수익률 산술
- [ ] 포지션 로컬 저장
- [ ] 종목 추천·목표가 UI **없음** (비범위)

### 3.3 데이터

- [ ] 일봉·시총 계층 → [DATA_SOURCES.md](DATA_SOURCES.md)
- [ ] 국면/전환 변경 웹 알림

### 3.4 이후

- [ ] 과거 유사도 → [HISTORICAL_PATTERN.md](HISTORICAL_PATTERN.md)
- [ ] 구독·광고 (핵심 UI 비가림)
- [ ] 수급·신용 등 보조 지표 (약관 확인 후)

## 4. Out of scope (MVP)

자동매매 · 계좌 주문 · 스크래핑 · 종목 추천 리스트 · “이 패턴이면 수익” 포장 · 별점 대가 보상
