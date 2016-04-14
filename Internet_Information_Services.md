---
title: Internet Information Services
permalink: /Internet_Information_Services/
---

Microsoft's Internet Information Services (IIS) is a very commonly used webserver on Windows. See [wikipedia](/:wikipedia:IIS "wikilink") for more information.

Having trouble getting phpMyAdmin working with IIS? [This link](http://www.tjitjing.com/blog/2006/05/php5-with-iis6-on-windows-server-2003.html) may help (especially the user comments, search for "IUSR").

IIS related Articles
--------------------

-   [FAQ 1.4](/FAQ_1.4 "wikilink") Using phpMyAdmin on IIS, I'm displayed the error message: "The specified CGI application misbehaved by not returning a complete set of HTTP headers ...".
-   [FAQ 1.5](/FAQ_1.5 "wikilink") Using phpMyAdmin on IIS, I'm facing crashes and/or many error messages with the HTTP or advanced authentication mode.
-   [FAQ 1.26](/FAQ_1.26 "wikilink") I just installed phpMyAdmin in my document root of IIS but I get the error "No input file specified" when trying to run phpMyAdmin.
-   [FAQ 1.32](/FAQ_1.32 "wikilink") Can I use HTTP authentication with IIS?
-   [FAQ 1.38](/FAQ_1.38 "wikilink") Using IIS the styles are not displayed correctly or I get an error like `...No` `such` `file` `or` `directory` `in` `C:\Php\phpMyAdmin\css\phpmyadmin.css.php` `on` `line` `7` or `Disallowed` `Parent` `Path`.

IIS7 (on Vista) using CGI
-------------------------

There is a known bug that prevents phpMyAdmin from updating data (explanation and hotfix: <http://support.microsoft.com/kb/932385/en-us> ). It will (hopefully) be fixed by the SP1 update.

[Category:Glossary](/Category:Glossary "wikilink") [Category:Server](/Category:Server "wikilink")