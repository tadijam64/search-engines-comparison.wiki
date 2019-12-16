We Retail is a Web shop that contains about 800 pages which is not much in aspect of what search engines can handle. Why is it good for testing search engines? For true comparison there is no sense to test edge cases to see which technology is better. It has more sense to test regular, usual business cases and see how easy or hard is it to implement some search engine in that cases. Another good point of working with We Retail application is that it is common application with the real content and search component as a core functionality.

There will also be additional content rendering to test the search performance, but for now focus will be on ease of starting to use the search engines mentioned and how well they perform at common, usual business case of Web-shop application.

<p align="center">
  <img width="813" height="402" alt="We Retail" src="https://user-images.githubusercontent.com/21061194/69993586-67b78680-154c-11ea-9fff-e21abdebae1a.png">
</p>
<p align="center">We Retail Home Page</p>


## Apache Lucene vs. Jackrabbit Oak Lucene
Apache Lucene is a great root of many search engines in many applications we use every day. It surely can be considered as a revolution in search world specially if we consider it was made in 1999. However, it is just a library and it is not efficient to use it since the whole system should be set up to have a fast, relevant and remote search engine. **Better approach would be to use some of engines with expanded capabilities based on Apache Lucene, like AEM's Jackrabbit Oak implementation of Lucene.**


Jackrabbit Oak Lucene is a search system, or functionality implemented as part of the AEM's JCR repository to "mark" data from the repository that should be indexed and searched. There are many rules that could be set up and can satisfy all clients’ needs except the following two:
* Searching external data - external data should be first saved to the repository to be searched which is often not efficient and scalable.
* Scalability - since it can search only data that is saved in the repository, it is not possible to search for external data which is often required by a client.


More details on Jackrabbit Oak Lucene are available in this [post](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Jackrabbit-Oak-Lucene----AEM).

Two problems mentioned above are solvable by using one the technologies from the following section.

## Apache Solr vs. Elasticsearch
These are both infrastructures that rely on Apache Lucene. They are similar since they are both using Lucene, but there are some differences to be compared.

<p align="center">
  <img width="713" height="252" alt="Apache Solr vs. Elasticsearch" src="https://logz.io/wp-content/uploads/2016/09/soir-versus-elasticsearch-1-1024x372.jpg">
</p>
<p align="center">Apache Solr vs. Elasticsearch</p>


> **Note that this research is based on using the search engines with Adobe Experience Manager and We Retail application, so it might not be the case for every other business case. Also, please take notice of the versions of used technologies mentioned in the [Introduction section](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Apache-Lucene-vs.-Apache-Solr-vs.-Elasticsearch#introduction), because both Apache Solr and Elasticsearch tend to improve their functionalities pretty often.**

For this purpose, there is a great article on top 10 criteria for evaluating search engines made by SEARCH TECHNOLOGIES - part of ACCENTURE. Every criterion is going to be mentioned and explained in relation with the research made in this project.


### 1. Core Technology
> * What’s the base programming technology?
> * Is it open source or proprietary?
> * What are the total licensing costs?
> * What are the skill sets needed?

Apache Solr and Elasticsearch are both written in Java and based on Apache Lucene. They are both open source projects. Skills needed are basic programming skills, because they can be implemented in almost all programming languages. Documentation is pretty detailed and there are a lot of examples available.

They both offer free trial, but enterprise use is defined by the price models which are developed based on user needs and implementation specifications.

**However, for me personally, Elasticsearch has better documentation and works on higher abstraction level with its High-Level-Rest-Java client. Also, it has documentation available in both Java or CURL, while for Apache Solr it is mostly written only for CURL.**

### 2. Scalability
> Consider the following factors to see whether it would be relatively easy or more complex to scale your search engine:
> * Number of data sources
> * Number of records
> * Number of updates

Scalability is what search engines are made for. Both compared search engines are very good with managing scalability.

In Solr, maximum number of documents per one index is 2 billion.  There are no other restrictions, but performance is significantly lower when unusual number of documents/fields are indexed. This could be avoided with proper use of indexes, documents fields and configuration files. I.e. dynamic fields are usually sign of a bad configuration in Solr. It is hard to reach limits on production app.

In Elasticsearch, borders are set in configuration files. The number of documents per one shard is 2 billion, but it is always recommended to use lower number of fields inside of one document, and larger number of documents. Maximum number of fields is defined inside of the configuration files. There are methods that can improve retrieving large number of documents like Scroll API.

<p align="center">
  <img width="713" height="402" alt="Scalability" src="http://merger.com/wp-content/uploads/2015/07/Increasing-Arrow-and-Bars-iStock-117247268.jpg">
</p>
<p align="center">Scalability</p>

**Since scalability is in correlation with speed, I will show you the difference in speed while searching terms with both search engines compared.** When using Solr or Elasticsearch for production purposes, it is always important to set results border. I.e. get only ~30 results by one request because getting billion of them will slow down the entire search. It is easier to send new request for every 30 results because user will rarely use any results that are not in the top 10. If user is using results lower in the list, then sorting mechanism or index configurations are not configured well enough.


> 16.12.2019 12:37:23.844 *INFO* [0:0:0:0:0:0:0:1 [1576496243629] GET /content/we-retail/language-masters/en/products.mysearchresults.json/_jcr_content/root/header/search HTTP/1.1] we.retail.core.servlets.SearchServlet **Solr - Getting 1000 items from index time: 211**


> 16.12.2019 12:37:42.099 *INFO* [0:0:0:0:0:0:0:1 [1576496261943] GET /content/we-retail/language-masters/en/products.mysearchresults.json/_jcr_content/root/header/search HTTP/1.1] we.retail.core.servlets.SearchServlet **Elasticsearch - Getting 1000 items from index time: 154**

Second time I've attempted to do the same:

> 16.12.2019 12:40:16.435 *INFO* [0:0:0:0:0:0:0:1 [1576496416269] GET /content/we-retail/language-masters/en/products.mysearchresults.json/_jcr_content/root/header/search HTTP/1.1] we.retail.core.servlets.SearchServlet **Solr - Getting 1000 items from index time: 165**


> 16.12.2019 12:39:44.241 *INFO* [0:0:0:0:0:0:0:1 [1576496384165] GET /content/we-retail/language-masters/en/products.mysearchresults.json/_jcr_content/root/header/search HTTP/1.1] we.retail.core.servlets.SearchServlet **Elasticsearch - Getting 1000 items from index time: 74**

**We can see that Elasticsearch is slightly faster in this particular business case.**
**This is only the time needed to get results from the index. Of course, both Apache Solr and Elasticsearch function on Apache Lucene, so the difference of these results is mainly in different configurations.**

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

In this case Adobe Experience Manager was used successfully.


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

It is possible to create a unique data taxonomy but that always depends on the business case. For the We Retail application one page represented one document while its properties were represented as a field of inside that document. The same was done with Assets (images). This is possible by using _Solr_ and _Elasticsearch_ as well.

Both Solr and Elasticsearch support entity recognition in text. In Elasticsearch it is done by _Annotated Text Plugin_.

There are options of introducing special rules based on machine learning analysis in both search engines.

**While elasticsearch is easier to get started with due to better documentation, higher abstraction level of its API, it is also possible to set many configuration options inside the Java code, without a need to edit configuration (.yaml) files. In Solr it is different, but once you set your .xml configuration files properly, you are ready to perform many search options with minimum room for making mistakes.**

### 5. Indexing
> Some aspects of an indexing task include:
> * Speed of indexing – this is a most commonly evaluated component of indexing. Faster indexing speed allows for greater efficiency, especially if you’re indexing data from social media (ex. millions of tweets per second) or other massive data sources.
> * Indexing latency – this is the time between indexing and when the content can actually be returned in search results.
> * Dynamic fields – some search engines require pre-defined fields before indexing while others can automatically define fields during indexing. With the latter, you won’t need to re-index everything
> as new fields are added; only new fields need to be added for re-indexing.

Latency primarily depends on configuration files, ways of implementation and physical memory. In Elasticsearch this is usually problem of not using _BulkIndexRequest_ class, but _IndexRequest_ class instead.

In _Solr_, dynamic fields can be set in configuration file, while in _Elasticsearch_ it is OOTB functionality.

<p align="center">
  <img width="613" height="302" alt="Indexing" src="https://www.docsvault.com/wordpress/wp-content/uploads/2017/01/document-indexing-400x266.jpg">
</p>
<p align="center">Indexing</p>

Time required for indexing in this case was the following:

> 16.12.2019 13:40:59.575 *INFO* [0:0:0:0:0:0:0:1 [1576500052006] GET /content/we-retail/language-masters/en/products.indexSolrPages.json/_jcr_content/root/header/search HTTP/1.1] we.retail.core.servlets.SolrIndexingServlet **Solr - Indexing ~1000 items takes: 7399**

> 16.12.2019 13:41:44.143 *INFO* [0:0:0:0:0:0:0:1 [1576500102131] GET /content/we-retail/language-masters/en/products.indexElasticsearchPages.json/_jcr_content/root/header/search HTTP/1.1] we.retail.core.servlets.ElasticsearchServlet **Elasticsearch - Indexing ~1000 items takes: 1031**

Difference here is significant considering only ~1000 documents are indexed. But again, this cannot prove anything since configurations and code implementations are different. When working with Elasticsearch we've used approach with indexing content in JSON format, while in the Solr case, we've created new object for every document and then index objects one by one. Tis is main difference in these results.

**Index creation and manipulation is satisfying for given use case in both search engines.**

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


Query speed in already mentioned in the Scalability section. Boolean search was used in Elasticsearch and it is pretty intuitive to work with querying. It is simple system to write more complex queries and combine them. Both search engines support wildcards which are used for partial term queries i.e. "*irt" when searching for "shirt".

Fields were searched, but only documents were returned in results since it is natural for AEM nodes.  Synonyms, stemming, lemming, range searches etc are all supported, but not used widely in this business case.

**All of above functionalities are expected of a search engine to be able to handle, and they are all possible to implement in both Apache Solr and Elasticsearch.**

### 7. Search Relevancy
> Your search engine should be able to seamlessly support the relevancy tuning tasks below.
> * Relevancy boosting – prioritizing search results based on specific criteria.
> * Engine scoring – this uses predictive analytics and sophisticated algorithms for calculating search accuracy metrics, which are helpful for comparing and improving search engine performance over time. Watch a live discussion and demo here.
> * Tunability – often open source search engines allow for more flexibility, making it easier to configure relevancy algorithms for your specific business or industry.

**There is huge amount of freedom to manipulate with relevancy that is based on Boolean and Vector-Space model (tf-idf algorithm). Both search engines offer search logs for analysis as well. No huge difference is noticed since both are based on Lucene relevancy system.**

### 8. Security

> In many organizations, the most sensitive documents are kept in repositories with particularly complex security regimes. Make sure the following capabilities are built-in or can be integrated seamlessly with your search engine.
> * Authentication / SSO (Single Sign On)
> * Authorization
> * Document-level security
> * Field-level security
> * Third-party security trimming APIs

For _Solr_ authentication is defined in _security.json_ file or with _Basic Authentication API_. Username and password are sent in a plain text so you should make sure to secure _SSL_. With _Elasticsearch_ authentication is defined in _elasticsearch.yaml_ file under x_pack.security.authc.realms_ section.


<p align="center">
  <img width="513" height="202" alt="Security" src="https://www.smsam.net/wp-content/uploads/2019/08/Cybersecurity.jpg">
</p>
<p align="center">Security</p>

Both search engines support existing authentication mechanisms like _LDAP_ (without support for sub-groups), _PKI, Active Directory, Kerberos_ etc...

_Apache Solr_ supports only rule-based authentication while _Elasticsearch_ supports both _rule-based_ and _attribute-based_ authentication.

### 9. User Interface
There is no OOTB user interface for Apache Solr and Elasticsearch.

### 10. Administration, Monitoring & Maintenance
Apache Solr has free administration interface, which is very detailed, intuitive and reliable, while Elasticsearch has the same, but it is free only for trail period of 14 days.


<p align="right"><a href="https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki">Apache Lucene vs. Apache Solr vs. Elasticsearch -></a></p>

***

# Would you like to know more?
This is the first part of the multi-part tutorial on this subject. This part keeps abstraction on high level, so no technical knowledge is needed. This is not the case for other parts of tutorial which follows:
* [Apache Lucene vs. Apache Solr vs. Elasticsearch](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki)
* [Apache Lucene](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Apache-Lucene)
* [Jackrabbit Oak Lucene](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Jackrabbit-Oak-Lucene----AEM)
* [Apache Solr](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Apache-Solr)
* [Elasticsearch](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Elasticsearch)

Also, more practical details of this research are in the **_search-engines-comparison-on-we-retail_** project which is made from a pure curiosity of how systems are today able to handle so much data and recognize valuable information so fast and with such reliability. This is part of my Master's Thesis on Faculty of Organization and Informatics - Varaždin, Croatia.

[Master's Thesis - Implementing Search Engines in Adobe Experience Manager](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/Tadija%20Malic%20-%20Integracija%20sustava%20pretra%C5%BEivanja%20i%20Adobe%20Experience%20Managera.pdf) is available in Croatian language under the root of this project.

Feel free to contribute to this open source project or contact me regarding any discussions and constructive critics on this or any other technical topics on one of the following profiles:

* [Tadija Malic - Linkedin](https://www.linkedin.com/in/tadijamalic/)
* [Tadija Malic - GitHub](https://github.com/tadijam64)
