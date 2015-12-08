rfml is a MarkLogic Server in-database analytics package for R. 

The purpose of the package is to enable R users to use MarkLogic without deep knowledge of JavaScript/XQuery or the REST API. It goes beyond ODBC and expose a lot of the functionality within MarkLogic.

It is using MarkLogic server built in [REST API](http://docs.marklogic.com/REST) with the use of [REST extensions](http://docs.marklogic.com/guide/rest-dev/extensions). 

Currently rfml is using the following extensions:
* rfml.dframe - handles the definition and data of a ml.data.frame object. 
* rfml.stat - for execution of statistics functions
* rfml.lm - for execution of a simple regression 
* rfml.matrix - for matrix type of functions such as summary and correlation matrix

In addition there is a library, rfmlUtilities.sjs, installed that consist of common used functions.

All backend code is developed in JavaScript. Depending on MarkLogic server version either [jsearch](http://docs.marklogic.com/js/jsearch) or [cts search](http://docs.marklogic.com/js/cts/search) functions are used. The code is trying to use existing Range indexes if possible, currently only element range indexes are supported.

The package is designed to utilize the MarkLogic server as much as possible by pushing processing back to the database and only keeping information about the data on the client.

Data retrieved from MarkLogic Server is always converted into a tabular format, the package supports both XML and JSON. 

For example consider the following XML document:
```XML
<iris>
    <Sepal.Length>6.4</Sepal.Length>
    <Sepal.Width>2.9</Sepal.Width>
    <Petal.Length>4.3</Petal.Length>
    <Petal.Width>1.3</Petal.Width>
    <Species>versicolor</Species>
</iris>
```
When viewed using rfml it will look like this:
```
iris1Sepal.Length iris1Sepal.Width iris1Petal.Length iris1Petal.Width iris1Species
6.4               2.9               4.3              1.3              versicolor
```
Column names are created based on the level the element is, having the names of the parent elements with a number after before the element name.
```XML
<iris><Sepal.Length>
```
becomes
```
iris1Sepal.Length
```