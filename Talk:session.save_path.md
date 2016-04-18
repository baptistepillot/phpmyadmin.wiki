---
title: Talk:session.save path
permalink: /Talk:session.save_path/
---

missing code
------------

their is missing some code, or? where is the error printed out? or where is the error catched? --[Sebastian Mendel](/User:Cybot "wikilink") 11:33, 14 January 2008 (CET)


well, I created the article coz many ppl just don't know why they get that "session failure" error message when pma is not able to create a session file and how to fix the issue (see <http://sourceforge.net/forum/forum.php?thread_id=1912588&forum_id=72909> for example). So I just can give them a link instead of writing the same stuff all over again. That's a wiki for, no? --[windkiel](/User:Jwind "wikilink") 12:22, 14 January 2008 (CET)


yes, is all ok, but WHERE is the error DISPLAYED??? you have an '@' in front of session_start() which prevents displaying any errors, and there is no other place in your piece of code where the error is printed out, or do i miss something? --[Sebastian Mendel](/User:Cybot "wikilink") 16:49, 14 January 2008 (CET)


Oh, now I understood (I thought you asked "where in pma..."). The @ suppresses the **first** warnings (otherwise the screen is messed up). If you put php_value session.save_path "/nonExistingDir" into a .htaccess you get an error message **on exit**:

"Warning: Unknown: open(/nonExistingDir\\sess_dkg0igh29j27d8ja7scq7dc1v4, O_RDWR) failed: No such file or directory (2) in Unknown on line 0

Warning: Unknown: Failed to write session data (files). Please verify that the current setting of session.save_path is correct (/nonExistingDir) in Unknown on line 0". --[windkiel](/User:Jwind "wikilink") 00:18, 15 January 2008 (CET)