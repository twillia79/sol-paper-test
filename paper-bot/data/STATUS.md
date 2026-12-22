# SOL cloud paper test

Status: **active**. No real orders or wallet access.

| Metric | Value |
| --- | --- |
| Simulated equity | $198.14 |
| Net P/L | $-1.86 |
| Realized P/L | $-1.86 |
| Assumed fees paid | $0.96 |
| Cash | $198.14 |
| Last successful observation | 2026-12-22T22:27:52.515Z |
| Last attempt | 2026-12-22T22:27:52.515Z |
| Observations with a gap over 10 minutes | 164 |

Decision: Ten-minute cooldown after the last exit.

The scheduler can be late or skip runs. Stops are evaluated at the next observed price; no missed fills are invented. Indicative SOL/USD prices can differ from on-chain swaps. Profitability is unproven.
