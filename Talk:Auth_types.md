---
title: Talk:Auth types
permalink: /Talk:Auth_types/
---

Limited Autologin
-----------------

If you want to make automatic login, while still protecting DB from others, you can modify config file so it will fill $cfg\['Servers'\] based on things like IP...

`if($_SERVER["REMOTE_ADDR"]=="127.0.0.1") {`
` $cfg['Servers'][$i]['auth_type'] = 'config';`
` $cfg['Servers'][$i]['user'] = 'root';`
` $cfg['Servers'][$i]['password'] = 'yourpassword';`
`} else {`
` $cfg['Servers'][$i]['auth_type'] = 'cookie';`
`}`

If you have your web browser on same machine as Apache, you are logging in from 127.0.0.1 - localhost

You get logged in automatically, everyone else is asked for password... --[TakeruDavis](/User:TakeruDavis "wikilink") 13:05, 4 January 2012 (CET)