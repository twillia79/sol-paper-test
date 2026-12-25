# SOL cloud paper test

Status: **active**. No real orders or wallet access.

| Metric | Value |
| --- | --- |
| Simulated equity | $197.93 |
| Net P/L | $-2.07 |
| Realized P/L | $-2.07 |
| Assumed fees paid | $1.12 |
| Cash | $197.93 |
| Last successful observation | 2026-12-25T06:59:23.316Z |
| Last attempt | 2026-12-25T06:59:23.316Z |
| Observations with a gap over 10 minutes | 174 |

Decision: Ten-minute cooldown after the last exit.

The scheduler can be late or skip runs. Stops are evaluated at the next observed price; no missed fills are invented. Indicative SOL/USD prices can differ from on-chain swaps. Profitability is unproven.
