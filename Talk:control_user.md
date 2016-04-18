---
title: Talk:control user
permalink: /Talk:control_user/
---

what requires a controluser
---------------------------

to use any of the pmadb features does not require a controluser! --[Sebastian Mendel](/User:Cybot "wikilink") 12:57, 19 September 2006 (CEST)


You need it for shared installation, where users do not have access to pmadb. --[Nijel](/User:Nijel "wikilink") 13:07, 19 September 2006 (CEST)

<!-- -->



yes, but only if you will allow EVERY user to use (and write) into this tables --[Sebastian Mendel](/User:Cybot "wikilink") 19:22, 19 September 2006 (CEST)

<!-- -->



phpMyAdmin uses controluser for queries on pmadb, so only controluser needs access to that. --[Nijel](/User:Nijel "wikilink") 13:06, 20 September 2006 (CEST)

<!-- -->



i know, i use pmadb for a long time - and never set up any controluser. --[Sebastian Mendel](/User:Cybot "wikilink") 14:19, 20 September 2006 (CEST)

<!-- -->



What about older MySQL versions -- even then a controluser is only needed for multi-user installs? In multi-user installs, do all users get access to all other user's bookmarks, etc?

<!-- -->



currently: yes --[Sebastian Mendel](/User:Cybot "wikilink") 19:22, 19 September 2006 (CEST)

<!-- -->



No, bookmarks are per user, unless you select to make it available for all. History is also per user, but rest (MIME, PDF pages) is global. --[Nijel](/User:Nijel "wikilink") 13:06, 20 September 2006 (CEST)

<!-- -->



oh, of course, there was something ... shame on me ... ;-) --[Sebastian Mendel](/User:Cybot "wikilink") 14:19, 20 September 2006 (CEST)

<!-- -->



What then if we change this page to say "\* to use the [pmadb](/pmadb "wikilink") features in a multi-user installation" which, while not technically accurate, is easiest to express. A note can be added to [pmadb](/pmadb "wikilink"), changing "A controluser needs to be configured to use this feature" to "All users must be granted permissions on pmadb. In a multi-user installation, the easiest way to do so is to configure a controluser." -- [Ibennetch](/User:Ibennetch "wikilink") 14:52, 19 September 2006 (CEST)

<!-- -->



this is something what not everybody would like to see (sharing bookmarks with all users), leaving write access to controluser or root and give all other users read access is fine and needs no controluser, also on a single-user installation there is no controluser required. --[Sebastian Mendel](/User:Cybot "wikilink") 19:22, 19 September 2006 (CEST)

<!-- -->


So the situation is that a controluser is needed for:

-   auth_types cookie and http with older MySQL (or PMA) versions
-   pmadb use in multi-user installs where either
    -   MySQL version is old
    -   all users do not have all privileges on pmadb (as a result, it's easier administratively to assign a controluser rather than individually grant access on pmadb)

Is that all correct? Also,in *all* cases, pma will only show users their own bookmarks (unless marked public) and history?? And thank you for helping me understand this!! -- [Ibennetch](/User:Ibennetch "wikilink") 14:54, 20 September 2006 (CEST)

Connection untrusted
--------------------

If I click <http://www.phpmyadmin.net/documentation/#linked-tables> Firefox warns me:

This Connection is Untrusted

You have asked Firefox to connect securely to docs.phpmyadmin.net, but we can't confirm that your connection is secure.

Why?

mysql.host is obsolete
----------------------

As of MySQL 5.6.7, the table mysql.host is not created during installation (https://dev.mysql.com/doc/relnotes/mysql/5.6/en/news-5-6-7.html). So the instructions are obsolete. [Жаворонок](/User:Жаворонок "wikilink") ([talk](/User_talk:Жаворонок "wikilink")) 19:35, 30 December 2013 (CET)