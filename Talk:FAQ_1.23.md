---
title: Talk:FAQ 1.23
permalink: /Talk:FAQ_1.23/
---

From [MySQL 5.0 Reference Manual](http://dev.mysql.com/doc/refman/5.0/en/name-case-sensitivity.html):

> Note that if you force this variable to 0 with --lower-case-table-names=0 on a case-insensitive filesystem and access MyISAM tablenames using different lettercases, index corruption may result.

Exactly this occurred in my case running MySQL 5.0.24 on Windows 2003 server.

--lower-case-table-names=0 should NOT be used.