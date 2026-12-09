# QVTR Index Record

Weekly published record of the **QuantInView Volatility-Targeted Rotation Index (QVTR)**, a rules-based index calculated by QuantInView.

QVTR scales leveraged Nasdaq-100 exposure inversely to recent volatility and rotates the remainder into the strongest defensive asset or into cash. Index levels are calculated every U.S. trading day from closing prices and are published here once a week, on Saturday at 10:00 KST. **The live record starts on 2026-12-07.**

A companion version, **QVTR 2X**, follows the same logic with total notional exposure kept at or below 2x. It is recorded alongside QVTR in the same files.

## Files

| File | Content |
|---|---|
| `qvtr_daily.csv` | Daily index levels: `date, QVTR, QVTR_2X, status`. Base value 1,000 on 2010-06-01 |
| `MANIFEST.json` | SHA-256 hashes of this week's published files, of the non-public records (daily weights, rebalancing log, calculation state), of the rulebook and of the calculation code |
| `manifests/` | Every weekly manifest, one per ISO week |
| `cards/` | Short weekly summaries (English, with a Korean summary) |

## Status: hypothetical vs. live

- Rows marked `hypothetical` are a back-calculation by rule for 2010-06-01 to 2026-12-04. They are **not** a record of actual trading.
- **Note on timing:** the hypothetical period was scheduled to be frozen on 2026-12-05 but was frozen and first published on 2026-12-09, two days after the live start date. The live start date was not moved, because the rulebook does not allow it once the date has passed. The rules, code and data source were fixed before this, and their hashes are in `MANIFEST.json`.
- Rows marked `live` were calculated and published week by week from the live start date onward.

## How to verify

- **Nothing is edited after publication.** Every weekly update is a separate commit with a tag such as `2026-W50`, so the full history of every value is visible in this repository.
- **The rulebook and code are fixed.** Their hashes appear in every manifest, so any later change would show up as a different hash. Under NDA, a counterparty can reproduce every published value from the rulebook and code.
- **Independent record.** The first 12 characters of each weekly manifest hash are also posted every week on the QuantInView TradingView profile.
- **Corrections are announced.** If an error is ever found, the correction, the reason and the affected period are published, and the original values stay in the history.

## Disclaimer

Index values are calculated by rule for information only. They are not investment advice or an offer of any financial product. Hypothetical values are not the results of actual trading and do not guarantee future performance. Leveraged ETFs can lose a large part of their value.

© QuantInView. All rights reserved. No license is granted to copy, redistribute or create products based on these index values without written permission.

---

**한국어 요약:** QuantInView가 규칙대로 계산하는 **QVTR 지수**의 일별 값을 매주 토요일 오전 10시(한국 시간)에 공개하는 저장소입니다. 실제 기록은 2026-12-07부터입니다. 총 노출을 2배 이하로 묶은 버전(QVTR 2X)도 같은 파일에 함께 기록합니다. `hypothetical` 표시는 규칙에 따른 가상 계산이고, `live`는 공개 시작일부터 실제로 매주 기록한 값입니다. 가상 구간(2010-06-01 ~ 2026-12-04)은 원래 12-05에 고정할 예정이었지만 12-09에 고정·첫 공개했습니다. 규칙서상 지난 공개 시작일은 바꿀 수 없어 12-07을 그대로 둡니다. 한 번 올린 값은 고치지 않으며, 규칙서와 계산 코드의 파일 지문을 매주 함께 남깁니다. 투자 권유가 아닙니다.
