You can test any action on current [[phpMyAdmin|phpMyAdmin]] versions on our demo servers.

You have full control over MySQL. Log in as **`root`** without a password (all released themes are available). You can [[support this server by donating|PmaWiki:Site_support#Wiki_and_demo_server_donations]]. You can play with [MySQL example databases](http://dev.mysql.com/doc/#sampledb) on this server.

Official demos
--------------

-   <http://demo.phpmyadmin.net/> - demos overview
-   [[config authentication|auth_types#config]], no need to login
    -   <http://demo.phpmyadmin.net/master-config> - latest development version ([[master|master]])
    -   <http://demo.phpmyadmin.net/master-config-mysql> - latest development version ([[master|master]]) (using mysql extension)
    -   <http://demo.phpmyadmin.net/master-config-nopmadb> - latest development version ([[master|master]]) without [[pmadb|pmadb]]
-   [[cookie authentication|auth_types#cookie]], login as `root` with empty password (or any user you create).
    -   <http://demo.phpmyadmin.net/master> - latest development version ([[master|master]])
    -   <http://demo.phpmyadmin.net/TESTING> - latest released testing version
    -   <http://demo.phpmyadmin.net/STABLE> - latest released stable version
-   [[http authentication|auth_types#http]], login as `root` with empty password (or any user you create).
    -   <http://demo.phpmyadmin.net/master-http> - latest development version ([[master|master]])

Technical details
-----------------

The source code is updated every hour, you can see current revision information in page footer.

Every 15 minutes the MySQL database is checked and several attempts to recover correct state are made. This includes permissions and standard database set (see below).

Every week the databases are cleaned up, but you can not rely on anything staying there as other users might delete your data :-).

Available databases
-------------------

The demo server always includes few databases which can help you show some features of phpMyAdmin:

-   [world database](http://dev.mysql.com/doc/world-setup/en/world-setup.html) contains list of countries, cities and languages
-   [sakila database](http://forge.mysql.com/wiki/SakilaSampleDB) is full featured example using all possible MySQL features
-   [opengis database](http://sourceforge.net/tracker/?func=detail&aid=3300081&group_id=23067&atid=377410) contains GIS data
-   [phpmyadmin database](http://wiki.phpmyadmin.net/pma/pmadb) for phpMyAdmin configuration storage
