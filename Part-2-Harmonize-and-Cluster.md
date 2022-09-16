
## Manage Gene-Sets

If the data is as desired, you can continue with the CombineGeneSets function, if not we can select types of interest using managePathways. In this case we are interested in Disease Ontology and Go Biological Process, so we managePathways to keep those data types and remove the others.

```{r Great with Background manage clusters}

man.Great.Object1 <- ManageGeneSets(Object = Great.bckgnrd.Object1, 
                                    keep.type =c("Disease Ontology","GO Biological Process" ), 
                                    exclude.type="")


ShowExperimentdata(Object =man.Great.Object1 )
ShowMeta(Object =man.Great.Object1 )
```
***
## Combine gene sets
Here we combine and cluster the Gene-Sets. The CombineGeneSets function  calculates the distance between Gene-Sets which is further used for clustering. The distance by default is a Relative Risk (RR), however if desired a user supplied functuon can also be provided (see 1.4.6). 

```{r Great with Background combine }

man.Great.Object2 <- CombineGeneSets(Object = man.Great.Object1)

```
## Optimal number of clusters
Once we have combined the gene-sets we need to determine the optimal number of clusters, to do this we use the function OptimalGeneSets. See more info here: [OptimalGeneSets](https://github.com/TranslationalBioinformaticsUnit/GeneSetCluster/wiki/Optimal-clustering-methods)

```{r Great with Background cluster }
OptimalGeneSets(object = man.Great.Object2, method = "silhouette", max_cluster= 24, cluster_method = "kmeans", main= "Kmeans for 24 clusters")

```

![clusterssilhouette](https://github.com/TranslationalBioinformaticsUnit/GeneSetCluster/blob/master/fig/EEWING_Optimal_clusterssilhouette.png)

## Cluster Gene sets 
The clustering can be done in 4 ways, kmeans, Kmeans per group, hierarchical, and hierarchical per group. depending on the data different clustering methods work better.

```{r Great with Background cluster }
man.Great.Object3 <- ClusterGeneSets(Object = man.Great.Object2, 
                                 clusters = 5, 
                                 method = "kmeans")
```


***
## Plot The great RR with background clusters
Using the PlotPathways function Object3 can be plotted into a heatmap with a bar for Group and cluster, allowing you to identify the groups. If desired you can add the annotation of the genes and Gene-Sets names using annotation.mol. Also the data is scaled. When there are very large Gene-Sets involved the scales of the RR can be very large. E.g. some Gene-Sets have a RR of >750 while other small ones are ~30. This makes it difficult to distuingish the different clusters. Use the RRmax function to scale the RR to the max desired. 

This is followed by exporting the data: [Exporting Data](https://github.com/TranslationalBioinformaticsUnit/GeneSetCluster/wiki/Part-3:-Exporting-data)

```{r plotPathways, echo=FALSE}
PlotGeneSets(Object =man.Great.Object3, fontsize = 3,
            legend = T,
            annotation.mol=F,
            main="Great_Background clustered with Kmeans without scaling \n Disease Ontology and GO Biological Process")

PlotGeneSets(Object =man.Great.Object3, fontsize = 3,
            legend = T,
            annotation.mol=F,
            RR.max = 60,
            main="Great_Background clustered with Kmeans \n Disease Ontology and GO Biological Process")
```
![Plotgenes](https://github.com/TranslationalBioinformaticsUnit/GeneSetCluster/blob/master/fig/plotgenes.png)
![Plotgenes](https://github.com/TranslationalBioinformaticsUnit/GeneSetCluster/blob/master/fig/plotgenes2.png)

### Breakup clusters
It is possible to breakup clusters using BreakUpClusters. If the one cluster isnt quite as separated as preferred, you can break it ip into subclusters. It is possible to do this multiple times. 

`man.Great.Object3 <- (Object = man.Great.Object3, breakup.cluster = 3, sub.cluster=3)   `

![BreakupClusters](https://github.com/TranslationalBioinformaticsUnit/GeneSetCluster/blob/master/fig/BreakUpCluster.V1.png) 


***
## PlotGeneNetworks
Using the PlotGeneNetworks function the clusters can be visualized in a network. Its important to set a RR relation, meaning that if the RRmin is set to 0, any Gene set combo that has an distance larger than 0 between them will get an edge. The labels of the gene sets can be added if desired. 

```{r Plot}
labels.idx <- c("Neuroinflammation Signaling Pathway", "Phagosome Maturation", "IL-4 Signaling")
 PlotGeneNetworks(Object = IPA.object3, labels=labels.idx, RRmin = 15)
```
![All pathways with RRs > 15 get an edge with specific labels](https://github.com/TranslationalBioinformaticsUnit/GeneSetCluster/blob/master/fig/Networks_5.png)


### Links
[CombineGeneSets](https://github.com/TranslationalBioinformaticsUnit/GeneSetCluster/wiki/CombineGeneSets)

[OptimalGeneSets](https://github.com/TranslationalBioinformaticsUnit/GeneSetCluster/wiki/OptimalGeneSets)

[ClusterGeneSets](https://github.com/TranslationalBioinformaticsUnit/GeneSetCluster/wiki/ClusterGeneSets)

[PlotGeneSets](https://github.com/TranslationalBioinformaticsUnit/GeneSetCluster/wiki/PlotGeneSets)

[PlotGeneNetworks](https://github.com/TranslationalBioinformaticsUnit/GeneSetCluster/wiki/PlotGeneNetworks)
