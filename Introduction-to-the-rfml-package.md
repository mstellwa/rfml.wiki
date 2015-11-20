rfml is a MarkLogic Server in-database analytics package for R. 

The purpose of the package is to enable R users to use MarkLogic without deep knowledge of JavaScript/XQuery or the REST API. It goes beyond ODBC and expose a lot of the functionality within MarkLogic.

It is using the [search REST API](http://docs.marklogic.com/REST/GET/v1/search) in combinations with [transformations](http://docs.marklogic.com/guide/rest-dev/transforms). The transform functions is used to extract structure/metadata and to transform the result in a more tabular format, they are also used to apply functions like correlation or linear regression on the result. 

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