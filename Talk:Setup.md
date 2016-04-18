---
title: Talk:Setup
permalink: /Talk:Setup/
---

[Edit on 10:01, 11 June 2007 by 71.239.72.124](http://wiki.cihar.com/wiki/index.php?title=Setup&curid=1444&diff=3827&oldid=3697)
--------------------------------------------------------------------------------------------------------------------------------

This isn't really true -- if one is running in a particular configuration, config.inc.php must be *`chown`ed* before the `o-rw` will work, it's still important to remove the read permissions on shared servers, as mentioned in Documentation.html. We could better explain that here, but I think this edit should be reverted. --[Ibennetch](/User:Ibennetch "wikilink") 14:49, 12 June 2007 (CEST)

Similar to [Quick Install](/Quick_Install "wikilink")
-----------------------------------------------------

Do you prefer to remove the similar content from [Quick Install](/Quick_Install "wikilink") and link to this from there? Alternatively [Setup](/Setup "wikilink") could redirect to the [setup script anchor](/Quick_Install#With_setup_script "wikilink") on the Quick Install page. (I'm indifferent about where it should be kept but think it's only needed in one of the two places). [Ibennetch](/User:Ibennetch "wikilink") 15:55, 14 August 2006 (CEST)

Suse setup.php
--------------

running Suse 10.3, it does not work no directory "phpmyadmin/scripts/setup.php" setup is here : phpMyAdmin/libraries/dbg/setup.php by yast default

what now ?


Either ask the suse ppl or download the latest pma version and install it anywhere inside your web space (using a folder name other than phpmyadmin, e.g., "pma2.11.4") as described in [Quick_Install](/Quick_Install "wikilink"). Please use the forum next time for such questions. --[windkiel](/User:Jwind "wikilink") 14:56, 20 January 2008 (CET)

