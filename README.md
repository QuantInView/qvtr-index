# QVTR index record

Weekly record of QVTR, a rules-based Nasdaq-100 index I run. Leveraged exposure goes down when volatility goes up, and the rest sits in a defensive asset or cash.

Updated Saturday mornings, Korea time. Live since 2026-12-07.

QVTR 2X is the same index with total exposure capped at 2x. Same files.

## Files

`qvtr_daily.csv`: one row per trading day. date, QVTR, QVTR_2X, status. Both start at 1,000 on 2010-06-01.

`MANIFEST.json`: SHA-256 hashes of this week's files, of the private records (daily weights, rebalancing log, calculation state), and of the rulebook and code.

`manifests/`: every week's manifest.

`cards/`: a short note for each week.

## Status

`hypothetical`: 2010-06-01 to 2026-12-04, calculated by the rules.

`live`: from 2026-12-07, added week by week.

## Checking

One commit and one tag per week (`2026-W49-freeze`, `2026-W50`, ...). History isn't rewritten.

Rulebook and code hashes are in every manifest, so any change to either would show.

The first 12 characters of each manifest hash also go up on X every week (@QuantInView), each post pointing to the week before.

Corrections, if any, get posted with the reason and the dates affected. Original values stay in the history.

Rulebook and code can be shared under NDA for reproduction.

## Disclaimer

Index values calculated by rule, not account returns. Not investment advice or an offer of any product. Leveraged ETFs can lose most of their value.

© QuantInView. All rights reserved. No copying, redistribution or products based on these values without written permission.

---

한국어 요약: 규칙대로 계산하는 나스닥100 지수 QVTR의 주간 기록입니다. 매주 토요일 오전(한국 시간)에 올립니다. 2026-12-07부터 실제 기록이고, 그 전(2010-06-01 ~ 2026-12-04)은 규칙으로 계산한 가상 구간입니다. 올린 값은 고치지 않고, 규칙서와 코드의 해시를 매주 남깁니다. 투자 권유가 아닙니다.
