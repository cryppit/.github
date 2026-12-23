<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Cryppit: free tools that tell you where your crypto is, and what to do next" src="assets/banner-light.svg" width="100%">
</picture>

Money gets stuck between chains, bridges and apps, and support answers are slow. Cryppit's tools read the public
blockchain records and tell you, in plain words, **where your money is, who can move it and the next step**. They never
ask for your keys, never sign anything and need no account.

## What happened?

| If this is you | Open | You paste |
|---|---|---|
| I'm about to send to an address and want to be sure the money can be reached there | [**Safe to Send**](https://cryppit.github.io/safe-to-send/) | the address and the chain you'll send on |
| I want to check an address has no typo before I send | [**Address check**](https://wheres-my-swap.station-wheres-my-swap.workers.dev/address) | the address |
| I swapped through NEAR Intents and the money never arrived | [**Where's My Swap**](https://wheres-my-swap.station-wheres-my-swap.workers.dev) | the transaction from your wallet |
| I need proof of where my stuck swap is, to show support | [**Intent Sentinel**](https://cryppit.github.io/intent-sentinel/) | any one ID from the swap |
| My ZEC is missing | [**Where's My ZEC**](https://cryppit.github.io/wheres-my-zec/) | the Zcash transaction ID or address |
| I sent ZEC or BTC into the NEAR Omni bridge and it never arrived | [**Zcash Refund Helper**](https://cryppit.github.io/zec-refund-helper/) | your deposit's transaction |
| I withdrew ZEC from an exchange: did it land shielded? | [**Shield Receipt**](https://cryppit.github.io/shield-receipt/) | the withdrawal's transaction and your address |
| My withdrawal from an Ethereum L2 (Base, Optimism, Arbitrum…) is stuck | [**Where's My Withdrawal**](https://cryppit.github.io/wheres-my-withdrawal/) | the withdrawal transaction |
| I sent to a smart-wallet address on the wrong chain | [**Recovery Checker**](https://cryppit.github.io/recovery-checker/) | the address and the chain the money landed on |
| My wallet was drained, or I signed something that "upgraded" it | [**Delegation Check**](https://cryppit.github.io/delegation-check/) | your wallet address |

## Before you send

**[Safe to Send](https://cryppit.github.io/safe-to-send/)**: some smart wallets, like an Abstract Global Wallet or a
Safe, exist on one chain only. Money sent to the same address on another chain can get stuck. Paste the address and the
chain: you get **Reachable**, **Caution** or **Don't send**, with the reason, read live on 34 chains. Abstract's
operators announced a shutdown for 15 Dec 2026; the check doesn't depend on it, because 4,304,695 Abstract wallets
(every one up to 15 Dec) are archived. Wallets and exchanges can use the
same check through a free API or the [`@cryppit/safe-to-send`](https://www.npmjs.com/package/@cryppit/safe-to-send) library.

**[Address check](https://wheres-my-swap.station-wheres-my-swap.workers.dev/address)**: tells you which chain an address
belongs to and whether it has a typo, on the 21 chains NEAR Intents pays out to. For Zcash, it says whether a
transparent-only or a shielded wallet can pay it. Everything runs in your browser.

**[Zcash Send Guard](https://github.com/cryppit/zcash-send-guard)**: since NU8, a valid Zcash address isn't always
payable. Given the address, the height and the pool your funds are in, it says whether the payment can be made, where
it lands and why not if it can't. A library for wallets and exchanges ([npm](https://www.npmjs.com/package/zcash-send-guard)),
with shared test vectors and a draft ZIP in review on the [Zcash forum](https://forum.zcashcommunity.com/t/60330).

## Your money is stuck on the way

| Tool | What you get |
|---|---|
| [**Where's My Swap**](https://wheres-my-swap.station-wheres-my-swap.workers.dev) | Every step of a NEAR Intents swap (used inside many wallets and apps), where the money is now, who can move it, and how to get it back if it was refunded. Payouts on 33 chains. |
| [**Intent Sentinel**](https://cryppit.github.io/intent-sentinel/) | What each step of a stuck cross-chain swap proves, and who has to act next. A daily fingerprint of the results is pinned on NEAR testnet, so anyone can check them later. |
| [**Where's My ZEC**](https://cryppit.github.io/wheres-my-zec/) | Where your ZEC is, who has to act next and what to send them. For a stuck Omni bridge deposit, the exact refund deadline, read from the bridge itself. |
| [**Zcash Refund Helper**](https://cryppit.github.io/zec-refund-helper/) | For ZEC or BTC stuck in the NEAR Omni bridge: where it stands and, if it can be refunded, every step left and the only address it can go back to. Used on mainnet to send a stuck 0.1 BTC home. |
| [**Shield Receipt**](https://cryppit.github.io/shield-receipt/) | Whether an exchange paid your ZEC to your transparent address (where anyone can see the amount) or to a shielded pool. Your address never leaves the page. |
| [**Where's My Withdrawal**](https://cryppit.github.io/wheres-my-withdrawal/) | For a withdrawal from 13 Ethereum L2s back to Ethereum: which step is missing (prove, wait, claim) and who can do it. Often anyone can, and the money still goes only to you. |

## When something already went wrong

- **[Recovery Checker](https://cryppit.github.io/recovery-checker/)**: sent money to a smart-wallet address on the wrong
  chain? It tells you honestly whether it can be recovered, and the risky steps if it can. It never does them for you.
- **[Delegation Check](https://cryppit.github.io/delegation-check/)**: since Ethereum's EIP-7702, a normal wallet can be
  told to run another contract's code, and scammers use that to drain wallets. Paste an address to see, on 31 chains,
  whether it is delegated and to what.

## In a chat

**[@WheresMySwap_Bot](https://t.me/WheresMySwap_Bot) on Telegram** answers without opening a page: `/check` a swap,
`/refund` a stuck Bitcoin or Zcash deposit, `/address` before you send. Every answer comes with a picture you can
forward to anyone.

## For wallet, exchange and support teams

- **[Flight Recorder](https://wheres-my-swap.station-wheres-my-swap.workers.dev/recorder)** watches the NEAR Intents
  orders your users ask about and tells your team the moment one stalls, is refunded, settles late or its payout never
  lands, with the timeline and evidence. Free during the pilot; ask at [@CryppitHQ on X](https://x.com/CryppitHQ).
- **Safe to Send API and library**: add the wrong-chain warning to your send screen. Free tier, MIT,
  [21 real test addresses](https://cryppit.github.io/safe-to-send/conformance/) your CI can run.

## Watching a network

**[NU8 Readiness](https://cryppit.github.io/nu8-readiness/)**: which Zcash wallets, signers, libraries and services know
the NU8 upgrade, read from their public source every three hours, with the errors users see when an app is behind.
48 projects tracked, 27 ready (23 Dec 2026).

**[NU7 Readiness](https://cryppit.github.io/nu7-readiness/)**: the same for the NU7 upgrade (6 Nov 2026), re-checked
every hour. 42 projects tracked, 26 fixed (23 Dec 2026).

## For developers

All code is open source:
[safe-to-send](https://github.com/cryppit/safe-to-send) ·
[delegation-check](https://github.com/cryppit/delegation-check) ·
[recovery-checker](https://github.com/cryppit/recovery-checker) ·
[wheres-my-withdrawal](https://github.com/cryppit/wheres-my-withdrawal) ·
[wheres-my-swap](https://github.com/cryppit/wheres-my-swap) ·
[intent-sentinel](https://github.com/cryppit/intent-sentinel) ·
[wheres-my-zec](https://github.com/cryppit/wheres-my-zec) ·
[zec-refund-helper](https://github.com/cryppit/zec-refund-helper) ·
[shield-receipt](https://github.com/cryppit/shield-receipt) ·
[nu8-readiness](https://github.com/cryppit/nu8-readiness) ·
[nu7-readiness](https://github.com/cryppit/nu7-readiness) ·
[zcash-send-guard](https://github.com/cryppit/zcash-send-guard) ·
[wallet-verify](https://github.com/cryppit/wallet-verify) (does a wallet page's output depend only on what it says?) ·
[zcash-tex-vectors](https://github.com/cryppit/zcash-tex-vectors) (ZIP 320 test vectors, a reference codec and which wallets can pay TEX) ·
[zshagun](https://github.com/cryppit/zshagun) (private gift links from shielded Zcash, NU7 testnet)

Independent checkers, written from the specification rather than anyone's code:
[zcash-digest-oracle](https://github.com/cryppit/zcash-digest-oracle) (Zcash transactions and blocks, v5 to v7) ·
[bip360-vectors](https://github.com/cryppit/bip360-vectors) (Bitcoin P2MR) ·
[ppk-check](https://github.com/cryppit/ppk-check) (the draft Private Policy Keystore ERC) ·
[chlohen-v2-verify](https://github.com/cryppit/chlohen-v2-verify) (ChloHen-PQ Sign v2)

When a tool finds a bug in someone else's code, we fix it there too: merged fixes in Zebra, Zingo, viem, ZecHub and the
NEAR docs, and fixes maintainers made from our reports (Gem Wallet, SSP Wallet, blockchain_utils, ShapeShift,
Unstoppable, Blockscout, librustzcash), are listed on [the founder's profile](https://github.com/Anirudh-712).

## How we work

- **Read-only, always.** No tool holds a key, signs a transaction or asks you to connect a wallet.
- **Every answer shows its proof.** Each result links to the transaction, block or contract it was read from.
- **Check that the site runs the public code.** Where's My Swap publishes a fingerprint of every file it serves with
  each release, and a script that compares the live site with your own build
  ([how](https://github.com/cryppit/wheres-my-swap#verify-the-copy-you-run)).

Built by [Anirudh Tumuluru](https://github.com/Anirudh-712) in Hyderabad, India. Not affiliated with any wallet, exchange
or bridge.
