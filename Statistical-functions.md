MarkLogic supports a large number of statistical function, which are exposed in the rfml package.

Currently Correlation, Covariance, Population Covariance, Variance, Population variance, Standard Deviation, Population Standard Deviation and median are implemented.

All above works only on a field level.

Example:
```R
library(rfml)

ml.connect("localhost", "8000", "myUser", "myPassword")

mlDf <- ml.data.frame("chevy AND corvette", collection = c("Analytics"))
mlDf$newBonus <- mlDf$orderLines1lineTotal * 0.01

cor(mlDf$orderLines1quantityOrdered, mlDf$newBonus)
cov(mlDf$orderLines1quantityOrdered, mlDf$newBonus)
var(mlDf$orderLines1quantityOrdered)
median(mlDf$orderLines1quantityOrdered)
sd(mlDf$orderLines1quantityOrdered)
```

In addition summary is also supported.
```R
library(rfml)

ml.connect("localhost", "8000", "myUser", "myPassword")

mlDf <- ml.data.frame("chevy AND corvette", collection = c("Analytics"))
mlDf$newBonus <- mlDf$orderLines1lineTotal * 0.01

summary(mlDf)
# ====>
# docUri             score            confidence       fitness          orderLines1orderNumber
# Length:53          Min.   :109568   Min.   :0.4883   Min.   :0.6711   Min.   :10104.000     
# Class :character   1st Qu.:109568   1st Qu.:0.4883   1st Qu.:0.6711   1st Qu.:10178.500     
# Mode  :character   Median :109568   Median :0.4883   Median :0.6711   Median :10259.000     
#                    Mean   :109568   Mean   :0.4883   Mean   :0.6711   Mean   :10258.755     
#                    3rd Qu.:109568   3rd Qu.:0.4883   3rd Qu.:0.6711   3rd Qu.:10333.500     
#                    Max.   :109568   Max.   :0.4883   Max.   :0.6711   Max.   :10425.000     
# 
# orderLines1orderDate orderLines1customerNumber orderLines1customerName orderLines1orderLineNumber
# Length:53            Min.   :112.000           Length:53               Min.   : 1.000            
# Class :character     1st Qu.:141.000           Class :character        1st Qu.: 4.000            
# Mode  :character     Median :166.000           Mode  :character        Median : 6.000            
#                      Mean   :220.075                                   Mean   : 7.151            
#                      3rd Qu.:292.500                                   3rd Qu.:10.500            
#                      Max.   :496.000                                   Max.   :17.000            
# 
# orderLines1productName orderLines1quantityOrdered orderLines1priceEach orderLines1lineTotal newBonus    
# Length:53              Min.   :20.000             Min.   : 28.290      Min.   : 721.440     Min.   : 7.214  
# Class :character       1st Qu.:27.000             1st Qu.: 36.600      1st Qu.:1190.820     1st Qu.:11.908  
# Mode  :character       Median :36.000             Median : 86.730      Median :1991.600     Median :19.916  
#                        Mean   :35.415             Mean   : 73.192      Mean   :2635.675     Mean   :26.357  
#                        3rd Qu.:43.500             3rd Qu.:102.800      3rd Qu.:3996.220     3rd Qu.:39.962  
#                        Max.   :49.000             Max.   :152.240      Max.   :6244.070     Max.   :62.441 
```
