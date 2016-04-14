---
title: mysql fix privilege tables
permalink: /mysql_fix_privilege_tables/
---

**mysql_upgrade** and **mysql_fix_privilege_tables** are two names for a script provided by MySQL AB within the MySQL installation. It is used to updated the privilege tables (tables inside the \`mysql\` database). Older MySQL versions used the name *mysql_fix_privilege_tables* and newer installations use *mysql_upgrade*; you should use the appropriate version that came with your new MySQL upgrade.

It should be executed with every update of MySQL server.

[phpMyAdmin](/phpMyAdmin "wikilink") tries to detect if these tables are up to date and reports an error if not so.

More information is available at <http://www.mysql.com> (or directly for MySQL [version 5.0](http://dev.mysql.com/doc/refman/5.0/en/mysql-fix-privilege-tables.html))