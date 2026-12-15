# Free AI Credits

A public record of AI apps that give free credits on a schedule (daily, weekly or monthly): how much, what it buys, the catches, and how good the output is.

- **Live page:** https://eldrgeek.github.io/free-ai-credits/
- **Data:** [`apps.json`](apps.json), one row per app. Git history is the change log for each free tier.

## Fields

| Field | Meaning |
|---|---|
| `free`, `cadence` | The free allowance and how often it resets |
| `buys` | Roughly what that allowance produces |
| `limits` | Watermarks, licence limits, sign-up requirements |
| `source` | `official` (vendor pricing page), `aggregator` (third-party roundup), `conflict` (sources disagree), `unknown` |
| `rating_prior` | 1–5, reputation only |
| `rating_ours` | 1–5, set after we have used the credits on real work |

Free tiers change often. Corrections are welcome as issues or pull requests; please link the vendor's page.
