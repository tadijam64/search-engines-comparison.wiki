<p align="center">
  <img width="513" height="202" alt = "Apache Lucene" src="https://lucene.apache.org/theme/images/lucene/tlp/mantle-community.png">
</p>
<p align="center">Apache Lucene Logo</p>

This post offers more about how _Lucene_ operates on theoretical level which is very important to understand because both _Apache Solr_ and _Elasticsearch_ are based on _Lucene_ indexing model.

_Apache Lucene_ functions on the following model:

**Retrieve data   ->   Add data to index   ->   Search data**

***

### Retrieving data
Retrieving data is a mechanism which is happening "outside of" Lucene, but it is crucial for its proper functioning. Sometimes data is imported from many different sources so **it is necessary to convert all of the data to the same format** so that index can treat it the same. One index can hold only one data format which is represented in its documents and fields.

> Important: _Lucene_ can have many indexes. Every index has many documents. Every document has many fields. Every field can have many different attributes.

Example of data that can be retrieved:
* Web
* XML
* TXT
* JSON
* PDF

***

### Indexing data
Adding data to the index is called indexing. Apache Lucene uses mechanism called **inverted index** to index given data. This is core concept of understanding Lucene indexing. It is going to be explained through an example of the following three sentences:

1. Lucene
2. Lucene and Solr
3. Solr extends Lucene

Every sentence represents one document, and they are all saved to one index. This index is inverted one, has flat architecture, and it looks like this:

<p align="center">
<img width="200" height="200" alt="Screenshot 2019-12-03 at 10 04 47" src="https://user-images.githubusercontent.com/21061194/70036094-599d5080-15b4-11ea-82a5-b092913b7153.png"></p>

<p align="center">Source: Lucene 4 Cookbook - Edwood Ng, 2015.</p>


**Words in index are sorted alphabetically so it is easy to find them, and other column shows in which index this specific word (term) can be found.**

To fasten way of searching even more, every word is converted to token on which different filters and analyzers are used.

I.e. for the following sentence: **„Lucene is an information library written in Java“**

The following tokens are going to be created: **{Lucene}, {is}, {an}, {information}, {library}, {written}, {in}, {Java}**.

If we then decide to use some analyzers on the following sentence, the following will happen:

Original sentence to be indexed:
> „Lucene is mainly used for information retrieval and you can read more about it at lucene.apache.org.“

Whitespace Analyzer:

> [Lucene] [is] [mainly] [used] [for] [information] [retrieval] [and] [you] [can] [read] [more] [about] [it] [at] [lucene.apache.org.]

Simple Analyzer:

> [lucene] [is] [mainly] [used] [for] [information] [retrieval] [and] [you] [can] [read] [more] [about] [it] [at] [lucene] [apache] [org]

Stop Analyzer:

> [lucene] [mainly] [used] [information] [retrieval] [you] [can] [read] [more] [about] [lucene] [apache] [org]

Standard Analyzer:

> [lucene] [mainly] [used] [information] [retrieval] [you] [can] [read] [more] [about] [lucene.apache.org]

Snowball Analyzer:

> [lucen] [is] [main] [use] [for] [inform] [retriev] [and] [you] [can] [read] [more] [about] [it] [at] [lucene.apache.org]

Many different analyzer classes apply different rules which can be seen above. It is important to choose correct analyzer according to the structure of data you are indexing.

**Another important thing is to be aware that analyzers are used not only on indexing time, but also on the query time.**


***

### Searching data
To search data from index, QueryParser class is used. QueryParser converts text to QueryObject by casting given string to token and applying analyzers on it. Then QueryObject is used to search matching documents in index.

**Search results mainly depends on index and query configuration.** For the term that user types, it first uses Boolean model to separate documents that match given term from the ones that doesn't.

After that, it is necessary to sort results that match given term. That is done using Vector-Space Model which is based on **term frequency - inverse document frequency** (tf-idf) algorithm. To keep this documents on high abstraction level, let's not go too deep into explaining this algorithm. The most important thing to remember is that results in Lucene are by default sorted in a way that top search result is the one that matches one document the most times in relation with its matching with other documents in index. This can be confusing so to explain it better:

If term "a" matches the document "A" on two different places inside of that document, and it does not match any other document in the index, its score will be the highest.

If it matches some other documents as well, it will then be considered in which of these documents given "term" appeared more times.

The lower its appearance is in other documents (or whole index), it will have higher score.




**After reading this, you are ready to dive deeper into practical work on implementing Jackrabbit Oak Lucene, Apache Solr and Elasticsearch.**

<p align="right"><a href="https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Jackrabbit-Oak-Lucene----AEM">Jackrabbit Oak Lucene -></a></p>


***

Key words: search, Lucene, Apache, inverted index, analyzers, documents, fields, data, AEM


***


# Would you like to know more?
This is the second part of the multi-part tutorial on this subject. Other parts are the following:

* [Apache Lucene vs. Apache Solr vs. Elasticsearch](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki)
* [Jackrabbit Oak Lucene](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Jackrabbit-Oak-Lucene----AEM)
* [Apache Solr](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Apache-Solr)
* [Elasticsearch](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Elasticsearch)
* [Research Results](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Research-Results)

Also, more practical details of this research are in the **_search-engines-comparison-on-we-retail_** project which is made from a pure curiosity of how systems are today able to handle so much data and recognize valuable information so fast and with such reliability. This is part of my Master's Thesis on Faculty of Organization and Informatics - Varaždin, Croatia.

[Master's Thesis - Implementing Search Engines in Adobe Experience Manager](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/Tadija%20Malic%20-%20Integracija%20sustava%20pretra%C5%BEivanja%20i%20Adobe%20Experience%20Managera.pdf) is available in Croatian language under the root of this project.

Feel free to contribute to this open source project or contact me regarding any discussions and constructive critics on this or any other technical topics on one of the following profiles:

* [Tadija Malic - Linkedin](https://www.linkedin.com/in/tadijamalic/)
* [Tadija Malic - GitHub](https://github.com/tadijam64)




