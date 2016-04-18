---
title: Talk:Quick Install
permalink: /Talk:Quick_Install/
---

Please use the help forum in the future: <http://sourceforge.net/forum/forum.php?forum_id=72909>.

------------------------------------------------------------------------

I wonder: MySQL seems to work OK (I can manage the databases via a 'Command Prompt'). I can also manage them via hand-edited \*.PHP files. When trying to use phpMyAdmin I can SEE and browse my databases, but I cannot change anything or make new additions. I cannot even change the theme. I keep getting all sorts of strange answers like '\#1064 - You have an error in your SQL syntax..' (where there is none) and

Warning: Cannot modify header information - headers already sent by (output started at c:\\Inetpub\\wwwroot\\phpMyAdmin\\tbl_replace.php:155) in c:\\Inetpub\\wwwroot\\phpMyAdmin\\libraries\\ob.lib.php on line 61

And YES of course I did check that nothing has been written either before "&lt;php?" or after "&gt;" in the files concerned (here ob.lib.php). Also my privileges seem to vanish when trying to access my databases via phpMyAdmin. I installed mySQL via mysql-5.0.24a-win32.zip. PHP is version 5.1.6 and I have tried different versions of phpMyAdmin. I use Windows 2003 server (updated etc.)

What could be wrong?


PHP 5.1.6 . Consider upgrading PHP and MySQL, PHP versions 5.1.5/6 are buggy, see <http://bugs.php.net/bug.php?id=39099> , <http://bugs.php.net/bug.php?id=39036> (php515/6 & mysql5024a bug). But can be cookies not working as intended or hardened php issues as well --[windkiel](/User:Jwind "wikilink") 13:25, 11 April 2007 (CEST)

Extract Files
-------------

Please label the steps as 1, 2, 3 if you are going to refer to them that way such as this: "put the files in a directory on your local machine, and, after step 3"

Install
-------

There appears to be many bugs and problems with phpMyAdmin. I have a desktop server, which I manage from a notebook (laptop)computer, using Windows XP Professional. All is on my server, the notebook does not support the server! We are using phpMyadmin 2.10.1, with these results:

1. I've only once been able to load the Main.php, at that time I could not write to a Mysql generated file. 2. I tried reinstalling and using Setup.php, it did not bring up setup.

`   a.it did not bring up setup`
`   b.it did not bring up setup`

3. Again tried reinstalling? Wrong permissions on configuration file, should not be world writable ,what is this? That was the Config.default, 'do not edit!'? 4. Applied chmode, from php. Now getting Server login or the same error. 5. If no one told you the configuation, is where you can change defaults from 'host name' or 'User'. However; right now nothing works, no matter how it is changed.; Blaming, php is not an answer! With 6. You have no cohesive way of answering legitimate questions, such as the one above! 7. Worse the problems are hidden, without possibilty of resolve, many of the answers do not work! 8.After over 30 years of programming, I just want 'out of the box' not a job, I have my Ph.D.. 9. Can I get a simple answer, (I'm 5 yrs old) to how to make you system work? 10. I can return the server and strike you from my system! 11. Do You Care!

In the "Configuration" section it says 'edit the "bowfish secret" '. This is BLOWFISH, not BOWFISH.

Specify Extraction
------------------

For the first part, where you have your own server machine, it says to upload to /vaw/www/. However, this does not specify where people should upload through FTP if needed, as well as which folder to put through.