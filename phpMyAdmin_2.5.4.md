---
title: phpMyAdmin 2.5.4
permalink: /phpMyAdmin_2.5.4/
---

Released January 23rd, 2005.

Release notes
-------------

### MySQL 4.1 Note

-   phpMyAdmin"s MySQL 4.1 support is still experimental

### Improvements

-   InnoDB support in Relation view
-   Login to arbitrary server
-   Sort results by index
-   Bookmarks for all users (public bookmarks)
-   "Select" page becomes "Search"
-   Compression of large Exports
-   Execute uploaded gzip/bzip"d SQL-files
-   Query window: new Edit button
-   Add Bookmark option to query window/tab
-   multi-row delete in browse mode
-   Icons links for index management
-   docSQL support must be explicitely enabled
-   new languages: Persian, Bosnian

### Fixes

-   no LOCK TABLES in db-specific privileges
-   BINARY as an operator
-   negative LIMIT
-   out of memory on extended inserts
-   separately export constraints, to avoid trouble on import
-   left frame was not refreshed when selecting a db from the super-user interface of databases
-   extra AND was generated on older PHP versions
-   could not delete a user that did not have WITH GRANT OPTION
-   PDF schema: when not selected, "Show color" now avoids all color on output
-   font size and Safari
-   export of partial results and aliases: table name was wrong
-   password was not kept when modifying user
-   row markers and Opera 7.20
-   tree view for Opera and Konqueror
-   avoid output buffering for PHP3
-   javascript errors when browsing a foreign table
-   Safari and fonts
-   scratchboard PDF editor and switching paper sizes

[Category:History](/Category:History "wikilink") [Category:Releases](/Category:Releases "wikilink")