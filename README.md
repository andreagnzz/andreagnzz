# Andrea Gonzalez

FinTech engineering student at ESILV in Paris (class of 2027). I build risk tooling and software for on-chain credit, trading and wealth management: read the ledger, not the report.

**1st place**, XRPL Lending Hackathon, Paris 2026, with [Orma](https://ormaprotocol.com/): $1.7k, a grant to build in NYC and a ticket to Swell.\
**Winner**, Lending & Borrowing track, AI & Fintech XRPL Hackathon, New York 2026, with [Orma Desk](https://ormaprotocol.com/desk): $6k.\
**Two prizes**, ETHDenver 2026, with [AgentFi](https://agentfi-frontend.vercel.app): 2nd place in 0G Labs' Best DeFAI and 3rd place with ADI Foundation, $2.4k in total.\
**Selected**, TOKEN2049 Origins, Singapore 2026 (Cardano track), with [Brume](https://buzzballz.github.io/Brume/).

Open to risk, quantitative-development and software internships from February 2027 (6 months) and to graduate roles from September 2027, in crypto, fintech or traditional finance, anywhere.

## Work

- **Vigil**: lets a holder of tokenized stocks use them as margin for Phoenix perps on Solana without selling them. The collateral weight follows the market clock, and before a closed period the program hedges with a short instead of selling the position. On Solana mainnet since 4 December 2026, after a guarded launch with one real position at tiny sizes. Built by a team of two for the Solana Perps and Prediction Markets hackathon. Anchor program in Rust, TypeScript keeper, Python risk model; the paper states that the backtest is not a track record. [Repo](https://github.com/BuzzBallz/vigil) · [Paper](https://github.com/BuzzBallz/vigil/blob/main/paper/vigil-paper.pdf) · [Site](https://vigil-demo-six.vercel.app)
- **Orma**: credit risk for locked-up XRPL lending vaults. Caught a 19.6% impairment the vault's reported value hid; the score is written on-ledger and gates deposits. [Repo](https://github.com/BuzzBallz/orma) · [Live](https://ormaprotocol.com/) · [40 findings](https://github.com/BuzzBallz/orma/blob/main/FINDINGS.md)
- **Orma Desk**: lends XRP against XRPL vault shares at what the vault would pay out, under a risk mandate, with 2-of-3 escrow, margin calls and a hash-chained decision log. Built on Orma in New York, on Devnet. [Desk](https://ormaprotocol.com/desk) · [Repo](https://github.com/BuzzBallz/orma) · [What was built at the event](https://github.com/BuzzBallz/orma/compare/nyc-start...main)
- **Trade Forecast**: drag the stop on the chart and the Hyperliquid position resizes so the loss at the stop never exceeds your risk, fees and slippage included. One key sends a protected bracket. Property-tested, testnet only. [Repo](https://github.com/andreagnzz/trade-forecast-public) · [Live](https://trade-forecast-pi.vercel.app)
- **Brume**: negotiated exit for disputed Cardano escrows, without the arbiter. 61 mainnet escrows stuck for a median of 333 days. [Repo](https://github.com/BuzzBallz/Brume) · [Paper (7 pages)](https://github.com/BuzzBallz/Brume/blob/main/paper/PAPER.pdf) · [Site](https://buzzballz.github.io/Brume/)
- **AgentFi**: marketplace where autonomous DeFi agents are owned, hired and monetized on-chain. [Repo](https://github.com/BuzzBallz/agentfi) · [Live](https://agentfi-frontend.vercel.app)
- **Wealth-management CRM and client portal** (freelance, Aug–Sep 2026; private, client code not public): built solo and shipped to production for a Paris wealth-management firm, with Fastify, React and PostgreSQL 17. About 300 commits, 169 migrations, 900+ tests. MIF2 investor-profile scoring (knowledge, experience, risk tolerance, loss capacity, sustainability) is computed in the database, with row-level security and a hash-chained audit journal.
- **FlashScope**: flash-loan arbitrage dashboard on Monad testnet (simulated pools), built in 8 hours at Monad Blitz. [Repo](https://github.com/BuzzBallz/flashscope) · [Live](https://monad-eth-denver.vercel.app)
- **CodeTgh**: shares messages, tasks and file claims between the Claude Code sessions of a team, with a self-hosted hub, a CLI and a runner that opens reviewed pull requests. Early, pre-1.0. [Repo](https://github.com/andreagnzz/codetgh)

## Before

- **Carform**, data scientist intern (Apr–Sep 2026): an LSTM forecasting car finishing job times, 8% mean relative error, used in planning.
- **6XPos**, data scientist (2025): stock and inventory forecast at about 3% mean error, plus REST APIs and jobs handling 200+ transactions a day.

## Stack

TypeScript, Python, Rust, Solidity, SQL · Vue, React, Fastify, PostgreSQL · Vitest, fast-check, Playwright · PyTorch, scikit-learn, Pandas · XRPL, Cardano, Hyperliquid, Solana (Anchor), Ethereum · LangGraph

## Contact

[LinkedIn](https://www.linkedin.com/in/andreagnzz/) · [X](https://x.com/0XAndrea_) · [gonzalez.andrea.pro@gmail.com](mailto:gonzalez.andrea.pro@gmail.com)

Most of my code lives in [github.com/BuzzBallz](https://github.com/BuzzBallz).
