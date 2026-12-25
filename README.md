# hawkes_market_making

> **Status:** Early stage — Literature review & mathematical formulation (Work in Progress)

An independent quantitative research project exploring high-frequency market microstructure through **Hawkes processes** and **stochastic optimal control** for market making, built from scratch in Python.

## Motivation

Classical market-making models typically assume stationary Poisson order arrivals and frictionless execution. Real limit order books, however, exhibit strong clustering in order flow (self- and cross-excitation), queue priority effects, latency, and adverse selection.

The goal of this repository is to bridge mathematical rigor and realistic microstructure modeling by:
1. Re-deriving and implementing foundational market-making frameworks (inventory control via Hamilton–Jacobi–Bellman equations).
2. Modeling order flow dynamics with Hawkes processes, including exact simulation, Maximum Likelihood Estimation (MLE), and statistical goodness-of-fit validation.
3. Confronting these models with real high-frequency order book data inside an event-driven simulator that accounts for execution frictions.
4. Documenting all derivations, numerical convergence checks, and model limitations in a standalone LaTeX technical paper.

## Roadmap

- [ ] **Phase 1 — Foundations:** Literature review, manual derivations (Avellaneda–Stoikov, Guéant–Lehalle–Fernandez-Tapia, Hawkes processes), and mathematical notes.
- [ ] **Phase 2 — Point Processes:** From-scratch Hawkes process simulator (thinning), MLE calibration, and time-rescaling goodness-of-fit diagnostics.
- [ ] **Phase 3 — Optimal Market Making:** Numerical solvers for inventory-constrained HJB formulations and comparative analysis under synthetic regimes.
- [ ] **Phase 4 — Empirical Microstructure:** Real L2/L3 order book ingestion, event-driven replay with queue/latency constraints, and adverse selection analysis.
- [ ] **Phase 5 — Technical Write-up:** Full LaTeX research report summarizing proofs, experimental protocols, and failure modes.

## Tech Stack

- **Implementation:** Python (focus on clean, modular, reproducible code from scratch)
- **Documentation & Proofs:** LaTeX

## Core References

### Papers
- Avellaneda, M., & Stoikov, S. (2008). *High-frequency trading in a limit order book*.
- Guéant, O., Lehalle, C.-A., & Fernandez-Tapia, J. (2013). *Dealing with the inventory risk: a solution to the market making problem*.
- Bacry, E., Mastromatteo, I., & Muzy, J.-F. (2015). *Hawkes processes in finance*.
- Ogata, Y. (1981). *On Lewis' simulation method for point processes*.

### Books
- Cartea, Á., Jaimungal, S., & Penalva, J. (2015). *Algorithmic and High-Frequency Trading*.
- Bouchaud, J.-P., Bonart, J., Donier, J., & Gould, M. (2018). *Trades, Quotes and Prices: Financial Markets Under the Microscope*.