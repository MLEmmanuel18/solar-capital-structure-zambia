# Financing a 200 MW solar plant in Zambia: capital structure analysis

Final-year dissertation, BSc Actuarial Science, University of Zambia (2025):
**"Financing Infrastructure in Developing Economies: A Capital Structure Analysis of a Renewable Energy Project".**

The question: how does the mix of senior debt, mezzanine debt and equity change the value and risk of a 200 MW grid-connected solar plant in Zambia?

This repository is a summary with sample figures and results. The full report, the Excel model and the R code are not included.

## Approach

1. **Solar resource.** Monthly solar irradiance for Zambia from NASA POWER, January 1984 to June 2025, converted to capacity factors and fitted to a Beta distribution by maximum likelihood.
2. **Deterministic model (Excel).** A 25-year project finance model: generation, revenue, operating costs, depreciation, loan schedules, tax, cash flow available for debt service, DSCR and equity cash flow, for three financing structures at three tariffs.
3. **Simulation (R).** 5,000 simulated operating years run through the finance model, giving distributions of NPV, equity IRR and DSCR.
4. **Grid search (R).** The simulation repeated over 159 financing splits (senior debt 0 to 80%, mezzanine 0 to 50%) at USD 0.095 per kWh.

Main assumptions: capital cost USD 1.1 million per MW, a 25-year power purchase agreement, operating costs of USD 10,000 per MW a year, a 12-month build and 0.5% yearly degradation.

## Sample figures

**Capacity factors fitted to a Beta distribution** (mean 18.77%, in line with Zambia's Ngonye solar plant):

![Beta distribution fit of historical capacity factors](images/beta-fit.png)

**Mean project NPV across the financing grid** (more senior debt lowers the cost of capital and raises NPV):

![Mean project NPV by senior and mezzanine share](images/npv-heatmap.png)

## Sample results

At USD 0.095 per kWh, 5,000 simulations per structure:

| Senior / mezzanine / equity | WACC | Mean project NPV | Mean equity IRR | Chance equity NPV < 0 | Chance DSCR < 1.2 |
|---|---|---|---|---|---|
| 30 / 0 / 70 | 12.2% | USD -47.7m | 10.5% | 100% | 0% |
| 50 / 20 / 30 | 9.0% | USD 3.8m | 14.1% | 92.3% | 0% |
| 70 / 0 / 30 | 8.4% | USD 14.8m | 16.0% | 7.1% | 0% |
| **60 / 20 / 20 (recommended)** | **8.0%** | **USD 22.6m** | **17.5%** | **0.5%** | **0%** |
| 80 / 10 / 10 | 6.8% | USD 50.3m | 31.4% | 0% | 0.1% |

## Findings

- The project is viable only at tariffs above about USD 0.09 per kWh.
- **Recommended structure: 60% senior debt, 20% mezzanine, 20% equity.** It gives a positive mean NPV, an equity IRR above the 15% target, and no simulated covenant breach.
- The 80/10/10 mix returns more but was rejected as not bankable: lenders in Zambia usually cap senior debt at 75%, and 10% equity is too little sponsor commitment.

## Data source

Irradiance data were obtained from the NASA Langley Research Center (LaRC) POWER Project, funded through the NASA Earth Science/Applied Science Program. https://power.larc.nasa.gov/

## Author

Emmanuel Mungungu, Lusaka, Zambia. [LinkedIn](https://www.linkedin.com/in/emmanuel-mungungu) · lulumbimungungu@gmail.com
