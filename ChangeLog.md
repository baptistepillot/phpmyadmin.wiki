---
title: ChangeLog
permalink: /ChangeLog/
---

When contributing code it is appreciated when a line in the ChangeLog file is included. Although the file itself if mostly self explanatory a few notes below may help to keep it consistent.

The `ChangeLog` file is included in the top-level directory of every version. The most recent version is available in [the git webinterface](https://github.com/phpmyadmin/phpmyadmin/blob/master/ChangeLog); ChangeLog files are rotated yearly and entries from previous years are in the [historical archive](https://github.com/phpmyadmin/history/tree/master/ChangeLogs).

Format
------

Example:

`- patch #0000001 [lang] Dutch update`

Prefix:

-   - is bugfix or change to existing code
-   + is new feature

Reference to tracker item: (optional)

-   bug \#<number>
-   patch \#<number>
-   rfe \#<number> - Request Feature enhancement

Category:

These are specified between brackets \[ \]

<table>
<colgroup>
<col width="50%" />
<col width="50%" />
</colgroup>
<thead>
<tr class="header">
<th align="left"><p>short name</p></th>
<th align="left"><p>Full name</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left"><p>auth</p></td>
<td align="left"><p>Authentication issues</p></td>
</tr>
<tr class="even">
<td align="left"><p>core</p></td>
<td align="left"><p>Core</p></td>
</tr>
<tr class="odd">
<td align="left"><p>GUI</p></td>
<td align="left"><p>Browser/W3C/JS compatibility</p></td>
</tr>
<tr class="even">
<td align="left"><p>charset</p></td>
<td align="left"><p>Character Sets and Collations</p></td>
</tr>
<tr class="odd">
<td align="left"><p>compatibility</p></td>
<td align="left"><p>Compatibility</p></td>
</tr>
<tr class="even">
<td align="left"><p>config</p></td>
<td align="left"><p>Configuration</p></td>
</tr>
<tr class="odd">
<td align="left"><p>export</p></td>
<td align="left"><p>Data Export</p></td>
</tr>
<tr class="even">
<td align="left"><p>import</p></td>
<td align="left"><p>Data Import</p></td>
</tr>
<tr class="odd">
<td align="left"><p>edit</p></td>
<td align="left"><p>Data insertion/extraction/manipulation</p></td>
</tr>
<tr class="even">
<td align="left"><p>display</p></td>
<td align="left"><p>Displaying results</p></td>
</tr>
<tr class="odd">
<td align="left"><p>doc</p></td>
<td align="left"><p>Documentation / How-To</p></td>
</tr>
<tr class="even">
<td align="left"><p>incompatibility</p></td>
<td align="left"><p>Incompatibility with new MySQL releases</p></td>
</tr>
<tr class="odd">
<td align="left"><p>interface</p></td>
<td align="left"><p>Interface</p></td>
</tr>
<tr class="even">
<td align="left"><p>lang</p></td>
<td align="left"><p>Internationalization</p></td>
</tr>
<tr class="odd">
<td align="left"><p>mime</p></td>
<td align="left"><p>MIME-transformations</p></td>
</tr>
<tr class="even">
<td align="left"><p>parser</p></td>
<td align="left"><p>MySQL Parser</p></td>
</tr>
<tr class="odd">
<td align="left"><p>navi</p></td>
<td align="left"><p>Navigation/Usability</p></td>
</tr>
<tr class="even">
<td align="left"><p>pdf</p></td>
<td align="left"><p>PDF</p></td>
</tr>
<tr class="odd">
<td align="left"><p>core</p></td>
<td align="left"><p>PHP errors</p></td>
</tr>
<tr class="even">
<td align="left"><p>privileges</p></td>
<td align="left"><p>Privileges</p></td>
</tr>
<tr class="odd">
<td align="left"><p>relation</p></td>
<td align="left"><p>Relations,Comments,History,...</p></td>
</tr>
<tr class="even">
<td align="left"><p>security</p></td>
<td align="left"><p>Security / Restrictions</p></td>
</tr>
<tr class="odd">
<td align="left"><p>prettyprint</p></td>
<td align="left"><p>SQL Query Pretty-Printer</p></td>
</tr>
<tr class="even">
<td align="left"><p>usability</p></td>
<td align="left"><p>Usability</p></td>
</tr>
<tr class="odd">
<td align="left"><p>webserver</p></td>
<td align="left"><p>Webserver-related</p></td>
</tr>
</tbody>
</table>

Description:

-   In most cases identical to the summary of the tracker item.
-   Please keep it short and to the point

[ChangeLog](/Category:Devel "wikilink")