---
title: php.ini
permalink: /php.ini/
---

**php.ini** is the name of the **PHP configuration file**. Normally you will find the **php.ini** file on \*nix systems in `/etc/php.ini` (or `/etc/php5/`<flavour>`/php.ini`) and on Windows systems in the PHP installation directory, e.g., `c:\php5\php.ini` or in the windows system folder like `c:\windows\php.ini`. Some kits load it from `...\apache\bin\php.ini` . On some systems (specifically Windows), you may have several copies of php.ini -- only one of which actually affects your system. Make sure you modify the correct one. To determine where your php.ini is, look at the output of `phpinfo()` -- phpMyAdmin includes the file phpinfo.php for just this purpose (but it is not enabled by default).

Related articles
----------------

-   [FAQ 1.22](/FAQ_1.22 "wikilink") I don't see the "Location of text file" field, so I cannot upload.
-   [FAQ 1.32](/FAQ_1.32 "wikilink") Can I use HTTP authentication with IIS?
-   [FAQ 2.3](/FAQ_2.3 "wikilink") The error message "Warning: MySQL Connection Failed: Can't connect to local MySQL server through socket '/tmp/mysql.sock' (111) ..." is displayed. What can I do?
-   [FAQ 2.8](/FAQ_2.8 "wikilink") I get "Missing parameters" errors, what can I do?
-   [FAQ 4.3](/FAQ_4.3 "wikilink") I get errors about not being able to include a file in /lang or in /libraries.

See [:php:configuration\#configuration.file](/:php:configuration#configuration.file "wikilink")

[Category:Configuration](/Category:Configuration "wikilink") [Category:Glossary](/Category:Glossary "wikilink")