# econ3916-lab22-clustering
# Clustering Economies with K-Means

## Objective

My objective was to use K-Means clustering to group countries based on their development indicators and compare the results with the World Bank's income groups.

## Methodology

- I used 10 World Bank development indicators and cleaned the dataset by removing aggregates and countries with insufficient data.
- I filled missing values with the median and standardized the indicators using StandardScaler.
- I fitted a K-Means model with K=4 to group countries based on their development indicators.
- I compared K values from 2 to 10 using the elbow method and silhouette scores.
- I used principal component analysis (PCA) to visualize the clusters in two dimensions.
- I compared the clusters with the World Bank's income groups using a cross-tabulation.
- I wrote a prompt asking AI to generate a function that selects K based on the highest silhouette score and checked its results against my original calculations.

## Key Findings

- After cleaning the dataset, I was left with 209 countries. I filled 18.2% of the Gini values with the median.
- The K-Means model with K=4 produced clusters of 53, 11, 51, and 94 countries.
- The highest silhouette score was 0.2729 at K=2, compared to 0.2065 at K=4. This suggests that two clusters provide better separation, although there is still considerable overlap between countries.
- The two principal components explained 54.8% of the variance in the standardized indicators.
- The clusters partially aligned with the World Bank's income groups. One cluster contained 50 high-income countries out of 51, while another contained 27 high-income and 50 upper-middle-income countries. This shows that income alone does not capture every aspect of economic development.
- My AI-generated function passed all checks in the first round, matching the original silhouette scores exactly with a 0% difference. No additional rounds were needed.
