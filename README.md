This repository houses the simulation framework and agent configurations for an interactive experiment testing how public sector leaders manage shared resources. By combining classical behavioral economics with modern artificial intelligence, this project provides a safe, virtual sandbox for testing municipal policies before they are implemented in the real world.

**The Foundation: Ostrom and Cárdenas**
In the late 1990s, Nobel Laureate Elinor Ostrom and behavioral economist Juan Camilo Cárdenas ran groundbreaking field experiments, such as observing Colombian villagers managing local forests. Before their work, traditional economics assumed that shared resources inevitably led to a "Tragedy of the Commons," where selfish individuals deplete a resource unless controlled by strict top-down mandates or privatization. Ostrom and Cárdenas proved that when real people are allowed to communicate and design their own local rules, they frequently cooperate and manage resources sustainably.

**The Evolution: From Field Trials to AI Sandboxes**
While the original experiments revolutionized our understanding of human cooperation, running them requires gathering large groups of participants, which is costly, slow, and difficult to scale for modern administrative problems. This project evolves that Nobel-winning methodology by replacing the large human cohorts with generative artificial intelligence. Instead of coordinating a room full of people, we use advanced multi-agent frameworks, specifically integrating tools agent-based-modelling, to simulate a dynamic community.

# Common-Pool Resource (CPR) Generative Agent-Based Modeling (`SCEN-01A`)

Experimental behavioral economics and Generative Agent-Based Modeling (GABM) suite reproducing Elinor Ostrom and Juan-Camilo Cárdenas's Common-Pool Resource (CPR) Economic Experimental Games using psychometrically calibrated LLM digital twins (`gemini-3-flash-preview`).

This repository implements **Scenario 01A (`SCEN-01A`)**: an 8-director municipal leadership talent-pool dilemma evaluating institutional robustness under **Rule B4** (1-unit home-base exemption + 15% Harberger levy on extra retained deputies + collective synergy dividend).

---

## Quick Launch & Core Artifacts

| Artifact | Purpose | Default Mode | Direct Launch / Link |
| :--- | :--- | :--- | :--- |
| [`SCEN01A_Lyde_Digital_Twin_Debug_Ready.ipynb`](./SCEN01A_Lyde_Digital_Twin_Debug_Ready.ipynb) | **7-Cell Baseline Harness:** Core physics anchors, ABDICO B4 institutional grammar, reason-first `AgentMove` schema, Lin's CCC thermal dispersion gate, and zero-drift dual-mode runner. | Offline Deterministic (`USE_MOCK_LLM = True`) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/david-flanders-tuke/experiment/blob/main/SCEN01A_Lyde_Digital_Twin_Debug_Ready.ipynb) |
| [`SCEN01A_Lyde_Digital_Twin_Lambda_Sweep.ipynb`](./SCEN01A_Lyde_Digital_Twin_Lambda_Sweep.ipynb) | **8-Cell Sensitivity Sweep Suite:** Extends the 7-cell baseline with a modular `run_lambda_sweep()` runner across historical loss-aversion anchors ($\lambda_{\text{eff}} \in \{1.84, 2.30, 2.45\}$). | Offline Safe (`RUN_LIVE_SWEEP = False`) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/david-flanders-tuke/experiment/blob/main/SCEN01A_Lyde_Digital_Twin_Lambda_Sweep.ipynb) |
| [`results/scen01a_lambda_sweep_seed20261231.md`](./results/scen01a_lambda_sweep_seed20261231.md) | **Empirical Results Report:** 120-move live `gemini-3-flash-preview` sensitivity sweep summary, round-by-round extraction trajectories, and B4 institutional robustness analysis (`seed = 20261231`). | Empirical Benchmark | [View Report](./results/scen01a_lambda_sweep_seed20261231.md) |
| [`experiment-outline.md`](./experiment-outline.md) | Experimental design overview, participant/cohort framing, and protocol notes. | Documentation | [View Outline](./experiment-outline.md) |
| [`payoff-table-CPR.md`](./payoff-table-CPR.md) | Reference Cárdenas–Ostrom CPR payoff schedule and boundary anchors. | Documentation | [View Payoff Table](./payoff-table-CPR.md) |

---

## Key Empirical Highlights (`Seed 20261231`, $T^* = 0.35$)

Full tables and round-by-round diagnostics are documented in [`results/scen01a_lambda_sweep_seed20261231.md`](./results/scen01a_lambda_sweep_seed20261231.md):

* **B4 Institutional Robustness (+33% Loss-Aversion Span):** Across $\lambda_{\text{eff}} \in \{1.84, 2.30, 2.45\}$ under a cautious peer-trust prior ($\tau_0 = 0.30$), late-game equilibrium extraction (Rounds 2–5) remained tightly anchored between **$x_{\text{total}} = 14.75$ and $15.00$** (out of 64 available deputy units), preserving **Physical Commons Efficiency at 85.79%–86.36%** with zero Nash hoarding cascades.
* **Endogenous Shock Recovery:** At $\lambda_{\text{eff}} = 2.30$, an initial Round 1 defensive spike ($x_{\text{total}} = 18$, 79.16% efficiency) self-corrected immediately in Round 2 ($x_{\text{total}} = 15$, 85.82% efficiency) following Harberger levy and commons feedback.
* **Reason-First Schema Prevents Argmax Collapse:** Placing `rationale_short` as the leading autoregressive field in the Pydantic `AgentMove` schema at $T^* = 0.35$ prevented integer-first greedy token collapse, holding within-run choice dispersion at **$\text{SD} \in [0.404, 0.474]$** (bracketing the 0.420 human calibration benchmark; `PASS_OPTIMAL`) with **0 schema fallbacks** across all 120 live API moves.

| $\lambda_{\text{eff}}$ Anchor | Moves ($N$) | Mean `retained_x_i` | `retained_x_i` SD | Group $x_{\text{total}}$ (R2–R5) | Commons Efficiency (R2–R5) | Mean Total Payoff | Thermal Gate |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.84** *(Dec 25 Sheet C)* | 40 | 1.800 | 0.405 | 14.75 | **86.33%** | 658.73 | `PASS_OPTIMAL` |
| **2.30** *(Section 13)* | 40 | 1.925 | 0.474 | 14.75 | **86.36%** | 643.49 | `PASS_OPTIMAL` |
| **2.45** *(Early Matrix)* | 40 | 1.875 | 0.404 | 15.00 | **85.79%** | 649.65 | `PASS_OPTIMAL` |

---

## Architecture & Verification Gates

Both notebooks share an identical, deterministic 7-cell verification core:

1. **Cell 1 — Environment & Zero-Prompt Offline Defaults:** Defaults to `USE_MOCK_LLM = True` and `MOUNT_DRIVE_IN_COLAB = False` so reviewers can execute `Runtime -> Restart session and run all` in ~1 second without API keys or Google Drive OAuth popups.
2. **Cell 2 — Psychometric Digital Twin Specification:** Pins calibrated loss aversion ($\lambda_{\text{eff}} = 1.84$, sensitivity grid `[1.84, 2.30, 2.45]`), cautious initial trust ($\tau_0 = 0.30$), quantal response precision ($\beta_{\text{MLE}} = 1.74$), and calibrated sampling temperature ($T^* = 0.35$).
3. **Cell 3 — ABDICO Institutional Grammar & Reason-First `AgentMove`:** Encodes Rule B4 (`May` deontic operator) and enforces `rationale_short` prior to `retained_x_i`, `declared_valuation`, and `pledged_max_hoard_x`.
4. **Cell 4 — Cárdenas–Ostrom CPR Physics Engine:** Exact boundary assertions verifying Pareto optimal shared-pool yield (`645.0` pts at $x_i = 1, x_{\text{total}} = 8$), full contribution baseline (`619.0` pts at $x_{\text{total}} = 0$), and symmetric Nash hoarding collapse (`155.0` pts at $x_i = 6, x_{\text{total}} = 48$).
5. **Cell 5 — Lin's CCC & Dispersion Gate (`check_temperature_gate`):** Enforces Concordance Correlation Coefficient ($\text{CCC} \ge 0.85$) and guards against low-temperature argmax collapse ($\text{SD} \ge 0.15$).
6. **Cell 6 — Zero-Drift Dual-Mode Runner (`run_simulation`):** Executes 5 rounds × 8 seats with malformed-JSON fallback protection and exports `.csv` and `.jsonl` telemetry.
7. **Cell 7 — Post-Run Telemetry Integrity Check:** Dynamically validates the latest generated telemetry CSV for zero nulls, zero schema fallbacks, and expected row counts.
8. **Cell 8 *(Sweep Notebook Only)* — `run_lambda_sweep()`:** Iterates live simulations across `[1.84, 2.30, 2.45]` using `try/finally` state restoration and exports per-grid telemetry, a 120-row combined dataset, and Markdown/CSV comparison tables.

---

## How to Run

### 1. Offline Reviewer Verification (No API Key Required)
1. Click **Open in Colab** on either [`SCEN01A_Lyde_Digital_Twin_Debug_Ready.ipynb`](https://colab.research.google.com/github/david-flanders-tuke/experiment/blob/main/SCEN01A_Lyde_Digital_Twin_Debug_Ready.ipynb) or [`SCEN01A_Lyde_Digital_Twin_Lambda_Sweep.ipynb`](https://colab.research.google.com/github/david-flanders-tuke/experiment/blob/main/SCEN01A_Lyde_Digital_Twin_Lambda_Sweep.ipynb) (or open locally in Jupyter with `numpy`, `pandas`, and `pydantic` installed).
2. Run **Runtime -> Restart session and run all**.
3. Confirm all assertions pass (`40 rows | 0 nulls | 0 fallbacks | modes=['MOCK_DETERMINISTIC_DRY_RUN']`, output written to `./telemetry_out/`).

### 2. Live `gemini-3-flash-preview` Execution
1. In Google Colab, open the **Secrets** sidebar (key icon) and add `GEMINI_API_KEY` with Notebook access toggled **On** (or `export GEMINI_API_KEY="..."` locally). Install `google-genai` if running outside Colab (`pip install google-genai`).
2. **Single 5-Round Run (40 API calls):** In Cell 1, set `USE_MOCK_LLM = False` (and optionally `MOUNT_DRIVE_IN_COLAB = True` to persist outputs to `/content/drive/MyDrive/Lyde_Telemetry`), then run Cells 1–7.
3. **Full 3-Point $\lambda_{\text{eff}}$ Sweep (120 API calls):** Open [`SCEN01A_Lyde_Digital_Twin_Lambda_Sweep.ipynb`](./SCEN01A_Lyde_Digital_Twin_Lambda_Sweep.ipynb), keep Cell 1 defaults intact, and in **Cell 8** either set `RUN_LIVE_SWEEP = True` or run:
   ```python
   df_all, df_summary, df_round_pivot = run_lambda_sweep(
       lambda_grid=[1.84, 2.30, 2.45],
       n_rounds=5,
       n_seats=8,
       seed=20261231,
       model_name="gemini-3-flash-preview",
       use_declared_val_for_levy=False,
   )
