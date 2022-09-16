# OptimalGeneSets

There are many ways to determine what is the best separation of the clusters. In this package the function OptimalGeneSets can help with determining what is the best separation. 

## Methods

There are 3 different statistics the function can plot that help with this; Gap, Elbow and Silhouette.

*  **Gap**: Compares the total within intra-cluster variation for different values of k with their expected values under null reference distribution of the data
* **Elbow**: For each k, calculate the total within cluster sum of squares
* **Silhouette**: Determines how wel each object lies within its cluster. Higher the better.

### Computing time

***

The computational time for each method is different:
![image](https://user-images.githubusercontent.com/45043947/190575258-abd907c6-45ce-4a2c-9feb-6bd9e529e7bc.png)

for an average of 10 iterations of example data the time it took R to calulate.

Mean times:
* Gap: 	23.35 ± 2.88
* Elbow: 	0.76 ± 0.174
* Silhouette: 0.75 ± 0.158


