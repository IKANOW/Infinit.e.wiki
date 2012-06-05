Release notes for v0.1.5189:

New functionality and technology upgrades:
# (INF-1452) Xpath support in the Unstructured Analysis Handler
# (INF-1477) Hadoop plugin manager GUI and test infrastructure

Bug fixes and improvements:
# (INF-1480) Hadoop plugin manager improvement - reporting job status
# (INF-1495) Changed sharding keys for entity and association filter tables
# (INF-1496) Fix for obscure geo ontology lookup bug
# (INF-1485) Widget uploader was using legacy API REST functions, as a result widget updates didn't work
# (INF-1493) Fixed DB install bugs (EC2 mode only)
# (INF-1468, 1464) Improvements to Hadoop infrastructure (allow all nodes to start jobs, increase job check frequency)
# (INF-1479) OSS compliance: completed actions from OpenLogic audit
# (INF-1301) Allow specification of a max documents per source (as new docs are harvested, the oldest ones are removed), also improved doc deletion framework allowing entity counts to be kept in sync across deletions
# (INF-1469) Hadoop API improvements (use title as well as _id as primary key)
# (INF-1442) Source management: prevent source updates from overwriting key fields (especially when they're in use!)
# (INF-1470) Source improvements: (1) Improved source key format, for long URLs the key was unwieldy (2) Improved source security, authentication and scripts are now by default private
# (INF-1463) Feed harvester: improved RSS metadata object format, improved general support for different types with the same (doc) metadata name
# (INF-1427) Fixed GUI bug where widget tabs were truncated if the names were too long.
