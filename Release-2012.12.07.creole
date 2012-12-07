Release notes for v0.1.XXX:

New functionality and technology upgrades:
# (INF-1817) Support for CentOS6 (Amazon 12.08) - online installs only.
# (INF-1795) API support for JSONP.
# (INF-1777) Added the ability to run Hadoop JARs via the core server without installing Hadoop (ie in a single thread) - useful for single-node installs.
# (INF-1203) Alpha release of manual entity/synonym specification (work-in-progress still, Beta should be available next month).
# (INF-1059) Beta release of the query browser widget, allows analysis of source metadata, entities, and associations returned from queries.
# (INF-513) Support for API keys

Bug fixes and improvements:
# (INF-1826) Fixed bug encoding foreign characters (JVM default encoding needs to be overridden to UTF-8)
# (INF-1825) XML ouput was broken by recent jar file change, updated Jackson library to 1.8.10.
# (INF-1802) Fix (workaround) for issue with new security layer breaking some Javascript calls. Access to all JARs on filesystem via javascript is allowed, except those in Hadoop directory.
# (INF-1761) (also github issue 1) Replaced internal Base64 encoding class with apache commons' version
# (INF-1714) Allow configuration of AlchemyAPI and OpenCalais on a per-source basis (and infrastructure to support configuration of other extractors)
# (INF-1085) Fixed social/person/update/email format bug.
# (INF-956) Provided "hidden" support for disabling aggregations (to workaround overloaded ElasticSearch clusters)

