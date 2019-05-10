
**Creating object with custom table**
When data wasnt run in GREAT or IPA the aproach can still be used. In fact it doesnt neccesary need to be proper pathways. The thing the code needs is a group, a name, and name content. Plus some meta info. We can also simulate a dataset.

**Creating random pathway data**
We can create a random data set. Assign the names as Pathway_1 etc. With the genes inside just being Gene_1 to Gene_200.

```{r Creating random pathway data}

Test.object <- matrix(data = NA, nrow = 50, ncol = 3)
colnames(Test.object) <- c("Pathways", "Genes", "Group")
Test.object[,"Pathways"] <- paste("Pathway", 1:nrow(Test.object), sep = "_")
Test.object[1:25,"Group"] <- "Group1"
Test.object[26:50,"Group"] <- "Group2"


#Create a random amount of genes per pathway

random.gene <- function()
{
  genenames <- paste("Gene", 1:200, sep = "_")#this gives 200 gene names
  genes <- round(runif(n = runif(n = 1,min =  7,max = 20), min = 1, max = 200), digits = 0)#This gives between 7 and 20 random whole numbers
  genes <- unique(genes)#remove duplicate numbers             
  genes <- genenames[genes]#get random genesnames
  return(genes)
}

for(i in 1:nrow(Test.object))
{
  Test.object[i, "Genes"] <- paste(random.gene(), collapse=",")#Collapse the genes into a string
}

```


**Creating object with custom table**
We can input this in the Object creator to generate a proper GeneSetCluster Object. 

```{r creating random pathway Object}

Test.object1 <- ObjectCreator(Pathways = Test.object[,1], 
                              Molecules = Test.object[,2], 
                              Groups = Test.object[,3],
                              Source = "Random",#we randomly generated this data
                              type = "Test",
                              structure = "SYMBOL",
                              sep = ",")#neccesay to seperate the different genes for combinations.

ShowExperimentdata(Object = Test.object1)
ShowMeta(Object = Test.object1)
```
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