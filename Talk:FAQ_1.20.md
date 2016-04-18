---
title: Talk:FAQ 1.20
permalink: /Talk:FAQ_1.20/
---

ext. path in php.ini
--------------------

Sometimes it's good idea to check modules direcotry path in php.ini

For example php.ini moduel path using WinLAMP under Windows:

`; Directory in which the loadable extensions (modules) reside.`
`extension_dir = "C:/Apache2/modules/php/ext"`

By the way, if the path is wrong it's good idea to check other paths as well in php.ini.

wrong php.ini
-------------

I installed this on Windows XP and this error message was driving me crazy. I checked, double checked, tripple checked .... my php.ini file and just couldn't see what was wrong. I finally found the problem. When I installed PHP the installation notes advised updating the windows PATH to include the PHP directory and leaving all of the PHP files in the PHP directory (including the php.ini file). I did this but for some reason it wouldn't work unless I put the php.ini file in the WINDOWS directory. Once I moved the php.ini file (and restarted apache) phpMyAdmin worked like a charm!

[Pacarene](/User:Pacarene "wikilink") 02:54, 2 October 2006 (CEST)

you can specify what php.ini to use in your httpd.conf before loading the module, f.e.

`PHPIniDir "C:/php_50104"`
`LoadModule php5_module "c:/php_50104/php5apache2.dll"`

--[Sebastian Mendel](/User:Cybot "wikilink") 08:25, 2 October 2006 (CEST)


Hi Sebastian. Thanks for moving my comments to the 'discussion' page. I'm still very new to wikis and so not entirely sure of the protocol w.r.t. where things go. Thanks for the suggestion about the phpinidir in the config file, I'll give it a go. [Pacarene](/User:Pacarene "wikilink")

<!-- -->



no problem. a good starting point for wiki-usage is to read the www.wikipedia.org editor guides. --[Sebastian Mendel](/User:Cybot "wikilink") 09:08, 2 October 2006 (CEST)

