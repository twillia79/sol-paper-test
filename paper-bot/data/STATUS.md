# SOL cloud paper test

Status: **active**. No real orders or wallet access.

| Metric | Value |
| --- | --- |
| Simulated equity | $196.95 |
| Net P/L | $-3.05 |
| Realized P/L | $-3.05 |
| Assumed fees paid | $0.79 |
| Cash | $196.95 |
| Last successful observation | 2026-12-17T15:24:11.892Z |
| Last attempt | 2026-12-17T15:24:11.892Z |
| Observations with a gap over 10 minutes | 139 |

Decision: Ten-minute cooldown after the last exit.

The scheduler can be late or skip runs. Stops are evaluated at the next observed price; no missed fills are invented. Indicative SOL/USD prices can differ from on-chain swaps. Profitability is unproven.
