# Clustering Economies with K-Means

**Objective:** Group 209 economies by 10 World Bank development indicators with K-Means, and compare the groups with the World Bank's income groups.

## Methodology
- Loaded 10 WDI indicators, dropped aggregates, kept 209 countries; filled blanks with the column median (18.2% of Gini values)
- Standardized the indicators with StandardScaler
- Fitted K-Means with K=4 (clusters of 53, 11, 51 and 94 countries)
- Compared K = 2 to 10 with the elbow and the silhouette
- Drew the clusters on two principal components (54.8% of the variance)
- Wrote a prompt for an AI-written function that chooses K, and checked it against my own numbers

## Key Findings
- The silhouette was highest at K=2 (0.2729), against 0.2065 at K=4
- Cluster 2 is 50 of 51 High-income; cluster 3 mixes 27 High-income with 50 Upper-middle economies
- The AI's function matched all my silhouettes in 1 round
