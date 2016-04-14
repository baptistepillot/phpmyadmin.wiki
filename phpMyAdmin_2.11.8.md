---
title: phpMyAdmin 2.11.8
permalink: /phpMyAdmin_2.11.8/
---

2.11.8.1

-   bug \#2027102, small fix for a notice about "lang"

2.11.8.0

-   patch \#1987593 \[interface\] Table list pagination in navi, thanks to Jason Day
-   bug \#1989081 \[profiling\] Profiling causes query to be executed again (really causes a problem in case of INSERT/UPDATE)
-   bug \#1990342 \[import\] SQL file import very slow on Windows, thanks to Richard Heaton
-   bug \[XHTML\] problem with tabindex and radio fields
-   bug \#1971221 \[interface\] tabindex not set correctly
-   bug \[views\] VIEW name created via the GUI was not protected with backquotes
-   bug \#1989813 \[interface\] Deleting multiple views (space in name)
-   bug \#1992628 \[parser\] SQL parser removes essential space
-   bug \#1989281 \[export\] CSV for MS Excel incorrect escaping of double quotes
-   bug \#1959855 \[interface\] Font size option problem when no config file
-   bug \#1982489 \[relation\] Relationship view should check for changes
-   bug \[history\] Do not save too big queries in history
-   \[security\] Do not show version info on login screen
-   bug \#2018595 \[import\] Potential data loss on import resubmit
-   patch \#2020630 \[export\] Safari and timedate, thanks to Sebastian Mendel, Isaac Bennetch and Jürgen Wind
-   bug \#2022182 \[import, export\] Import/Export fails because of Mac files
-   \[security\] protection against cross-frame scripting and new directive AllowThirdPartyFraming, thanks to YGN Ethical Hacker Group
-   \[security\] possible XSS during setup, thanks to YGN Ethical Hacker Group
-   \[interface\] revert language changing problem introduced with 2.11.7.1
