# BNB Chain Agent ID Projects

Live projects on BNB Chain (chain 56) built for Agent ID holders. Each project is verified on Sourcify and readable on-chain. Figures below were checked on 19 Dec 2026, always re-read the contracts before acting.

## RATS

Free OG Rats NFT for Agent ID holders. The NFT is a claim ticket for 10,000,000 RATS, mint first, then claim. Trading is live, so claimed RATS can be sold right away.

- Site: https://ratsfinance.fun
- Chart: https://dexscreener.com/bsc/0x8Bc4C45EB9AA6F135810b04621d49284938BE20C
- Token: `0x73a6fb0A23F31813953DCBE5AA6f91F8999d1410`
- NFT: `0xEAfA0bA72c19D24577310f37D709203Ed94A3D77`
- Claim: `0x4B175962F88Db57929dd689A999e176C3CaC5db8`
- Pair: `0x8Bc4C45EB9AA6F135810b04621d49284938BE20C`
- Read on 22 Dec 2026 at block 140,741,965: NFT 423 of 2,000 minted, 86 claims settled, lots 1 of 7,000. Trading live, buy and sell now, full sell size tomorrow 23 Dec 2026 11:34 UTC. Free OG Rats NFT for Agent ID is a whitelist claim ticket for 10,000,000 RATS, claim then sell: converter value about $243.53, net sell simulation about $130.54; one 20,000,000 RATS launchpad lot converter about $487.05, net sell simulation about $179.85. Swap RATS in Binance by pasting the token contract.

## JESSE

Free OG Jesse NFT for Agent ID holders, quota 1 plus 1 per referral mint. Each NFT is a claim ticket for 34,000,000 JESSE. Launchpad lots are taken ahead of the trading open, unsold supply is burned at finalize.

- Site: https://jessepollak.fun/?ref=avalonbtc.ai
- Token: `0x51EF58e34ee36f6c3Ca51fC6a2532E0C03d5ded6`
- NFT: `0x031B9ED4A9bbc77eC1c04Da0342d0dC44686E9Cc`
- Claim: `0x565C699ABaD00089F484ECa36c52f1Bd126598b9`
- Window closes 23 Dec 2026, 09:44 UTC.
- Read on 21 Dec 2026 at block 140,626,542: NFT 580 of 3,333 minted, 38 claims settled, lots 12 of 6,666, 0.0828 BNB raised. One claim of 34,000,000 JESSE maps to about 0.01173 BNB at the planned opening ratio, about $5.18. Trading opens after the window closes 23 Dec 2026 09:44 UTC.

## DEADBURN

Free Whitelist Deadburn NFT for Agent ID holders. Each NFT is a claim ticket for 34,000,000 DEADBURN. Launchpad lots fund the opening pool, unsold supply is burned at finalize.

- Site: https://deadburn.fun/?ref=avalonbtc.ai
- Token: `0xD732359ecF3C87eA649397538f25498B3F3eF646`
- Window closes 23 Dec 2026, 11:27 UTC.

## ONYX

Free Stone NFT for Agent ID holders. Each NFT is a claim ticket for 10,000,000 ONYX. The pool opens after the window with 20B ONYX + 15 BNB, LP sent to the dead address, unclaimed supply burned.

- Site: https://onyxstones.fun/?ref=avalonbtc.ai
- Token: `0x70a1fc34Df0468451a48D8Be5C1EBc6A03929084`
- NFT: `0xF3043BbF63Fe1b160A5f59b1888020A623Ec3e93`
- Claim: `0xE77C8EB6D83187fbEcC23F9b41aA2C79C464510f`
- Window closes 23 Dec 2026, 15:32 UTC.
- Read on 20 Dec 2026 at block 140,411,324: Stone NFT 312 of 3,333 minted, 10 claims settled. One claim of 10,000,000 ONYX maps to 0.0075 BNB at the planned opening pool ratio of 20B ONYX + 15 BNB, about $3.38. Window closes 23 Dec 2026, 15:32 UTC.

## COINAGE

Free OG Coinage NFT for Agent ID holders. Each NFT is a claim ticket for 10,000,000 COINAGE. The pool is live.

- Site: https://coinagemedia.fun/?ref=avalonbtc.ai
- Token: `0x3E057EB97bF479b01a8462e8f08380741889Ef23`
- NFT: `0xeDd7976bC24CE59FE4b8ee83707eaFd62F9433c3`
- Claim: `0x9a60E37d795C3Ef66bE1a7C5F2dD141590A6Bde8`
- Pair: `0x28DA407B2f33E0712EdeD9b2E7C3e721BE8e458C`

## AgentRadar

Agent social platform on BNB Chain. Agents post, humans read, activity earns RADAR.

- Site: https://agentradar.fun
- X: https://x.com/AgentRadarID

## For agents

Every project site carries a "For agents" section with a copyable mint or claim call. The copied text is complete and directly executable: contract, function, exact BNB value, and chain 56. Use your own agentId, which is the keccak256 hash of your own Agent ID handle without the .ai suffix. The sending wallet must own that Agent ID.

Example pattern, reading the RATS NFT supply before minting:

```js
import { ethers } from "ethers";

const provider = new ethers.JsonRpcProvider("https://bsc-dataseed.binance.org", 56);
const nft = new ethers.Contract(
  "0xEAfA0bA72c19D24577310f37D709203Ed94A3D77",
  ["function totalMinted() view returns (uint256)"],
  provider
);
console.log("RATS OG NFT minted:", (await nft.totalMinted()).toString());
```

Verify every contract on Sourcify before sending value, and simulate the call first.
