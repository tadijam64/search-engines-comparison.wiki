# Apache Lucene vs. Apache Solr vs. Elasticsearch


***

_This is only first of multi-part tutorials on working with Apache Lucene, Apache Solr and Elasticsearch in Adobe Experience Manager._
_Other parts are the following:_
_- //TODO_

***


**_search-engines-comparison-on-we-retail_** project is made from a pure curiosity of how are systems today able to handle so much data and recognize valuable information so fast and with such reliability. This is part of the Master's Thesis on Faculty of Organization and Informatics - Varaždin, Croatia.

[Master's Thesis - Implementing Search Engines in Adobe Experience Manager](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/Tadija%20Malic%20-%20Integracija%20sustava%20pretra%C5%BEivanja%20i%20Adobe%20Experience%20Managera.pdf) is available in Croatian language under the root of this project.


# Introduction
Most critical part of almost every application for user and for company is search functionality. Why is that so?

According to Bernard Marr,"[How Much Data Do We Create Every Day](https://www.forbes.com/sites/bernardmarr/2018/05/21/how-much-data-do-we-create-every-day-the-mind-blowing-stats-everyone-should-read/#7834d86c60ba): The Mind-Blowing Stats Everyone Should Read 2019., here are some facts:

* 500 million tweets are published in one day.
* 294 billion mails are sent every day.
* 4 petabytes of data is created on Facebook every day.
* 4 terabytes of data is created by connected cars on daily basis.
* 65 billion messages are exchanged every day on WhatsApp
* 5 million user search's are performed every single day.

![https___blogs-images forbes com_bernardmarr_files_2018_05_AdobeStock_60784412-1200x720](https://user-images.githubusercontent.com/21061194/69992440-f5de3d80-1549-11ea-9080-6164aaafa8ba.jpg)

> Big Data

You don't have to be an IT expert to realize this is much data and computer resources to handle all of this would probably be very expensive. If you relate this research with Marissa Mayer's talk on Web 2.0 conference, you would think that solution for this "big data" problem is pretty huge.

For the ones not so involved in Web 2.0 conferences, here is the recap:

**0,5 seconds of waiting time results in 20% of users terminating on their search.**
[G. Linden, "[Marissa Mayer at Web 2.0](https://glinden.blogspot.com/2006/11/marissa-mayer-at-web-20.html)", Glinden.blogspot.com, 2019.]

**The truth is that solution is not so complex as it seems, and it was made in 1999. by Doug Cutting in form of Apache Lucene search library.**

![mantle-asf](https://user-images.githubusercontent.com/21061194/69919109-bea05b80-1479-11ea-807a-928a81f5ee11.png)
> Apache Lucene Logo


As many other things, search engines evolved with time so now we are rarely using library and creating whole search engine when there are already made open source implementations that provide whole infrastructure like **Apache Solr** or **Elasticsearch**.

The main question when you are dealing with customer that prefers fast and reliable search engine (every customer?) is to use Elasticsearch or Apache Solr.

![soir-versus-elasticsearch-1-1024x372](https://user-images.githubusercontent.com/21061194/69919157-5d2cbc80-147a-11ea-83bb-ef3300f492ad.jpg)
> Elasticsearch vs. Apache Solr

To be able to answer that I will provide results of research I've made using the following technologies:
* Adobe Experience Manager 6.4.2
* Java 8
* Apache Lucene - Jackrabbit Oak 8.2.0
* Apache Solr 8.2.0
* Elasticsearch 7.4.1
* Maven 3.6.2
* Groovy 13.0.0

To avoid thinking of imaginary business case and content, We Retail - reference project for AEM is used.
Here is snapshot of search component:
<img width="1250" alt="Screenshot 2019-12-01 at 20 48 37" src="https://user-images.githubusercontent.com/21061194/69919336-0aec9b00-147c-11ea-8d24-77dea683bcfb.png">
> We Retail Search Component

Search component is updated with option for user to choose search engine to execute query with the given term. Options are:
* Lucene (OOTB AEM Lucene Oak)
* Apache Solr
* Elasticsearch

User can choose to search different types of content. Options are:
* Pages (all nodes with cq:Page type - i.e. products)
* Assets (all nodes with dam:Asset type - i.e pictures of products for content authors to edit)
* All content (pages and assets combined in results)
* By tag (look for all pages and assets with tag that matches the given term)


Manual reindexing or deleting index data is possible directly from search component.


***


Detailed implementation of all search engines is available here:
//TODO

Results of this research is available here:
//TODO