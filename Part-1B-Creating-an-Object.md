
**Creating object with custom table**

When data wasnt run in GREAT or IPA the aproach can still be used. In fact it doesnt neccesary need to be proper pathways. The thing the code needs is a group, a name, and name content. Plus some meta info. We can also simulate a dataset.

**Loading IPA data**

As an example we show that with simple information present the object can be created
```{r Loading tables into R}

require(GeneSetCluster)

IPA.files <- c(system.file("extdata", "MM10.IPA.KO.uGvsMac.Canonical_pathways.xls", package = "GeneSetCluster"),
               system.file("extdata", "MM10.IPA.WT.uGvsMac.Canonical_pathways.xls", package = "GeneSetCluster"),
               system.file("extdata", "MM10.IPA.KO.uGvsMac.Functional_annotations.xls", package = "GeneSetCluster"),
               system.file("extdata", "MM10.IPA.WT.uGvsMac.Functional_annotations.xls", package = "GeneSetCluster"))
canonical.files <- IPA.files[grep("Canonical", IPA.files)]

##################
#Loading the data as a table
MM10.IPA.KO.uGvsMac.Canonical <- read_excel(path = system.file("extdata", "MM10.IPA.KO.uGvsMac.Canonical_pathways.xls", package = "GeneSetCluster"),
                                            skip=1, sheet = 1)
MM10.IPA.WT.uGvsMac.Canonical <- read_excel(path = system.file("extdata", "MM10.IPA.WT.uGvsMac.Canonical_pathways.xls", package = "GeneSetCluster"),
                                            skip=1, sheet = 1)

MM10.IPA.KO.uGvsMac.Canonical <- as.data.frame(MM10.IPA.KO.uGvsMac.Canonical)
MM10.IPA.WT.uGvsMac.Canonical <- as.data.frame(MM10.IPA.WT.uGvsMac.Canonical)

head(MM10.IPA.KO.uGvsMac.Canonical)
```
![head(MM10.IPA.KO.uGvsMac.Canonical)](https://github.com/TranslationalBioinformaticsUnit/GeneSetCluster/blob/master/fig/Capture_Loaded_Table_v1.PNG)
**Making R objects**

IPA exports a lot of data, but we are only interested in Gene-Sets with a pvalue < 0.05 (aka -log10(pvalue) > 1.31) and more than 5 molecules. When running ObjectCreator, the user needs to do the filtering of the relevant pathways. 
```{r creating random pathway Object}
#Calculating the number of molecules:
#we can see that the string is comma seperated for these molecules:
MM10.IPA.KO.uGvsMac.Canonical$MoleculesCount <- NA
for(can.i in 1:nrow(MM10.IPA.KO.uGvsMac.Canonical))
{
  mol.i <- as.vector(strsplit2(as.character(MM10.IPA.KO.uGvsMac.Canonical[can.i,"Molecules"]), split=","))
  MM10.IPA.KO.uGvsMac.Canonical[can.i,"MoleculesCount"]<- length(mol.i)
}

head(MM10.IPA.KO.uGvsMac.Canonical)
```
![head(MM10.IPA.WT.uGvsMac.Canonical)](https://github.com/TranslationalBioinformaticsUnit/GeneSetCluster/blob/master/fig/Capture_Loaded_Table_v2.png)
```{r creating random pathway Object}
MM10.IPA.KO.uGvsMac.Canonical.filtered <- MM10.IPA.KO.uGvsMac.Canonical[MM10.IPA.KO.uGvsMac.Canonical$`-log(p-value)` > 1.31 & 
                                                                          MM10.IPA.KO.uGvsMac.Canonical$MoleculesCount > 5,]

nrow(MM10.IPA.KO.uGvsMac.Canonical.filtered)
#We can see that we have 53 Gene-Sets which are significant according to our definition.

#Repeat for WT 
MM10.IPA.WT.uGvsMac.Canonical$MoleculesCount <- NA
for(can.i in 1:nrow(MM10.IPA.WT.uGvsMac.Canonical))
{
  mol.i <- as.vector(strsplit2(as.character(MM10.IPA.WT.uGvsMac.Canonical[can.i,"Molecules"]), split=","))
  MM10.IPA.WT.uGvsMac.Canonical[can.i,"MoleculesCount"]<- length(mol.i)
}

head(MM10.IPA.WT.uGvsMac.Canonical)


MM10.IPA.WT.uGvsMac.Canonical.filtered <- MM10.IPA.WT.uGvsMac.Canonical[MM10.IPA.WT.uGvsMac.Canonical$`-log(p-value)` > 1.31 & 
                                                                          MM10.IPA.WT.uGvsMac.Canonical$MoleculesCount > 5,]

nrow(MM10.IPA.WT.uGvsMac.Canonical.filtered)

#We can see that we have 281 Gene-Sets which are significant according to our definition.


```

We can see that we have 281 Gene-Sets which are significant according to our definition.


**Creating Combine and clustering custom object**

The combining and clustering works exactly the same as autoloaded objects.

```{r combining and clustering custom Object}
Test.object2 <- CombineGeneSets(Object = Test.object1)
Test.object3 <- ClusterGeneSets(Object = Test.object2, 
                                                clusters = 4, 
                                                method = "kmeans", 
                                                order = "group")

```


**Plotting custom Object**
The plotting works the same as any other object. 


```{r plotting random Object}
PlotGeneSets(Object = Test.object3, fontsize =5,
            legend = T,
            annotation.mol=F,
            main="Random genes", RR.max = 50)
```

![Object_creator_test](https://github.com/TranslationalBioinformaticsUnit/GeneSetCluster/blob/master/fig/Object_creator_test.png)


## Links

[https://github.com/TranslationalBioinformaticsUnit/GeneSetCluster/wiki/ObjectCreator](ObjectCreator)