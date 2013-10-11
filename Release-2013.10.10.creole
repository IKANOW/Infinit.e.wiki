Release notes for v0.2-805 (pre-install: v0.2-61) (note the change in version format, this is due to a recent move from SVN to git - the version number is now a build number).

New functionality and technology upgrades:
# INF-2183: "Harvester: date parsing improvements (support Excel dates and also some natural language support)"
# INF-2182: "UI infrastructure: as a foreign user, I would like a localization infrastructure in place across the main GUI, management framework, GUI utilities, and widgets" (built outline framework for manager, filled in with source editor only)
# INF-2177: "Plugin manager: broke it with max splits set to INT_MAX"
# INF-2173: "Harvest engine: rss search config was trying to do arithmetic on maxDocsPerCycle when it was set to max docs"
# INF-1929: "Source builder: convert the existing server code to use the new source builder format, re-using code components as much as possible (no new functionality for now)" (currently in alpha, use at own risk)
# INF-1883: "Source Builder GUI: basic framework" (covers changes to source editor to handle source pipeline)

Bug fixes and improvements:
# INF-2228: "User Experience: The left and right keyboard arrows toggle between widgets even when modifying a textbox within a widget."
# INF-2227: "Limit number of artefacts displayed in main GUI, and in event graph widget"
# INF-2203: "Database harvester: doesn't work with Oracle, Theo has fixed, need to re-integrate patch into core"
# INF-2199: "Moved distributed transaction/application lock utilities to data model"
# INF-2191: "Harvester: testing doesn't work on zip files because of classpath issues (gridfs from shared loader loads mongodb which has already been loaded from standard loader)"
# INF-2192: "Communities: currently adding a child of a child messes up the index (it appears the add alias operation does not support aliasing)"
# INF-2194: "As a devops I would like a configurable logging infrastructure" (add tomcat logging on errors or failures)
# INF-2179: " Community manager: has (pending delete) stopped being appended to communities?" (was just display bug)
# INF-2176: "File harvester: "Un-terminated quoted field at end of CSV line:au.com.bytecode.opencsv.CSVParser.parseLine:-1 (Occurences: 1)" shoudl only affect that one line"
# INF-2163: "Removed a commented out block and some unused imports in GUI code after earlier community handling fixes"
# INF-2160: "AuthUtils.isAdmin() failed intermittently"
# INF-2019: "API/Management GUI: api key is a disaster, since it can collide. Should probably auto-generate (plus display in the gui) .. maybe only allow admin to specify it, users have to auto-generate" (for now only change: in secure mode, only admins can create API keys)
# INF-1314 "Social: community objects aren't updated when a user updates their profile (ALSO: Change in ownership doens't change owner's full name...) ALSO2: change in username does not update display name on comms they already own"
