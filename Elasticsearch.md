In this post, I'll show you how to make modern, fast, and reliable search engines using Elasticsearch in Adobe Experience Manager. Although this post is for Adobe Experience Manager, it is pretty much the same for every other technology, especially the ones based on Java. You are going to learn what is Elasticsearch, why it is used, and how to index and search different structured and unstructured data. 

<p align="center">
  <img width="800" height="400" alt="Elasticsearch" src="https://miro.medium.com/max/3422/1*BmvPfSSm2G8C-khX1rhCGg.png">
</p>
<p align="center">Source: <a href="https://towardsdatascience.com/dive-into-elasticsearch-fbf848e8cf08">Medium - Dive into Elasticsearch</a></p>

## Introduction

**Elasticsearch** is an open-source project based on Java and **Lucene** library that offers a whole infrastructure when working with search engines. There are many tools that go well with Elasticsearch, and they are all from **Elastic** toolset. The main concept of Elasticsearch is to offer developers the use of Apache Lucene on a much higher abstraction level which comes from using its simplistic REST API - **High-Level-Java-Client**.

It is distributed system that saves documents in real-time where every field is indexed and can be searched. It has the ability to scale on a hundred servers and petabytes of data.

For indexing and searching usual data format is JSON, while configuration files are mostly written using YAML. Since it is based on Lucene, it works on the same principles, indexing data by using an inverted index and then searching through it. More about Lucene can be found [here](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Apache-Lucene), and everything can be applied to the Elasticsearch as well.

### Difference between Elasticserch and Apache Lucene
* Elasticsearch is a **server**, while Lucene is just a **library**.
* Elasticsearch is made on top of the Lucene and it provides **REST API** based on JSON to easily use Lucene's functionalities.
* Elasticsearch is **distributed** system unlike the Lucene
* Elasticsearch offers **additional functionalities** like working with threads, nodes, rows, clusters, supervision of API and data, clusters management
* Elasticsearch offers data **replication** since it is distributed system
* **JSON** interface for reading and writing complex queries
* **No schema needed** so data format does not need to be defined in advance

**In the context of AEM, it is also important to mention that external data, not saved to the repository can be indexed using Elasticsearch.**

There are three ways of implementing Elasticsearch in your application:
* **Elasticsearch as the core of your application** - Elasticsearch is both a search engine and data repository.
* **Adding Elasticsearch on the existing database** - the existing system has expanded and the relational database can not scale well enough. Then it is useful to have a search engine that will do the search and updating and inserting operations are still going to be done inside of the existing database.
* **Using Elasticsearch with additional programs from Elastic stack** - There is a whole environment built around Elasticsearch so there are many use cases where Elasticsearch can be used together with i.e. Kibana or Logstash.

## Implementation
What do we want to achieve? We want to make users able to index data, delete the existing index and search for Elasticsearch data all from one search component like this:


<p align="center">
  <img width="800" height="300" alt="Elasticsearch index management" src="https://user-images.githubusercontent.com/21061194/70546421-8c74b500-1b6f-11ea-8da7-0d8d653267c2.png">
</p>
<p align="center">Elasticsearch index management</p>


The search component is updated with an option for the user to choose a search engine to execute a query with the given term.

Options are:

* Lucene (OOTB AEM Lucene Oak)
* Apache Solr
* **Elasticsearch**

The user can choose to search for different types of content.

Options are:

* Pages (all nodes with _cq:Page_ type - i.e. products)
* Assets (all nodes with _dam:Asset_ type - i.e pictures of products for content authors to edit)
* All content (pages and assets combined in results)
* Content by tag (look for all pages and assets with a tag that matches the given term)


Manual reindexing or deleting index data is also possible directly from the search component.

Before diving deeper into implementation details, if you are new to the Elasticsearch, make sure to go through [this part of the great documentation that Elasticsearch provides](https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started.html) to install and set everything before doing more detailed implementation that follows. 


To achieve this, the frontend part is pretty basic (not the best looking though), so we will focus on the backend part. There we will have to implement indexing, deleting indexed data, and searching.

### Indexing with Elasticsearch
To be able to index data, unlike with the Apache Solr, no special configurations are needed. This is what makes Elasticsearch so easy to start working with. **You don't even have to know the format of the data which is going to be indexed**. However, this might be a problem because Elasticsearch can wrongly interpret some fields inside the index. It works with the respect to the first field in the index. If it is recognized as a date in the first document, the same field in every other document is going to be set as a date, even if its format has nothing to do with the date.

`By default, when a previously unseen field is found in a document, Elasticsearch will add the new field to the type mapping. This behavior can be disabled, both at the document and at the object level, by setting the dynamic parameter to false (to ignore new fields) or strict (to throw an exception if an unknown field is encountered).`

This can be tricky, but it is still a lot easier to deal with it when you already see your data and it is not throwing exceptions because of the wrong configurations.

To start our indexing process, the following dependencies have to be added:

```*.xml
<!-- Elasticsearch Rest High Level Client-->
            <dependency>
                <groupId>org.elasticsearch.client</groupId>
                <artifactId>elasticsearch-rest-high-level-client</artifactId>
                <version>${elasticsearch.version}</version>
            </dependency>
            <dependency>
                <groupId>org.elasticsearch</groupId>
                <artifactId>elasticsearch</artifactId>
                <version>${elasticsearch.version}</version>
            </dependency>
            <dependency>
                <groupId>org.elasticsearch.client</groupId>
                <artifactId>elasticsearch-rest-client</artifactId>
                <version>${elasticsearch.version}</version>
            </dependency>
```

These dependencies are not OSGi bundles, but JAR's, so if working with AEM, it is necessary to do the following:
1. add this to your [core pom.xml_maven-bundle-plugin](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/core/pom.xml) to be able to use packages from other bundles.
```*.xml
            <plugin>
                <groupId>org.apache.felix</groupId>
                <artifactId>maven-bundle-plugin</artifactId>
                <extensions>true</extensions>
                <configuration>
                    <instructions>
                        <Embed-Dependency>*;scope=compile|runtime</Embed-Dependency>
                        <Embed-Transitive>true</Embed-Transitive>
                        <Embed-Directory>OSGI-INF/lib</Embed-Directory>
                        <Export-Package>we.retail.core.model*</Export-Package>
                        <Import-Package>*;resolution:=optional</Import-Package>
                        <Private-Package>
                            we.retail.core*
                        </Private-Package>
                        <Sling-Model-Packages>
                            we.retail.core.model
                        </Sling-Model-Packages>
                    </instructions>
                </configuration>
            </plugin>
```


2. Add this to your [apps pom.xml _content-package-maven-plugin](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/ui.apps/pom.xml) file:
```*.xml
            <embedded>
               <groupId>com.adobe.cq.sample</groupId>
               <artifactId>we.retail.core</artifactId>
               <target>/apps/weretail/install</target>
            </embedded>
            <embedded>
               <groupId>org.elasticsearch.client</groupId>
               <artifactId>elasticsearch-rest-high-level-client</artifactId>
               <target>/apps/weretail/install</target>
            </embedded>
            <embedded>
               <groupId>org.elasticsearch</groupId>
               <artifactId>elasticsearch</artifactId>
               <target>/apps/weretail/install</target>
            </embedded>
            <embedded>
               <groupId>org.elasticsearch.plugin</groupId>
               <artifactId>rank-eval-client</artifactId>
               <target>/apps/weretail/install</target>
            </embedded>
```

3. Now it is necessary to convert JAR's of added dependencies to the OSGi bundles and upload them to the project bundles. There are many ways of doing this, but the easiest one I've found is to use Eclipse in the following way:

1. Download needed .jar from the [Maven Central Repository](https://mvnrepository.com/search?q=elasticsearch)
2. Go to Eclipse and go to "File -> New -> Other -> Plug-in Development -> Plug-in from Existing JAR Archives -> Next".
3. "Add External" downloaded JAR file -> Next.
4. Set bundle name as the "Project name", set "This plug-in is targeted to run with: an OSGi framework:" and choose option "standard". Mark all options and press Finish.
5. Open the "MANIFEST.MF" file and go to the "Runtime" tab.  Click "Add" and add all of the libraries shown.
6. Right-click on your newly created project and click "Export", and export it as the "Plug-in Development -> Deployable plug-ins and fragments"

Now your OSGi bundle is ready to be uploaded to the AEM. To do this, open the "http://localhost:4902/system/console/bundles", click "Install/Update", mark the "Start Bundle" option, and load your exported bundle. Alternative to this step is to add bundles to your project apps/install folder. Then they will be installed automatically when building your program.

**Make 3rd step for these dependencies - elasticsearch-rest-high-level-client, elasticsearch, elasticsearch-client**

#### Setting Elasticsearch server information

It is going to be done through AEM WebConsole: The content author will be able to access "http://localhost:4902/system/console/configMgr" and search for _AEM Elasticsearch Search - Elasticsearch Configuration Service_. This way all relevant Elasticsearch server information could be set:

<p align="center">
  <img width="800" height="300" alt="Elasticsearch server configurations" src="https://user-images.githubusercontent.com/21061194/70550874-bed5e080-1b76-11ea-9597-d7e9b1822bf8.png">
</p>
<p align="center">Elasticsearch server configurations</p>


To make this done in the following way:

[ElasticsearchConfigurationService](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/core/src/main/java/we/retail/core/services/EsConfigService.java)

```*.java
@ObjectClassDefinition(name = "AEM Elasticsearch Search - Elasticsearch Configuration Service", description = "Service Configuration")
public @interface EsConfigService
{
    @AttributeDefinition(name = "Protocol", description = "Configuration value") //
      String protocolValue() default "http";

    @AttributeDefinition(name = "Elasticsearch Server Name", description = "Server name or IP address") //
      String serverName() default "localhost";

    @AttributeDefinition(name = "Elasticsearch Server Port", description = "Server Port") //
      String serverPort() default "9200";

    @AttributeDefinition(name = "Elasticsearch Second Server Port", description = "Second Server Port") //
      String secondServerPort() default "9201";

    @AttributeDefinition(name = "Elasticsearch Index Name", description = "Core name in Elasticsearch server") //
      String serverIndex() default "gettingstarted";
}
```

[ElasticsearchServerConfiguration](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/core/src/main/java/we/retail/core/config/ElasticsearchServerConfiguration.java)

```*.java
public interface ElasticsearchServerConfiguration
{
    String getElasticsearchProtocol();

    String getElasticsearchServerName();

    String getElasticsearchServerPort();

    String getElasticsearchSecondServerPort();

    String getElasticsearchIndexName();
}
```

[ElasticsearchServerConfigurationImpl](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/core/src/main/java/we/retail/core/config/impl/ElasticsearchServerConfigurationImpl.java)

```*.java
/**
 * Configuration impl class.
 * Values can be set using AEM Web Console - OSGi Configuration
 */
@Component(immediate = true, service = ElasticsearchServerConfiguration.class, configurationPolicy = ConfigurationPolicy.REQUIRE)
@Designate(ocd = EsConfigService.class)
public class ElasticsearchServerConfigurationImpl implements ElasticsearchServerConfiguration
{
    private String elasticsearchProtocol;
    private String elasticsearchServerName;
    private String elasticsearchServerPort;
    private String elasticsearchSecondServerPort;
    private String elasticsearchIndexName;

    @Activate
    @Modified
    public void activate(EsConfigService config)
    {
        this.elasticsearchProtocol = config.protocolValue();
        this.elasticsearchServerName = config.serverName();
        this.elasticsearchServerPort = config.serverPort();
        this.elasticsearchSecondServerPort = config.secondServerPort();
        this.elasticsearchIndexName = config.serverIndex();
    }

    @Override
    public String getElasticsearchProtocol()
    {
        return this.elasticsearchProtocol;
    }

    @Override
    public String getElasticsearchServerName()
    {
        return this.elasticsearchServerName;
    }

    @Override
    public String getElasticsearchServerPort()
    {
        return this.elasticsearchServerPort;
    }

    @Override
    public String getElasticsearchSecondServerPort()
    {
        return this.elasticsearchSecondServerPort;
    }

    @Override
    public String getElasticsearchIndexName()
    {
        return this.elasticsearchIndexName;
    }
}
```

Not much time will be wasted on configuration since it is pretty straightforward. This way it is easy to change Elasticsearch server info, and it is easily accessible in the code by the implemented interface.


Indexing is done inside the ElasticsearchServet. The request is sent to this servlet by trying to index data or delete indexed data. Here is the main concept of indexing with Elasticsearch:

```*.java
/**
     * This method calls other methods for indexing content or deleting indexed content from the Elasticsearch server.
     * This is based on the user's choice provided in the given request.
     * This method writes response of successful or unsuccessful indexing/deleting.
     * @param request
     * @param response
     */
    @Override
    protected void doPost(@Nonnull SlingHttpServletRequest request, @Nonnull SlingHttpServletResponse response)
    {
        response.setContentType(CT_TEXT_HTML);
        String indexType = request.getParameter(PARAM_INDEX_TYPE);

        try (RestHighLevelClient client = getEsClient(this.esConfigService); ResourceResolver resourceResolver = request.getResourceResolver())
        {
            if (indexType.equalsIgnoreCase(PROP_INDEX_TYPE_INDEX))
            {
                indexData(response, client, resourceResolver);
            }
            else if (indexType.equalsIgnoreCase(PROP_INDEX_TYPE_DELETE))
            {
                deleteData(client, response);
            }
        }
        catch (ElasticsearchException ex)
        {
            handleElasticsearchException(ex);
        }
        catch (IOException | RepositoryException ex)
        {
            LOG.error("Elasticsearch exception: {}", ex);
        }
    }
```

Rest high-Level Java Client is instantiated and given to the indexData or deleteData methods based on the user’s choice.

To index data, we do the following:

```*.java
/**
     * This method performs indexing.
     * This is done by taking Elasticsearch server-client and resourceResolver to index data and writes indexing response
     * @param response
     * @param client
     * @param resourceResolver
     * @throws IOException
     * @throws RepositoryException
     */
    private void indexData(SlingHttpServletResponse response, RestHighLevelClient client, ResourceResolver resourceResolver) throws IOException, RepositoryException
    {
        Session session = resourceResolver.adaptTo(Session.class);
        String indexName = this.esConfigService.getElasticsearchIndexName();

        GetIndexRequest getIndexRequest = new GetIndexRequest(indexName);
        boolean indesNameExists = client.indices().exists(getIndexRequest, RequestOptions.DEFAULT);

        if (indesNameExists)
        {
            response.getWriter().write("Index already exists. Choose different index name.");
        }
        else
        {
            List<XContentBuilder> builders = this.elasticsearchService.crawlContent(session);

            CreateIndexRequest createIndexRequest = new CreateIndexRequest(indexName);
            setIndexRequestOptions(createIndexRequest);
            client.indices().create(createIndexRequest, RequestOptions.DEFAULT);

            BulkRequest bulkRequest = new BulkRequest();
            addDocsToRequest(bulkRequest, builders, indexName);

            BulkResponse indexResponse = client.bulk(bulkRequest, RequestOptions.DEFAULT);
            writeResponse(indexResponse, response);
        }
    }
```

It is first checked if the index already exists. If that is not the case, all AEM repository data is crawled through and put inside of the ContentBuilder list which represents JSON data format.

When our data is ready and in the right format, it is indexed using Bulk Index Request (Bulk since many documents are going to be indexed at once).

To add documents to the request we use the following method:

```*.java
/**
     * This method adds retrieved indexed documents to bulk requests needed for synchronous indexing of many documents
     * @param bulkRequest
     * @param builders
     * @param indexName
     */
    private void addDocsToRequest(BulkRequest bulkRequest, List<XContentBuilder> builders, String indexName)
    {
        for (XContentBuilder builder : builders)
        {
            String id = Integer.toString(builders.indexOf(builder));
            IndexRequest indexRequest = new IndexRequest(indexName).id(id).source(builder);
            bulkRequest.add(indexRequest);
        }
    }
```

To crawl the content and save it to resulting list, the following two methods are used:


```*.java
/**
     * This method takes session to crawls AEM content querying CRXDE.
     * This content is returned to be indexed on ES server.
     * @param session
     * @return List<XContentBuilder> list of json objects (documents) adapted to correct format
     * @throws IOException
     * @throws RepositoryException
     */
    @Override
    public List<XContentBuilder> crawlContent(Session session) throws IOException, RepositoryException
    {
        Map<String, String> predicatesMap = new HashMap<>();
        prepareQuery(predicatesMap);

        PredicateGroup predicates = PredicateConverter.createPredicates(predicatesMap);
        Query query = this.queryBuilder.createQuery(predicates, session);
        SearchResult searchResults = query.getResult();

        LOG.info("Found '{}' matches in CRXDE for query. Indexing process continues.", searchResults.getTotalMatches());
        return createResultsList(searchResults);
    }

    /**
     * This method takes search results and converts every result hit to the JSON page or JSON asset object.
     * @param searchResults
     * @return list of json builders
     * @throws IOException
     * @throws RepositoryException
     */
    private List<XContentBuilder> createResultsList(SearchResult searchResults) throws IOException, RepositoryException
    {
        ArrayList<XContentBuilder> builders = new ArrayList<>();

        for (Hit hit : searchResults.getHits())
        {
            Resource resource = hit.getResource();
            if (StringUtils.equals(resource.getResourceType(), NT_PAGE))
            {
                builders.add(createPageObject(resource, hit));
            }
            else if (StringUtils.equals(resource.getResourceType(), NT_DAM_ASSET))
            {
                builders.add(createAssetObject(resource));
            }
        }

        return builders;
    }
```

If the user’s choice was to delete existing data from the index, it is done in the following way:

```*.java
 /**
     * This method takes Elasticsearch server client to delete indexed data and write a response
     * @param client
     * @param response
     * @throws IOException
     */
    private void deleteData(RestHighLevelClient client, SlingHttpServletResponse response) throws IOException
    {
        String indexName = this.esConfigService.getElasticsearchIndexName();

        DeleteIndexRequest deleteRequest = new DeleteIndexRequest(indexName);
        AcknowledgedResponse deleteIndexResponse = null;
        boolean acknowledged = false;

        try
        {
            deleteIndexResponse = client.indices().delete(deleteRequest, RequestOptions.DEFAULT);
            acknowledged = deleteIndexResponse.isAcknowledged();
        }
        catch (ElasticsearchException ex)
        {
            LOG.error("Index can not be found", ex);
        }
        finally
        {
            writeResponse(acknowledged, response, indexName);
        }
    }
```


Our content is now saved into the Elasticsearch index and it is ready to be searched for.

### Searching indexed data through Elasticsearch

Search user interface is accomplished through the following frontend part of the search component:

```*.html
<form class="cmp-search__form" data-cmp-hook-search="form" method="get" action="${currentPage.path @ addSelectors=['mysearchresults'], extension='json', suffix = search.relativePath}" autocomplete="off">
        <div class="cmp-search__field">
            <i class="cmp-search__icon" data-cmp-hook-search="icon"></i>
            <span class="cmp-search__loading-indicator" data-cmp-hook-search="loadingIndicator"></span>
            <input class="cmp-search__input" data-cmp-hook-search="input" type="text" name="fulltext" placeholder="${'Search' @ i18n}" role="combobox" aria-autocomplete="list" aria-haspopup="true" aria-invalid="false">
            <button class="cmp-search__clear" data-cmp-hook-search="clear">
                <i class="cmp-search__clear-icon"></i>
            </button>
        </div>
        <div>
            <h3>Choose search options</h3>
            <div style="display:inline-block;margin-right:10px;">
                <select style="background-color:#D43732;" name="searchContent">
                    <option value="pages" selected> Pages</option>
                    <option value="assets"> Assets</option>
                    <option value="allContent"> All content</option>
                    <option value="tags"> Content with tag</option>
                </select>
            </div>

            <div style="display:inline-block">
                <select style="background-color:#D43732;" name="searchEngine" id="searchEngine" onchange="yesnoCheck(this);">
                    <option value="lucene" selected> Lucene</option>
                    <option value="solr"> Solr</option>
                    <option value="elasticsearch"> Elasticsearch</option>
                </select>
            </div>
        </div>
    </form>
```

This way, by typing search term, the request is sent and dealt with by the "SearchServlet", the same it was done with _Apache Solr_ example.


```*.java
/**
     * This method takes request to return search results by querying index on remote Elasticsearch server
     * @param request
     * @return list of search results
     */
    private List<ListItem> getElasticsearchResults(SlingHttpServletRequest request)
    {
        List<ListItem> results = new ArrayList<>();
        String fulltext = request.getParameter(PREDICATE_FULLTEXT);
        String searchContentType = request.getParameter(PROP_SEARCH_CONTENT_TYPE);
        String indexName = this.esConfigService.getElasticsearchIndexName();

        try (RestHighLevelClient client = getEsClient(this.esConfigService))
        {
            BoolQueryBuilder boolQueryBuilder = getBoolQuery(fulltext, searchContentType);
            SearchSourceBuilder sourceBuilder = getSourceBuilder(boolQueryBuilder);
            SearchRequest searchRequest = getSearchRequest(sourceBuilder, indexName);

            SearchResponse searchResponse = client.search(searchRequest, RequestOptions.DEFAULT);

            addResultsToResultItemList(results, request, searchResponse);
        }
        catch (ElasticsearchException | IOException e)
        {
            LOGGER.error("Exception due to ", e);
        }

        return results;
    }
```
The term typed by the user is saved in the "fulltext" variable. Using data from the earlier set configurations, we are able to connect to the Elasticsearch RestHighLevelClient. With the client, we are going to look for the data after the proper query parameters are set. In this case, we are using _BoolQueryParameters_ in the following way:

```*.java
    /**
     * This method takes user's search input (fulltext) parameter and search type (searchContentType) parameter
     * to return query based on these parameters
     * @param fulltext
     * @param searchContentType
     * @return
     */
    public static BoolQueryBuilder getBoolQuery(String fulltext, String searchContentType)
    {
        BoolQueryBuilder boolQueryBuilder = QueryBuilders.boolQuery();

        if (searchContentType.equalsIgnoreCase(PROP_SEARCH_TAGS))
        {
            boolQueryBuilder.should(QueryBuilders.matchQuery("tags", "*" + fulltext + "*"));
        }
        else
        {
            boolQueryBuilder.must(QueryBuilders.queryStringQuery(fulltext));

            if (searchContentType.equalsIgnoreCase(PROP_SEARCH_ASSETS))
            {
                boolQueryBuilder.must(QueryBuilders.matchPhraseQuery(PROP_SEARCH_TYPE, NT_DAM_ASSET));
            }
            else if (searchContentType.equalsIgnoreCase(PROP_SEARCH_PAGES))
            {
                boolQueryBuilder.must(QueryBuilders.matchPhraseQuery(PROP_SEARCH_TYPE, NT_PAGE));
            }
        }
        return boolQueryBuilder;
    }
```

It can be seen how query predicates are set based on the user’s choice to search for pages, assets, all content or tags.

After that query is executed and results are converted to the format that will be needed for showing search results to the user.

```*.java
/**
     * This method takes search results and request to convert each result to data format needed for indexing
     * @param results
     * @param request
     * @param searchResponse
     */
    public static void addResultsToResultItemList(List<ListItem> results, SlingHttpServletRequest request, SearchResponse searchResponse)
    {
        long numberOfHits = searchResponse.getHits().getTotalHits().value;
        LOG.info("Number of hits recieved from index: {}", numberOfHits);

        ResourceResolver resourceResolver = request.getResourceResolver();
        SearchHits hits = searchResponse.getHits();

        for (SearchHit hit : hits)
        {
            Map<String, Object> sourceAsMap = hit.getSourceAsMap();

            String path = (String) sourceAsMap.get("id");
            Resource res = resourceResolver.getResource(path);

            if (res != null)
            {
                if (res.getResourceType().equals(NT_PAGE))
                {
                    addPageToResultsList(results, request, res);
                }
                else if (res.getResourceType().equals(NT_DAM_ASSET))
                {
                    addAssetToResultsList(results, request, res);
                }
            }
        }
    }
```

At the end, content is shown to the user:

<p align="center">
  <img width="800" height="400" alt="Elasticsearch on We Retail page" src="https://user-images.githubusercontent.com/21061194/70622945-3f4f1c80-1c1d-11ea-95d5-df52411d207a.png">
</p>
<p align="center">Elasticsearch on We Retail page</a></p>

This is how _Elasticsearch_ was implemented in the We Retail project. For further details and complete comparisson between _Apache Lucene_, _Apache Solr_ and _Elasticsearch_, check out the following post.

<p align="right"><a href="https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Research-Results">Research Results -></a></p>

***

# Would you like to know more?
This is the first part of the multi-part tutorial on this subject. This part keeps abstraction on high level, so no technical knowledge is needed. This is not the case for other parts of the tutorial which follows:
* [Apache Lucene vs. Apache Solr vs. Elasticsearch](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki)
* [Apache Lucene](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Apache-Lucene)
* [Jackrabbit Oak Lucene](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Jackrabbit-Oak-Lucene----AEM)
* [Apache Solr](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Apache-Solr)
* [Research Results](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Research-Results)

Also, more practical details of this research can be found in the **_search-engines-comparison-on-we-retail_** project which is made from a pure curiosity of how systems are today able to handle so much data and recognize valuable information so fast and with such reliability. This is part of my Master's Thesis on Faculty of Organization and Informatics - Varaždin, Croatia.

[Master's Thesis - Implementing Search Engines in Adobe Experience Manager](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/Tadija%20Malic%20-%20Integracija%20sustava%20pretra%C5%BEivanja%20i%20Adobe%20Experience%20Managera.pdf) is available in the Croatian language under the root of this project.

Feel free to contribute to this open-source project or contact me regarding any discussions and constructive critics on this or any other technical topics on one of the following profiles:

* [Tadija Malic - Linkedin](https://www.linkedin.com/in/tadijamalic/)
* [Tadija Malic - GitHub](https://github.com/tadijam64)
