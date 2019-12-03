Oak has it's own implementation of Apache Lucene. Full documentation is available here: https://jackrabbit.apache.org/oak/docs/query/lucene.html
In this post, it is going to be shown how to work with Lucene from AEM on example of We Retail project. After reading this, you should be ready to create fast, reliable and secure search implementation in AEM.

# Introduction
The idea behind this post is to explain how to create a functionality for user to search for pages which represents products, sites, blogs etc... Also, content authors in AEM are often searching for assets to edit them. We should make that possible. Other use case that might be useful is search for pages and assets by tags. Last functionality would be to implement all of above aggregated in one search.

> Note: We Retail project have only images, but assets could be also document or other types of data. In this blog only images search will be provided, but it is the same for every other asset.

This is the result that we want to achieve:

<img width="1251" alt="Screenshot 2019-12-02 at 22 15 03" src="https://user-images.githubusercontent.com/21061194/69995878-32616780-1551-11ea-8176-c90dd4a39caa.png">

With click on one of products from results, we got something like this:

<img width="1237" alt="Screenshot 2019-12-02 at 22 25 44" src="https://user-images.githubusercontent.com/21061194/69996605-b1a36b00-1552-11ea-8c0e-72ec8d91abea.png">

Search component is updated with option for user to choose search engine to execute query with the given term. Options are:

* Lucene (OOTB AEM Lucene Oak)
* Apache Solr
* Elasticsearch


User can choose to search different types of content. Options are:

* Pages (all nodes with cq:Page type - i.e. products)
* Assets (all nodes with dam:Asset type - i.e pictures of products for content authors to edit)
* All content (pages and assets combined in results)
* By tag (look for all pages and assets with tag that matches the given term)


Since we are going to search pages and images, we want to be able to get search results by typing only part of the title, or only part of any attribute it has.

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


