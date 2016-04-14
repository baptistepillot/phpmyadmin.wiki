---
title: phpMyAdmin 2.8.0
permalink: /phpMyAdmin_2.8.0/
---

Released March 6, 2006.

Release notes
-------------

### Improvements

-   PHP 5.1.2 compatibility
-   Possibility to hide databases
-   Configurable memory limit for [import](/import "wikilink")/[export](/export "wikilink")
-   Better support for [CGI](/CGI "wikilink")
-   Web-based [setup](/Setup "wikilink")
-   (rc2) no longer needs a .htaccess in the main directory

### Fixes

-   [XSS](/XSS "wikilink") vulnerability (set_theme)
-   mysqli problems with [zend.ze1_compatibility_mode](/:phpini:zend.ze1-compatibility-mode "wikilink") enabled
-   setup script did not save the mysql/mysqli extension
-   [XSS](/XSS "wikilink") vulnerability (calling directly css files under themes)
-   other [XSS](/XSS "wikilink") vulnerabilities (lang, theme, db)

[Category:History](/Category:History "wikilink") [Category:Releases](/Category:Releases "wikilink")