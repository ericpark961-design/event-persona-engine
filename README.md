# Event Persona Engine

뉴스 → 사슬 판독 → 가설 → 페르소나 → 정직한 채점. 6개월 학습 엔진.

StockSentinel(별도 repo) 위에 올리는 검증 레이어.
출시가 아니라 **학습**이 목표.

## 6 하드룰 (코드에 강제, 위반 시 PR 반려)

1. **예측 금지** — 출력은 사실 판독. 미래시제·목표가·"사라/팔아라/오른다" 금지. 챗봇·카드·브리핑 전부 동일.
2. **사전 등록 불변** — `hypotheses.locked_at` 이후 `thesis_text`/`horizon`/`target_codes`/`entry_ts` UPDATE 금지. DB 트리거 + 앱 양쪽.
3. **개체군 전체 판정** — 죽은 페르소나도 영구 보존(묘지). soft-delete조차 금지. 생존자만 보여주는 뷰 만들지 않는다.
4. **이중 벤치마크** — 모든 채점은 (a) KOSPI 보유 + (b) 1차 붐빔 노드 페르소나 대비. 다중비교 보정(BH/Bonferroni).
5. **군집 단위 해석** — 개별 봇은 데이터 점. 분석·노출은 `cohort_key` 가설군 단위.
6. **챔피언은 잠정적** — 성과 1등 단독 선발 금지. 3관문 통과(아웃오브샘플 / 반복 / 인과 설명) + 엣지 분류된 군만. decay 모니터로 강등.

## 빌드 순서

| Phase | 산출물 | 상태 |
|---|---|---|
| 0 | StockSentinel 기반 4건 (리졸버·페르소나 ruleset·유니버스·레버리지) | PR-1 완료 / PR-2~4 진행 |
| 1 | `hypotheses`/`events` 테이블 + 사전등록 잠금 트리거 | 대기 |
| 2 | 뉴스 인입 → 사슬 판독 → 가설 추출 (4태그 강제) | 대기 |
| 3 | 가설 → 페르소나 → 가상 매매 | 대기 |
| 4 | judge_at 채점 + 이중 벤치마크 + 묘지 + anatomy | 대기 |
| 5 | cohort 군집화 + 엣지 분류 + 챔피언 3관문 | 대기 |
| 6 | 6개월 운영 + 학습 대시보드 | 대기 |

1~4 = MVP. 5~6 = 학습 엔진 완성.

## 디렉토리

- `spec/` — 빌드 스펙·Phase 0 지시서 (원본 보존)
- `migrations/` — `hypotheses`/`events` SQL 스키마 (Phase 1)
- `src/` — 엔진 코드 (Phase 2~)
- `tests/` — 6 하드룰 invariant 테스트
- `scripts/` — 일일 잡·백필
- `docs/` — 결정 로그·임계 변경 기록 (하드룰 6 운영 원칙)

## 의존성 (현재)

- StockSentinel HTTP API (별도 repo): `/v1/stock`, `/v1/discover`, `/v1/paper`, `/v1/strategies/*`
- 데이터: KRX 마스터 snapshot, KOSPI/KOSDAQ OHLCV

## 출력 정책

본 엔진의 모든 사용자 노출 출력은 하드룰 1을 따른다. 학습 결과는 "구조적 엣지가 있다/없다"의 형태로만 보고하며, 매수/매도 신호 발신 X.
