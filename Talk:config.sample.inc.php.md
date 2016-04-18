---
title: Talk:config.sample.inc.php
permalink: /Talk:config.sample.inc.php/
---

shouldn't $cfg\['Servers'\]\[$i\]\['controluser'\] better be empty as set in config.default and as discussed in [Talk:controluser](/Talk:controluser "wikilink") or at least ='pma' instead of 'pmausr' like in scripts/create_tables... : "GRANT SELECT, ... ON \`phpmyadmin\`.\* TO 'pma'@localhost;" ? --[windkiel](/User:Jwind "wikilink") 00:57, 3 November 2006 (CET)


I agree (but haven't gotten around to filing an SF tracker item about it). [Ibennetch](/User:Ibennetch "wikilink") 04:20, 3 November 2006 (CET)

<!-- -->



agree on empty or 'pma' ? Maybe Michal is reading this, so we need no trk item ;) --[windkiel](/User:Jwind "wikilink") 12:12, 3 November 2006 (CET)

<!-- -->



I read this :-). Wouldn't be better to comment out those sections? --[Nijel](/User:Nijel "wikilink") 12:51, 3 November 2006 (CET)

<!-- -->



Either way would be fine by me (to set blank or comment out default values) - I think either way users needing those features can figure out what they need to do. -- [Ibennetch](/User:Ibennetch "wikilink") 14:54, 3 November 2006 (CET)

<!-- -->



I vote for changing 'pmausr' to 'pma' **and** commenting out the section. --[windkiel](/User:Jwind "wikilink")

<!-- -->



Okay, sample changed. --[Nijel](/User:Nijel "wikilink") 21:07, 10 November 2006 (CET)

<!-- -->



I second that. Also please consider if the default install/setup SQL should GRANT those rights to user 'pma', as this seems to create a user 'pma' with no password, if using your own user and pass. Thanks. --[AlleyKat](/User:AlleyKat "wikilink") 22:12, 9 November 2006 (CET)

<!-- -->



There is SQL for creating user including password in docs, where is user created without password? --[Nijel](/User:Nijel "wikilink") 21:07, 10 November 2006 (CET)

