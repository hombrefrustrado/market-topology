# S&P 500 Market Topology & Community Detection via Complex Networks

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![NetworkX](https://img.shields.io/badge/NetworkX-3.0%2B-orange.svg)](https://networkx.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-150458.svg)](https://pandas.pydata.org/)
[![Español](https://img.shields.io/badge/Leer%20en-Espa%C3%B1ol-red.svg)](README.es.md)

> **Market Topology Modeling and Unsupervised Financial Community Detection in the S&P 500 via Graph Theory and the Louvain Algorithm.**

*Read this in other languages: **English** | [Español](README.es.md)*

---

## Project Overview

In quantitative finance and portfolio management, naively computing correlations on raw asset prices often leads to **spurious correlations** driven by macroeconomic trends or inflation. Moreover, working with large, dense correlation matrices (~$500 \times 500$) introduces substantial statistical noise, obscuring the underlying structure of the market.

This project implements a rigorous pipeline grounded in **Econophysics and Complex Network Theory**:
1. **Data Extraction & Cleaning**: Automated retrieval of S&P 500 constituents and historical prices via `yfinance` and Wikipedia.
2. **Stationarity Transformation**: Computation of daily logarithmic returns $r_t = \ln(P_t / P_{t-1})$.
3. **Network Noise Filtering**: Construction of thresholded correlation graphs and extraction of the **Minimum Spanning Tree (MST)** using ultrametric distances.
4. **Community Detection (Louvain)**: Unsupervised clustering to recover the market's sectoral architecture without prior knowledge of sector labels.

---

## Mathematical & Financial Methodology

### 1. Daily Logarithmic Returns
To ensure time-series stationarity and eliminate spurious price-level correlations:
$$r_{i,t} = \ln\left(\frac{P_{i,t}}{P_{i,t-1}}\right)$$

### 2. Pearson Correlation Matrix
$$\rho_{ij} = \frac{\text{Cov}(r_i, r_j)}{\sigma_i \sigma_j}, \quad \rho_{ij} \in [-1, 1]$$

### 3. Ultrametric Distance Metric (Mantegna's Metric Space)
To transform correlation coefficients into valid Euclidean distances satisfying the triangle inequality:
$$d_{ij} = \sqrt{2(1 - \rho_{ij})}, \quad d_{ij} \in [0, 2]$$
* If $\rho_{ij} = 1 \implies d_{ij} = 0$ (maximum proximity / identical assets).
* If $\rho_{ij} = -1 \implies d_{ij} = 2$ (maximum distance).

### 4. Minimum Spanning Tree (MST)
Kruskal's/Prim's algorithm is applied to the distance-weighted graph to extract the connected acyclic subgraph with the lowest total edge weight. This tree represents the "backbone" of the market and helps identify nodes with high betweenness centrality (systemic risk *hubs*).

### 5. Community Detection (Louvain Algorithm)
The modularity function $Q$ is optimized through a two-phase heuristic approach:
$$Q = \frac{1}{2m} \sum_{i,j} \left[ A_{ij} - \frac{k_i k_j}{2m} \right] \delta(c_i, c_j)$$
Where $A_{ij}$ is the edge weight (correlation $\rho_{ij}$), $k_i$ is the weighted degree of node $i$, and $\delta(c_i, c_j) = 1$ if nodes $i$ and $j$ belong to the same community.

---

## Results & Visualizations

### 1. Market Clusters (Louvain, $\rho \ge 0.6$)
The algorithm groups index constituents with high economic purity into **14 coherent sectoral clusters**:

![Louvain Clusters](assets/louvain_clusters.png)

#### Sectoral Breakdown & Analysis of the 14 Clusters:

* **Cluster 0 (68 companies) — Heavy Industry, Manufacturing, Construction & Cyclicals**:
  * *Representative companies*: `CAT` (Caterpillar), `DE` (Deere), `HON` (Honeywell), `ITW` (Illinois Tool Works), `DOV` (Dover), `ETN` (Eaton), `EMR` (Emerson Electric), `LEN` (Lennar), `DHI` (D.R. Horton), `HD` (Home Depot), `LOW` (Lowe's), `GM` (General Motors), `F` (Ford), `PPG`, `DOW`.
  * *Interpretation*: Core of the traditional U.S. industrial economy and residential housing cycle. Strongly correlated with aggregate demand, construction activity, and capital goods investment.

* **Cluster 1 (53 companies) — Commercial Banking, Investment Banking & Financial Services**:
  * *Representative companies*: `JPM` (JPMorgan Chase), `BAC` (Bank of America), `GS` (Goldman Sachs), `MS` (Morgan Stanley), `WFC` (Wells Fargo), `C` (Citigroup), `BLK` (BlackRock), `BRK-B` (Berkshire Hathaway), `AXP` (American Express), `KKR`, `BX` (Blackstone), `SCHW` (Charles Schwab), `MET` (MetLife).
  * *Interpretation*: Banking institutions, asset managers, and multi-line insurers highly sensitive to the interest rate yield curve, interbank liquidity, and credit conditions.

* **Cluster 2 (35 companies) — Real Estate (REITs) & Digital Infrastructure**:
  * *Representative companies*: `PLD` (Prologis — logistics), `SPG` (Simon Property — retail malls), `BXP` (Boston Properties — offices), `EQIX` (Equinix — data centers), `DLR` (Digital Realty), `AMT` (American Tower — telecom), `CCI` (Crown Castle), `PSA` (Public Storage), `CBRE`, `SPGI` (S&P Global), `MCO` (Moody's).
  * *Interpretation*: Residential, logistics, and telecom infrastructure Real Estate Investment Trusts (REITs). Their strong correlation reflects sensitivity to the cost of capital and rent-indexed revenues.

* **Cluster 3 (28 companies) — Utilities & Regulated Services (Electric, Gas & Water)**:
  * *Representative companies*: `NEE` (NextEra Energy), `DUK` (Duke Energy), `SO` (Southern Company), `AEP` (American Electric Power), `SRE` (Sempra), `EXC` (Exelon), `XEL` (Xcel Energy), `ED` (Consolidated Edison), `AWK` (American Water Works), `WEC`.
  * *Interpretation*: Defensive regulated assets with stable cash flows and high dividend yields. They co-move tightly as fixed-income proxies in response to interest rate changes.

* **Cluster 4 (27 companies) — Semiconductors, Lithography Equipment & Cybersecurity**:
  * *Representative companies*: `NVDA` (Nvidia), `AMD`, `QCOM` (Qualcomm), `AVGO` (Broadcom), `TXN` (Texas Instruments), `ADI` (Analog Devices), `AMAT` (Applied Materials), `LRCX` (Lam Research), `KLAC`, `ADBE`, `NOW` (ServiceNow), `PANW` (Palo Alto Networks), `CRWD` (CrowdStrike).
  * *Interpretation*: The engine of the tech hardware cycle, artificial intelligence, and high-beta cloud software—clearly separated from mega-cap digital platforms.

* **Cluster 5 (21 companies) — Oil, Gas & Traditional Energy (Upstream, Midstream & Refining)**:
  * *Representative companies*: `XOM` (ExxonMobil), `CVX` (Chevron), `COP` (ConocoPhillips), `EOG` (EOG Resources), `SLB` (Schlumberger), `HAL` (Halliburton), `OXY` (Occidental Petroleum), `MPC` (Marathon Petroleum), `PSX` (Phillips 66), `VLO` (Valero), `KMI` (Kinder Morgan), `WMB` (Williams).
  * *Interpretation*: Integrated producers, exploration firms, refiners, and pipeline operators whose return dynamics track crude oil prices (WTI/Brent) and refining margins (*crack spreads*).

* **Cluster 6 (9 companies) — Life Sciences, Diagnostics & Analytical Instruments**:
  * *Representative companies*: `TMO` (Thermo Fisher Scientific), `DHR` (Danaher), `A` (Agilent Technologies), `MTD` (Mettler-Toledo), `WAT` (Waters), `IQV` (IQVIA), `RVTY` (Revvity), `CRL` (Charles River Laboratories), `TECH` (Bio-Techne).
  * *Interpretation*: Medical technology, genomics, and pharmaceutical laboratory instrumentation firms. The algorithm successfully isolated them from traditional pharmaceuticals due to their B2B biotech R&D supplier dynamics.

* **Cluster 7 (9 companies) — Consumer Staples / Defensive (Food, Beverages & Personal Care)**:
  * *Representative companies*: `PG` (Procter & Gamble), `KO` (Coca-Cola), `PEP` (PepsiCo), `MDLZ` (Mondelez), `CL` (Colgate-Palmolive), `KMB` (Kimberly-Clark), `KHC` (Kraft Heinz), `GIS` (General Mills), `MNST` (Monster Beverage).
  * *Interpretation*: Established mass-market consumer brands with strong *pricing power* and low demand elasticity during economic recessions.

* **Cluster 8 (6 companies) — Commercial Airlines & Cruise Lines**:
  * *Representative companies*: `DAL` (Delta Air Lines), `UAL` (United Airlines), `LUV` (Southwest Airlines), `CCL` (Carnival), `RCL` (Royal Caribbean), `NCLH` (Norwegian Cruise Line).
  * *Interpretation*: A pure passenger travel and leisure micro-cluster heavily correlated with jet fuel prices, travel demand cycles, and discretionary consumer confidence.

* **Cluster 9 (6 companies) — Hotels, Resorts & Casinos (Hospitality & Gaming)**:
  * *Representative companies*: `MAR` (Marriott International), `HLT` (Hilton Worldwide), `HST` (Host Hotels & Resorts), `MGM` (MGM Resorts), `WYNN` (Wynn Resorts), `LVS` (Las Vegas Sands).
  * *Interpretation*: Upscale hospitality and casino operators. Separated from airlines due to their reliance on hospitality real estate cash flows, corporate conference spending, and in-person leisure.

* **Cluster 10 (5 companies) — Aerospace & Defense**:
  * *Representative companies*: `LMT` (Lockheed Martin), `NOC` (Northrop Grumman), `GD` (General Dynamics), `LHX` (L3Harris Technologies), `HII` (Huntington Ingalls Industries).
  * *Interpretation*: Strategic U.S. government defense contractors. Their behavior is decoupled from the commercial business cycle and driven by federal defense budgets and geopolitical tensions.

* **Cluster 11 (4 companies) — Insurance Brokerage & Corporate Risk Consulting**:
  * *Representative companies*: `AON` (Aon plc), `MRSH` (Marsh & McLennan), `AJG` (Arthur J. Gallagher), `BRO` (Brown & Brown).
  * *Interpretation*: Corporate risk advisors and insurance intermediaries without direct balance-sheet exposure to traditional underwriting claims, resulting in an exceptionally dense subgraph among themselves.

* **Cluster 12 (4 companies) — Digital Platforms & Big Tech (Hyperscalers)**:
  * *Representative companies*: `GOOG` (Alphabet Class C), `GOOGL` (Alphabet Class A), `META` (Meta Platforms), `AMZN` (Amazon).
  * *Interpretation*: Digital economy giants powered by online advertising, mass-scale e-commerce, and hyperscale cloud data center infrastructure (*AWS / Google Cloud*).

* **Cluster 13 (4 companies) — Healthcare Coverage & Managed Care**:
  * *Representative companies*: `UNH` (UnitedHealth Group), `ELV` (Elevance Health), `HUM` (Humana), `CNC` (Centene).
  * *Interpretation*: Private health insurance operators and government healthcare program administrators (Medicare / Medicaid). Their shared risk reflects *Medical Loss Ratios (MLR)* and U.S. healthcare regulation.

---

### 2. Minimum Spanning Tree (MST)
Representation of the market's underlying topology after removing cycles and redundant edges:

![Minimum Spanning Tree](assets/minimum_spanning_tree.png)

---

### 3. General Correlation Network ($\rho \ge 0.6$)
Force-directed graph (Fruchterman-Reingold layout) with 415 nodes and 5,442 significant edges:

![Correlation Network](assets/network_graph_threshold_050.png)

---

## Applications in Quantitative Finance

1. **Portfolio Optimization (Hierarchical Risk Parity — HRP)**:
   * Prevents hidden risk concentration. Investing across multiple stocks belonging to the same dense cluster does not provide genuine diversification.
2. **Statistical Arbitrage / Pairs Trading Strategies**:
   * Asset pairs with the highest likelihood of cointegration and mean reversion are typically found inside the most compact, densely connected clusters.
3. **Early Detection of Systemic Risk**:
   * Monitoring the MST and centrality coefficients over time makes it possible to track how liquidity or volatility shocks propagate across the graph's bridge nodes.

---

## Repository Structure

```text
├── assets/                           # Exported high-resolution figures
│   ├── correlation_heatmap.png
│   ├── louvain_clusters.png
│   ├── minimum_spanning_tree.png
│   └── network_graph_threshold_050.png
├── data/                             # Processed intermediate data (log returns)
│   └── logreturns.csv
├── raw_data/                         # Raw downloaded data
│   └── precios_empresas.csv
├── src/                              # Modular source code
│   ├── download_treat_data.ipynb     # ETL Pipeline: Scraping, downloading & log-return computation
│   └── correlation_calc.ipynb        # Analytical Pipeline: Graphs, MST & Louvain clustering
├── requirements.txt                  # Project dependencies
├── README.md                         # Technical documentation (English)
└── README.es.md                      # Technical documentation (Spanish)
```

---

## Installation & Usage

### 1. Clone the repository
```bash
git clone https://github.com/hombrefrustrado/market-topology.git
cd market-topology
```

### 2. Create a virtual environment and install dependencies
```bash
python3 -m venv venv
source venv/bin/activate  # On Linux/macOS
# venv\Scripts\activate   # On Windows

pip install -r requirements.txt
```

### 3. Run the pipeline
1. Execute [`src/download_treat_data.ipynb`](src/download_treat_data.ipynb) to download and preprocess S&P 500 historical prices.
2. Execute [`src/correlation_calc.ipynb`](src/correlation_calc.ipynb) to generate the correlation matrix, network graphs, and Louvain clusters.

---

## Tech Stack

* **Language:** Python 3.10+
* **Financial Data:** `yfinance`, `pandas`, `requests`, `lxml`
* **Numerical Computing:** `numpy`, `scipy`
* **Graph Theory:** `networkx`
* **Visualization:** `matplotlib`, `seaborn`
