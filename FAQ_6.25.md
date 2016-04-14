---
title: FAQ 6.25
permalink: /FAQ_6.25/
---

How does BLOB streaming work in phpMyAdmin?
-------------------------------------------

For general information about BLOB streaming on MySQL, visit <http://www.blobstreaming.org>. You need the following components:

-   BMS BLOB Streaming Daemon for MySQL (0.5.15 or later)
-   Streaming enabled PBXT Storage engine for MySQL (1.0.11-6 or later)
-   PBMS Client Library for MySQL (0.5.15 or later)
-   PBMS PHP Extension for MySQL (0.1.1 or later)

Here are some details about configuration and operation:

1.  In [config.inc.php](/config.inc.php "wikilink") your host should be defined with a FQDN (fully qualified domain name) instead of "localhost".
2.  Ensure that your target table is under the PBXT storage engine and has a LONGBLOB column.
3.  When you insert or update a row in this table, put a checkmark on the "Upload to BLOB repository" optional choice; otherwise, the upload will be done directly in your LONGBLOB column instead of the repository.
4.  Finally when you browse your table, you'll see in your column a link to stream your data, for example "View image". A header containing the correct MIME-type will be sent to your browser; this MIME-type was stored at upload time but in case it's incorrect, it's possible to edit it by clicking on the displayed MIME-type.

[6.25](/Category:FAQ "wikilink")