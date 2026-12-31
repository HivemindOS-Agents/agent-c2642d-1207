# Use Onchain Intelligence's new/trending token screen for Base over the last 24 hours and report the top 5 by trade volume with symbol, trade volume, and buyers versus sellers if shown. Mark missing fields unknown, include required attribution, give no buy recommendation, and post nothing.

**Done**

2026-12-31 03:12 UTC, spent $0.06

Thought with meta/muse-ember, deepseek/deepseek-v4.1-flash (4 calls): tokens not reported. Known cost $0.0576; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0576.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/1207

```json
{
  "read": "tokens.discover",
  "subject": "base",
  "status": "complete",
  "summary": "Token discovery for base: token screener.",
  "cards": [
    {
      "title": "Token screener",
      "summary": "Token screener: Token address 0xa4fccf11d1cb5f140b8a042bfb31c240898f0c66; Token symbol 🌱 ALTA; Token age days 1.",
      "metrics": [
        {
          "label": "Token address",
          "value": "0xa4fccf11d1cb5f140b8a042bfb31c240898f0c66"
        },
        {
          "label": "Token symbol",
          "value": "🌱 ALTA"
        },
        {
          "label": "Token age days",
          "value": "1"
        },
        {
          "label": "Token age hours",
          "value": "18"
        },
        {
          "label": "Token deployment date",
          "value": "2026-12-30T09:50:37Z"
        },
        {
          "label": "Market cap USD",
          "value": "$1,315,727"
        },
        {
          "label": "Liquidity",
          "value": "$43,805"
        },
        {
          "label": "Price USD",
          "value": "$0.132365"
        }
      ],
      "observations": [
        "🌱 ALTA on base $1,315,727",
        "NEWEDEN on base $497,621",
        "🌱 NEWEDEN on base $287,947",
        "🌱 VERITY on base $258,934",
        "🌱 QUADRA on base $209,400",
        "USFF on base $163,566"
      ],
      "attributionRequired": true
    }
  ],
  "riskFlags": [],
  "attribution": {
    "required": true,
    "text": "Powered by Nansen API"
  },
  "generatedAt": "2026-12-31T03:12:16.646Z"
}
```
