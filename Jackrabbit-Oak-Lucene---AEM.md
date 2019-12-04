<p align="center">
  <img width="300" height="300" src="https://jackrabbit.apache.org/oak/oak_logo.png">
</p>
<p align="center">Apache Jackrabbit Oak Logo</p>

_Oak_ has its own implementation of _Apache Lucene_. In this post, **I'm going to show you how to work with _Lucene_ from _AEM_ on example of _We Retail_ project**. After reading this, you should be ready to create fast, reliable and secure search implementation in _AEM_. Full documentation of _Jackrabbit Oak Lucene_ is available here: https://jackrabbit.apache.org/oak/docs/query/lucene.html

## Implementation plan
The implementation idea behind this post is to explain how to create a functionality for user to search for pages which represents products, sites, blogs etc... Also, content authors in _AEM_ are often searching assets to edit them. We should make that possible. Other use case that might be useful is search for pages and assets by tags. Last functionality would be to implement all of above aggregated in one search.

> Note: We Retail project have only images, but assets could be also document or other types of data. In this blog only images search will be provided, but it is the same for every other asset.

This is the result that we want to achieve:

<img width="1251" alt="Screenshot 2019-12-02 at 22 15 03" src="https://user-images.githubusercontent.com/21061194/69995878-32616780-1551-11ea-8176-c90dd4a39caa.png">

With click on one of products from results, we got something like this:

<img width="1237" alt="Screenshot 2019-12-02 at 22 25 44" src="https://user-images.githubusercontent.com/21061194/69996605-b1a36b00-1552-11ea-8c0e-72ec8d91abea.png">

Search component is updated with the option for user to choose search engine to execute query with the given term. Options are:

* Lucene (OOTB AEM Lucene Oak)
* Apache Solr
* Elasticsearch


User can choose to search different types of content. Options are:

* Pages (all nodes with cq:Page type - i.e. products)
* Assets (all nodes with dam:Asset type - i.e pictures of products for content authors to edit)
* All content (pages and assets combined in results)
* By tag (look for all pages and assets with tag that matches the given term)


Since we are going to search pages and images, we want to be able to get search results by typing only part of the title, or only part of any attribute it has.

## Creating new page and asset properties

To make our job more difficult, let's add couple of properties to pages and assets.

To add properties to pages, it is necessary to find _cq:dialog_ of base page and add properties there so they are available on all pages.

Base page can be found under: `apps/weretail/components/structure/page/_cq_dialog/.content.xml`

To add _Search engines_ tab to every page property add the following:

`<searchEngines
    cq:showOnCreate="{Boolean}true"
    jcr:primaryType="nt:unstructured"
    jcr:title="searchEnginesTitle"
    sling:orderBefore="thumbnail"
    sling:resourceType="granite/ui/components/coral/foundation/fixedcolumns">
    <items jcr:primaryType="nt:unstructured">
        <column
            jcr:primaryType="nt:unstructured"
            sling:resourceType="granite/ui/components/coral/foundation/container">
            <items jcr:primaryType="nt:unstructured">
                <section
                    jcr:primaryType="nt:unstructured"
                    jcr:title="searchEnginesSectionTitle"
                    sling:resourceType="granite/ui/components/coral/foundation/form/fieldset">
                    <items jcr:primaryType="nt:unstructured">
                        <searchDescription
                            jcr:primaryType="nt:unstructured"
                            fieldLabel="searchPageDescription"
                            name="./searchDescription"
                            emptyText="searchDescriptionPlaceholder"
                            sling:resourceType="granite/ui/components/foundation/form/textfield"/>
                        <manualCreationDate
                            jcr:primaryType="nt:unstructured"
                            sling:resourceType="granite/ui/components/foundation/form/datepicker"
                            displayedFormat="MMMM DD, YYYY hh:mm a"
                            displayTimezoneMessage="{Boolean}true"
                            fieldLabel="searchManualCreationDate"
                            name="./manualCreationDate"
                            renderReadOnly="{Boolean}true"
                            type="datetime"/>
                        <pageImportanceRank
                            jcr:primaryType="nt:unstructured"
                            sling:resourceType="granite/ui/components/foundation/form/numberfield"
                            fieldLabel="pageImportanceRank"
                            defaultValue="0"
                            min="0"
                            max="10"
                            step="1"
                            name="./pageImportanceRank"/>
                    </items>
                </section>
            </items>
        </column>
    </items>
</searchEngines>`







<p align="right"><a href="https://www.linkedin.com/in/tadijamalic/">Apache Solr -></a></p>


***


# Would you like to know more?
This is the second part of the multi-part tutorial on this subject. Other parts are the following:

* [Apache Lucene vs. Apache Solr vs. Elasticsearch](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki)
* [Jackrabbit Oak Lucene](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Jackrabbit-Oak-Lucene---AEM)
* [Apache Solr](https://www.linkedin.com/in/tadijamalic/)
* [Elasticsearch](https://www.linkedin.com/in/tadijamalic/)
* [Research Results](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Research-Results)

Also, more practical details of this research are in the **_search-engines-comparison-on-we-retail_** project which is made from a pure curiosity of how systems are today able to handle so much data and recognize valuable information so fast and with such reliability. This is part of my Master's Thesis on Faculty of Organization and Informatics - Varaždin, Croatia.

[Master's Thesis - Implementing Search Engines in Adobe Experience Manager](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/Tadija%20Malic%20-%20Integracija%20sustava%20pretra%C5%BEivanja%20i%20Adobe%20Experience%20Managera.pdf) is available in Croatian language under the root of this project.

Feel free to contribute to this open source project or contact me regarding any discussions and constructive critics on this or any other technical topics on one of the following profiles:

* [Tadija Malic - Linkedin](https://www.linkedin.com/in/tadijamalic/)
* [Tadija Malic - GitHub](https://github.com/tadijam64)


