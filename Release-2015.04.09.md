March 2015 version 0.5-1207.108

As noted on the main page, it is recommended that v0.4 and earlier users remain on v0.4 (Jan 2015), which will continue to be maintained. 

Major changes:
* Compiled against JDK8 - meanining JDK8 must be installed in `/usr/java` as `/usr/java/latest` and `/usr/java/default` - upgrade instructions are [here](https://ikanow.jira.com/wiki/display/INFOSS/Java+upgrade+notes)
* The lowest supported version of elasticsearch is 1.4, which is not backwards compatible with earlier versions: upgrade instructions are [here](https://ikanow.jira.com/wiki/display/INFOSS/Elasticsearch+upgrade+notes)
* The only supported version of Hadoop is MRv1 installed via CDH5, this is not backwards compatible with v0.4- (which used CDH3). The upgrade instructions are [here](https://ikanow.jira.com/wiki/pages/viewpage.action?pageId=67731547).
  * (Annoyingly the next minor release v0.6 (EDIT: this is now called 1.0), will require YARN and work best with HDP, as part of the migration to Aleph2). YARN upgrade instructions [here](https://ikanow.jira.com/wiki/display/INFOSS/Installing+Hortonworks+HDP+2.0+and+integrating+with+Infinit.e)
* From v0.5, the lowest supported MongoDB version is 2.6. The upgrade instructions are here: [here](https://ikanow.jira.com/wiki/display/INFOSS/Elasticsearch+upgrade+notes).
* The harvester javascript engine now uses Nashorn for increased speed - this change is backwards compatible