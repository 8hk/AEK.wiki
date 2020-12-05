## What is the Elasticsearch?
It is distributed search and analytic engine. You can enable it for all kind of data type. It is written with Java/Apache Lucene but it has official distributions for Python, C# and several languages.

Elasticsearch does not search from text, instead it searches the keywords from indexes.
You can see how data is stored in Elasticsearch
![ElasticSearch](https://user-images.githubusercontent.com/39605552/101258649-02850b00-3735-11eb-975c-db1d0ff910af.png)

## Components
There are several components of Elasticsearch. I wrote the details about the important components. But they are not covering whole components. I mentioned the components that probably will be implemented during project. For example I did not mention about shards or replicas because we probably will not use them

### **Indice**
Indice is equivalent to the Database of Relational Databases. 
Each Elasticsearch Cluster could have several indices.

### **Type**
Type is equivalent to the Table of Relational Databases. 
Each indice could have several types.


### **Documents**
Documents are equivalent to the Rows of Relational Database. 
Each type has several documents.


### **Fields**
Fields are equivalent to the Columns of Relational Databases. 
Each documents could have several fields.



### **Index**
Relations database has scheme. Instead, Index has mapping in Elasticsearch. In other words, collection of several type of documents and their properties.



### **Analyzers**
Analyzer helps us to parse phrases and expressions into their constituent terms.
The most common analyzers include the Standard Analyzer and the Simple Analyzer, as well as several language-specific analyzers. 
Example:

```
POST _analyze
{
  "analyzer": "standard",
  "text": "The 2 QUICK Brown-Foxes jumped over the lazy dog's bone."
}
```

OUTPUT:

`[ the, 2, quick, brown, foxes, jumped, over, the, lazy, dog's, bone ]`

### **Node**
Node is single server of Elasticsearch. If cluster is enabled during implementation, each node of cluster has UUID.

## How to Install

* Please read instructions how to download [Elasticsearch with Debian Package](https://www.elastic.co/guide/en/elasticsearch/reference/current/deb.html) or [with RPM](https://www.elastic.co/guide/en/elasticsearch/reference/current/rpm.html)
* Please read instructions how download [Python Client](https://www.elastic.co/guide/en/elasticsearch/client/python-api/current/installation.html)

## Python Client
Elasticsearch has official client for Python. [The detailed information about how to use Python Client and some examples](https://elasticsearch-py.readthedocs.io/en/7.10.0/).
Another useful link that describes how to create a dict for Elasticsearch search or instantiate the dict can be found from [here](https://kb.objectrocket.com/elasticsearch/how-to-use-the-search-api-for-the-python-elasticsearch-client-265)


References
1. https://logz.io/blog/10-elasticsearch-concepts/
1. https://medium.com/@kdrcandogan/elasticsearch-nedir-45d237c29b26
1. https://www.elastic.co
1. https://www.elastic.co/guide/en/elasticsearch/reference/current/deb.html
1. https://www.elastic.co/guide/en/elasticsearch/client/python-api/current/installation.html
1. https://stackoverflow.com/questions/15025876/what-is-an-index-in-elasticsearch
1. https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-standard-analyzer.html