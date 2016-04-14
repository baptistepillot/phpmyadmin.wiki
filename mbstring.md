---
title: mbstring
permalink: /mbstring/
---

The PHP `mbstring` functions provide support for languages represented by multi-byte character sets, e.g., Chinese, Japanese, Korean, Russian and more. See the [PHP manual section](/:php:mbstring "wikilink") on mbstring for more information on how this might affect you.

phpMyAdmin sometimes requires these functions to properly display database information, though no database corruption should result if it is not installed [1](http://sourceforge.net/forum/message.php?msg_id=4023588).

For Windows users having particular difficulty installing the extension, [this forum link](http://sourceforge.net/forum/forum.php?thread_id=1570587&forum_id=72909) suggests the following:

-   Place `php_mbstring.dll` (included only in the `.zip` distribution of php) in the `ext` subdirectory of your PHP install (for example, in to `C:\php5\ext\`)
-   Edit `php.ini` and verify or add the following:

:\* Correct extension_dir:

`; Directory in which the loadable extensions (modules) reside.`
`extension_dir = C:\PHP\ext`

:\* Dynamic Extensions (near other lines of "extension=..."):

`extension=php_mbstring.dll `

:\* In the Windows Extension section, un-comment (by removing the semi-colon):

`;extension=php_mbstring.dll `

-   Now save php.ini; a web-server restart may be needed for the changes to take effect.

------------------------------------------------------------------------

Non windows installations need `--enable-mbstring` in the configure options, see [PHP manual section](/:php:mbstring "wikilink") and <http://php.net/manual/en/install.unix.php>