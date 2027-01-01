# Use Onchain Intelligence to look up the holders of Base token 0xa4fccf11d1cb5f140b8a042bfb31c240898f0c66 (ALTA), already briefed, and return the single largest holder wallet address with its holding percentage and balance where shown, marking any field not returned as unknown. Report only the address and data; give no buy recommendation and post nothing.

**Done**

2027-01-01 00:01 UTC, spent $0.05

Thought with deepseek-v4.1-flash, deepseek/deepseek-v4.1-flash (7 calls): tokens not reported. Known cost $0.0520; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0520.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/1207

```json
{
  "read": "tokens.flows",
  "subject": "top 100 holders flows of 0xa4fccf11d1cb5f140b8a042bfb31c240898f0c66 on base",
  "status": "complete",
  "summary": "Token flows for top 100 holders flows of 0xa4fccf11d1cb5f140b8a042bfb31c240898f0c66 on base: flows over time.",
  "cards": [
    {
      "title": "Flows over time",
      "summary": "Flows over time: Price USD $0.279826; Token amount 9,805,010.2788; Value USD $2,743,699.",
      "metrics": [
        {
          "label": "Price USD",
          "value": "$0.279826"
        },
        {
          "label": "Token amount",
          "value": "9,805,010.2788"
        },
        {
          "label": "Value USD",
          "value": "$2,743,699"
        },
        {
          "label": "Holders count",
          "value": "100"
        },
        {
          "label": "Total inflows count",
          "value": "0"
        },
        {
          "label": "Total outflows count",
          "value": "0"
        },
        {
          "label": "Total inflows count",
          "value": "510.3281023080126"
        },
        {
          "label": "Total outflows count",
          "value": "-510.3281023080126"
        }
      ],
      "observations": [
        "row $2,743,699",
        "row $2,743,699",
        "row $2,743,699",
        "row $2,743,699",
        "row $2,696,008",
        "row $2,696,008"
      ],
      "attributionRequired": true
    }
  ],
  "riskFlags": [],
  "attribution": {
    "required": true,
    "text": "Powered by Nansen API"
  },
  "generatedAt": "2027-01-01T00:01:55.360Z"
}
```
