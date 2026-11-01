# S&P 500 Market Topology & Community Detection via Complex Networks

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![NetworkX](https://img.shields.io/badge/NetworkX-3.0%2B-orange.svg)](https://networkx.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-150458.svg)](https://pandas.pydata.org/)

> **Modelado de Topología de Mercado y Detección No Supervisada de Comunidades Financieras en el S&P 500 mediante Teoría de Grafos y Algoritmo de Louvain.**

---

## Descripción del Proyecto

En finanzas cuantitativas y gestión de carteras, el cálculo ingenuo de correlaciones sobre precios brutos suele generar **correlaciones espurias** inducidas por tendencias macroeconómicas o inflación. Asimismo, trabajar con matrices de correlación completas de gran tamaño (~$500 \times 500$) introduce una gran cantidad de ruido estadístico que dificulta la identificación de la estructura real del mercado.

Este proyecto implementa una metodología rigurosa basada en **Econofísica y Teoría de Redes Complejas**:
1. **Extracción y limpieza de datos**: Descarga automatizada de los componentes del índice S&P 500 vía `yfinance` y Wikipedia.
2. **Transformación estacionaria**: Cálculo de retornos logarítmicos diarios $r_t = \ln(P_t / P_{t-1})$.
3. **Filtrado de ruido de red**: Construcción de grafos umbralizados y extracción del **Árbol de Expansión Mínima (MST)** usando distancias ultramétricas.
4. **Detección de Comunidades (Louvain)**: Agrupamiento no supervisado para recuperar la arquitectura sectorial del mercado sin conocimiento previo de las etiquetas.

---

## Metodología Matemática y Financiera

### 1. Retornos Logarítmicos Diarios
Para garantizar la estacionariedad de las series temporales y eliminar correlaciones espurias de nivel de precio:
$$r_{i,t} = \ln\left(\frac{P_{i,t}}{P_{i,t-1}}\right)$$

### 2. Matriz de Correlación de Pearson
$$\rho_{ij} = \frac{\text{Cov}(r_i, r_j)}{\sigma_i \sigma_j}, \quad \rho_{ij} \in [-1, 1]$$

### 3. Métrica de Distancia Ultramétrica (Espacio Métrico de Mantegna)
Para transformar coeficientes de correlación en distancias euclidianas válidas que satisfagan la desigualdad triangular:
$$d_{ij} = \sqrt{2(1 - \rho_{ij})}, \quad d_{ij} \in [0, 2]$$
* Si $\rho_{ij} = 1 \implies d_{ij} = 0$ (máxima cercanía / activos idénticos).
* Si $\rho_{ij} = -1 \implies d_{ij} = 2$ (máxima distancia).

### 4. Árbol de Expansión Mínima (Minimum Spanning Tree - MST)
Se aplica el algoritmo de Kruskal/Prim sobre el grafo ponderado por distancia para extraer el subgrafo conexo acíclico de menor peso total. Este árbol representa la "columna vertebral" del mercado y permite identificar nodos con alta centralidad de intermediación (*hubs* de riesgo sistémico).

### 5. Detección de Comunidades (Algoritmo de Louvain)
Se optimiza la función de modularidad $Q$ mediante un enfoque heurístico bi-fase:
$$Q = \frac{1}{2m} \sum_{i,j} \left[ A_{ij} - \frac{k_i k_j}{2m} \right] \delta(c_i, c_j)$$
Donde $A_{ij}$ es el peso de la arista (correlación $\rho_{ij}$), $k_i$ es el grado ponderado del nodo, y $\delta(c_i, c_j) = 1$ si los nodos $i$ y $j$ pertenecen a la misma comunidad.

---

## Resultados y Visualizaciones

### 1. Clústeres de Mercado (Louvain, $\rho \ge 0.55$)
El algoritmo agrupa con alta pureza económica las empresas del índice en **14 clústeres sectoriales coherentes**:

![Clústeres Louvain](assets/louvain_clusters.png)

#### Desglose y Análisis Sectorial de los 14 Clústeres:

* **Clúster 0 (68 empresas) — Industria Pesada, Manufactura, Construcción y Cíclicas**:
  * *Empresas representativas*: `CAT` (Caterpillar), `DE` (Deere), `HON` (Honeywell), `ITW` (Illinois Tool Works), `DOV` (Dover), `ETN` (Eaton), `EMR` (Emerson Electric), `LEN` (Lennar), `DHI` (D.R. Horton), `HD` (Home Depot), `LOW` (Lowe's), `GM` (General Motors), `F` (Ford), `PPG`, `DOW`.
  * *Interpretación*: Núcleo de la economía industrial tradicional y ciclo residencial estadounidense. Fuertemente correlacionados con la demanda agregada, construcción e inversión en bienes de capital.

* **Clúster 1 (53 empresas) — Banca Comercial, Banca de Inversión y Servicios Financieros**:
  * *Empresas representativas*: `JPM` (JPMorgan Chase), `BAC` (Bank of America), `GS` (Goldman Sachs), `MS` (Morgan Stanley), `WFC` (Wells Fargo), `C` (Citigroup), `BLK` (BlackRock), `BRK-B` (Berkshire Hathaway), `AXP` (American Express), `KKR`, `BX` (Blackstone), `SCHW` (Charles Schwab), `MET` (MetLife).
  * *Interpretación*: Entidades bancarias, gestoras de activos y aseguradoras multilínea altamente sensibles a la curva de tipos de interés, liquidez interbancaria y condiciones de crédito.

* **Clúster 2 (35 empresas) — Sector Inmobiliario (REITs) e Infraestructura Digital**:
  * *Empresas representativas*: `PLD` (Prologis - logística), `SPG` (Simon Property - centros comerciales), `BXP` (Boston Properties - oficinas), `EQIX` (Equinix - centros de datos), `DLR` (Digital Realty), `AMT` (American Tower - telecom), `CCI` (Crown Castle), `PSA` (Public Storage), `CBRE`, `SPGI` (S&P Global), `MCO` (Moody's).
  * *Interpretación*: Fideicomisos de inversión inmobiliaria (REITs) residenciales, logísticos y de infraestructura de telecomunicaciones. Su alta correlación responde a su sensibilidad al coste de capital e ingresos indexados a rentas.

* **Clúster 3 (28 empresas) — Utilities y Suministros Regulados (Electricidad, Gas y Agua)**:
  * *Empresas representativas*: `NEE` (NextEra Energy), `DUK` (Duke Energy), `SO` (Southern Company), `AEP` (American Electric Power), `SRE` (Sempra), `EXC` (Exelon), `XEL` (Xcel Energy), `ED` (Consolidated Edison), `AWK` (American Water Works), `WEC`.
  * *Interpretación*: Activos defensivos regulados con flujos de caja estables y alta rentabilidad por dividendo. Covarían estrechamente como sustitutos de renta fija ante variaciones de tasas.

* **Clúster 4 (27 empresas) — Semiconductores, Equipos de Fotolitografía y Ciberseguridad**:
  * *Empresas representativas*: `NVDA` (Nvidia), `AMD`, `QCOM` (Qualcomm), `AVGO` (Broadcom), `TXN` (Texas Instruments), `ADI` (Analog Devices), `AMAT` (Applied Materials), `LRCX` (Lam Research), `KLAC`, `ADBE`, `NOW` (ServiceNow), `PANW` (Palo Alto Networks), `CRWD` (CrowdStrike).
  * *Interpretación*: El motor del ciclo de hardware tecnológico, inteligencia artificial y software en la nube de alta beta. Muy diferenciado de las grandes plataformas digitales.

* **Clúster 5 (21 empresas) — Petróleo, Gas y Energía Tradicional (Upstream, Midstream y Refino)**:
  * *Empresas representativas*: `XOM` (ExxonMobil), `CVX` (Chevron), `COP` (ConocoPhillips), `EOG` (EOG Resources), `SLB` (Schlumberger), `HAL` (Halliburton), `OXY` (Occidental Petroleum), `MPC` (Marathon Petroleum), `PSX` (Phillips 66), `VLO` (Valero), `KMI` (Kinder Morgan), `WMB` (Williams).
  * *Interpretación*: Productores integrados, exploradores, refinadores y operadores de oleoductos cuya dinámica de retornos está indexada al precio del crudo (WTI/Brent) y márgenes de refino (*crack spreads*).

* **Clúster 6 (9 empresas) — Ciencias de la Vida, Diagnóstico y Herramientas Analíticas**:
  * *Empresas representativas*: `TMO` (Thermo Fisher Scientific), `DHR` (Danaher), `A` (Agilent Technologies), `MTD` (Mettler-Toledo), `WAT` (Waters), `IQV` (IQVIA), `RVTY` (Revvity), `CRL` (Charles River Laboratories), `TECH` (Bio-Techne).
  * *Interpretación*: Empresas de tecnología médica, genómica e instrumentación de laboratorio farmacéutico. El algoritmo las aisló con éxito de las farmacéuticas tradicionales gracias a su dinámica de proveedor B2B de investigación biotecnológica.

* **Clúster 7 (9 empresas) — Consumo Básico / Defensivo (Alimentación, Bebidas y Cuidado Personal)**:
  * *Empresas representativas*: `PG` (Procter & Gamble), `KO` (Coca-Cola), `PEP` (PepsiCo), `MDLZ` (Mondelez), `CL` (Colgate-Palmolive), `KMB` (Kimberly-Clark), `KHC` (Kraft Heinz), `GIS` (General Mills), `MNST` (Monster Beverage).
  * *Interpretación*: Marcas consolidadas de consumo masivo con poder de fijación de precios (*pricing power*) y baja elasticidad de demanda ante recesiones.

* **Clúster 8 (6 empresas) — Aerolíneas Comerciales y Líneas de Cruceros**:
  * *Empresas representativas*: `DAL` (Delta Air Lines), `UAL` (United Airlines), `LUV` (Southwest Airlines), `CCL` (Carnival), `RCL` (Royal Caribbean), `NCLH` (Norwegian Cruise Line).
  * *Interpretación*: Micro-clúster puro de transporte y turismo masivo altamente correlacionado con el precio del combustible de aviación, aperturas de viajes y confianza del consumidor cíclico.

* **Clúster 9 (6 empresas) — Hoteles, Resorts y Casinos (Hospitality & Gaming)**:
  * *Empresas representativas*: `MAR` (Marriott International), `HLT` (Hilton Worldwide), `HST` (Host Hotels & Resorts), `MGM` (MGM Resorts), `WYNN` (Wynn Resorts), `LVS` (Las Vegas Sands).
  * *Interpretación*: Industria hotelera de gama alta y casinos. Se diferencia de las aerolíneas al depender de flujos inmobiliarios turísticos y gasto corporativo en conferencias y ocio presencial.

* **Clúster 10 (5 empresas) — Aeroespacial y Defensa Militar**:
  * *Empresas representativas*: `LMT` (Lockheed Martin), `NOC` (Northrop Grumman), `GD` (General Dynamics), `LHX` (L3Harris Technologies), `HII` (Huntington Ingalls Industries).
  * *Interpretación*: Contratistas estratégicos de defensa del gobierno estadounidense. Su comportamiento está desacoplado del ciclo comercial y guiado por presupuestos federales de defensa y tensiones geopolíticas.

* **Clúster 11 (4 empresas) — Corredurías de Seguros y Consultoría de Riesgos Corporativos**:
  * *Empresas representativas*: `AON` (Aon plc), `MRSH` (Marsh & McLennan), `AJG` (Arthur J. Gallagher), `BRO` (Brown & Brown).
  * *Interpretación*: Intermediarios y asesores de riesgo corporativo sin exposición directa a balances de siniestralidad de aseguradoras tradicionales, lo que genera un subgrafo extremadamente denso entre ellos.

* **Clúster 12 (4 empresas) — Plataformas Digitales y Big Tech (Hiper-Escaladores)**:
  * *Empresas representativas*: `GOOG` (Alphabet Class C), `GOOGL` (Alphabet Class A), `META` (Meta Platforms), `AMZN` (Amazon).
  * *Interpretación*: Gigantes de la economía digital sustentados por publicidad online, e-commerce masivo e infraestructura de centros de datos de hiperescala (*AWS / Google Cloud*).

* **Clúster 13 (4 empresas) — Cobertura Médica y Seguros de Salud (Managed Care)**:
  * *Empresas representativas*: `UNH` (UnitedHealth Group), `ELV` (Elevance Health), `HUM` (Humana), `CNC` (Centene).
  * *Interpretación*: Operadores de seguros médicos privados y programas gubernamentales (Medicare / Medicaid). Su riesgo conjunto responde a ratios de siniestralidad médica (*Medical Loss Ratio - MLR*) y regulaciones sanitarias de EE. UU.

---

### 2. Árbol de Expansión Mínima (MST)
Representación de la topología subyacente del mercado eliminando bucles y aristas redundantes:

![Minimum Spanning Tree](assets/minimum_spanning_tree.png)

---

### 3. Red de Correlación General ($\rho \ge 0.50$)
Grafo de fuerza elástica (Fruchterman-Reingold) con 415 nodos y 5.442 aristas significativas:

![Red de Correlación](assets/network_graph_threshold_050.png)

---

## Aplicaciones en Finanzas Cuantitativas

1. **Optimización de Carteras (Hierarchical Risk Parity - HRP)**:
   * Evita la concentración oculta de riesgo. Invertir en múltiples empresas pertenecientes al mismo clúster denso no proporciona diversificación real.
2. **Estrategias de Arbitraje Estadístico / Pairs Trading**:
   * Las parejas de activos con mayor probabilidad de cointegración y reversión a la media se encuentran en los clústeres más compactos y con mayor densidad de aristas.
3. **Detección Temprana de Riesgo Sistémico**:
   * El seguimiento temporal del MST y de los coeficientes de centralidad permite monitorizar cómo se transmiten los shocks de liquidez o volatilidad a través de los nodos articuladores del grafo.

---

## Estructura del Repositorio

```text
├── assets/                           # Gráficos de alta resolución exportados
│   ├── correlation_heatmap.png
│   ├── louvain_clusters.png
│   ├── minimum_spanning_tree.png
│   └── network_graph_threshold_050.png
├── data/                             # Datos intermedios procesados (retornos logarítmicos)
│   └── logreturns.csv
├── raw_data/                         # Datos brutos descargados
│   └── precios_empresas.csv
├── src/                              # Código fuente modular
│   ├── download_treat_data.ipynb     # Pipeline ETL: Scraping, descarga y cálculo de retornos
│   └── correlation_calc.ipynb        # Pipeline Analítico: Grafos, MST y Louvain
├── requirements.txt                  # Dependencias del proyecto
└── README.md                         # Documentación técnica
```

---

## Instalación y Uso

### 1. Clonar el repositorio
```bash
git clone https://github.com/tu-usuario/sp500-market-topology.git
cd sp500-market-topology
```

### 2. Crear un entorno virtual e instalar dependencias
```bash
python3 -m venv venv
source venv/bin/activate  # En Linux/Mac
# venv\Scripts\activate   # En Windows

pip install -r requirements.txt
```

### 3. Ejecución del flujo
1. Ejecutar [`src/download_treat_data.ipynb`](src/download_treat_data.ipynb) para descargar y preprocesar los precios del S&P 500.
2. Ejecutar [`src/correlation_calc.ipynb`](src/correlation_calc.ipynb) para generar las matrices, grafos de red y clústeres de Louvain.

---

## Tecnologías Utilizadas

* **Lenguaje:** Python 3.10+
* **Datos Financieros:** `yfinance`, `pandas`, `requests`, `lxml`
* **Computación Numérica:** `numpy`, `scipy`
* **Teoría de Grafos:** `networkx`
* **Visualización:** `matplotlib`, `seaborn`
