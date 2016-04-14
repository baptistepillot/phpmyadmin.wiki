---
title: phpMyAdmin 2.2.5
permalink: /phpMyAdmin_2.2.5/
---

Released on 23 Mar, 2002.

Release notes
-------------

### Improvements

-   stduser/stdpass are replaced by controluser/controlpass to avoid confusion about what is a "standard user"
-   user management: support for wildcard databases
-   "relation" feature extended to PHP3
-   fulltext/partialtext support in vertical mode
-   support for mysql safe_show_database
-   japanese kanji encoding conversion
-   optional support to let users change their password
-   new language: estonian
-   do not display the true password after a password change
-   support for the tabindex feature (on some browsers) to go directly to the next field when editing
-   remove confirmation stage for multiple OPTIMIZE
-   title improved when no db selected
-   better detection for Opera browser
-   better js for null/not null fields

### Bugfixes

-   missing headers
-   missing settings for the password cookie
-   wrong data by using a table twice
-   PHP3 parse errors
-   missing Create Database link
-   default NOW() for timestamp fields
-   comments not displayed in print view
-   length of float fields
-   selecting a database with blanks in the name
-   records get inserted twice
-   some stats were not valid, depending on the table type
-   always take into account the get_magic_quotes status
-   js bugs with MSIE autocomplete feature

[Category:Releases](/Category:Releases "wikilink") [Category:History](/Category:History "wikilink")