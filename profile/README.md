<p align="center">
  <a href="https://fairmark.trade"><img src="./assets/banner.png" alt="FairMark — Stop overpaying for Solana stocks" width="100%"></a>
</p>

<h1 align="center">See the real price.</h1>

<p align="center">
  <b>Pre-trade execution terminal for tokenized stocks on Solana.</b><br>
  One ticker splits across competing SPL mints. FairMark ranks every one against an OI-weighted
  69+ venue consensus mark, strips the fake-OI traps, then routes the swap in one tap.
</p>

<p align="center">
  <a href="https://fairmark.trade"><img alt="Web terminal" src="https://img.shields.io/badge/fairmark.trade-000000?style=flat-square&logoColor=D4FF00&logo=googlechrome"></a>
  <a href="https://x.com/fairmark_trade"><img alt="X" src="https://img.shields.io/badge/%40fairmark__trade-000000?style=flat-square&logo=x&logoColor=FFFFFF"></a>
  <a href="https://github.com/chainsona/fairmark"><img alt="Source" src="https://img.shields.io/badge/chainsona%2Ffairmark-000000?style=flat-square&logo=github&logoColor=FFFFFF"></a>
  <a href="https://www.coingecko.com/en/api"><img alt="Data by CoinGecko" src="https://img.shields.io/badge/Data-CoinGecko-000000?style=flat-square&logoColor=D4FF00"></a>
</p>

---

### Why FairMark

- **Multi-issuer fragmentation** — `xStocks`, `Ondo`, `Backpack`/`Sunrise` and `PreStocks` all list the same ticker at different prices. FairMark ranks every Solana SPL mint against an OI-weighted trimmed-median **Global Consensus Mark** drawn from 69+ venues.
- **Wash-volume & unit traps** — Fake-OI venues are stripped before the mark is computed; basis is recomputed as `(mark - index) / index`; symbol collisions and `1g`/`1oz` mismatches are flagged rather than silently averaged in.
- **Above Jupiter, not inside it** — Jupiter optimises *within* one mint. FairMark is the neutral referee that picks the mint, then routes through Jupiter + Seeker Seed Vault.
- **Phone-native** — Home-screen widget, Share Sheet `$TICKER` resolver, live spread alerts and one-tap Share Proof on Solana Seeker.

### Live

| | |
|---|---|
| Web terminal | [fairmark.trade](https://fairmark.trade) |
| API health | [fairmark.trade/health](https://fairmark.trade/health) |
| Source | [chainsona/fairmark](https://github.com/chainsona/fairmark) |
| X | [@fairmark_trade](https://x.com/fairmark_trade) |

---

<p align="center">
  <a href="https://fairmark.trade"><img src="./assets/logo-inverse.svg" alt="FairMark" width="56"></a>
</p>

<p align="center">
  <sub><b>Data by CoinGecko API.</b> Consensus marks, mint rankings and trap labels are FairMark
  calculations, not CoinGecko figures. Not investment advice.</sub>
</p>
