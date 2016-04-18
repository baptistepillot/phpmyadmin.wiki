---
title: Talk:FAQ 2.3
permalink: /Talk:FAQ_2.3/
---

Error Message 2002
------------------

"Error \#2002 - The server is not responding (or the local MySQL server's socket is not correctly configured)"

This error should also be covered in the FAQ. FAQ 2.3 seems to be the closest existing article. I'll comment further as I figure out what's wrong, and how to fix it. [dafydd](/User:Dafydd "wikilink") 19:21, 22 August 2007 (CEST)


Adding /tmp/mysql.sock to php.ini does not change this behavior. [dafydd](/User:Dafydd "wikilink") 19:45, 22 August 2007 (CEST)

<!-- -->



Find out where your MySQL server is running (either ask your ISP for the connection info or, if you're hosting your own, connect from the 'mysql' command-line client and type 'status' to get the connection type and socket or port number). You can then plug those values in to config.inc.php. You can also get better (quicker) responses at the help forums: <http://sourceforge.net/forum/forum.php?forum_id=72909> -- [Ibennetch](/User:Ibennetch "wikilink") 16:33, 24 August 2007 (CEST)

