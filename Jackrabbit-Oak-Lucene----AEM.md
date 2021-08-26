<p align="center">
  <img width="600" height="300" alt = "Apache Jackrabbit Oak" src="https://jackrabbit.apache.org/jcr/images/logos/jlogo.gif">
</p>
<p align="center">Apache Jackrabbit Oak Logo</p>

_Oak_ has its own implementation of _Apache Lucene_. In this post, **I'm going to show you how to work with _Lucene_ from _AEM_ on the example of _We Retail_ project**. We are going to create new properties on pages and assets, give them some random values and then save them to index, apply specific rules they require and search for them. After reading this, you should be ready to create fast, reliable, and secure search implementation in _AEM_. Full documentation of _Jackrabbit Oak Lucene_ is available here: https://jackrabbit.apache.org/oak/docs/query/lucene.html

## Implementation plan
The implementation idea behind this post is to explain how to create functionality for users to search for pages that represent products, sites, blogs, etc... Also, content authors in _AEM_ are often searching for assets to edit them. We should make that possible. Another use case that might be useful is search for pages and assets by tags. The last functionality would be to implement all of the above aggregated in one search.

> Note: We Retail project has many assets, but they are all images. An asset can also be a document or some other type of data. In this blog, only images search will be provided, but it works the same for every other type of asset.

This is what we want to achieve:
<p align="center">
<img width="900" height="350" alt="We Retail - Search component" src="https://user-images.githubusercontent.com/21061194/69995878-32616780-1551-11ea-8176-c90dd4a39caa.png">
</p>
<p align="center">Search component</p>


By selecting one of the products from the results, we are redirected to the page of product details:


<p align="center">
<img width="900" height="450" alt="Product page" src="https://user-images.githubusercontent.com/21061194/69996605-b1a36b00-1552-11ea-8c0e-72ec8d91abea.png">
</p>
<p align="center">Product page</p>

**Search component is updated with the option for a user to choose a search engine to execute the query with the given term.** Options are:

* _Lucene_ (OOTB AEM Lucene Oak)
* _Apache Solr_
* _Elasticsearch_


**User can choose to search different types of content.** Options are:

* Pages (all nodes with _cq:Page_ type - i.e. products)
* Assets (all nodes with _dam:Asset_ type - i.e pictures of products for content authors to edit)
* All content (pages and assets combined in results)
* By tag (look for all pages and assets with the tag that matches the given term)

Since we are going to search for both pages and images, we want to be able to get search results by typing only part of the title, or only part of any attribute it has.

I.e. we want to get the product "Expedition Tech Long-Sleeved Shirt", by typing only "Tech" or "Shirt".

## Creating new properties for pages and assets

To make our job more difficult, let's add a couple of properties to pages and assets. This way we are going to add additional fields inside one document to be searched.

**To add properties to pages, it is necessary to find the _cq:dialog_ file of the base page and add properties there so they are available on all pages.**

Base page can be found under `apps/weretail/components/structure/page/_cq_dialog/.content.xml`

To add _Search engines_ tab to every page property add the following code to your content.xml file with the path written above:


<p align="center">
<img width="601" height="653" alt="New properties on pages" src="https://user-images.githubusercontent.com/21061194/70219010-63ee5480-1744-11ea-8be4-e4e655920f0b.png">
</p>
<p align="center">Adding new properties on all pages</p>


You can notice that I've added three properties of different types, just to see how Oak indexing and searching will handle different data types. An important property is "searchPageDescription" because it will contain a large amount of text as its value.

**Now it's time to add new properties to assets as well. It is usually done by editing metadata schema directly in AEM.**

On AEM server go to the "_Tools/Assets/Metadata Schema_" and edit the "_default_" schema. I have added following three properties to the "_Advanced_" tab.
<p align="center">
<img width="393" height="609" alt="New properties on assets" src="https://user-images.githubusercontent.com/21061194/70220392-cd6f6280-1746-11ea-9e38-6b597caa77f5.png">
</p>
<p align="center">Adding new properties on all assets</p>


You can add a random value to the fields for now. Changes that we've made can be seen in the CRXDE on the following path:
`/conf/global/settings/dam/adminui-extension/metadataschema/default/items/tabs/items/tab2/items/col3/items`.

**To prevent AEM from overriding new properties with every start of the instance, this change should be pulled to our codebase. It can be done by creating a package in the package manager and importing it manually to our repository, but when using IntelliJ IDE there is an easier way. We can use _IntelliVault_ plugin to automatically pull all changes from the CRXDE to our codebase.**

Details on how to install and set up _IntelliVault_ can be found [here](https://plugins.jetbrains.com/plugin/7328-intellivault) (don't forget to set your server data in the settings of the plugin). It takes only a couple of minutes to set everything up and pull your code.

To pull our code, do a right click on the `conf/global/settings/dam/adminui-extension/metadataschema/default/` (if you don't have this file structure, just create it manually), and then click the following:

<p align="center">
<img width="584" height="431" alt="Pull changes from CRXDE with IntelliVault" src="https://user-images.githubusercontent.com/21061194/70221210-3efbe080-1748-11ea-8e15-28b90ac62943.png">
</p>
<p align="center">Pulling the changes from CRXDE with IntelliVault</p>

This should pull all the changes to our codebase. If there are some errors, it's probably because _IntelliVault_ settings inside of IntelliJ are not set properly.

**There is one last step to make sure our changes won't be overwritten on every project build. It is setting our newly added files to the filter.xml file of the “ui.content” module.**

Go to the `.../ui.content/src/main/content/META-INF/vault/filter.xml` and add the following filter:

`<filter root="/conf/global/settings/dam/adminui-extension/metadataschema/default" mode="merge" />`

This will merge everything from the given path with the changes found in CRXDE. Now we are done with adding new properties on pages and assets. 

***

**The next step would be adding values to our new properties**. Since there are already ~ 800 pages and assets, it would require much effort to add them manually. We don't have our indexes properly set up for this project yet so the only way to do this quickly and without much consequences is by creating a Groovy script. Why?

**Groovy scripts can easily iterate through already created nodes without querying them which is hard to do inside of AEM. There is an AEM support for running Groovy scripts which can be installed and run directly on the server.**

To install and use Groovy scripts in AEM, go to the following URL:

https://github.com/icfnext/aem-groovy-console

After successfully installing Groovy on the AEM instance, let's run the following two scripts which will iterate through all the pages and assets we have in the project and add different values to them:
* [Adding random values to page properties](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/core/src/resources/groovyScripts/pagesUpdate.groovy)
* [Adding random value to asset properties](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/core/src/resources/groovyScripts/assetUpdate.groovy)

You can notice that Groovy syntax is very similar to Java with a couple of AEM methods added. **There are also a couple of similar values added to all the pages and assets. The reason the values are similar is that we want to make it harder for a search engines to provide us with the "right" info we were looking for. This way will make us invest additional time configuring indexes properly and to the details or otherwise the user won't get the results he is looking for.**

***
## Indexing data from the CRXDE
Now when our fresh data is ready, we want to index it so it can be searched through quickly. Indexing in AEM is done inside of CRXDE repository. There are two index types that are going to be shown here - Property Index and Lucene Index.

### Property Index
Per Oak's documentation, **property index is useful whenever there is a query with a property constraint that is not full text**. You can read more about it [here](https://jackrabbit.apache.org/oak/docs/query/property-index.html). Implementation of this type of index is pretty simple. It is necessary to create an index under “oak:index” node and set its type to _oak:QueryIndexDefinition_.

Here are properties set for the Property node we've added:

<p align="center">
<img width="494" height="221" alt="Property Index" src="https://user-images.githubusercontent.com/21061194/70223861-9308c400-174c-11ea-91e2-32cbad036d3d.png">
</p>
<p align="center">Property Index for tags</p>

This property is created as an example of a property index and it will serve us to search for tags. This is declared by setting the following property:
`declaringNodeTypes: cq:tags`

Other important properties to notice from the previous image are "type" and "unique" whose names speak for themselves.

> To completely understand the meaning of indexing and specifically this index, it is necessary to stay on this post until its end.

Now we are going to create a couple of Lucene Indexes in order to search for all pages and assets.
### Lucene Index
First, we are going to create a _LuceneBackupIndex_. Why is it called backup? **Because before using any index, Lucene calculates the cost of using it. This is important for us because we don't want to create large indexes with a high costs that will not be used at the end because there are the ones with the lower cost. That is why we will create specific indexes for searching pages and for searching assets.** However, we will still create one index that serves for indexing both pages and assets together - _LuceneBackupIndex_. This index will have a higher cost and will not be used in regular situations, except when there is some problem with _LucenePageIndex_ or _LuceneAssetIndex_.

**This index will be as well created under the “oak:index” node and its type will be _oak:QueryIndexDefinition_. After creating the index, we should set some basic properties to be able to save it.**

<p align="center">
<img width="494" height="221" alt="LuceneBackupIndex" src="https://user-images.githubusercontent.com/21061194/70251942-c6654600-1780-11ea-8ebe-18053a2d1384.png">
</p>
<p align="center">LuceneBackupIndex</p>

* async - set to the value async -> this is what sends the index update process to a background thread
* compatVersion - by default Oak uses older Lucene index implementation which does not support property restrictions, index time aggregation etc. To make use of this feature set it to 2.
* excludedPaths - List of paths that should be excluded from indexing. In these cases, these are system paths and replication paths (always make sure to restrict paths where already indexed data will be indexed first. Whenever you have 2 paths with the same data on them, always restrict one of them to make the index faster).
* reindex - this can be set to true/false for manual reindexing.
* reindexCount - number of times manual reindexing is done (this is a lot for this project since we are experimenting with different index settings. Usually only asynchronous indexing will be enough).
* type - Required and should always be _Lucene_. We already showed how to create a property index, but all that can be done with a property index can also be done by using a _Lucene_ index type.

**After setting properties, two descendant nodes should be created.**

* aggregates - sometimes it is useful to include the contents of descendant nodes into a single node to easier search on content that is scattered across multiple nodes.
This will be clearer after seeing the following example.
* indexRules - while indexing any node the indexer would look up for applicable indexRule for that node based on its primaryType. If a direct match is found, then that rule would be used otherwise it would look for the rule for any of the parent types. The rules are looked up in the order of their entry under the indexRules node.


<p align="center">
<img width="418" height="300" alt="Aggregations" src="https://user-images.githubusercontent.com/21061194/70382023-3d533800-1955-11ea-9f59-ec8960df317a.png">
</p>
<p align="center">LuceneBackupIndex Aggregations</p>

From the previous picture it can be seen how I've made aggregation for all nodes of type _nt:file_ (and it's every subtype) and _dam:Assets_. Showed example does the magic of considering the main node and its descendant node named "jcr:content" the same while indexing them.


<p align="center">
<img width="972" height="326" alt="Page node" src="https://user-images.githubusercontent.com/21061194/70382012-18f75b80-1955-11ea-823f-22372db683de.png">
</p>
<p align="center">Example of the page node: Experiences</p>

**In this example, we want to index new fields we have added: "manualCreationDate", "pageImportanceRank" and "searchDescription". All of these fields are added to the "jcr:created" node which is the descendant node of the experience node. Experience node contains some basic info about this page, but for indexing this is usually not enough. This is a use case where it is great to have the ability to aggregate two nodes this easily.**

IndexingRules adds us an ability to set a different rule on specific properties of a node. Rules are set by specifying property with a descendant node of the indexRule node. All rules are then set inside of that node. Example:

<p align="center">
<img width="258" height="392" alt="IndexRules" src="https://user-images.githubusercontent.com/21061194/70382126-cf0f7500-1956-11ea-83a3-1a61823c5da0.png">
</p>
<p align="center">IndexRules</p>

It can be seen how there are many special rules applied for indexing. We will have a focus on the new fields we've created and apply some rules on indexing them.

<p align="center">
<img width="682" height="154" alt="pageDescription" src="https://user-images.githubusercontent.com/21061194/70382206-73de8200-1958-11ea-8f8f-276906bae876.png">
</p>
<p align="center">pageDescription indexing rules</p>

<p align="center">
<img width="682" height="154" alt="pageImportanceRank" src="https://user-images.githubusercontent.com/21061194/70382221-abe5c500-1958-11ea-8ce7-e725e54da1d7.png">
</p>
<p align="center">pageImportanceRank indexing rules</p>

<p align="center">
<img width="682" height="154" alt="manualCreationDate" src="https://user-images.githubusercontent.com/21061194/70382232-e0598100-1958-11ea-97b7-cf00ec24bdeb.png">
</p>
<p align="center">manualCreationDate indexing rules</p>

Now we have defined the type for indexing for all of newly added properties. Another important rule is _nodeScopeIndex_ which when set to "_true_" means that this property should be enabled for the full-text search. _propertyIndex_ set to "_true_" means the index for this property is used for equality conditions, ordering, and is not null conditions. We've also added the ability to these properties to be used for search suggestion.

**With this we are finished with creating our LuceneBackupIndex. This index and two more specific ones - LuceneIndex and LuceneAssetsIndex can be [here](https://github.com/tadijam64/search-engines-comparison-on-we-retail/tree/master/ui.content/src/main/content/jcr_root/_oak_index).**

***


## Lucene Search
To check if indexes are set correctly and all queries search the index they should, there is a great tool in AEM called **Query Performance**. It can be found under _Tools/Diagnosis/_. This way you can execute queries even before implementing search functionality.

Our pageDescription field has the random value "_Lorem ipsum dolor ..._", so we will try to search for "**_ipsum_**" term to get all the pages in the search results.

Inside of Query Performance, go to "Explain Query" tab and execute the following query:
`/jcr:root/content/we-retail/language-masters/en//element(*, cq:Page)[(jcr:contains(., '*ipsum*'))]	`
* Language: XPath
* Include Execution Time
* Include Node Count

<p align="center">
<img width="258" height="366" alt="Explain Query" src="https://user-images.githubusercontent.com/21061194/70393053-87382e80-19e6-11ea-95cc-5a524021a9f3.png">
</p>
<p align="center">Explain Query for searching pages</p>

It can be seen how to correct index is used since with this query we wanted to search nodes of type "cq:Page". It can also be seen that there are different 125 pages in this project and that the total time for query execution and return of results is 19s.

**How did AEM know which index it should use? We've already talked about that, but the Query Performance tool explained it in more detail under the "Logs" section:**

```
"XPath > SQL2: explain select [jcr:path], [jcr:score], * from [cq:Page] as a where contains(*, '*ipsum*') and isdescendantnode(a, '/content/we-retail/language-masters/en') /* xpath: /jcr:root/content/we-retail/language-masters/en//element(*, cq:Page)[(jcr:contains(., '*ipsum*'))] */\n"
```

As it is mentioned earlier, queries are first translated to the SQL syntax and then executed.

```
"**cost for** [/oak:index/**LuceneIndex**] of type (lucene-property) with plan [lucene:LuceneIndex(/oak:index/LuceneIndex) full:jcr:content/cq:tags:*ipsum*^2.0 :fulltext:*ipsum* ft:(\"*ipsum*\")] is **1628.00**\n",
            "**cost for** [/oak:index/**LuceneBackupIndex**] of type (lucene-property) with plan [lucene:LuceneBackupIndex(/oak:index/LuceneBackupIndex) full:jcr:content/metadata/cq:tags:*ipsum*^2.0 full:jcr:content/cq:tags:*ipsum*^2.0 :fulltext:*ipsum* ft:(\"*ipsum*\")] is **140735.00**\n",
            "**cost for lucene-property**[/oak:index/LuceneIndex] is **1628.0**\n",
            "**cost for aggregate lucene is Infinity**\n",
            "**cost for solr is Infinity**\n",
            "**cost for traverse is Infinity**\n",
```

After that cost for executing the query with every index is calculated and it can be seen how the lowest cost of getting results of the query is with LuceneIndex because it contains only "nt:Page" nodes. In other words, this index is specialized to deal with queries for pages, while for example LuceneBackupIndex can be used for queries looking for pages and assets as well, so its cost is higher.

Note: try the following queries as well and see if you are satisfied with choose of the index used to retrieve the results.

`/jcr:root/content/we-retail/language-masters/en//element(*, dam:Asset)[(jcr:contains(., '*ipsum*'))]	`
`(/jcr:root/content/we-retail/language-masters/en//element(*, cq:Page)[(jcr:contains(., '*ipsum*'))] | /jcr:root/content/dam/we-retail//element(*, dam:Asset)[(jcr:contains(., '*ipsum*'))])	`


**Now it's time to implement the search functionality.**

The whole frontend part of the search component can be found [here](https://github.com/tadijam64/search-engines-comparison-on-we-retail/tree/master/ui.apps/src/main/content/jcr_root/apps/weretail/components/structure/search). This post has a focus on the backend part of implementing search functionality. With every writing of terms, a request to the SearchServlet is going to be called. **Full implementation of search servlet can be found [here](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/core/src/main/java/we/retail/core/servlets/SearchServlet.java).** Every method has Java docs written so it is easily understandable. However, the main concepts of performing a search in AEM will be explained here.

**As there are many options of performing a search in this project, we have to decide which one to use by reading the users choose from the options bar.**

<p align="center">
<img width="1000" height="570" alt="Search Servlet" src="https://user-images.githubusercontent.com/21061194/70393831-d2563f80-19ee-11ea-8230-d253f7010cf8.png">
</p>
<p align="center">Search Servlet - search method choice</p>

For Lucene search, the "getLuceneResults method is called with parameters representing the current page from which search is executed, request, and resource of the search component.

Here is how search is executed using Predicates.

<p align="center">
<img width="1000" height="570" alt="Search Servlet" src="https://user-images.githubusercontent.com/21061194/70394498-f2d5c800-19f5-11ea-8239-7bf440504858.png">
</p>
<p align="center">Search Servlet - get Lucene search results</p>

1. get term from the user's input and check its length.
2. set query predicates to define what type of results we want to achieve (for example, put "*" wildcard before and after a given term to return results where the term is only part of the result):
```java
/**
     * This method set query predicates to search pages, assets, all content or tags
     * @param request
     * @param predicatesMap
     * @param fulltext
     * @param searchRootPagePath
     */
    public static void setQueryPredicates(SlingHttpServletRequest request, Map<String, String> predicatesMap, String fulltext, String searchRootPagePath)
    {
        predicatesMap.put(PREDICATE_FULLTEXT, "*" + fulltext + "*");
        String searchContentType = request.getParameter(PROP_SEARCH_CONTENT_TYPE);

        if (searchContentType.equalsIgnoreCase(PROP_SEARCH_ASSETS))
        {
            addQueryConditions(predicatesMap, PROP_SEARCH_ROOT_ASSETS, NT_DAM_ASSET);
        }
        else if (searchContentType.equalsIgnoreCase(PROP_SEARCH_PAGES))
        {
            addQueryConditions(predicatesMap, searchRootPagePath, NT_PAGE);
        }
        else
        {
            if (searchContentType.equalsIgnoreCase(PROP_SEARCH_TAGS))
            {
                addTagQueryConditions(request, predicatesMap);
            }

            prepareAllContentQuery(searchRootPagePath, predicatesMap);
        }
    }


```
3. Execute query with its predicates and get results (hits)
4. Add hits to resultItems which will represent the data displayed on the user’s interface.

**This was the last step in reproducing search functionality using Oak Lucene. More details are available inside of [the GitHub repository](https://github.com/tadijam64/search-engines-comparison-on-we-retail).**

<p align="right"><a href="https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Apache-Solr">Apache Solr -></a></p>


***

Keywords: search, Lucene, Apache, Oak, index, analyzers, documents, fields, data, AEM, rules, aggregations

***





# Would you like to know more?
This is the third part of the multi-part tutorial on this subject. Other parts are the following:

* [Apache Lucene vs. Apache Solr vs. Elasticsearch](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki)
* [Apache Lucene](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Apache-Lucene)
* [Apache Solr](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Apache-Solr)
* [Elasticsearch](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Elasticsearch)
* [Research Results](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Research-Results)

Also, more practical details of this research can be found in the **_search-engines-comparison-on-we-retail_** project which is made from a pure curiosity of how systems are today able to handle so much data and recognize valuable information so fast and with such reliability. This is part of my Master's Thesis on Faculty of Organization and Informatics - Varaždin, Croatia.

[Master's Thesis - Implementing Search Engines in Adobe Experience Manager](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/Tadija%20Malic%20-%20Integracija%20sustava%20pretra%C5%BEivanja%20i%20Adobe%20Experience%20Managera.pdf) is available in the Croatian language under the root of this project.

Feel free to contribute to this open-source project or contact me regarding any discussions and constructive critics on this or any other technical topics on one of the following profiles:

* [Tadija Malic - Linkedin](https://www.linkedin.com/in/tadijamalic/)
* [Tadija Malic - GitHub](https://github.com/tadijam64)


