# Welcome to the search-engines-comparison-on-we-retail wiki!

This project is made from a pure curiosity of how are systems today able to handle so much data and recognize valuable information so fast and with such reliability. This is part of the Master's Thesis on Faculty of Organization and Informatics - Varaždin, Croatia.

[Master's Thesis - Implementing Search Engines in Adobe Experience Manager](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/Tadija%20Malic%20-%20Integracija%20sustava%20pretra%C5%BEivanja%20i%20Adobe%20Experience%20Managera.pdf) is available in Croatian language under the root of this project.

# Introduction
Most critical part of almost every application for user and for company is search functionality. Why is that so?

According to R.Kwok,"[Best Practice #2](https://www.apteligent.com/technical-resource/best-practice-2-maintain-a-crash-rate-of-less-than-0-25-in-your-apps-three-most-critical-userflows/): Maintain a crash rate of less than 0.25% in your app’s three most critical userflows - Apteligent", Apteligent, 2019. here are some facts:

* 500 million tweets are published in one day.
* 294 billion mails are sent every day.
* 4 petabytes of data is created on Facebook every day.
* 4 terabytes of data is created by connected cars on daily basis.
* 65 billion messages are exchanged every day on WhatsApp
* 5 million user search's are performed every single day.

![franki-chamaki-1K6IQsQbizI-unsplash](https://user-images.githubusercontent.com/21061194/69962905-513f0a00-150f-11ea-9b65-95b822feb58b.jpg)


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

# Research Results
We Retail is a Web shop that contains about 800 pages which is not much in aspect of what search engines can handle, but it is common application with real content and search engine component as a core functionality. There will also be additional content rendering to test search performance, but for now the focus will be on ease of starting to use the search engines mentioned and how well they perform at common, usual business case of Web-shop application.

## Apache Lucene vs. Jackrabbit Oak Lucene
Apache Lucene is a great root of many search engines of many applications we use everyday. It surely can be considered as a revolution in search world specially if we consider it was made in 1999. However, it is just a library and it is not efficient to use it since the whole system should be set up to have a fast, relevant and remote search engine. **Better approach would be to use some of engines that have expanded capabilities based on Apache Lucene, like AEM's Jackrabbit Oak implementation of Lucene.**

Jackrabbit Oak Lucene is search implemented as part of AEM's JCR repository to "mark" data from the repository that should be indexed and searched. There are many rules that could be set up and can satisfy all clients needs except the following two:
* Scalability - it can search only data that is saved in repository which requires large memory resources.
* Searching external data - external data should be first saved to the repository to be searched which is often not efficient and scalabile.

Many details of Jackrabbit Oak Lucene is available in this post:
//TODO

## Apache Solr vs. Elasticsearch
These are both infrastructures that rely on Apache Lucene. They are similar since they are both using Lucene, but there are some differences to be compared.

> **Note that this research is based on using the search engines with Adobe Experience Manager and We Retail application, so it might not be the case for every other business case. Also, please take notice of versions mentioned in the [Introduction section](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Apache-Lucene-vs.-Apache-Solr-vs.-Elasticsearch#introduction), because these parameters can be changed in the future.**

For this purpose, there is a great article on top 10 criteria for evaluating search engines made by SEARCH TECHNOLOGIES - part of ACCENTURE. Every one of them is going to be mentioned and explained in relation with research made in this project.


### 1. Core Technology
> * What’s the base programming technology?
> * Is it open source or proprietary?
> * What are the total licensing costs?
> * What are the skill sets needed?

Apache Solr and Elasticsearch are both written in Java and based on Apache Lucene. They are both open source projects, so no licensing costs are needed. Skills needed are basic programming skills, because they can be implemented in almost all programming languages. Documentation is pretty detailed and there are a lot of examples available.

**However, for me personally, Elasticsearch has better documentation and works on higher abstraction level with its High-Level-Rest-Java client. Also, it has documentation available in both Java or CURL, while for Apache Solr it is mostly written only for CURL.**

### 2. Scalability
> Consider the following factors to see whether it would be relatively easy or more complex to scale your search engine:
> * Number of data sources
> * Number of records
> * Number of updates

Scalability is what search engines are made for. Both compared search engines are very good with managing scalability.

In Solr, maximum number of documents per one index is 2 billion.  There are no other restrictions, but performance is significantly lower when unusual number of documents/fields are indexed. This could be avoided with proper use of indexes, documents fields and configuration files. I.e. dynamic fields are usually sign of a bad configuration in Solr. It is hard to reach limits on production app.

In Elasticsearch, borders are set in configuration files. The number of documents per one shard is 2 billion, but it is always recommended to use lower number of fields inside of one document, and larger number of documents. Maximum number of fields is defined inside of configuration files. There are methods that can improve retrieving large number of documents like Scroll API.

**The app used for this research had only ~800 documents so it had no scalability problems.**

### 3. Connectors
> Some search engines provide pre-built connectors to common business applications while others (especially open source engines) do not. In some cases, out-of-the-box connectors may be sufficient. In other cases, you may need custom-built connectors to ensure availability, data quality, and security.

**Both Solr and Elasticsearch support following connectors:**
* File systems
* Relational Database
* Content Management Systems (Adobe Experience Manager)
* Collaboration apps
* Staging Repositories
* Social Media Apps
* Many Others

### 4. Content Processing

> Records merging can follow these rules:
> * Merging by identifier
> * Merging by rule
> * Merging by content similarity
> * Custom data structures
> * Returning specific field set

It is necessary to bring all data (no matter of its source) to the same format for indexing. Other than that, it is important to be aware of required taxonomy based on document categorisation and use of complex rules which helps organisations to achieve their idea of a search functionality.

![Screenshot 2019-12-02 at 17 04 36](https://user-images.githubusercontent.com/21061194/69974580-d503f100-1525-11ea-9116-1a9e7c63302a.png)
> This is why is good content processing important

_Apache Solr_ uses _IndexMergeTool_ to merge different indexes into one, while _Elasticsearch_ has no specific tool for doing this, but it can be done by setting configuration field "max_num_segments=1" and then running _forcemerge_ function.

It is possible to create a unique data taxonomy but it always depends on the business case. For the We Retail application one page represented one document while its properties were represented as a field inside that document. The same was done with Assets (images). It is possible by using _Solr_ and _Elasticsearch_ as well.

Both Solr and Elasticsearch support entity recognition in text. In Elasticsearch it is done by _Annotated Text Plugin_.

There are options of introducing special rules based on machine learning analysis in both search engines.

**While elasticsearch is easier to get started with due to better documentation, higher abstraction level of its API, it is also possible to set many configuration options inside of Java code, without a need to edit configuration (.yaml) files. In Solr it is different, but once you set your .xml configuration files properly, you are ready to perform many search options with minimum room for making a mistake.**

### 5. Indexing
> Some aspects of an indexing task include:
> * Speed of indexing – this is a most commonly evaluated component of indexing. Faster indexing speed allows for greater efficiency, especially if you’re indexing data from social media (ex. millions of tweets per second) or other massive data sources.
> * Indexing latency – this is the time between indexing and when the content can actually be returned in search results.
> * Dynamic fields – some search engines require pre-defined fields before indexing while others can automatically define fields during indexing. With the latter, you won’t need to re-index everything
> as new fields are added; only new fields need to be added for re- indexing.

Latency primarily depends on configuration files, ways of implementation and physical memory. In Elasticsearch this is usually problem of not using _BulkIndexRequest_ class, but _IndexRequest_ class instead.

In _Solr_, dynamic fields can be set in configuration file, while in _Elasticsearch_ it is OOTB functionality.

### 6. Query Functionality
> * Query speed
> * Keyword search
> * Boolean search
> * Wildcards
> * XML search
> * Field searches
> * Facets
> * Sorting
> * Range searches
> * Stemming/lemmatization
> * Synonyms
> * “Did you mean”
> * Auto suggestion/query completion

**All of above functionalities are expected of a search engine to be able to handle, and they are all possible to implement in both Apache Solr and Elasticsearch.**

### 7. Search Relevancy
> Your search engine should be able to seamlessly support the relevancy tuning tasks below.
> * Relevancy boosting – prioritizing search results based on specific criteria.
> * Engine scoring – this uses predictive analytics and sophisticated algorithms for calculating search accuracy metrics, which are helpful for comparing and improving search engine performance over time. Watch a live discussion and demo here.
> * Tunability – often open source search engines allow for more flexibility, making it easier to configure relevancy algorithms for your specific business or industry.



### 8. Security

### 9. User Interface

### 10. Administration, Monitoring & Maintenance

Detailed implementation of all search engines is available here:
TODO


