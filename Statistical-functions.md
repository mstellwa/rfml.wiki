MarkLogic server has a large number of statistical functions built in that the rfml package exposes. 

## Field level functions
The built in functions are primary on field level, one or more fields that can be used as inputs. Se further down for information on functions that can be used on the ml.data.frame object.

Currently Pearson correlation, Covariance, Population Covariance, Variance, Population variance, Standard Deviation, Population Standard Deviation and median are implemented.

Example of field level functions:
```R
library(rfml)

ml.connect("localhost", "8000", "myUser", "myPassword")

mlDf <- ml.data.frame("chevy AND corvette", collection = c("Analytics"))
mlDf$newBonus <- mlDf$orderLines1lineTotal * 0.01

cor(mlDf$orderLines1quantityOrdered, mlDf$newBonus)
# ==>
# [1] 0.5444701
cov(mlDf$orderLines1quantityOrdered, mlDf$newBonus)
# ==>
# [1] 85.9492
var(mlDf$orderLines1quantityOrdered)
# ==>
# [1] 87.51669
median(mlDf$orderLines1quantityOrdered)
# ==>
# [1] 36
sd(mlDf$orderLines1quantityOrdered)
# ==>
# [1] 9.355036
```
## ml.data.frame level functions

In addition to the built in field level functions there is a number of statistical functions that take a ml.data.frame object as input. These functions are as well executed on the server side and only the result are returned.

Currently summary and Pearson Correlation, returns a matrix, are implemented. 

Example using summary:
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
Example using correlation:
```R
library(rfml)

ml.connect("localhost", "8000", "myUser", "myPassword")

mlDf <- ml.data.frame("chevy AND corvette", collection = c("Analytics"))
mlDf$newBonus <- mlDf$orderLines1lineTotal * 0.01

cor(mlDf)
# ====>
#                            score confidence fitness orderLines1orderNumber orderLines1customerNumber orderLines1orderLineNumber orderLines1quantityOrdered orderLines1priceEach  orderLines1lineTotal newBonus            
# score                      NA    NA         NA      NA                     NA                        NA                         NA                         NA                    NA                   NA                  
# confidence                 NA    "NaN"      "NaN"   "NaN"                  "NaN"                     "NaN"                      "NaN"                      "NaN"                 "NaN"                "NaN"               
# fitness                    NA    "NaN"      "NaN"   "NaN"                  "NaN"                     "NaN"                      "NaN"                      "NaN"                 "NaN"                "NaN"               
# orderLines1orderNumber     NA    "NaN"      "NaN"   "1"                    "-0.214338670460013"      "-0.143251076049049"       "0.00754886447798777"      "0.0732564250423178"  "0.0497897744423624" "0.0497897744423624"
# orderLines1customerNumber  NA    "NaN"      "NaN"   "-0.214338670460013"   "1"                       "-0.0256412959191317"      "-0.185082438861201"       "-0.0725623378358781" "-0.173405002600938" "-0.173405002600938"
# orderLines1orderLineNumber NA    "NaN"      "NaN"   "-0.143251076049049"   "-0.0256412959191317"     "1"                        "0.254299093775074"        "0.223933555125861"   "0.280906164982421"  "0.280906164982421" 
# orderLines1quantityOrdered NA    "NaN"      "NaN"   "0.00754886447798777"  "-0.185082438861201"      "0.254299093775074"        "1"                        "0.124485549689846"   "0.544470147846801"  "0.544470147846801" 
# orderLines1priceEach       NA    "NaN"      "NaN"   "0.0732564250423178"   "-0.0725623378358781"     "0.223933555125861"        "0.124485549689846"        "1"                   "0.878284086232019"  "0.878284086232019" 
# orderLines1lineTotal       NA    "NaN"      "NaN"   "0.0497897744423624"   "-0.173405002600938"      "0.280906164982421"        "0.544470147846801"        "0.878284086232019"   "1"                  "1" 
# newBonus                   NA    "NaN"      "NaN"   "0.0497897744423624"   "-0.173405002600938"      "0.280906164982421"        "0.544470147846801"        "0.878284086232019"   "1"                  "1"                 

```