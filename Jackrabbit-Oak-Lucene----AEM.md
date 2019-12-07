<p align="center">
  <img width="300" height="300" src="https://jackrabbit.apache.org/oak/oak_logo.png">
</p>
<p align="center">Apache Jackrabbit Oak Logo</p>

_Oak_ has its own implementation of _Apache Lucene_. In this post, **I'm going to show you how to work with _Lucene_ from _AEM_ on example of _We Retail_ project**. We are going to create new properties on pages and assets, give them some random values and then save them to index, apply specific rules they require and search for them. After reading this, you should be ready to create fast, reliable and secure search implementation in _AEM_. Full documentation of _Jackrabbit Oak Lucene_ is available here: https://jackrabbit.apache.org/oak/docs/query/lucene.html

## Implementation plan
The implementation idea behind this post is to explain how to create a functionality for users to search for pages which represent products, sites, blogs etc... Also, content authors in _AEM_ are often searching assets to edit them. We should make that possible. Other use case that might be useful is search for pages and assets by tags. Last functionality would be to implement all of above aggregated in one search.

> Note: We Retail project has many assets, but they are all images. Asset can also be a document or some other type of data. In this blog only images search will be provided, but it works the same for every other type of asset.

This is what we want to achieve:
<p align="center">
<img width="900" height="350" alt="We Retail - Search component" src="https://user-images.githubusercontent.com/21061194/69995878-32616780-1551-11ea-8176-c90dd4a39caa.png">
</p>
<p align="center">Search component</p>


By selecting one of products from results, we are redirected to the page of product details:


<p align="center">
<img width="900" height="450" alt="Product page" src="https://user-images.githubusercontent.com/21061194/69996605-b1a36b00-1552-11ea-8c0e-72ec8d91abea.png">
</p>
<p align="center">Product page</p>

**Search component is updated with the option for user to choose search engine to execute query with the given term.** Options are:

* _Lucene_ (OOTB AEM Lucene Oak)
* _Apache Solr_
* _Elasticsearch_


**User can choose to search different types of content.** Options are:

* Pages (all nodes with _cq:Page_ type - i.e. products)
* Assets (all nodes with _dam:Asset_ type - i.e pictures of products for content authors to edit)
* All content (pages and assets combined in results)
* By tag (look for all pages and assets with tag that matches the given term)

Since we are going to search for both pages and images, we want to be able to get search results by typing only part of the title, or only part of any attribute it has.

I.e. we want to get the product "Expedition Tech Long-Sleeved Shirt", by typing only "Tech" or "Shirt".

## Creating new properties for pages and assets

To make our job more difficult, let's add couple of properties to pages and assets. This way we are going to add additional fields inside one document to be searched.

To add properties to pages, it is necessary to find _cq:dialog_ of base page and add properties there so they are available on all pages.

Base page can be found under: `apps/weretail/components/structure/page/_cq_dialog/.content.xml`

To add _Search engines_ tab to every page property add the following code to your content.xml file with the path written above:


<p align="center">
<img width="601" height="653" alt="New properties on pages" src="https://user-images.githubusercontent.com/21061194/70219010-63ee5480-1744-11ea-8be4-e4e655920f0b.png">
</p>
<p align="center">Adding new properties on all pages</p>

<p align="right"><a href="https://www.linkedin.com/in/tadijamalic/">Apache Solr -></a></p>

You can notice that I've added three properties of different types, just to see how Oak indexing and searching will handle different data types. Important property is the "searchPageDescription" because it will contain a large amount of text as its value.

Now it's time to add new properties to assets as well. It is usually done by editing metadata schema directly in AEM.

On AEM server go to "Tools/Assets/Metadata Schema" and edit the "default" schema. I have added following three properties to the "Advanced" tab.
<p align="center">
<img width="393" height="609" alt="New properties on assets" src="https://user-images.githubusercontent.com/21061194/70220392-cd6f6280-1746-11ea-9e38-6b597caa77f5.png">
</p>
<p align="center">Adding new properties on all assetes</p>

You can add a random values to the fields for now. Changes that we've made can be seen in the CRXDE on the following path:
"/conf/global/settings/dam/adminui-extension/metadataschema/default/items/tabs/items/tab2/items/col3/items".

To prevent AEM to override new properties on every new start of the instance, this should be pulled to our code base. It can be done by creating a package in package manager and importing it to our repository, but when using IntelliJ IDE there is an easier way. We can use _IntelliVault_ plugin to automatically pull all changes from the CRXDE to our code base.

Details on how to install and set up _IntelliVault_ can be found [here](https://plugins.jetbrains.com/plugin/7328-intellivault) (dont forget to set you server data in settings of the plugin). It takes only couple of minutes to set everything up and pull our code.

To pull our code do a right click on the "conf/global/settings/dam/adminui-extension/metadataschema/default/" (if you dont have this file structure, just create it manually), and then click the following:

<p align="center">
<img width="584" height="431" alt="Pull changes from CRXDE with IntelliVault" src="https://user-images.githubusercontent.com/21061194/70221210-3efbe080-1748-11ea-8e15-28b90ac62943.png">
</p>
<p align="center">Pulling changes from CRXDE with IntelliVault</p>

This should pull all the changes to our code base. If there are some errors, it's probably because your _IntelliVault_ settings inside of IntelliJ are not set properly.

There is one last step to make sure our changes won't be overwritten. It is setting our newly added files to the filter.xml file of ui.content module.

Go to the ".../ui.content/src/main/content/META-INF/vault/filter.xml" and add the following line:

`<filter root="/conf/global/settings/dam/adminui-extension/metadataschema/default" mode="merge" />`

Now we are done with adding new properties on pages and assets. 

***

The next step is to add values to our new properties. Since there are already ~ 800 pages and assets, it would require much effort to add them manually. We don't have our indexes properly set up for this project yet so the only way to do this quick and without much consequences is by creating a Groovy scripts.

Groovy scripts can easily iterate through already created nodes without querying them which is hard to do inside of AEM. There is an AEM support for using Groovy scripts which can be installed and used directly on server.

To install and use Groovy scripts in AEM, go to the following URL:

https://github.com/icfnext/aem-groovy-console

After successfully installing Groovy on AEM instance, let's run the following two scripts:
* [Adding random values to page properties](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/core/src/resources/groovyScripts/pagesUpdate.groovy)
* [Adding random value to asset properties](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/core/src/resources/groovyScripts/assetUpdate.groovy)

You can notice that Groovy is very similar to Java code with couple of AEM methods added. There are couple of similar values added to all pages and assets. The reason the values are similar is that we want to make it hard for search engine to provide us with the info we are looking for. This way will make us configure it properly and to the details or otherwise the user won't get the results he is looking for.

***
## Indexing data from the CRXDE
Now when our fresh data is ready, we want to index it so it can be searched quickly. Indexing in AEM is done inside of CRXDE repository. There are two index types that are going to be shown here - Property Index and Lucene Index.

### Property Index
Per Oak's documentation, property index is useful whenever there is a query with a property constraint that is not full-text. You can read more about it [here](https://jackrabbit.apache.org/oak/docs/query/property-index.html). Implementation of this type of index is pretty simple. It is necessary to create an index under oak:index node and set its type to _oak:QueryIndexDefinition_.

Here are properties set for the Property node:

<p align="center">
<img width="494" height="221" alt="Property Index" src="https://user-images.githubusercontent.com/21061194/70223861-9308c400-174c-11ea-91e2-32cbad036d3d.png">
</p>
<p align="center">Property Index for tags</p>

This property is created as an example of property index and it will serve us to search for tags. This is declared by setting the following property:
`declaringNodeTypes: cq:tags`

Other important property to notice from previous image are type and unique which names speaks of their meanings so no further explanations are needed.

> To completely understand meaning of indexing and specifically this index, it is necessary to stay on this post until its end.

Now we are going to create couple of Lucene Indexes in order to search for all pages and assets.
### Lucene Index
First we are going to create a _LuceneBackupIndex_. Why is it called backup? Because before using any index, Lucene calculates cost of using it. This is important for us because we don't want to create large indexes with  high cost that will not be used at the end because there are the ones with the lower cost. That is why we will create specific indexes for searching pages and for searching assets. However, we will still create one index that serves for indexing both pages and assets together - _LuceneBackupIndex_. This index will have higher cost and will not be used in regular situations, except when there is some problem with _LucenePageIndex_ or _LuceneAssetIndex_.

This index will be as well created under oak:index node and its type will be _oak:QueryIndexDefinition_. After creating index, we should set some basic properties to be able to save it.

<p align="center">
<img width="624" height="241" alt="Property Index" src="https://user-images.githubusercontent.com/21061194/70251942-c6654600-1780-11ea-8ebe-18053a2d1384.png">
</p>
<p align="center">LuceneBackupIndex</p>

# Would you like to know more?
This is the third part of the multi-part tutorial on this subject. Other parts are the following:

* [Apache Lucene vs. Apache Solr vs. Elasticsearch](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki)
* [Apache Lucene](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Apache-Lucene)
* [Apache Solr](https://www.linkedin.com/in/tadijamalic/)
* [Elasticsearch](https://www.linkedin.com/in/tadijamalic/)
* [Research Results](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Research-Results)

Also, more practical details of this research are in the **_search-engines-comparison-on-we-retail_** project which is made from a pure curiosity of how systems are today able to handle so much data and recognize valuable information so fast and with such reliability. This is part of my Master's Thesis on Faculty of Organization and Informatics - Varaždin, Croatia.

[Master's Thesis - Implementing Search Engines in Adobe Experience Manager](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/Tadija%20Malic%20-%20Integracija%20sustava%20pretra%C5%BEivanja%20i%20Adobe%20Experience%20Managera.pdf) is available in Croatian language under the root of this project.

Feel free to contribute to this open source project or contact me regarding any discussions and constructive critics on this or any other technical topics on one of the following profiles:

* [Tadija Malic - Linkedin](https://www.linkedin.com/in/tadijamalic/)
* [Tadija Malic - GitHub](https://github.com/tadijam64)


