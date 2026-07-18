# STRUCTURE — 폴더·실행

문서 목록 → [README.md](README.md)

```
주식불장레이더/
├── README.md
├── docs/
│   ├── README.md
│   ├── PRODUCT.md
│   ├── REQUIREMENTS.md
│   ├── SIGNALS.md              # 시총 계층·전환 국면 핵심
│   ├── DATA_SOURCES.md
│   ├── STRUCTURE.md
│   ├── SAFE_LANGUAGE.md
│   └── HISTORICAL_PATTERN.md
├── server/                     # (예정) Node API
│   └── src/
│       ├── sources/            # 증권사·벤더 어댑터
│       ├── market/             # indicators, tiers, score, transitions
│       └── routes/
└── app/                        # (예정) 웹앱
```

## 데이터 흐름

```
브라우저 웹앱
    → API 서버 (캐시)
        → 공식/라이선스 시세·시총
        → 시총 계층 집계 (L/M/S)
        → score + transition 라벨
```

## 점수 엔진 인터페이스 (BULLRADAR와 공유 가능)

```
computeMarketState(adapter)  // candles, universe tiers, extras
```

코인 어댑터 대신 **주식 어댑터**만 교체. 조건 표는 [SIGNALS.md](SIGNALS.md).
