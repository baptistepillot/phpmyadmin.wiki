---
title: phpMyAdmin 2.4.0
permalink: /phpMyAdmin_2.4.0/
---

Released February 23, 2003.

Release notes
-------------

### Some improvements

-   [PDF schema](/PDF_schema "wikilink")
    -   new data dictionary
    -   support for deleting a PDF page definition
    -   better browser support
-   [cookie login](/auth_types#cookie "wikilink"): login error message
-   new server/user management interface with sub-pages
    -   more intuitive [interface](/interface "wikilink")
    -   interface to most MySQL status variables
    -   server traffic & query statistics
    -   support new MySQL 4 privileges
    -   support for user resource limits
    -   privileges may now be edited without reloading the user tables
    -   copy user profiles
-   [export](/export "wikilink")
    -   export to [LaTeX](/export#LaTeX "wikilink") format
    -   better handling of [charset](/charset "wikilink") conversion
    -   better output order of inserts/creates
    -   export results of any single-table SELECT
-   option to only copy data (append) to a table
-   better handling of confirmation requests (bookmarks) and LIMIT
-   support EXTRACT ... FROM
-   check/uncheck all for field selection
-   moving cursor with ctrl/arrows in table creation and row editing
-   images in PNG format where possible
-   display UPDATE SQL statement after a row edit
-   in Select sub-page, drop-down for ENUMs
-   support for compressed connections to the MySQL server
-   upload of binary file into a field
-   new documentation layout
-   (for phpMyAdmin developers) interface to DBG extension for debugging/profiling
-   show blob size

### Some fixes

-   output handler warning for PHP &gt;= 4.3.0
-   usernames with "@" character
-   links or submit buttons for db search results
-   warning for [bzip2](/bzip2 "wikilink") problem of PHP 4.2.1
-   wrong "Back" links
-   UNION processing generated undefined variables
-   handling of "LOCAL" in recent MySQL versions for LOAD DATA INFILE
-   wrong drop-down for foreign keys in Select sub-page
-   wrong charset information in [XML exports](/export#XML "wikilink")
-   parsing error for the single quote case
-   problem with [SQL validator](/SQL_validator "wikilink") interface
-   wrong parsing of INTERVAL and AUTO_INCREMENT
-   no longer allow invalid options like UNSIGNED in SET/ENUM
-   problem entering comments in [relation view](/relation#Relation_view "wikilink")
-   fix for [kanji encoding](/kanji_encoding "wikilink") problem
-   empty field names on add fields page caused problems
-   the quicklinks on top of each page are now pointing to the default tabs
-   problem with recieving the database list with MySQL &gt;= 4.0.2-alpha
-   adjusted [font sizes](/font_size "wikilink") for Opera 7 for Windows and Konqueror
-   problems with editing the contents of the SQL query boxes with Opera 7 for Windows
-   [query-by-example](/query-by-example "wikilink") and only one table
-   do not display edit link for database-independent queries
-   fix some of the problems with record counting

[Category:History](/Category:History "wikilink") [Category:Releases](/Category:Releases "wikilink")