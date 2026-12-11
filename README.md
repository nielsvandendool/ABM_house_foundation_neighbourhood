# Agent-Based Model of Household Responses to Foundation Problems (Proof of Concept)

An Agent-Based Model (ABM) developed for the **Engineering and Policy Analysis (EPA) Societal Challenge Project** (TU Delft) exploring how households in urban areas respond to foundation problems (*funderingsproblematiek*) under different municipal policy interventions, using **Bloemhof (Municipality of Rotterdam)** as a conceptual proof-of-concept case study.

---

## Project Context

Foundation problems in urban areas are not solely a technical or physical issue (such as soil subsidence, groundwater fluctuations, or foundation deterioration); they are also a social and behavioural challenge. Households differ in their awareness of foundation risks, risk perception, financial capacity, trust in authorities, and susceptibility to neighbourhood influence.

This proof-of-concept ABM simulates how individual household characteristics, social influence, and municipal interventions interact over time to shape collective neighbourhood outcomes. Its main optimisation objective is to **maximise equitable household action**—encouraging residents to take timely action while limiting socioeconomic inequalities across income groups.

---

## Contents

- `foundation_abm.ipynb` — Fully documented Jupyter notebook containing the Mesa ABM implementation, spatial visualisations, multi-scenario experiments, and KPI comparison plots.
- `README.md` — Project overview, model specification, and usage instructions.

---

## Requirements & Running the Notebook

The notebook was developed and tested with **Python 3.12**. Install the required packages with:

```bash
pip install mesa pandas numpy matplotlib jupyter
```

Then launch Jupyter and open `foundation_abm.ipynb`:

```bash
jupyter notebook foundation_abm.ipynb
```

Run all cells sequentially from top to bottom. All simulations use `seed=42` for reproducibility.

---

## Model Specification

The proof-of-concept model represents a neighbourhood of **100 households** placed on a **10×10 grid**, where each simulation step corresponds to **one month**.

### Household Attributes (`Household`)

| Attribute | Initial Value / Distribution | Description |
| :--- | :--- | :--- |
| `income` | `"low"` (30%), `"middle"` (40%), `"high"` (30%) | Socioeconomic income group |
| `financial` | `0.2` (low), `0.5` (middle), `0.9` (high) | Financial capacity to undertake repairs |
| `awareness` | $\mathcal{U}(0.1, 0.5)$ | Awareness and knowledge of foundation risks |
| `trust` | $\mathcal{U}(0.3, 0.8)$ | Trust in municipal authorities |
| `actual_risk` | $\mathcal{U}(0.4, 0.9)$ | Physical foundation risk of the dwelling |
| `perceived_risk` | $\text{actual\_risk} \times \mathcal{U}(0.4, 0.8)$ | Household's subjective risk perception |
| `action` | `False` | Binary indicator of whether the household has acted |
| `x`, `y` | Integers in `[0, 9]` | Grid coordinates on the 10×10 neighbourhood grid |

### Decision-Making Rule & Risk Evolution

In each monthly step, inactive households compute a weighted decision score incorporating neighbourhood social influence (`share_acted`, the share of all households that have already acted):

$$\text{score} = 0.30 \cdot \text{awareness} + 0.30 \cdot \text{perceived\_risk} + 0.20 \cdot \text{financial} + 0.20 \cdot \text{trust} + 0.08 \cdot \text{share\_acted}$$

- **Action threshold**: If $\text{score} \ge 0.5$, the household takes action (`action = True`).
- **Risk update**:
  - If action is taken, `actual_risk` decreases by `0.15` (floored at `0.0`).
  - If no action is taken, `actual_risk` increases by `0.01` per month (capped at `1.0`).
  - `perceived_risk` is recalculated each step as `min(1, actual_risk * U(0.4, 0.8))`.

### Municipal Policy Interventions (`FoundationModel`)

At the start of each monthly step, the selected intervention modifies agent attributes (each capped at `1.0`):

| Scenario | Policy Description | Per-Step Effect in Model |
| :--- | :--- | :--- |
| `baseline` | No additional municipal intervention | None |
| `information` | **Information campaigns**: Targeted provision of information on foundation risks | `awareness += 0.05` |
| `inspections` | **Foundation inspections**: Inspections to identify damage and clarify dwelling condition | `awareness += 0.03`, `perceived_risk += 0.06` |
| `subsidies` | **Repair subsidies**: Partial municipal financial contributions to lower repair costs | `financial += 0.08` (low income), `financial += 0.04` (middle income) |
| `collective` | **Collective repair possibilities**: Facilitating joint inspections/repairs among neighbours | `financial += 0.05`, `trust += 0.02` |

---

## Experiments & Key Performance Indicators (KPIs)

The notebook runs two experiments:

1. **Six-Month Baseline Spatial Evolution** (`n=100`, `intervention="baseline"`, `seed=42`)
   - Visualises monthly 10×10 neighbourhood snapshots (Months 1–6) showing completed actions (green) and remaining risk severity (white to dark red).
2. **Ten-Month Policy Intervention Comparison** (`n=100`, all 5 scenarios, `seed=42`)
   - Tracks two neighbourhood KPIs over time:
     - **Average Remaining Foundation Risk**: Mean `actual_risk` among households that have *not* taken action.
     - **Inequality in Action Rates**: Standard deviation (in percentage points) of action rates across low-, middle-, and high-income groups.

---

## Limitations & Future Extensions

### Proof-of-Concept Simplifications
- Abstract `[0, 1]` attribute scales and random `(x, y)` grid placement (allowing multiple agents to map to the same grid cell) rather than empirical parcel-level data.
- Global neighbourhood influence (`share_acted`) rather than local neighbour networks or Homeowners' Association (VvE) group dynamics.
- Single-seed execution (`seed=42`) rather than multi-seed Monte Carlo ensembles.

### Towards the Full Rotterdam ABM Product
Existing tools in Rotterdam—such as *Funderingsviewer*, *FunderMaps*, Rotterdam's *Funderingskaart*, *Funderingsloket*, *Omgevingsloket* (*Vergunningcheck*), and commercial tools (*Struck*, *Bimpact*)—support individual steps of the repair journey but do not capture how digital policies, financing, and coordination affect repair timelines. Future development of the full Rotterdam ABM aims to incorporate:
- Empirical household and dwelling attributes (tenure status, foundation type, damage probability/severity, repair costs, property value).
- Deferred-action cost escalation and financing dynamics (building on Van Rooijen, 2026).
- Joint decision-making and VvE coordination among neighbouring owners (building on Nava-Guerrero et al., 2021).
- Municipal permit-processing stages and **elapsed time by stage** KPIs to pinpoint bottlenecks and shorten the foundation repair trajectory.
