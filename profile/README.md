<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Cryppit: free tools that tell you where your crypto is, and what to do next" src="assets/banner-light.svg" width="100%">
</picture>

**Cryppit builds free, open-source tools that read public blockchain data and say, in plain words, where money is,
who can move it and what happens next.** Zcash, Bitcoin, Ethereum and NEAR.

- **Keyless.** No tool asks for a key, signs anything or needs an account.
- **Shows its proof.** Every answer links to the transaction, block or source line it came from.
- **Checked independently.** Our checkers are written from the specification, not copied from the code they check.

## Need help now?

- **About to send?** Check the address can be reached on that chain: [Safe to Send](https://cryppit.github.io/safe-to-send/)
- **A NEAR Intents swap never arrived?** See every step and who can move the money: [Where's My Swap](https://wheres-my-swap.station-wheres-my-swap.workers.dev)
- **Missing ZEC?** Find where it is and what to send to whom: [Where's My ZEC](https://cryppit.github.io/wheres-my-zec/)
- **ZEC in Sapling, or a Zcash wallet that stopped sending?** See which wallets work after NU8 and which can move Sapling funds out: [Zcash readiness](https://cryppit.github.io/zcash-readiness/)
- **An L2 withdrawal is stuck?** See the missing step (prove, wait, claim): [Where's My Withdrawal](https://cryppit.github.io/wheres-my-withdrawal/)

## For developers

**Libraries and test vectors**

- [zcash-send-guard](https://github.com/cryppit/zcash-send-guard): can these funds pay this Zcash address, and where will it land ([npm](https://www.npmjs.com/package/zcash-send-guard))
- [safe-to-send](https://github.com/cryppit/safe-to-send): will funds sent to this address be reachable on this chain ([npm](https://www.npmjs.com/package/@cryppit/safe-to-send))
- [zcash-tex-vectors](https://github.com/cryppit/zcash-tex-vectors): ZIP 320 TEX address vectors and a reference codec
- [bip360-vectors](https://github.com/cryppit/bip360-vectors): extra BIP-360 (P2MR) vectors that catch three rules the published ones miss

**Independent checkers**

- [zcash-digest-oracle](https://github.com/cryppit/zcash-digest-oracle): Zcash transactions and blocks, v5 to v7, from the ZIPs
- [ppk-check](https://github.com/cryppit/ppk-check): the draft Private Policy Keystore ERC
- [chlohen-v2-verify](https://github.com/cryppit/chlohen-v2-verify): ChloHen-PQ Sign v2 approval statements
- [wallet-verify](https://github.com/cryppit/wallet-verify): does a wallet page's output depend only on what it says?

**Live readiness boards**

- [Zcash readiness](https://cryppit.github.io/zcash-readiness/): which Zcash wallets and services keep working through each network change, from public source. One page for the [Sapling exit board](https://cryppit.github.io/zcash-readiness/sapling/), [NU8 Readiness](https://cryppit.github.io/nu8-readiness/) and [NU7 Readiness](https://cryppit.github.io/nu7-readiness/)

<sub>Every other tool (Intent Sentinel, Shield Receipt, Zcash Refund Helper, Recovery Checker, Delegation Check and more) is in
the [repositories list](https://github.com/orgs/cryppit/repositories).</sub>

## Upstream

When a tool finds a bug in someone else's code, we fix it there too: **20 merged pull requests** (Zebra, the ZIPs, Zingo,
ZecHub, viem, NEAR docs and more) and **8 fixes maintainers made from our reports**. Every one, with links:
[the founder's profile](https://github.com/Anirudh-712).

---

Built by [Anirudh Tumuluru](https://github.com/Anirudh-712) in Hyderabad, India · [@CryppitHQ](https://x.com/CryppitHQ) ·
Not affiliated with any wallet, exchange or bridge.
