> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

<a href="https://mevfinder.com"><img src="ui/og-image.jpg" alt="MEV Finder: live MEV and arbitrage tracker on six chains" width="100%"></a>

<div align="center">

**MEV Finder follows six blockchains block by block and surfaces every arbitrage — who made it, how, and what they kept.**

The live site covers Ethereum and Base. This codebase also runs BSC, Arbitrum, Optimism and Robinhood Chain — just point it at your own node.

<a href="https://mevfinder.com"><img src="https://img.shields.io/badge/Open_the_site-mevfinder.com-2563eb?style=for-the-badge" alt="Open the site"></a>
<a href="https://github.com/HarshMPareek/mevfinder/issues/new"><img src="https://img.shields.io/badge/Found_a_wrong_label%3F-tell_us-f59e0b?style=for-the-badge" alt="Report a wrong label"></a>
<a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/Help_build_it-contribute-16a34a?style=for-the-badge" alt="Contribute"></a>

[![License: Apache 2.0](https://img.shields.io/badge/license-Apache_2.0-blue.svg)](LICENSE)

</div>

## 🎮 Try it in 30 seconds

1. **Watch a trade unfold.** Open [this arbitrage](https://mevfinder.com/ethereum/tx/0xe4140cd1bad5a13c8f7355db8e85584ee613573f73f09ae8e9f0dbcc90b10f3f) and press **▶ Replay** to follow the bot's coins through each pool, one step at a time.
2. **Play an entire block.** Open [a block](https://mevfinder.com/ethereum/block/26415892) and press **Play the block** to see 276 transactions in execution order, with the arbitrage lighting up.
3. **Find the cat.** 🐱 It's in the bottom right of every page. Click it to open *Kitty Run*.

<table>
<tr>
<td width="50%"><img src="docs/images/transaction.png" alt="One arbitrage: result, fee, tip to the builder, route"></td>
<td width="50%"><img src="docs/images/block.png" alt="One block in execution order"></td>
</tr>
</table>

## 🔍 How it works

| | |
|:-:|---|
| 📦 | **A block comes in.** A follower per chain reads every transaction, its receipt and its call trace. |
| 🔁 | **Find the loops.** Swaps that begin and end in the same coin, across two or more pools, are candidates. |
| 🕵️ | **Check the trace.** A candidate counts only if the call trace shows that the bot itself ran the loop and kept a gain, exact to the last unit. Order fills, rebalances, loans and exploits are ruled out. |
| 💸 | **Follow the money.** What the bot paid the block's builder, what it paid in fees, and what it kept. |

Every rule — and the transaction that taught it — is documented in [docs/METHOD.md](docs/METHOD.md).

## 🧩 Spot the arbitrage

Same coins in, more coins out. But is it actually arbitrage? Click to find out.

<details>
<summary><b>1.</b> A bot swaps 1,000 USDC → WETH on pool A, then WETH → 1,012 USDC on pool B, all in one transaction.</summary>

✅ **Arbitrage.** A closed loop in a single coin through two pools that the bot called itself, +12 USDC. MEV Finder counts it, then subtracts the fee and the builder's tip.
</details>

<details>
<summary><b>2.</b> A solver fills your order: it takes 1,000 USDC from you, gives you 0.33 WETH, and keeps 5 USDC.</summary>

❌ **Order fill.** The 5 USDC is the solver's margin on *your* order, not a loop of its own. It is never counted.
</details>

<details>
<summary><b>3.</b> A bot buys and sells on the same pool, ending up 2 USDC richer.</summary>

❌ **Round trip.** One pool both ways is not a price difference between venues. It is never counted.
</details>

<details>
<summary><b>4.</b> A vault pulls its liquidity out of a pool, swaps, and puts it back.</summary>

❌ **Rebalance.** The pool's own liquidity moved in the same transaction — a position change, not arbitrage.
</details>

## 🚀 Run it yourself

```sh
git clone https://github.com/HarshMPareek/mevfinder.git && cd mevfinder
uv sync                                      # then put an RPC URL in .env, e.g. ETH_HTTP_URL=…
./arb -c ethereum scan 26149000-26149010     # classify ten blocks
./arb ui                                     # see them at http://127.0.0.1:8787
```

<details>
<summary>More commands</summary>

```sh
./arb -c base tx 0x…                  # one transaction with its whole block
./arb -c ethereum follow              # classify every new block, forever
./arb -c ethereum live-status         # how far behind, any gaps
./arb --help                          # everything
```
All commands and fields: [docs/REFERENCE.md](docs/REFERENCE.md)
</details>

<details>
<summary>What's inside</summary>

```
mevlab/    the classifier: decode → receipt → trace → block
arbkit/    the app: chain · scan · value · live · site · verify · cli
chains/    one folder per chain (Ethereum, Base, BSC, Arbitrum, OP, Robinhood)
ui/        the website (plain JS and CSS)
content/   Learn articles
tests/     offline tests on recorded transactions
```
The full map: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
</details>

## 🤝 Help out

| You can | Here |
|---|---|
| 🐞 Report a wrong label | [open an issue](https://github.com/HarshMPareek/mevfinder/issues/new) with the link |
| 🏊 Add a missing pool or token | [tell us](https://github.com/HarshMPareek/mevfinder/issues/new), or edit `chains/<chain>/dex.toml` |
| ✍️ Write a Learn article | add a Markdown file to [`content/learn/`](content/learn) |
| 🛠️ Fix a rule or a page | [CONTRIBUTING.md](CONTRIBUTING.md) |
| 🧠 Take on an open problem (CEX-DEX, cross-chain, ...) | [docs/OPEN_PROBLEMS.md](docs/OPEN_PROBLEMS.md) |

This repository *is* [mevfinder.com](https://mevfinder.com): once merged, a change goes live by itself after the tests and checks pass.
Questions: [info@mevfinder.com](mailto:info@mevfinder.com)

---

<div align="center">
<sub>Created with help from Claude 🤖 · <a href="LICENSE">Apache License 2.0</a></sub>
</div>


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
