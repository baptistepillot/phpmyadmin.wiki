---
title: Talk:Internet Information Services
permalink: /Talk:Internet_Information_Services/
---

Running phpMyAdmin on Apache 2 on a Windows Visat laptop.

I have been using phpMyAdmin for some time, recently on a Windows XP laptop using Apache 2. Over the Christmas period a new laptop arrived which had Vista installed. I have installed Apache 2, PHP5 & MySQL 5.0, all seem to be running OK.

When I try to use phpMyAdmin I cannot get it to work, getting the following error:-

\[Mon Jan 07 17:26:50 2008\] \[error\] \[client 127.0.0.1\] PHP Warning: Unknown: Failed to write session data (files). Please verify that the current setting of session.save_path is correct (C:\\\\Users\\\\JONOSB~1\\\\AppData\\\\Local\\\\Temp\\\\php\\\\session) in Unknown on line 0

This is not something I have seen when using the product on previous installs.

AnyIdeas?

thanks

Jon


It seems like the session.save_path in your php.ini is set to a dir to which php is not allowed to write to (maybe by a faulty installer), see [Requirements](/Requirements "wikilink") (point 7) and learn more from <http://php.net> . Please ask your questions in the help forums next time, see links on the main page of this wiki. --[windkiel](/User:Jwind "wikilink") 23:49, 7 January 2008 (CET)

<!-- -->



current PHP versions do not require session.save_path to be set. --[Sebastian Mendel](/User:Cybot "wikilink") 10:27, 8 January 2008 (CET)

<!-- -->



I don't agree on that. If you don't set session.save_path php uses $_ENV\['TMP'\] (user dependent! , see above "JONOSB~1") where php almost never has rights to write to.--[windkiel](/User:Jwind "wikilink") 21:14, 8 January 2008 (CET)

<!-- -->



edit: my first formulation was not correct. Jon didn't forget to set s.s_p but it is not set properly. --[windkiel](/User:Jwind "wikilink") 02:27, 10 January 2008 (CET)

<!-- -->



IMHO this is a missconfiguration, $_ENV\['TMP'\] should lead to the users TEMP under which the web server is running, if this does not work the webserver is not setup correctly or the user under which the web server runs. And if this is the case a not accessible session folder is the least problem the server will have. PHP is not the only component of a websevrer which could need access to a TEMP directory and configuring each part of the web server independently will lead to more trouble/problems. --[Sebastian Mendel](/User:Cybot "wikilink") 09:50, 9 January 2008 (CET)


May be it so - at least by setting session.save_path to a proper value often helps (e.g.,if $_ENV\['TMP'\] isn't set) and can't hurt. Another benefit is that you can avoid that your session gets destroyed by other applications (garbage collection) when you choose a unique foldername. --[windkiel](/User:Jwind "wikilink") 23:17, 9 January 2008 (CET)

please use forum or mailing list to discuss problems, probbaly your permissions are not setup correctly. --[Sebastian Mendel](/User:Cybot "wikilink") 10:27, 8 January 2008 (CET)

