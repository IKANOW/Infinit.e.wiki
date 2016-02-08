Welcome to the IKANOW community edition (Infinit.e) github wiki!

The web site describing the IKANOW community platform platform is [here](https://ikanow.jira.com/wiki/display/INFOSS/Infinit.e+Overview). We're currently "in between" developer forums, we can be contacted via the [github issues page](https://github.com/IKANOW/Infinit.e/issues) or at support@ikanow.com.

This includes instructions for using yum to download the binaries generated from the sources maintained here: [yum install details](https://ikanow.jira.com/wiki/display/INFOSS/Infinit.e+-+downloading%2C+installing%2C+and+maintaining+the+platform). **Note the recommended URLs for the yum repositories have changed as of Jan 2014, use "yum.ikanow.com" in the URLs in repo files.**

The latest binaries are hosted [here](http://www.ikanow.com/?page_id=9787). An archive of all old releases (starting Jan 2013) is [here](https://ikanow.jira.com/builds/browse/label/release).

The web site describing the Infinit.e REST and Widget APIs is [here](https://ikanow.jira.com/wiki/display/INFAPI/Home).

This page will contain details of all (bi-monthly) releases:

**Important News, May 2015**: Infinit.e is moving into a maintenance cycle as we focus new development efforts on Infinit.e's successor, [Aleph2](https://github.com/IKANOW/Aleph2/wiki/Aleph2-basic-concepts), which will be available in beta ~Q3 2015.

Here is the plan with regard to Infinit.e:
* We recommend existing "v0" community users do not upgrade beyond the latest v0.4 release (Jan 2015). To simplify this, we are leaving the existing YUM repo (yum.ikanow.com/infinit.e-install-repo and /infinit.e-preinstall-repo) pointed at that version. We will be rolling out bug fixes to this release.
* We will continue to build limited new functionality (and bug fixes) to v1.0 and beyond (an increment in minor version number indicates a non-backwards compatible change) - these will be released as open source and can be obtained via different repos (yum.ikanow.com/newest/infinit.e-install-repo and /newest/infinit.e-preinstall-repo). (All our enterprise customers are already at v0.5+, moving shortly to v1.0+)
* For V1 users (v1.0+) requiring/desiring the new functionality provided by Aleph2, it will be possible to use "V2" plugins within V1. These will be documented on the Aleph2 github site as they become available. 

**Release v1.6.1301.0 - January 2016**. v1.6 - updated Logstash to 2.1, improvements to legacy manager UI (inc integration with the new [Aleph2 bucket builder UI](https://github.com/Alex-Ikanow/aleph2_bucket_builder) and SSO).

**Release v1.5.1293.0 - November/December 2015**. v1.5 - misc aleph2/next gen UI integration fixes/improvements.

**Release v1.4.1289.0 - October 2015**. v1.4 - added support for HDP2.3.

**Release v1.4.1286.0 - September 2015**. v1.3 - added support for v2 purge and test harvest functions. 

**Release v1.2.1276.0 - August 2015**. v1.2 - upgraded to tomcat7 support (tomcat6 no longer supported, upgrade instructions [here](https://ikanow.jira.com/wiki/display/INFOSS/Tomcat+upgrade+instructions)). Added optional elasticsearch 1.7 support (upgrade instructions [here](https://ikanow.jira.com/wiki/display/INFOSS/Elasticsearch+upgrade+notes)). The overarching install RPM for v1.2 is available [here](https://ikanow.jira.com/builds/browse/INF-PREOSS-96/artifact/JOB1/Infinit.e-Install-RPM/infinit.e-install-1.2-online.noarch.rpm).

**Release v1.2.1274.0 - July 2015**. v1.1 - Added support for the new OpenCalais format. 

**Release v1.0.1270.0 - June 2015**. v1.0 - Added support for forthcoming "next gen UI", and dual support for YARN and MRv1 (on both CDH5 and HDP2.x, though HDP is recommended due to its support for storm which will be required by aleph2 - YARN upgrade instructions are [here](https://ikanow.jira.com/wiki/display/INFOSS/Installing+Hortonworks+HDP+2.0+and+integrating+with+Infinit.e)).

[Release v0.5.1207.108](https://github.com/IKANOW/Infinit.e/wiki/Release-2015.04.09) - March 2015. v0.5 upgrades a number of core technologies (Elasticsearch, Java, MonogDB, Hadoop). As noted above, v0.5+ lives in a different repository and it is recommended that v0.4- users remain at v0.4 (which will get the same bug fixes as v0.5+)

[Release v0.4.1207](https://github.com/IKANOW/Infinit.e/wiki/Release-2015.01.28) - Jan 2015, highlights: Technology updates to elasticsearch 1.4, Further custom/source editing integration, Templated source widget, support for command-line scripting, Shareable saved queries and pivots (=query settings/sources)

[Release v0.4.1154](https://github.com/IKANOW/Infinit.e/wiki/Release-2014.11.13) - November 2014, highlights: Technology upgrades to elasticsearch 1.0 (1.3 supported), MongoDB 2.6, Java 7; [Ability to run custom jobs over records](https://ikanow.jira.com/wiki/display/INFAPI/GUI+Utilities+-+Plugin+Manager); A monitoring UI for custom jobs; [Support for CORS-compliant access](https://ikanow.jira.com/wiki/display/INFAPI/3rd+Party+App+Integration+-+Example); [Documents and the results of Hadoop jobs can now be viewed from the Kibana-based Record Analyzer](https://ikanow.jira.com/wiki/display/INFAPI/Record+Analyzer).

[Release v0.3.1088](https://github.com/IKANOW/Infinit.e/wiki/Release-2014.09.18) - September 2014, highlights: [Support for viewing docs and custom results in Kibana](https://ikanow.jira.com/wiki/display/INFAPI/8.+Visualization+Widgets), [Distributed logstash processing](https://ikanow.jira.com/wiki/display/INFAPI/Logstash+extractor), [Alpha Federated query capability - add results from external APIs to query results](https://ikanow.jira.com/wiki/display/INFAPI/Federated+Query+Source), [Substitution variables for more secure use of access credentials in sources](https://ikanow.jira.com/wiki/display/INFAPI/Substitution+variables).

[Release v0.3.1014](https://github.com/IKANOW/Infinit.e/wiki/Release-2014.07.03) - July 2014, highlights: [Read/write functionality for shares](https://ikanow.jira.com/wiki/display/INFAPI/Social+-+Share+-+Add+-+Community), [A new "self merge" mode for custom Hadoop plugins](https://ikanow.jira.com/wiki/display/INFOSS/Hadoop+Plugin+Guide#HadoopPluginGuide-Mappingpreviousoutput(selfmerge)-AdvancedTopics)

[Release v0.3.996](https://github.com/IKANOW/Infinit.e/wiki/Release-2014.05.19) - May 2014, v0.3 - Major release of new functonality: Upgrade to elasticsearch 1.0; A new more lightweight [Record object](https://ikanow.jira.com/wiki/display/INFAPI/Record+objects), ingested via [Logstash](https://ikanow.jira.com/wiki/display/INFAPI/Logstash+extractor) and visualized via [Kibana](https://ikanow.jira.com/wiki/display/INFAPI/Record+Analyzer); A new [incremental Map/Reduce mode](https://ikanow.jira.com/wiki/display/INFOSS/Hadoop+Plugin+Guide) allowing modification of the data generated from previous runs. **This upgrade requires additional steps, details inside**

[Release v0.2.942 2014-03-11](https://github.com/IKANOW/Infinit.e/wiki/Release-2014.03.11) - March 2014 release, highlights: Ability to join efficiently data from custom analytics/document sources, with either [new custom plugins, particularly using the built-in Hadoop/javascript scripting engine](https://ikanow.jira.com/wiki/display/INFAPI/Javascript+Engine+for+Plugin+Manager) or [new sources](https://ikanow.jira.com/wiki/display/INFAPI/Lookup+tables). [Ability to read directly from HDFS in custom plugins](https://ikanow.jira.com/wiki/display/INFOSS/Hadoop+Plugin+Guide#HadoopPluginGuide-ReadingFromFiles-AdvancedTopics).

[Release v0.2.911 2014-02-13](https://github.com/IKANOW/Infinit.e/wiki/Release-2014.02.13) - February 2014 release, minor bug fixes and enhancements (source builder improvements, Hadoop performance). **Note it is recommended to upgrade the DB RPM in addition to the usual 3 RPMs, this can be done without restarting the DB as described in the release page.**

[Release v0.2.882 - 2014-01-10](https://github.com/IKANOW/Infinit.e/wiki/Release-2014.01.10) - January 2014 release, minor bug fixes and enhancements only, **Note it is recommended to upgrade infinit.e-hadoop-installer in addition to the usual 3 RPMs. a breaking change to the uploaded Hadoop JARs requiring their recompilation, and a minor breaking change to the custom job query format - see details inside.**

[Release v0.2.850 - 2013-12-16](https://github.com/IKANOW/Infinit.e/wiki/Release-2013.12.16) - December 2013 release, minor bug fixes only, **plus one major bug fix for an issue that only affects new instances built from the November release**. **Note includes a minor breaking change to _"pipeline"_ sources that used the field "docGeo", which has been renamed "geotag".**

[Release v0.2.835 - 2013-11-21](https://github.com/IKANOW/Infinit.e/wiki/Release-2013.11.21) - November 2013 release, minor bug fixes and enhancements only

[Release v0.2.805 - 2013-10-10](https://github.com/IKANOW/Infinit.e/wiki/Release-2013.10.10) - October 2013 release: [Alpha release of new source pipeline harvest process](https://ikanow.jira.com/wiki/display/INFAPI/Source+Pipeline+Documentation)

[Release v0.1.8009 - 2013-08-29](https://github.com/IKANOW/Infinit.e/wiki/Release-2013.08.29) - September 2013 release, minor bug fixes only.

[Release-v0.1.7991 - 2013-08-13](https://github.com/IKANOW/Infinit.e/wiki/Release-2013.08.13) - August 2013 release, highlights: [Ability to harvest directly from shares or custom task results](https://ikanow.jira.com/wiki/display/INFAPI/Using+the+File+Harvester), [A better debug environment within the Plugin Manager](https://ikanow.jira.com/wiki/display/INFAPI/GUI+Utilities+-+Plugin+Manager), [A new less intrusive administrator account type](https://ikanow.jira.com/wiki/display/INFAPI/Infinit.e.Manager+-+People) (beta). **Note includes a breaking change to the uploaded Hadoop JARs requiring their recompilation, details inside.**

[Release-v0.1.7714 - 2013-07-01](https://github.com/IKANOW/Infinit.e/wiki/Release-2013.07.01) - July 2013 release, highlights: Mostly just minor bug fixes, plus a couple of copy/paste functions: the ability to copy a link describing the current workspace to the clipboard for sharing/retrieval, and the ability to snapshot individual widgets to an image that can be copied, or saved to file.

[Release-v0.1.7552 - 2013-06-11](https://github.com/IKANOW/Infinit.e/wiki/Release-2013.06.11) - June 2013 release, highlights: [Source Editor improvements](https://ikanow.jira.com/wiki/display/INFAPI/Infinit.e.Manager+-+Sources), [Ability to launch the GUI into a specified query via the URL](https://ikanow.jira.com/wiki/display/INFAPI/Override+the+GUI+setup+from+the+URL).

[Release-v0.1.7362 - 2013-05-07](https://github.com/IKANOW/Infinit.e/wiki/Release-2013.05.07) - May 2013 release, highlights: [Support for exporting Mahout vectors to HDFS](https://ikanow.jira.com/wiki/display/INFAPI/GUI+Utilities+-+Plugin+Manager), [A drag and drop framework for the main GUI, including example implementations in the significance/sentiment/event graph widgets](https://ikanow.jira.com/wiki/display/INFAPI/Special+Widget+Information#SpecialWidgetInformation-widgetdragdrop), [Support for harvesting from S3](https://ikanow.jira.com/wiki/display/INFAPI/Using+the+File+Harvester), [Opened access to document content storage](https://ikanow.jira.com/wiki/display/INFAPI/Document+Contents+JSON+Format). **Note includes a change to the elasticsearch index naming convention, which may require action, see the release page.**

[Release-v0.1.7213 - 2013-04-02](https://github.com/IKANOW/Infinit.e/wiki/Release-2013.04.02) - April 2013 release, highlights: Upgraded to version 0.19 of elasticsearch, [Open Source release of "1-click importer" Chrome extension](https://github.com/IKANOW/Infinit.e/tree/master/utility/chrome.extension.source-updater), Some minor GUI performance/clarity improvements, [Added the ability to query on entity and association sentiment](https://ikanow.jira.com/wiki/display/INFAPI/Knowledge+-+Query+-+Query+Terms#Knowledge-Query-QueryTerms-Entities) **Note includes a change to the elasticsearch RPM, and a (minor) breaking change to the harvesting framework.**

[Release-v0.1.7006 - 2013-03-11](https://github.com/IKANOW/Infinit.e/wiki/Release-2013.03.11) - March 2013 release, highlights: [Alpha release of "moments", per-entity temporal aggregations](https://ikanow.jira.com/wiki/display/INFAPI/Knowledge+-+Query+-+Output+options#Knowledge-Query-Outputoptions-Moments), [Visual and functional improvements to the widgets](https://ikanow.jira.com/wiki/display/INFAPI/Quickstart), [Basic security framework for sharing](https://ikanow.jira.com/wiki/display/INFAPI/Share+JSON+Format). **Note includes a change to the DB RPM, and a (very minor) breaking change to the alias framework.**

[Release-v0.1.6852 - 2013-02-06](https://github.com/IKANOW/Infinit.e/wiki/Release-2013.02.06) - February 2013 release, highlights: [Integrated query scoring options with GUI](https://ikanow.jira.com/wiki/display/INFAPI/Knowledge+-+Query+-+Scoring+Parameters), performance improvements to the harvester, [Manual entity aliasing framework](https://ikanow.jira.com/wiki/display/INFAPI/Knowledge+-+Document+-+Query+-+Manual+Aliases).

[Release-v0.1.6643 - 2013-01-07](https://github.com/IKANOW/Infinit.e/wiki/Release-2013.01.07) - January 2013 release, highlights: [Improvements to query scoring options](https://ikanow.jira.com/wiki/display/INFAPI/Knowledge+-+Query+-+Scoring+Parameters).

[Release-v0.1.6410 - 2012-12-07](https://github.com/IKANOW/Infinit.e/wiki/Release-2012.12.07) - December 2012 release, highlights: Beta release of Query Metrics widget, [official CentOS6 compatibility for online installation](https://ikanow.jira.com/wiki/display/INFOSS/Infinit.e+-+downloading+and+installing+the+platform), easier single-node Hadoop support (["local_mode"](https://ikanow.jira.com/wiki/display/INFOSS/2+-+infinit.e-hadoop-installer.offline+or+.online)), [support for API keys](https://ikanow.jira.com/wiki/display/INFAPI/Infinit.e.Manager+-+People), [support for JSONP](https://ikanow.jira.com/wiki/display/INFAPI/API+Framework#Overview), support for ingesting JSON files.

(No November 2012 release, paternity leave!)

[Release-v0.1.6074 - 2012-09-28](https://github.com/IKANOW/Infinit.e/wiki/Release-2012.09.28) - October 2012 release, highlights: Beta release of the [Java driver](https://github.com/IKANOW/Infinit.e/tree/master/core/infinit.e.data_model/src/com/ikanow/infinit/e/data_model/driver), a useful [Javascript prototyping engine for Hadoop](https://github.com/IKANOW/Infinit.e/tree/master/utility/infinit.e.hadoop.prototyping_engine), and a [security layer](https://ikanow.jira.com/wiki/display/INFAPI/Transforming+data+with+JavaScript) to prevent data leakage from harvester scripts.

[Release-v0.1.5883 - 2012-08-29](https://github.com/IKANOW/Infinit.e/wiki/Release-2012.08.29) - September 2012 release, highlights: [A new all-purpose keyphrase extractor](https://ikanow.jira.com/wiki/display/INFAPI/Enrichment+engines), [support for sorting and limiting Map/Reduce results](https://ikanow.jira.com/wiki/display/INFAPI/Custom+-+Map+Reduce+-+Schedule+Job), [more fine-grained control over field indexing](https://ikanow.jira.com/wiki/display/INFAPI/Source+configuration+objects), [a new Hadoop splitter library that increases performance by x20 for typical Infinit.e clusters](https://ikanow.jira.com/wiki/display/INFOSS/Hadoop+Plugin+Guide), and [a new Chrome extension that allows "1-click" source import](https://ikanow.jira.com/wiki/display/INFAPI/Chrome+Source+Extension).

[Release-v0.1.5728 - 2012-08-01](https://github.com/IKANOW/Infinit.e/wiki/Release-2012.08.01) - August 2012 release, highlights: [a new integrated user/community/source manager GUI](https://ikanow.jira.com/wiki/display/INFAPI/Infinit.e.Manager), [SSL support](https://ikanow.jira.com/wiki/display/INFOSS/Installing+SSL+into+the+Interface+Engine), [Tika support for web-accessible "office" documents](https://ikanow.jira.com/wiki/display/INFAPI/Enrichment+engines).

(No July 2012 release, summer holidays!)

[Release-v0.1.5352 - 2012-06-05](https://github.com/IKANOW/Infinit.e/wiki/Release-2012.06.05) - June 2012 release, highlights: [xpath support for web metadata generation](https://ikanow.jira.com/wiki/display/INFAPI/Unstructured+Analysis+-+Overview), [hadoop plugin manager gui](https://ikanow.jira.com/wiki/display/INFAPI/GUI+Utilities+-+Plugin+Manager), [hadoop test harness](https://ikanow.jira.com/wiki/display/INFOSS/Hadoop+Plugin+Guide). 

[Release-v0.1.4993 - 2012-05-03](https://github.com/IKANOW/Infinit.e/wiki/Release-2012.04.10) - May 2012 release, highlights: [entity/association filter in the API and GUI](https://ikanow.jira.com/wiki/display/INFAPI/Knowledge+-+Query+-+Output+options); [a new harvest module supporting link scraping](https://ikanow.jira.com/wiki/display/INFAPI/Using+the+Feed+Harvester).

[Release-v0.1.4776 - 2012-04-10](https://github.com/IKANOW/Infinit.e/wiki/Release-2012.04.10) - Removed probably-not-distributable-binaries + a few bug fixes.

[Release-v0.1.4748 - 2012-04-04](https://github.com/IKANOW/Infinit.e/wiki/Release-2012.04.04) - [First OSS release](https://ikanow.jira.com/wiki/display/INFOSS/Infinit.e+Overview).