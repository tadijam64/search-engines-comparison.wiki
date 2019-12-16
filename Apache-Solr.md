In this post I'll show you what is Apache Solr and what are advantages of using it.
It will also be shown how to index and search data using **Apache Solr and AEM**, how to properly index unstructured data from AEM and what are the ways of searching through it.

<p align="center">
  <img width="800" height="350" ale = "Apache Solr" src="https://zdnet1.cbsistatic.com/hub/i/2019/11/25/68e2e51f-d8b1-40eb-ae85-ac106f1ea199/fc320bb28e59d4b427284511960e5954/apache-solr-logo.png">
</p>
<p align="center">Source: <a href="https://www.zdnet.com/article/exploit-code-published-for-two-dangerous-apache-solr-remote-code-execution-flaws/">ZDNet</a></p>

## Introduction
**Apache Solr** is the search engine written in Java and based on Apache Lucene library. It acts as Enterprise Search Server. Good thing about Solr is that it can be used to index external data which doesn't need to be saved to the repository which makes stuff faster and requires less memory resources. It supports XML and JSON files and offers server, data crawler and great API - **SolrJ**.

With every good thing, there is at least one bad. In this case it is regarding the additional effort needed to edit **configuration files** in order to properly index data and it requires some additional time to get your index up and running.

There are three different ways of using Apache Solr with AEM.
* Embedded Solr
* Remote Solr
* **RESTFul Solr integration**

Per [Adobe documentation](https://helpx.adobe.com/uk/experience-manager/6-4/sites/deploying/using/queries-and-indexing.html#TheSolrIndex) embedding Solr is good only for testing purposes.
> Do not use an embedded Solr server in a production environment. It should be used only in a development environment.

Both Embedded Solr and Remote Solr are happening on the repository level. Remote Server can be set inside the Web Console in the Configuration Manager, and more about it can be found [here](https://helpx.adobe.com/uk/experience-manager/6-4/sites/deploying/using/queries-and-indexing.html#TheSolrIndex). 

**The only Adobe's recommended way of integrating Solr with AEM is implementing custom Solr integration using its REST Client.**

## RESTful Apache Solr
First step to start working with Solr, [after downloading it](https://lucene.apache.org/solr/downloads.html), is to edit its configuration files. There are few of them:
* **solr.xml** - general Solr configuration like host, hostPort, timeouts etc.
* **zoo.cfg** - needed for SolrCloud mode
* **protwords.xml** - if there are some words to be indexed that have the same root, but we don't want stemming to equalise them, this is the place to put them
* **stopwords.xml** - words that are going to be removed from indexing because they are irrelevant like "is", "the", "a" etc...
* **synonyms.xml** - it's self-explanatory
* **solrconfig.xml** - Solr server configurations. It is important to set right Lucene version.
* **managed-schema.xml** - this is the file that should be changed to our data needs. Here we define all the types of data that the index can receive and set how that data should be handled.

After downloading Solr, run it by going to the _"solr-version/bin"_ and run _./solr start -e cloud_ command from your console. Also it will be useful to check the files mentioned above.

## Implementation


### What we want to achieve?

We want user to be able to index data, delete indexing data and search for data in Elasticsearch all from one component like this:


<p align="center">
  <img width="700" height="350" alt = "Solr collection" src="https://user-images.githubusercontent.com/21061194/70898464-ff10e500-1ff4-11ea-959b-0732cfa42302.png">
</p>
<p align="center">Solr collection management</p>


How to do this?

### Configuration files
First, we are going to show the most important snippets we've changed to be able to work with the data from AEM. All work from this chapter is done inside of manager-schema.xml file. Other files didn't need any specific change for purpose of establishing a regular search application for AEM data. It does not mean that this is true for all business cases. It is often required to define at least some synonyms.


```xml
<?xml version="1.0" encoding="UTF-8" ?>

<schema name="aem-config" version="1.6">

    <field name="id" type="string" indexed="true" stored="true" required="true" multiValued="false" />
    <field name="type" type="string" indexed="true" stored="true" required="true" multiValued="false" />
    <!-- docValues are enabled by default for long type so we don't need to index the version field  -->
    <field name="_version_" type="plong" indexed="false" stored="false"/>

    <!-- If you don't use child/nested documents, then you should remove the next two fields:  -->
    <!-- for nested documents (minimal; points to root document) -->
    <field name="_root_" type="string" indexed="true" stored="false" docValues="false" />
    <!-- for nested documents (relationship tracking) -->
    <field name="_nest_path_" type="_nest_path_" /><fieldType name="_nest_path_" class="solr.NestPathField" />

    <!-- PAGES -->
  <field name="jcr_title" type="string" indexed="true" stored="true" />
  <field name="jcr_created" type="pdate" indexed="true" stored="true" />
  <field name="jcr_description" type="string" indexed="true" stored="true" />
  <field name="cq_lastModified" type="pdate" indexed="true" stored="true" />
  <field name="jcr_name" type="string" indexed="true" stored="true" />
  <field name="jcr_primaryType" type="string" indexed="true" stored="true" />
  <field name="sling_resourceType" type="string" indexed="true" stored="true" />
  <field name="cqTags" type="strings" indexed="true" stored="true" />
  <field name="searchDescription" type="text_general" indexed="true" stored="true" omitNorms="true"/>
  <field name="pageImportanceRank" type="pint" indexed="true" stored="true" />
  <field name="manualCreationDate" type="pdate" indexed="true" stored="true" />


  <!-- ASSETS -->
  <field name="damAssetId" type="string" indexed="true" stored="true" />
  <field name="jcr_mimeType" type="string" indexed="true" stored="true" />
  <field name="dam:MIMEtype" type="string" indexed="true" stored="true" />
  <field name="cqName" type="string" indexed="true" stored="true" />
  <field name="cqParentPath" type="text_general" indexed="true" stored="true" />
  <field name="damRelativePath" type="text_general" indexed="true" stored="true" />
  <field name="description" type="text_general" indexed="true" stored="true" omitNorms="true"/>
  <field name="sellingPriotiry" type="pint" indexed="true" stored="true" />
  <field name="creationDate" type="pdate" indexed="true" stored="true" />
  <field name="cqTags_asset" type="strings" indexed="true" stored="true" />

```

**In the snippet above, it is shown how fields are defined for pages and assets.** These are the fields we expect to have in our index, and we are going to send them to the SolrJ API in the format given in this xml file.

**All of written fields have their own type defined, but Solr can not know what that type is. It does not automatically recognise what "string" means. The same is with "text_general", "pint" and other field types. Since it is not recognised, it should be defined explicitly.**


```xml
<!-- catchall field, containing all other searchable text fields (implemented via copyField further on in this schema -->
<field name="text" type="text_general" indexed="true" stored="false" multiValued="true"/>
```


It is also important to have one field defined to **catch all** (backup) fields which are not recognised by existing schema and to treat them as a _text_general_ field. This is done by the line above.


```xml
<!-- Dynamic field definitions allow using convention over configuration
       for fields via the specification of patterns to match field names.
       EXAMPLE:  name="*_i" will match any field ending in _i (like myid_i, z_i)
       RESTRICTION: the glob-like pattern in the name attribute must have a "*" only at the start or the end.  -->
   
    <dynamicField name="*_i"  type="pint"    indexed="true"  stored="true"/>
    <dynamicField name="*_is" type="pints"    indexed="true"  stored="true"/>
    <dynamicField name="*_s"  type="string"  indexed="true"  stored="true" />
    <dynamicField name="*_ss" type="strings"  indexed="true"  stored="true"/>
    <dynamicField name="*_l"  type="plong"   indexed="true"  stored="true"/>
    <dynamicField name="*_ls" type="plongs"   indexed="true"  stored="true"/>
    <dynamicField name="*_t" type="text_general" indexed="true" stored="true" multiValued="false"/>
    <dynamicField name="*_txt" type="text_general" indexed="true" stored="true"/>
    <dynamicField name="*_b"  type="boolean" indexed="true" stored="true"/>
    <dynamicField name="*_bs" type="booleans" indexed="true" stored="true"/>
    <dynamicField name="*_f"  type="pfloat"  indexed="true"  stored="true"/>
    <dynamicField name="*_fs" type="pfloats"  indexed="true"  stored="true"/>
    <dynamicField name="*_d"  type="pdouble" indexed="true"  stored="true"/>
    <dynamicField name="*_ds" type="pdoubles" indexed="true"  stored="true"/>
    <!--<dynamicField name="*" type="text_general" indexed="true" stored="true" /> -->
    <dynamicField name="random_*" type="random"/>
    <dynamicField name="ignored_*" type="ignored"/>


    <!-- Type used for data-driven schema, to add a string copy for each text field -->
    <dynamicField name="*_str" type="strings" stored="false" docValues="true" indexed="false" useDocValuesAsStored="false"/>

    <dynamicField name="*_dt"  type="pdate"    indexed="true"  stored="true"/>
    <dynamicField name="*_dts" type="pdate"    indexed="true"  stored="true" multiValued="true"/>
    <dynamicField name="*_p"  type="location" indexed="true" stored="true"/>
    <dynamicField name="*_srpt"  type="location_rpt" indexed="true" stored="true"/>

    <!-- payloaded dynamic fields -->
    <dynamicField name="*_dpf" type="delimited_payloads_float" indexed="true"  stored="true"/>
    <dynamicField name="*_dpi" type="delimited_payloads_int" indexed="true"  stored="true"/>
    <dynamicField name="*_dps" type="delimited_payloads_string" indexed="true"  stored="true"/>

    <dynamicField name="attr_*" type="text_general" indexed="true" stored="true" multiValued="true"/>

```

Dynamic fields are important in situations where some fields can be recognised by their name. Example from the last line of snippet above: all fields beginning with "attr_" are always be saved and indexed as _fulltext_ (_text_general_) fields.

```xml
<!-- Field to use to determine and enforce document uniqueness. Unless this field is marked with required="false", it will be a required field -->
<uniqueKey>id</uniqueKey>
```

It is also necessary to define unique identification field as shown above.

```xml
 <!-- copyField commands copy one field to another at the time a document
       is added to the index.  It's used either to index the same field differently,
       or to add multiple fields to the same field for easier/faster searching. -->
       <!-- copyField commands copy one field to another at the time a document
        is added to the index.  It's used either to index the same field differently,
        or to add multiple fields to the same field for easier/faster searching.  -->

    <copyField source="jcr_title" dest="text"/>
    <copyField source="jcr_description" dest="text"/>
    <copyField source="jcr_name" dest="text"/>
    <copyField source="jcr_primaryType" dest="text"/>
    <copyField source="sling_resourceType" dest="text"/>
    <copyField source="cqTags" dest="text"/>
    <copyField source="searchDescription" dest="text"/>
    <copyField source="pageImportanceRank" dest="text"/>
    <copyField source="manualCreationDate" dest="text"/>

    <copyField source="cqName" dest="text"/>
    <copyField source="cqParentPath" dest="text"/>
    <copyField source="damRelativePath" dest="text"/>
    <copyField source="description" dest="text"/>
    <copyField source="sellingPriotiry" dest="text"/>
    <copyField source="creationDate" dest="text"/>
    <copyField source="cqTags_asset" dest="text"/> 
```

Sometimes, when there are situations where many fields are required to be saved as one field, or some specific field should be saved in many different ways, **copyFields** are used. 

Example above: _creationDate_ - we want user to be able to search dates by typing full date in search field, but also is he writes only part of that date, he will expect the same results. For us this means that creationDate should be saved as date, but also as text_general (for _fulltext_ search). This is why we copy this field into text.

```xml
<!-- The StrField type is not analyzed, but indexed/stored verbatim. -->
    <fieldType name="string" class="solr.StrField" sortMissingLast="true" docValues="true" />
    <fieldType name="strings" class="solr.StrField" sortMissingLast="true" multiValued="true" docValues="true" />

    <!-- boolean type: "true" or "false" -->
    <fieldType name="boolean" class="solr.BoolField" sortMissingLast="true"/>
    <fieldType name="booleans" class="solr.BoolField" sortMissingLast="true" multiValued="true"/>

    <!--
      Numeric field types that index values using KD-trees.
      Point fields don't support FieldCache, so they must have docValues="true" if needed for sorting, faceting, functions, etc.
    -->
    <fieldType name="pint" class="solr.IntPointField" docValues="true"/>
    <fieldType name="pfloat" class="solr.FloatPointField" docValues="true"/>
    <fieldType name="plong" class="solr.LongPointField" docValues="true"/>
    <fieldType name="pdouble" class="solr.DoublePointField" docValues="true"/>

    <fieldType name="pints" class="solr.IntPointField" docValues="true" multiValued="true"/>
    <fieldType name="pfloats" class="solr.FloatPointField" docValues="true" multiValued="true"/>
    <fieldType name="plongs" class="solr.LongPointField" docValues="true" multiValued="true"/>
    <fieldType name="pdoubles" class="solr.DoublePointField" docValues="true" multiValued="true"/>
    <fieldType name="random" class="solr.RandomSortField" indexed="true"/>

    <!-- since fields of this type are by default not stored or indexed,
       any data added to them will be ignored outright.  -->
    <fieldType name="ignored" stored="false" indexed="false" multiValued="true" class="solr.StrField" />
```


In the block above are field type definitions. I.e. strings is marked as a field which can consist many values.


```*.xml
<!-- A general text field that has reasonable, generic
         cross-language defaults: it tokenizes with StandardTokenizer,
	       removes stop words from case-insensitive "stopwords.txt"
	       (empty by default), and down cases.  At query time only, it
	       also applies synonyms.
	  -->
    <fieldType name="text_general" class="solr.TextField" positionIncrementGap="100" multiValued="true">
      <analyzer type="index">
        <tokenizer class="solr.StandardTokenizerFactory"/>
        <filter class="solr.StopFilterFactory" ignoreCase="true" words="stopwords.txt" />
        <!-- in this example, we will only use synonyms at query time
        <filter class="solr.SynonymGraphFilterFactory" synonyms="index_synonyms.txt" ignoreCase="true" expand="false"/>
        <filter class="solr.FlattenGraphFilterFactory"/>
        -->
        <filter class="solr.LowerCaseFilterFactory"/>
      </analyzer>
      <analyzer type="query">
        <tokenizer class="solr.StandardTokenizerFactory"/>
        <filter class="solr.StopFilterFactory" ignoreCase="true" words="stopwords.txt" />
        <filter class="solr.SynonymGraphFilterFactory" synonyms="synonyms.txt" ignoreCase="true" expand="true"/>
        <filter class="solr.LowerCaseFilterFactory"/>
      </analyzer>
    </fieldType>
```

**For type text_general in the code above it is defined which analyzers and filters are going to be used on its indexing. Similar is done for all fields mentioned in this document.**

It is also possible to define languages this way where different analyzers are used. I.e. stemming does not work the same for every other language as it works for english.

Now we have our configuration set properly to work with Apache Solr. **All Solr configuration files can be found** [here](https://github.com/tadijam64/search-engines-comparison-on-we-retail/tree/master/core/src/resources/solrConfig).

<p align="center">
  <img width="350" height="300" alt="Apache Solr Configuration" src="https://media.giphy.com/media/1bHdnX1QMeQTe/giphy.gif">
</p>
<p align="center">Apache Solr Configuration Hell</a></p>

### Indexing

To be able to work with Solr, these dependencies have to be added (versions can differ):

```*.xml
            <!-- Solr Dependencies -->
            <dependency>
                <groupId>org.apache.servicemix.bundles</groupId>
                <artifactId>org.apache.servicemix.bundles.solr-solrj</artifactId>
                <version>5.4.1_1</version>
            </dependency>
            <dependency>
                <groupId>log4j</groupId>
                <artifactId>log4j</artifactId>
                <version>1.2.17</version>
            </dependency>
            <dependency>
                <groupId>org.noggit</groupId>
                <artifactId>noggit</artifactId>
                <version>0.5</version>
            </dependency>
            <dependency>
                <groupId>org.apache.zookeeper</groupId>
                <artifactId>zookeeper</artifactId>
                <version>3.5.6</version>
            </dependency>
```

<b> Since these dependencies are not all bundles, but jars, and they have some transitive dependencies required, they should be added to the _maven-bundle-plugin_ inside the core module as well. </b>

This is important because AEM functions above the OSGi technology which require special manifest file to be added inside of jar to be considered as a bundle. Then bundles communicate with each other based on Whiteboard pattern. Bundle can be created manually out of the .jar file, but _maven-bundle-plugin_ does that automatically for us.

```*.xml
<plugin>
                <groupId>org.apache.felix</groupId>
                <artifactId>maven-scr-plugin</artifactId>
            </plugin>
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

Note: with this line we have added all dependencies, and with them Solr dependencies should be added as well to this plugin (because of already mentioned reasons).
`<Embed-Dependency>*;scope=compile|runtime</Embed-Dependency>`


The following is a frontend code which allows user to index and search for data with Solr:


```*.html
<form id="solrForm" action="${currentPage.path @ addSelectors=['indexSolrPages'], extension='json', suffix = search.relativePath}" autocomplete="off" method="get" style="display: none;">
        <h3>Solr collection management</h3>
        <button name="indexType" type="submit" value="indexpages" style="background-color:#D43732; border-radius: 8px; display:inline-block;  margin-right:10px">
            Index data
        </button>
        <button name="indexType" type="submit" value="deleteindexdata" style="background-color:#D43732; border-radius: 8px; display:inline-block;">
            Delete index
        </button>
    </form>
    <form id="elasticsearchForm" action="${currentPage.path @ addSelectors=['indexElasticsearchPages'], extension='json', suffix = search.relativePath}" autocomplete="off" method="get" style="display: none;">
        <h3>Elasticsearch index management</h3>
        <button name="indexType" type="submit" value="indexpages" style="background-color:#D43732; border-radius: 8px; display:inline-block;  margin-right:10px">
            Index data
        </button>
        <button name="indexType" type="submit" value="deleteindexdata" style="background-color:#D43732; border-radius: 8px; display:inline-block;">
            Delete index
        </button>
    </form>
    <br>
</section>

<script>
    function yesnoCheck(that) {
        if (that.value == "solr") {
            document.getElementById("solrForm").style.display = "block";
            document.getElementById("elasticsearchForm").style.display = "none";
        } else if (that.value == "elasticsearch") {
            document.getElementById("solrForm").style.display = "none";
            document.getElementById("elasticsearchForm").style.display = "block";
        } else {
            document.getElementById("solrForm").style.display = "none";
            document.getElementById("elasticsearchForm").style.display = "none";
        }
    }
</script>
```


**Now user will be able to do the indexing and searching with Solr on one screen.**


<p align="center">
  <img width="800" height="300" alt="Apache Solr Search" src="https://user-images.githubusercontent.com/21061194/70437795-b4d7b300-1a8c-11ea-8a13-982198da2c9d.png">
</p>
<p align="center">Apache Solr Search</a></p>

To index data, first we have to add configuration where content authors will be able to enter Solr server details. It is done in the following way:

[SolrConfigurationService](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/core/src/main/java/we/retail/core/services/SolrConfigurationService.java)

```*.java
@ObjectClassDefinition(name = "AEM Solr Search - Solr Configuration Service", description = "Service Configuration")
public @interface SolrConfigurationService
{
    @AttributeDefinition(name = "Protocol", description = "Configuration value") //
      String protocolValue() default "http";

    @AttributeDefinition(name = "Solr Server Name", description = "Server name or IP address") //
      String serverName() default "localhost";

    @AttributeDefinition(name = "Solr Server Port", description = "Server Port") //
      String serverPort() default "8983";

    /**
     * This is a collection (index) name in Solr terminology
     */
    @AttributeDefinition(name = "Solr Core Name", description = "Core name in Solr server") //
      String serverCollection() default "gettingstarted";
}
```

These are the details content authors need to enter for us to be able to communicate with _Solr API_.

[SolrServerConfiguration](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/core/src/main/java/we/retail/core/config/SolrServerConfiguration.java)

```*.java
public interface SolrServerConfiguration
{
    String getSolrProtocol();

    String getSolrServerName();

    String getSolrServerPort();

    String getSolrCoreName();
}
```

[SolrServerConfigurationImpl](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/core/src/main/java/we/retail/core/config/impl/SolrServerConfigurationImpl.java)

```*.java
/**
 * Configuration impl class.
 * Values can be set using AEM Web Console - OSGi Configuration
 */
@Component(immediate = true, service = SolrServerConfiguration.class, configurationPolicy = ConfigurationPolicy.REQUIRE)
@Designate(ocd = SolrConfigurationService.class)
public class SolrServerConfigurationImpl implements SolrServerConfiguration
{
    private String solrProtocol;
    private String solrServerName;
    private String solrServerPort;
    private String solrCoreName;

    @Activate
    @Modified
    public void activate(SolrConfigurationService config)
    {
        this.solrProtocol = config.protocolValue();
        this.solrServerName = config.serverName();
        this.solrServerPort = config.serverPort();
        this.solrCoreName = config.serverCollection();
    }

    @Override
    public String getSolrProtocol()
    {
        return this.solrProtocol;
    }

    @Override
    public String getSolrServerName()
    {
        return this.solrServerName;
    }

    @Override
    public String getSolrServerPort()
    {
        return this.solrServerPort;
    }

    @Override
    public String getSolrCoreName()
    {
        return this.solrCoreName;
    }
}
```

**This way content authors can edit Solr server details inside the `system/console/configMgr`:**

<p align="center">
  <img width="1200" height="200" alt="Apache Solr Server" src="https://user-images.githubusercontent.com/21061194/70439164-a9d25200-1a8f-11ea-886d-e84d4876f3ac.png">
</p>
<p align="center">Apache Solr Server Details</a></p>


Request for indexing or deleting indexed data is done by [SolrIndexingServlet](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/core/src/main/java/we/retail/core/servlets/SolrIndexingServlet.java). Code explanation follows:


```*.java
/**
     * This method calls other methods for indexing content or deleting indexed content from Solr server.
     * This is based on user's choice provided in given request.
     * This method writes response of successful or unsuccessful indexing/deleting.
     * @param request
     * @param response
     */
    @Override
    protected void doPost(@Nonnull SlingHttpServletRequest request, @Nonnull SlingHttpServletResponse response)
    {
        response.setContentType(CT_TEXT_HTML);
        String indexType = request.getParameter(PARAM_INDEX_TYPE);
        String url = getSolrServerUrl(this.solrConfigurationService);

        if (indexType.equalsIgnoreCase(PROP_INDEX_TYPE_INDEX))
        {
            indexData(request, response, url);
        }
        else if (indexType.equalsIgnoreCase(PROP_INDEX_TYPE_DELETE))
        {
            deleteData(url, response);
        }
    }
```

**Request parameters are evaluated and depending on the user’s choice, method for indexing data or deleting index are called.**

If **deleting existing data** is required, it is easily done with the following:

```*.java
/**
     * This method takes URL of Solr client to write info response about index data deletion.
     * @param url
     * @param response
     */
    private void deleteData(String url, SlingHttpServletResponse response)
    {
        try (HttpSolrClient server = new HttpSolrClient(url))
        {
            server.deleteByQuery("*:*");
            server.commit();
            response.getWriter().write("<h3>Deleted all the indexes from solr server </h3>");
        }
        catch (SolrServerException | IOException e)
        {
            LOG.error("Exception due to ", e);
        }
    }
```

However, if indexing is requested, it requires more coding.

```*.java
/**
     * This method performs indexing.
     * It is done by taking Solr server URL to create client, index data and return response
     * @param request
     * @param response
     * @param url
     */
    private void indexData(SlingHttpServletRequest request, SlingHttpServletResponse response, String url)
    {
        Resource resource = request.getResource();
        try (HttpSolrClient server = new HttpSolrClient(url); ResourceResolver resourceResolver = resource.getResourceResolver())
        {
            Session session = resourceResolver.adaptTo(Session.class);
            List<AbstractSolrItemModel> indexPageData = this.solrSearchService.crawlContent(session);
            boolean dataIndexed = this.solrSearchService.indexPagesToSolr(indexPageData, server);

            writeResponse(dataIndexed, response);
        }
        catch (Exception e)
        {
            LOG.error("Exception due to ", e);
        }
    }
```

With the data set in the configuration manager, **_HttpSolrClient_** is created. Then two methods are called. First one is called _crawlContent_ because it crawls through the content to return it in shape defined by the **_AbstractSlrItemModel_**.

After that all of returned data is indexed using the _indexPageToSolr_ method. **At the end, response of successful or unsuccessful indexing is returned to user.**

```*.java
/**
     * This method takes session of the resource to perform search in JCR
     *
     * @param session session from servlet's request
     * @return List<AbstractSolrItemModel> with all data to be indexed
     */
    @Override
    public List<AbstractSolrItemModel> crawlContent(Session session) throws RepositoryException
    {
        Map<String, String> predicatesMap = new HashMap<>();
        prepareQuery(predicatesMap);

        PredicateGroup predicates = PredicateConverter.createPredicates(predicatesMap);
        Query query = this.queryBuilder.createQuery(predicates, session);
        SearchResult searchResults = query.getResult();

        LOG.info("Found '{}' matches in CRXDE for query. Indexing process continues.", searchResults.getTotalMatches());
        return createItemsMetadataArray(searchResults);
    }
```


**This method queries all data from our repository to create an ItemsMetadataArray which will then be used for indexing.**


```*.java
/**
     * This method takes search result of content pages and creates a ArrayList of page and asset objects
     * object with properties
     * @param searchResults
     * @return
     * @throws RepositoryException
     */
    @Override
    public List<AbstractSolrItemModel> createItemsMetadataArray(SearchResult searchResults) throws RepositoryException
    {
        List<AbstractSolrItemModel> solrItemList = new ArrayList<>();
        for (Hit hit : searchResults.getHits())
        {
            Resource hitRes = hit.getResource();
            if (hitRes.getResourceType().equals(NT_PAGE))
            {
                SolrPageModel solrPage = hitRes.adaptTo(SolrPageModel.class);
                addItemToArray(solrPage, solrItemList);
            }
            else if (hitRes.getResourceType().equals(NT_DAM_ASSET))
            {
                SolrAssetModel solrAsset = hitRes.adaptTo(SolrAssetModel.class);
                addItemToArray(solrAsset, solrItemList);
            }
        }

        return solrItemList;
    }

    /**
     * This method adds solr objects (pages and assets) to the same list
     * @param solrItem
     * @param solrItemList
     */
    private void addItemToArray(AbstractSolrItemModel solrItem, List<AbstractSolrItemModel> solrItemList)
    {
        if (solrItem != null)
        {
            solrItemList.add(solrItem);
        }
    }
```

**Every result hit is first converted to the correct data that Solr expects (defined earlier in its configuration) and adds that data to the array regardless if that's assets data or pages data.**

This is possible because our array has type of **AbstractSolrItemModel** which is abstract class representing all items in CRXDE. Two classes are inheriting this class and those are **SolrPageModel** and **SolrAssetModel**.

**After this, all data is ready to be indexed. This method is used for indexing:**

```*.java
/**
     * This method connects to the Solr server and indexes page content using Solrj API. This is used by bulk update handler (servlet)
     * @param indexItemData
     * @param server
     * Takes Json array and iterates over each object and index solr
     * @return boolean true if it indexes successfully to solr server, else false.
     * @throws SolrServerException
     * @throws IOException
     */
    @Override
    public boolean indexPagesToSolr(List<AbstractSolrItemModel> indexItemData, HttpSolrClient server) throws SolrServerException, IOException
    {
        if (null != indexItemData)
        {
            for (int i = 0; i < indexItemData.size(); i++)
            {
                SolrInputDocument doc = null;
                if (indexItemData.get(i).getType().equals(NT_PAGE))
                {
                    SolrPageModel pageModel = (SolrPageModel) indexItemData.get(i);
                    doc = createPageSolrDoc(pageModel);
                }
                else if (indexItemData.get(i).getType().equals(NT_DAM_ASSET))
                {
                    SolrAssetModel assetModel = (SolrAssetModel) indexItemData.get(i);
                    doc = createAssetSolrDoc(assetModel);
                }
                server.add(doc);
            }
            server.commit();
            return true;
        }

        return false;
    }

    /**
     * This method gets metadata from page and converts it to Solr page object to create a document
     * @param solrPageModel
     * @return Solr document
     */
    private SolrInputDocument createPageSolrDoc(SolrPageModel solrPageModel)
    {
        SolrInputDocument doc = new SolrInputDocument();

        doc.addField("id", solrPageModel.getId());
        doc.addField("type", solrPageModel.getType());

        doc.addField("jcr_title", solrPageModel.getJcrTitle());
        doc.addField("jcr_created", solrPageModel.getJcrCreated());
        doc.addField("jcr_description", solrPageModel.getJcrDescription());
        doc.addField("cq_lastModified", solrPageModel.getCqLastModified());
        doc.addField("jcr_name", solrPageModel.getJcrName());
        doc.addField("jcr_primaryType", solrPageModel.getJcrPrimaryType());
        doc.addField("sling_resourceType", solrPageModel.getSlingResourceType());
        doc.addField("cqTags", solrPageModel.getCqTags());
        doc.addField("searchDescription", solrPageModel.getSearchDescription());
        doc.addField("pageImportanceRank", solrPageModel.getPageImportanceRank());
        doc.addField("manualCreationDate", solrPageModel.getManualCreationDate());

        return doc;
    }
```


The same is done for assets as well. It works in the simple way. Just create the SolrInputDocument (document) variable and add fields together with its type inside of it.

**Every document is then added to the server. With this indexing is done, and indexed data can be seen on intuitive and free Solr Administrator Interface - http://hostname:8983/solr/.**

One of our documents in the index look like this:


```
{
        "id":"/content/we-retail/ca/en",
        "type":"cq:Page",
        "jcr_title":"English",
        "jcr_created":"2019-11-21T09:58:39Z",
        "cq_lastModified":"2016-09-24T01:25:59Z",
        "jcr_primaryType":"cq:PageContent",
        "sling_resourceType":"weretail/components/structure/page",
        "searchDescription":["Lorem ipsum dolor sit amet, consectetur adipiscing elit. On no twenty spring of in esteem spirit likely estate. Continue new you declared differed learning bringing honoured. At mean mind so upon they rent am walk. Shortly am waiting inhabit smiling he chiefly of in. Lain tore time gone him his dear sure."],
        "pageImportanceRank":5,
        "manualCreationDate":"2018-08-04T12:11:00Z",
        "_version_":1651429020968943616}
```

### Search

We are now ready to search indexed data.


<p align="center">
  <img width="350" height="350" alt="Apache Solr Search" src="https://media.giphy.com/media/26n6WywJyh39n1pBu/giphy.gif">
</p>
<p align="center">Apache Solr Search</a></p>

Same as with Jackrabbit Oak Lucene, search request is handled by the SearchServlet class.

```*.java
/**
     * This method takes request to return search results by querying index on remote Solr server
     * @param request
     * @return list of search results
     */
    private List<ListItem> getSolrResults(SlingHttpServletRequest request)
    {
        List<ListItem> results = new ArrayList<>();
        String fulltext = request.getParameter(PREDICATE_FULLTEXT);
        String searchContentType = request.getParameter(PROP_SEARCH_CONTENT_TYPE);

        SolrQuery query = new SolrQuery();
        addPredicatesToQuery(searchContentType, query, fulltext);

        try (HttpSolrClient server = new HttpSolrClient(getSolrServerUrl(this.solrConfigurationService)))
        {
            QueryResponse response = server.query(query);
            SolrDocumentList resultDocs = response.getResults();

            addResultDocsToResultItemList(resultDocs, request, results);
        }
        catch (SolrServerException | IOException e)
        {
            LOGGER.error("Exception due to ", e);
        }

        return results;
    }
```

After taking the request parameters such as search term (fulltext), _SolrQuery_ is instantiated. After that predicated are added to the _SolrQuery_ variable. When query is ready, _HttpSolrClient_ method is instantiated using already explained configuration and query response is forwarded to the _addResultDocsToResultItemList_ method.

**Depending on users choice, query predicates are set to query _Solr_ index for assets, pages, all content or content by tags.**


```*.java
/**
     * This method takes searchContentType to add different query parameters
     * @param searchContentType
     * @param query
     * @param fulltext
     */
    public static void addPredicatesToQuery(String searchContentType, SolrQuery query, String fulltext)
    {
        if (searchContentType.equalsIgnoreCase(PROP_SEARCH_ASSETS))
        {
            query.setFilterQueries(PROP_SEARCH_TYPE + ":\"" + NT_DAM_ASSET + "\"");
        }
        else if (searchContentType.equalsIgnoreCase(PROP_SEARCH_PAGES))
        {
            query.setFilterQueries(PROP_SEARCH_TYPE + ":\"" + NT_PAGE + "\"");
        }

        if (searchContentType.equalsIgnoreCase(PROP_SEARCH_TAGS))
        {
            query.setQuery("(" + PROP_SEARCH_TAGS_ON_PAGES + ":*" + fulltext + ") OR (" + PROP_SEARCH_TAGS_ON_ASSETS + ":*" + fulltext + ")");
        }
        else
        {
            query.setQuery(PROP_SOLR_QUERY_FULLTEXT + fulltext);
        }
        query.setStart(0);
        query.setRows(10);
    }
```


**After that every result we got from this query is converted to the format expected in users results.**


```*.java
**
     * This method takes lucene query results to create Solr documents ready for indexing
     * @param resultDocs
     * @param request
     * @param results
     */
    public static void addResultDocsToResultItemList(SolrDocumentList resultDocs, SlingHttpServletRequest request, List<ListItem> results)
    {
        ResourceResolver resourceResolver = request.getResourceResolver();

        for (SolrDocument solrDocument : resultDocs)
        {
            String path = solrDocument.getFieldValue("id").toString();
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

**This way user gets the desired results:**

<p align="center">
  <img width="800" height="400" alt="Apache Solr Search Results" src="https://user-images.githubusercontent.com/21061194/70442220-2f590080-1a96-11ea-9cd6-a301d78dcdac.png">
</p>
<p align="center">Apache Solr Search Results</p>

<p align="right"><a href="https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Elasticsearch">Elasticsearch -></a></p>


***




# Would you like to know more?
This is the third part of the multi-part tutorial on this subject. Other parts are the following:

* [Apache Lucene vs. Apache Solr vs. Elasticsearch](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki)
* [Apache Lucene](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Apache-Lucene)
* [Jackrabbit Oak Lucene](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Jackrabbit-Oak-Lucene----AEM)
* [Elasticsearch](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Elasticsearch)
* [Research Results](https://github.com/tadijam64/search-engines-comparison-on-we-retail/wiki/Research-Results)

Also, more practical details of this research are in the **_search-engines-comparison-on-we-retail_** project which is made from a pure curiosity of how systems are today able to handle so much data and recognize valuable information so fast and with such reliability. This is part of my Master's Thesis on Faculty of Organization and Informatics - Varaždin, Croatia.

[Master's Thesis - Implementing Search Engines in Adobe Experience Manager](https://github.com/tadijam64/search-engines-comparison-on-we-retail/blob/master/Tadija%20Malic%20-%20Integracija%20sustava%20pretra%C5%BEivanja%20i%20Adobe%20Experience%20Managera.pdf) is available in Croatian language under the root of this project.

Feel free to contribute to this open source project or contact me regarding any discussions and constructive critics on this or any other technical topics on one of the following profiles:

* [Tadija Malic - Linkedin](https://www.linkedin.com/in/tadijamalic/)
* [Tadija Malic - GitHub](https://github.com/tadijam64)



