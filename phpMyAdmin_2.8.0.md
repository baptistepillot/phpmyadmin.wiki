Released March 6, 2006.

Release notes
-------------

### Improvements

-   PHP 5.1.2 compatibility
-   Possibility to hide databases
-   Configurable memory limit for [[import|import]]/[[export|export]]
-   Better support for [[CGI|CGI]]
-   Web-based [[setup|Setup]]
-   (rc2) no longer needs a .htaccess in the main directory

### Fixes

-   [[XSS|XSS]] vulnerability (set_theme)
-   mysqli problems with [[zend.ze1_compatibility_mode|:phpini:zend.ze1-compatibility-mode]] enabled
-   setup script did not save the mysql/mysqli extension
-   [[XSS|XSS]] vulnerability (calling directly css files under themes)
-   other [[XSS|XSS]] vulnerabilities (lang, theme, db)

[[Category:History|Category:History]] [[Category:Releases|Category:Releases]]