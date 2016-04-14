---
title: phpMyAdmin 2.6.4
permalink: /phpMyAdmin_2.6.4/
---

Released September 10, 2005.

Release notes
-------------

### Improvements

-   Foreign-key dropdowns can be more customized
-   [Export](/Export "wikilink"): configurable filename templates
-   Display column comments while editing data
-   [Transformations](/Transformations "wikilink"): new hexadecimal mode
-   [HTTP auth](/auth_types#http "wikilink"): support [FastCGI](/FastCGI "wikilink")
-   [Themes](/Themes "wikilink"): can now have different theme per server
-   OLD_PASSWORD in the list of functions
-   Better messages when checking numerical input
-   Allow adding DROP TABLE when copying databases
-   Better support of information_schema
-   Various interface [CSS](/CSS "wikilink") improvements
-   Tree subgroups in left panel database selector
-   Documentation: links and anchors to every FAQ item
-   Table comments move to page header
-   [Export](/Export "wikilink"): configurable default charset
-   Removed warning about PmaAbsoluteUri not set

### Fixes

-   Database search in [MySQL](/MySQL "wikilink") 5.0.x on fields without a charset
-   Invalid "normal" cursor style
-   Browsing state when deleting multiple rows
-   Support bigger queries in print view, insert row, export results
-   Unsaved changes to relations were lost when changing display field
-   Exporting under [IE](/IE "wikilink") 6 (Windows XP SP2)
-   Better catching of parse errors in config file
-   [XSS](/XSS "wikilink") on the cookie-based login panel
-   Show all while browsing foreign values
-   Escaping of special characters in ENUM or SET
-   [XSS](/XSS "wikilink") on table creation page
-   Using [mysqli](/mysqli "wikilink") extension with [MySQL](/MySQL "wikilink") 4.0.x
-   "empty result set" message was sometimes not returned
-   Incorrect message "You should define a primary key"
-   Abide cfg\['Lang'\] settings even if using [MySQL](/MySQL "wikilink") &gt; 4.1.x
-   [XSS](/XSS "wikilink") on username ([cookie-based login](/auth_types#cookie "wikilink"))

[Category:History](/Category:History "wikilink") [Category:Releases](/Category:Releases "wikilink")