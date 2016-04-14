---
title: SSL
permalink: /SSL/
---

MySQL and [phpMyAdmin](/phpMyAdmin "wikilink") allow the optional configuration of SSL to secure communications between the MySQL server and the webserver running phpMyAdmin. See configuration option [`$cfg['Servers'][$i][ssl]`](http://docs.phpmyadmin.net/en/latest/config.html#cfg_Servers_ssl) (and the few related directives that follow) for more details. This may require additional configuration and creating/installing the proper certificates.

phpMyAdmin also allows forcing SSL for connections between the client (your web browser) and the web server. Doing so requires your webserver to be properly configured for serving https connections. Set [`$cfg['ForceSSL']` `=` `true;`](http://docs.phpmyadmin.net/en/latest/config.html#cfg_ForceSSL) to enable to this option.

See also the wikipedia description what [SSL](/:wikipedia:Secure_Sockets_Layer "wikilink") is.

[Category:Configuration](/Category:Configuration "wikilink")