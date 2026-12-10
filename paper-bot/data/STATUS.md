# SOL cloud paper test

Status: **active**. No real orders or wallet access.

| Metric | Value |
| --- | --- |
| Simulated equity | $196.18 |
| Net P/L | $-3.82 |
| Realized P/L | $-3.82 |
| Assumed fees paid | $0.63 |
| Cash | $196.18 |
| Last successful observation | 2026-12-10T03:39:23.966Z |
| Last attempt | 2026-12-10T03:39:23.966Z |
| Observations with a gap over 10 minutes | 125 |

Decision: Ten-minute cooldown after the last exit.

The scheduler can be late or skip runs. Stops are evaluated at the next observed price; no missed fills are invented. Indicative SOL/USD prices can differ from on-chain swaps. Profitability is unproven.
