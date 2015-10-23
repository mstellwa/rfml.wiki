MarkLogic supports a large number of statistical function, which are exposed in the rfml package.

Currently Correlation, Covariance, Population Covariance, Variance, Population variance, Standard Deviation, Population Standard Deviation and median are implemented.

All functions works only on a field level.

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
