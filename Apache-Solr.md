**In this post I'll show you what is Apache Solr and what are advantages of using it.**

It will also be shown how to index and search data using **Apache Solr and AEM**, how to properly index unstructured data from AEM and what are the ways of searching through it.

<p align="center">
  <img width="800" height="400" src="https://zdnet1.cbsistatic.com/hub/i/2019/11/25/68e2e51f-d8b1-40eb-ae85-ac106f1ea199/fc320bb28e59d4b427284511960e5954/apache-solr-logo.png">
</p>
<p align="center">Source: <a href="https://www.zdnet.com/article/exploit-code-published-for-two-dangerous-apache-solr-remote-code-execution-flaws/">ZDNet</a></p>

## Introduction
**Apache Solr** is the search engine written in Java and based on Apache Lucene library. It acts as Enterprise Search Server. Good thing about Solr is that it can be used to index external data which doesn't need to be saved to the repository which makes stuff faster. It supports XML and JSON files and offers server, data crawler and great API - **SolrJ**. With every good thing, there is at least one bad. In this case it will require some additional effort to edit **configuration files** in order to properly index data and it requires some additional time to get your index up and running.

There are three different ways of using Apache Solr with AEM.
* Embedded Solr
* Remote Solr
* RESTFul Solr integration

Per [Adobe documentation](hhttps://helpx.adobe.com/uk/experience-manager/6-4/sites/deploying/using/queries-and-indexing.html#TheSolrIndex) embedding Solr is good only for testing purposes.
> Do not use an embedded Solr server in a production environment. It should be used only in a development environment.

Both Embedding Solr and Remote Solr are happening on the repository level. Remote Server can be set inside the Web Console in Configuration Manager, and more about it can be [here](https://helpx.adobe.com/uk/experience-manager/6-4/sites/deploying/using/queries-and-indexing.html#TheSolrIndex). **The only recommended way of integrating Solr to AEM by Adobe is to implement custom Solr integration using its REST Client.**

## RESTful Apache Solr









