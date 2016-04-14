---
title: Debian
permalink: /Debian/
---

Packaging
---------

Debian (and Ubuntu, which uses very same package) packaging tries to setup all stuff for you, so following things can be done automatically:

-   Configuration of web server (works for Apache and lighttpd).
-   Creating of [phpMyAdmin configuration storage](/pmadb "wikilink").
-   Securing setup script.

You can find more details about packaging in [README.Debian](https://aphrodite.kinkhorst.nl/wsvn/debian/phpmyadmin/trunk/debian/README.Debian) (also available in the package as /usr/share/doc/phmyadmin/README.Debian).

Common problems
---------------

### Failure during installation

You might get failure during installation when you install phpMyAdmin together with MySQL server, because the MySQL server is not yet fully functional and [pmadb](/pmadb "wikilink") can not be created.

To fix this simply reconfigure phpmyadmin package after the installation:

`sudo dpkg-reconfigure -plow phpmyadmin`

### Not found (HTTP/404)

You get a 404 "not found" error when you installed phpMyAdmin using apt-get and point your browser at <http://localhost/phpmyadmin/>.

Most likely you did not enable configuration for your webserver during installation. You can reconfigure phpmyadmin package to get the selection again and choose webserver you are using (eg. "Apache 2"):

`sudo dpkg-reconfigure -plow phpmyadmin`

You can also manually install the shipped configuration file to Apache conf.d directory (but the above way is preferred):

`sudo ln -s /etc/phpmyadmin/apache.conf /etc/apache2/conf.d/phpmyadmin.conf`
`sudo /etc/init.d/apache2 reload`