---
title: FAQ 1.20
permalink: /FAQ_1.20/
---

I receive the error "cannot load [MySQL extension](/mysql "wikilink"), please check PHP Configuration".
-------------------------------------------------------------------------------------------------------

To connect to a [MySQL](/MySQL "wikilink") server, [PHP](/PHP "wikilink") needs a set of MySQL functions called "MySQL extension". This extension may be part of the PHP distribution (compiled-in), otherwise it needs to be loaded dynamically. Its name is probably mysql(i).so or php_mysql(i).dll. [phpMyAdmin](/phpMyAdmin "wikilink") tried to load the extension but failed.

Make sure that the extension files do exist in the folder which the "extension_dir" points to and that the corresponding lines in your php.ini are not commented out. See [phpinfo()](/:php:phpinfo "wikilink") for where you can find those files.

Usually, on \*ix systems the problem is solved by installing a software package called `PHP-MySQL`, `libapache2-mod-php5`, or something similar.

[1.20](/Category:FAQ "wikilink")

------------------------------------------------------------------------

I spent the last couple of days trying to get phpMyAdmin working. My OS is Windows 7 64 bit. The Apache server is version 2.2 (downloaded installer httpd-2.2.17-win32-x86-openssl-0.9.8o.msi). PHP version is PHP 5.3.6 (cli) (built: Mar 17 2011 10:37:07). MySQL version is 5.5 (downloaded installer mysql-5.5.12-winx64.msi).

Everything appeared to install and run correctly. Apache and MySQL were running as a service. PHP appeared to be OK. However after successfully going through the configuration of phpMyAdmin, when I tried to start it I got the “cannot load mysql extension” error.

I combed through a lot of documentation and forums. Thanks to all for posting your experiences. Here is what I tried and how I finally got it working.

Remember that in Win7 /64 bit there are no “Windows” and “WINNT” directories. Apache should be in “Program Files (x86)”, MySQL should be in “Program Files” and I put PHP in folder “C:\\PHP”.

One person advised that the PHP directories be placed at the beginning of the PATH. I figured why not so I opened a command window and changed PATH so that the first four entries are:

PATH C:\\PHP\\;C:\\PHP\\ext;C:\\Program Files\\MySQL\\MySQL Server 5.5\\bin;C:\\Program Files\\MySQL\\MySQL Server 5.5\\lib; %PATH%

Another person advised that in your Apache httpd.conf file set your PHP section to something like this:

`LoadFile "C:/php/php5ts.dll"`
`LoadModule php5_module "C:/php/php5apache2_2.dll"`
<IfModule php5_module>
`    PHPIniDir "C:/PHP"`
`   `<Location />
`       AddType text/html .php .phps`
`       AddHandler application/x-httpd-php .php`
`       AddHandler application/x-httpd-php-source .phps`
`   `</Location>
</IfModule>

Ensure that the dll files actually do exist in the directories specified and adjust them if necessary.

However, the final piece of the puzzle is in the php.ini file. You need to comment out the PostGres extensions as follows:

`;[PHP_PGSQL]`
`;extension=php_pgsql.dll`

(Thanks to homiesimpson@gmail.com in thread <http://www.apachelounge.com/viewtopic.php?t=3180> ) for this final bit of information.

If you are working on Win7 64 bit and having trouble give this a whirl.