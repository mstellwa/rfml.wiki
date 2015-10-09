# Data Mining Algorithms
MarkLogic has built in support for Linear Model, K-means clustering and SVM classification, all of these are exposed in the rfml package to be used in R.

To use Linear Regression
```R
library(rfml)
# connect to source database
ml.connect("192.168.33.10", "8030", "admin", "Pass1234")
# create a ml.data.frame based on search text
mlDf <- ml.data.frame("försäkringskassan AND alf")
# create a Linear Model based on the fields score and fitness
myLm <- ml.lm(score~fitness, mlDf)
# print
myLm
```