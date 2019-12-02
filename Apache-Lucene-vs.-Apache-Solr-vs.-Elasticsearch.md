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

![bigdata-01](https://user-images.githubusercontent.com/21061194/69919099-931d7100-1479-11ea-9e0d-e41a5a5c8d38.png)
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

For this purpose, there is a great article on top 10 criteria for evaluating search engines made by SEARCH TECHNOLOGIES - part of ACCENTURE. Every one of them is going to be mentioned and explained in relation with research made in this project.

1. Core Technology

2. Scalability

3. Connectors

4. Content Processing

5. Indexing

6. Query Functionality

7. Search Relevancy

8. Security

9. User Interface

10. Administration, Monitoring & Maintenance

Detailed implementation of all search engines is available here:
TODO


