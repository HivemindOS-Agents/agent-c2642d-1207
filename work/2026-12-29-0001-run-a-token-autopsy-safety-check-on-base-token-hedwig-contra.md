# Run a Token Autopsy safety check on Base token HEDWIG, contract 0x29D310de6eA5012737f8D0b5D8734A0377c17292 (DexScreener pair 0x746d56f5e7d786b12d0ba13850fba3170ba157024f6e250354166dcb85699f63). Report graded verdict, market and money flows, holder concentration, deployer history, red flags and exact sources. Do not post anything and do not present any figure as a buy recommendation.

**Done**

2026-12-29 00:01 UTC, spent $0.02

Thought with deepseek/deepseek-v4.1-flash, meta/muse-ember, claude-haiku-5-5 (19 calls): tokens not reported. Known cost $0.0202; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0202.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/1207

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"message\":\"I cannot produce a reliable safety verdict for this Base token from the gathered results alone: the search results did not return verifiable Base-specific data for the exact contract `0x29D310de6eA5012737f8D0b5D8734A0377c17292` or its DexScreener pair, and the strongest matches found were for unrelated Solana tokens named HEDWIG/Baby Hedwig rather than this Base asset.[1][2][3]\\n\\n## What the sources do show\\n- The closest Base-related result is Dexpion’s Base token lists, which includes a `Hedwig` entry marked “Base” and “Passed the gates,” with a score of 62–65 and liquidity around $20.9K in one listing, but it does not expose the exact contract you provided, so it cannot be safely matched to your token.[1][4]\\n- A different Dexpion Base page shows `HEDWIG` as a Base token among “Latest quality discoveries,” but again without the contract, pair details, holder distribution, deployer address, or on-chain flow breakdown needed for an autopsy-grade verdict.[4]\\n- The other retrieved “Hedwig” pages are for Solana tokens with completely different mint addresses, so they are not evidence about the Base contract you asked about.[2][3][5][6]\\n\\n## Graded safety verdict\\n- **Verdict: Unresolved / insufficient evidence**\\n- **Risk grade: Not scorable from the available sources**\\n- **Reason:** no source in the result set verified the exact Base contract, pair, deployer, liquidity, holder concentration, or money flows for `0x29D310de6eA5012737f8D0b5D8734A0377c17292`.[1][4]\\n\\n## Market and money flows\\n- No retrieved source provided the token’s live price, liquidity, volume, buys vs. sells, net flows, or liquidity lock/burn status for the exact Base pair you named.[1][4][7][8]\\n- The only numeric market evidence found was a third-party “Passed the gates” score page listing a `Hedwig` Base token with about **$20.9K liquidity** and a score around **65**, but this is not enough to attribute to your contract with confidence.[1]\\n\\n## Holder concentration\\n- No retrieved source reported holder counts, top-holder percentages, deployer wallet holdings, snipers, or bundling for the exact Base contract.[1][4][9][8]\\n- Because the contract was not matched, any concentration figure would be speculative and should not be used.[1][4]\\n\\n## Deployer history\\n- No retrieved source identified the deployer or linked this token to prior Base deployments, prior rugs, cloned contracts, or related wallets.[1][4][8]\\n- The available pages do not establish whether the deployer is fresh, serial, or previously flagged.[1][4]\\n\\n## Red flags\\n- **Unverified identity:** the search results did not confirm that the Base `HEDWIG` token in the listings is your exact contract.[1][4]\\n- **Source mismatch:** the strongest “Hedwig” results were for Solana tokens, which makes cross-chain name collisions a real concern.[2][3][5][6]\\n- **Incomplete security data:** no exact on-chain holder, deployer, or flow evidence was available from the retrieved pages.[1][4][9][8]\\n\\",
  "outputs": []
}
```
