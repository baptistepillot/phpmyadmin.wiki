---
title: Auth types
permalink: /Auth_types/
---

Overview
--------

There are a number of [authentication methods](/Config#auth_type "wikilink") you may want to choose depending on your specific needs. This can be set in [config.inc.php](/config.inc.php "wikilink") using $cfg\['Servers'\]\[$i\]\['auth_type'\]. For a personal server running behind a firewall, [config](/auth_types#config "wikilink") may be desirable whereas a multi-user facility (such as an ISP) will want to use [cookie](/auth_types#cookie "wikilink") or [http](/auth_types#http "wikilink"). Read on for more information about each. If you have trouble, don't forget you need to set a password for MySQL itself *mysqladmin -u root password XXXXXXXX* if you haven't already.

config
------

[`auth_type`](/Config#auth_type "wikilink") `=` `'config'` is the most basic authentication mode. The username and password are stored in [phpMyAdmin configuration file](/phpMyAdmin_configuration_file "wikilink"). It is good for troubleshooting problems and single-user installations where "root" (or some similar super-user) is used for all administrative work. Config does not password protect phpMyAdmin; anyone who accesses the correct URL is logged directly in and can manipulate your server.

If you use config, please also place your server behind a firewall or use your webserver's authentication (such as an Apache [.htaccess](/.htaccess "wikilink") file) to limit access to your data.

In [config.inc.php](/config.inc.php "wikilink"), also fill in values for [user](/Config#user "wikilink") and [password](/Config#password "wikilink").

cookie
------

[`auth_type`](/Config#auth_type "wikilink") `=` `'cookie'` prompts for a MySQL username and password in a friendly HTML form. This is also the only way by which one can log in to an arbitrary server (if [`$cfg['AllowArbitraryServer'`](/Config#AllowArbitraryServer "wikilink")`]` is enabled). Cookie is good for most installations (default in pma 3.1+), it provides security over config and allows multiple users to use the same phpMyAdmin installation. For IIS users, `cookie` is often easier to configure than `http`.

Having the PHP [`mcrypt`](/:php:mcrypt "wikilink") extension will speed up access considerably, but is only *required* on 64bit machines at the moment (due to <http://bugs.php.net/bug.php?id=40894>).

In [`config.inc.php`](/config.inc.php "wikilink") do not fill in values for `[[/Config#user|$cfg['Servers'][$i]['user']]]` and `[[/Config#password|$cfg['Servers'][$i]['password']]]`. You also should provide a secret passphrase: `$cfg['blowfish_secret']` `=` `'anythingShorterThan42(?)characters';`

If your MySQL version is older than 4.1.2 (or is running with `--skip-show-database`) see the section on configuring a [controluser](/controluser "wikilink").

http
----

[`auth_type`](/Config#auth_type "wikilink") `=` `'http'` also prompts for a MySQL username and password, but does so using HTTP Basic authentication. The look of the prompt is determined by the browser; most pop up a login window. Http provides security over the config method and allows multiple users to use the same phpMyAdmin installation. The differences between http and cookie for the end user are mostly cosmetic, however [IIS](/IIS "wikilink") users should see [FAQ 1.32](/FAQ_1.32 "wikilink") and Apache CGI-mode users should see [FAQ 1.35](/FAQ_1.35 "wikilink").

In [`config.inc.php`](/config.inc.php "wikilink") do not fill in values for `[[/Config#user|$cfg['Servers'][$i]['user']]]` and `[[/Config#password|$cfg['Servers'][$i]['password']]]`. If your MySQL version is older than 4.1.2 (or is running with `--skip-show-database`), you should see the section on configuring a [controluser](/controluser "wikilink").

### Articles related to HTTP authentication

-   [FAQ 1.32](/FAQ_1.32 "wikilink") Can I use HTTP authentication with IIS?
-   [FAQ 1.35](/FAQ_1.35 "wikilink") Can I use HTTP authentication with Apache CGI?
-   [FAQ 4.1](/FAQ_4.1 "wikilink") I'm an ISP. Can I setup one central copy of phpMyAdmin or do I need to install it for each customer.
-   [FAQ 4.2](/FAQ_4.2 "wikilink") What's the preferred way of making phpMyAdmin secure against evil access.
-   [FAQ 4.4](/FAQ_4.4 "wikilink") phpMyAdmin always gives "Access denied" when using HTTP authentication.

signon
------

auth_type `signon` is a feature to allow phpMyAdmin to integrate with [Single Sign-on](/:wikipedia:Single_sign_on "wikilink") (SSO) systems. Administrators can configure their phpMyAdmin installations to get a MySQL username and password from an existing SSO session, allowing the user sign in once to a control panel, for example, and then switching between applications such as phpMyAdmin without the need to log in again.

If you want to provide fallback solution when user is not logged in in SSO, you can create additional [cookie](/auth_types#cookie "wikilink") authenticated server in configuration and use [SignonURL](/Config#SignonURL "wikilink") for redirecting to second server (URL will look like http://host/server/index.php?server=2).

[Category:Configuration](/Category:Configuration "wikilink") [Category:Security](/Category:Security "wikilink")

Example config.inc.php to work with examples/signon.php :

`<?php`
`$i = 0;`
`$i++;`
`$cfg['Servers'][$i]['extension']     = 'mysqli';`
`$cfg['Servers'][$i]['auth_type']     = 'signon';`
`$cfg['Servers'][$i]['SignonSession'] = 'SignonSession';`
`$cfg['Servers'][$i]['SignonURL']     = 'examples/signon.php';`
`?>`

You have to populate the 'SignonSession' in your own application:

`<?php`
`// ... `
`if(!empty($_POST)) {`
`// make the cookie reachable :`
`session_set_cookie_params(0, '/', '', 0);`
`// same as in config.inc.php : `
`session_name('SignonSession');`
`session_start();`
`$_SESSION['PMA_single_signon_user'] = $_POST['user'];`
`$_SESSION['PMA_single_signon_password'] = $_POST['password'];`
`$_SESSION['PMA_single_signon_host'] = $_POST['host']; // pma >= 2.11`
`// save changes :`
`session_write_close();`
`// finally redirect to phpMyAdmin :`
`header('Location: ../index.php?server=1');`
`}`
`// ... the login form may follow here ...`
`?>`

How to create a simple login form (see examples/signon.php) :

<form action="signon.php" method="post">
`Username: `<input type="text" name="user" />
`Password: `<input type="password" name="password" />
`Host: (will use the one from config.inc.php by default) `
<input type="text" name="host" />
<input type="submit" />

</form>
