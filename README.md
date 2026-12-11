# The Conflict in Sudan: Network Analysis of the Interactions between the Actors Involved

*Il conflitto in Sudan: Network Analysis delle interazioni tra gli attori coinvolti*

Bachelor's thesis in Statistics for Management, Sapienza University of Rome  
Author: Luca Cardoni · Supervisor: Prof. Paolo Dell'Olmo · Academic year 2025/2026

![Network of the armed actors](images/rete_totale.png)
*Network of interactions between armed actors (118 nodes, 216 edges). Node size is proportional to degree, colour indicates the actor category.*

## Abstract
The conflict that broke out in Sudan on 15 April 2023 between the Sudanese Armed Forces (SAF) and the Rapid Support Forces (RSF) is one of the most severe humanitarian crises in the world, yet it receives limited international attention. This thesis studies its structure through network analysis, representing the actors involved as the nodes of a network and their interactions as edges.

The data come from the ACLED project and include 22,387 events recorded between 15 April 2023 and 23 October 2026. After an exploratory analysis in R, clashes between armed actors were used to build a network of 118 nodes and 216 edges, analysed in Gephi through centrality measures, community detection and the comparison of yearly networks.

The results show a network strongly centralized around the RSF, while the SAF are concentrated almost exclusively on the direct confrontation with them. The network splits into communities that largely follow the country's geography and, alongside the main war, numerous local conflicts emerge. Over time, the conflict shifts from the centre of the country towards Kordofan and Darfur. Overall, the war in Sudan appears as a system of overlapping conflicts, more complex than a confrontation between two armed forces.

## Key results
| | |
|---|---|
| Network | 118 actors, 216 edges, density 0.031 |
| Main edge | SAF–RSF clashes account for 86.8% of the network's events |
| Centrality | RSF: degree 71, betweenness 0.715 |
| Communities | 11 communities (Louvain, unweighted), modularity 0.443 |
| Evolution | Kordofan's share of events: 7.6% (2023) → 52.0% (2026) |

## Thesis structure
1. **Introduction**: the conflict in Sudan, the choice of the case study, network analysis
2. **ACLED data and exploratory analysis**: event types, trends over time, geographical distribution, main actors
3. **Building the network**: from 22,387 events to a network of 118 armed actors
4. **Network analysis**: visualization, general properties, centrality, communities, yearly networks
5. **Conclusions**: main results, limitations, possible developments

## Contents
- `Tesi_Cardoni_Sudan_Network_Analysis.pdf`: full text of the thesis (in Italian)
- `Presentazione_discussione.pdf`: slides of the thesis defence (in Italian)
- `latex/`: LaTeX source of the thesis (sapthesis class), with bibliography and figures
- `images/`: figures used in this README

## Data and tools
The analysis uses data from ACLED (Armed Conflict Location & Event Data, https://acleddata.com) on events recorded in Sudan between 15 April 2023 and 23 October 2026 (version downloaded on 31 October 2026).

**Not included in this repository:** the original ACLED dataset, the node and edge files derived from it, and the Gephi project, which contains the same data. ACLED's terms of use do not allow its data to be redistributed. To reproduce the analysis, the data can be downloaded directly from ACLED after registering; event-level data for the most recent 12 months require an access level above the standard Research tier.

Tools: R (exploratory analysis and data preparation), Gephi (network analysis), LaTeX (writing).