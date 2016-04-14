---
title: Drizzle for developers
permalink: /Drizzle_for_developers/
---

About Drizzle
-------------

Drizzle is a transactional, relational, community-driven open-source database that is forked from the popular MySQL database.

The Drizzle team has removed non-essential code, has re-factored the remaining code, and has converted the code to modern C++ and modern libraries.

Charter

-   A database optimized for Cloud infrastructure and Web applications
-   Design for massive concurrency on modern multi-CPU architectures
-   Optimize memory use for increased performance and parallelism
-   Open source, open community, open design

Scope

-   Re-designed modular architecture providing plugins with defined APIs
-   Simple design for ease of use and administration
-   Reliable, ACID transactional

(Copied from [Drizzle documentation](http://docs.drizzle.org/))

Drizzle in phpMyAdmin
---------------------

Drizzle is mostly compatible with MySQL, with almost all differences covered by phpMyAdmin library functions. Most differences are covered in [Notable MySQL Differences](http://docs.drizzle.org/mysql_differences.html) chapter in Drizzle documentation.

While developing code for phpMyAdmin you can use the PMA_DRIZZLE constant to differentiate standard MySQL/MariaDB (false) from Drizzle (true). Also, early Drizzle versioning schema differed from MySQL so PMA_MYSQL_\*_VERSION constants behave a bit differently.

Constants
---------

### PMA_DRIZZLE

Boolean constant saying whether current server is Drizzle or not.

### PMA_MYSQL_STR_VERSION

Full server version as reported by database VERSION() function and follows official server version number. For MySQL it's <major version>.<minor version>.<release number>. For Drizzle it's the same -- starting with 7.1.33. Prior to that, version numbers were <year>.<month>.<build number>(.<patch rev>). Examples:

-   MySQL: 5.5.14
-   Drizzle: 7.2.5
-   Drizzle (prior to 7.1.33): 2011.03.13

### PMA_MYSQL_INT_VERSION

Numeric server version. For MySQL it comprises of three parts: two digits for major version, one digit for minor version and two digits for release version. For older Drizzle it's an equivalent of PMA_MYSQL_STR_VERSION with dots removed. Examples:

-   MySQL: 50514
-   Drizzle: 070205
-   Drizzle (prior to 7.1.33): 20110313

### PMA_MYSQL_MAJOR_VERSION

Major server version. For old Drizzle versions it makes little sense as release numbering uses dates. Examples:

-   MySQL: 5
-   Drizzle: 7
-   Drizzle (prior to 7.1.33): 2011

[Category:Devel](/Category:Devel "wikilink")