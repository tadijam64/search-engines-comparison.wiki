# Apache Lucene vs. Apache Solr vs. Elasticsearch


Since we are witnessing fast growth of data, scalability isn't a problem that only big companies need to worry about. This tutorial will show you how to build scalable **search engines** and how should big data be handled with keeping high performance of your application.


<p align="center">
  <img width="800" height="400" alt="Search engines" src="https://previews.123rf.com/images/vectortone/vectortone1609/vectortone160900021/62742793-big-data-and-data-analysis-information-data-and-gadgets-icon-flowing-through-the-searching-operation.jpg">
</p>
<p align="center">Source: <a href="https://www.123rf.com/photo_62742793_stock-vector-big-data-and-data-analysis-information-data-and-gadgets-icon-flowing-through-the-searching-operation.html">123RF</a></p>

## TL;DR
**I'll show you how to build fast and reliable search functionality using real data while comparing three most popular search engines - Apache Lucene, Apache Solr and Elasticsearch, all combined with world’s most popular CMS - Adobe Experience Manager.**

My research has shown that Apache Solr and Elasticsearch are almost equally capable of handling regular business use cases like it is We Retail application.
Using Apache Lucene has its advantages in implementation freedom, but I personally consider it not worth the effort since it is after all just a library, and search engine should then be created from the scratch.

However, there are slight differences worth noticing that are going to be explained later in this tutorial. Take into consideration that I have a slight bias for Elasticsearch because of the faster implementation and modern documentation.

## What are you going to learn?

**Creating new properties in AEM**
* on pages
* on assets

**Groovy scripts**
* What are they and why are they used?
* Uploading values to new properties

**Jackrabbit Oak Lucene Indexes**
* Getting started
* Property Indexes
* Lucene Indexes
* Searching indexed data

**Apache Solr**
* Getting started (installation + configuration)
* Indexing data
* Searching indexed data

**Elasticsearch**
* Getting started (installation + configuration)
* Indexing data
* Searching indexed

**Comparison**
* Research results
* Lucene vs. Solr vs. Elasticsearch


# Why search engines?

The most critical part of almost every application for both users and companies is a search functionality. Why is that so?

According to Bernard Marr, "[How Much Data Do We Create Every Day](https://www.forbes.com/sites/bernardmarr/2018/05/21/how-much-data-do-we-create-every-day-the-mind-blowing-stats-everyone-should-read/#7834d86c60ba): The Mind-Blowing Stats Everyone Should Read 2019.", here are some facts:

* 500 million tweets are published in one day.
* 294 billion e-mails are sent every day.
* 4 petabytes of data are created on Facebook every day.
* 4 terabytes of data are created by connected cars on daily basis.
* 65 billion messages are exchanged every day on WhatsApp
* 5 million user searches are performed every single day.


<p align="center">
  <img width="870" height="300" ale= "Big Data" src="https://images.unsplash.com/photo-1527474305487-b87b222841cc?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1267&q=80">
</p>
<p align="center">Source: <a href="https://images.unsplash.com/photo-1527474305487-b87b222841cc?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1267&q=80">Unsplash</a></p>

You don't have to be an IT expert to realise this is much data and computer resources to handle all of this would probably be very expensive.

For the ones not so involved in Web 2.0 conferences, here is one fact that Marissa Mayer put out:

**0,5 seconds of waiting time results in 20% of users terminating on their search.**
[G. Linden, "[Marissa Mayer at Web 2.0](https://glinden.blogspot.com/2006/11/marissa-mayer-at-web-20.html)", Glinden.blogspot.com, 2019.]

If you correlate this research with Marissa Mayer's talk on Web 2.0 conference, you would think that solution for this "big data" problem is pretty complex and probably involves upgrading of some kind of memory.

**The truth is that the solution is not so complex as it seems, and it was made in 1999. by Doug Cutting in the form of Apache Lucene search library.**

<p align="center">
  <img width="513" height="202" alt="Apache Lucene" src="https://lucene.apache.org/theme/images/lucene/mantle-power.png">
</p>
<p align="center">Apache Lucene Logo</p>

As many other things, search engines evolved with time so now we are rarely using library and creating search engines from scratch when there are existing open source implementations that provide the whole infrastructure like **Apache Solr** or **Elasticsearch**.


## Why Elasticsearch and Apache Solr?
The answer is simple -  they are most popular search engines currently and they both offer a great documentation.
Since the main goal of this tutorial is to learn how search engines function, they are ideal because they are both open source and free to use.
There are also some other search engines which can be found [here](https://alternativeto.net/software/apache-solr/).

# Implementation plan

The main question when you are dealing with customer that prefer fast and reliable search engine (every customer?) is to use Elasticsearch or Apache Solr.
<p align="center">
  <img width="870" height="300" alt="Elasticsearch vs. Apache Solr" src="https://logz.io/wp-content/uploads/2016/09/soir-versus-elasticsearch-1-1024x372.jpg">
</p>
<p align="center">Source: <a href="https://logz.io/blog/solr-vs-elasticsearch/">logz.io</a></p>
With the goal of answering that question, I'll provide the results of my research made using the following technologies:


* Adobe Experience Manager 6.4.2
* Java 8
* Apache Lucene - Jackrabbit Oak 8.2.0
* Apache Solr 8.2.0
* Elasticsearch 7.4.1
* Maven 3.6.2
* Groovy 13.0.0

To avoid thinking of an imaginary business case and content, We Retail - reference project for AEM is used.
Here is snapshot of search component:

<img width="1250" height="300" alt="We Retail Search Component" src="https://user-images.githubusercontent.com/21061194/69919336-0aec9b00-147c-11ea-8d24-77dea683bcfb.png">

<p align="center">We Retail Search Component</p>
The search component is updated with an option for the user to choose a search engine to execute a query with the given term.

Options are:

* Lucene (OOTB AEM Lucene Oak)
* Apache Solr
* Elasticsearch

The user can choose to search different types of content.

Options are:

* Pages (all nodes with cq:Page type - i.e. products)
* Assets (all nodes with dam:Asset type - i.e pictures of products for content authors to edit)
* All content (pages and assets combined in results)
* Content by tag (look for all pages and assets with tag that matches the given term)


Manual reindexing or deleting index data is possible directly from the search component.

**This way user is going to be able to perform different search options very fast with the three search engines mentioned above. After giving you implementation details, I will compare all search engines and see which one offers performances on real data from the We Retail project. This will also be tested with some additional data to test the scaling abilities.**

***

Key words: search, Lucene, Solr, Elasticsearch, Elastic, Apache, index, data, AEM

<p align="right"><a href="https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Apache-Lucene">Apache Lucene -></a></p>

***

# Would you like to know more?
This is the first part of the multi-part tutorial on this subject. This part keeps abstraction on high level, so no technical knowledge is needed. This is not the case for other parts of tutorial which follows:
* [Apache Lucene](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Apache-Lucene)
* [Jackrabbit Oak Lucene](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Jackrabbit-Oak-Lucene----AEM)
* [Apache Solr](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Apache-Solr)
* [Elasticsearch](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Elasticsearch)
* [Research Results](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Research-Results)

Also, more practical details of this research are in the **_search-engines-comparison-on-we-retail_** project which is made from a pure curiosity of how systems are today able to handle so much data and recognize valuable information so fast and with such reliability. This is part of my Master's Thesis on Faculty of Organization and Informatics - Varaždin, Croatia.

[Master's Thesis - Implementing Search Engines in Adobe Experience Manager](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/Tadija%20Malic%20-%20Integracija%20sustava%20pretra%C5%BEivanja%20i%20Adobe%20Experience%20Managera.pdf) is available in Croatian language under the root of this project.

Feel free to contribute to this open source project or contact me regarding any discussions and constructive critics on this or any other technical topics on one of the following profiles:

* [Tadija Malic - Linkedin](https://www.linkedin.com/in/tadijamalic/)
* [Tadija Malic - GitHub](https://github.com/tadijam64)