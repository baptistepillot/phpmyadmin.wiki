---
title: Config PmaAbsoluteUri
permalink: /Config/PmaAbsoluteUri/
---

Defines the URL under which phpMyAdmin is accessible from the users browser.

Complete the variable below with the full URL in the style of `<schema>://<server>[:<port>][/<path>]` - like `http://example.com:8080/phpMyAdmin/`

`$cfg['PmaAbsoluteUri'] = '';`

Usually the path is case sensitive, sometimes even on windows systems, e.g., when an [Alias](http://httpd.apache.org/docs/2.2/mod/mod_alias.html#alias) is used for the pma folder (like in the [xampp](http://xampp.org) kit).

In most cases phpMyAdmin will detect the URL correctly, so there is no need to fill this.

When a web server is running on one port and is redirected (through a proxy or some such) to another port or if you use an SSL-Proxy phpMyAdmin can not gather all needed Information to create the correct value for this needed setting itself.

f. e. user enters following URL: https://ssl.example.org/pma.example.org/ now the proxy at ssl.example.org will ask http://pma.example.org/ and return the result to the user

phpMyAdmin will wrongly detect http://pma.example.org/ as **PmaAbsoluteUri** resulting in wrong links in generated HTML code aso.

so you have to set

`$cfg['PmaAbsoluteUri'] = 'https://ssl.example.org/pma.example.org/';`

Reverse proxies
---------------

To avoid getting errors like:

> ` `<i>`db_create.php: Missing parameter: new_db (FAQ 2.8)`</i>

when using a reverse proxy you should follow [helmo's](http://sourceforge.net/users/helmo/) advice in the discussion around [Tracker ID: 1675249](http://sourceforge.net/tracker/index.php?func=detail&aid=1675249&group_id=23067&atid=377408):

> After experimenting with a similar setup I can confirm that I have a working setup. Both using version 2.11.9.4 and 3.1.3, without setting PmaAbsoluteUri.
>
> I run an Apache 2.2.3 with mod_proxy accessible over https, which proxies to an plain http url.
>
> To be able to use cookie auth apache must know that it has to rewrite set-cookie headers.
>
> Example from the Apache 2.2 documentation:
>
>     ProxyPass /mirror/foo/ http://backend.example.com/
>     ProxyPassReverse /mirror/foo/ http://backend.example.com/
>     ProxyPassReverseCookieDomain backend.example.com public.example.com
>     ProxyPassReverseCookiePath / /mirror/foo/
>
> One side-note: if the backend url looks like <http://host/~user/phpmyadmin>, the tilde (~) must be url encoded as %7E in the ProxyPassReverse\* lines. This seems unrelated to phpmyadmin, and just the behavior of Apache.
>
>     ProxyPass /mirror/foo/ http://backend.example.com/~user/phpmyadmin
>     ProxyPassReverse /mirror/foo/
>     http://backend.example.com/%7Euser/phpmyadmin
>     ProxyPassReverseCookiePath /%7Euser/phpmyadmin /mirror/foo

I'd add that you need to use the public hostname specified in the ProxyPassReverseCookieDomain:

` `[`https://public.example.com/mirror/foo/`](https://public.example.com/mirror/foo/)

rather than:

` `[`https://public/mirror/foo/`](https://public/mirror/foo/)

say, and re-iterate that you should have:

` cfg['PmaAbsoluteUri'] = '';`

[PmaAbsoluteUri](/Category:Configuration "wikilink")