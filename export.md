---
title: export
permalink: /export/
---

[phpMyAdmin](/phpMyAdmin "wikilink") can export into text files (even compressed) on your local disk (or a special the webserver "[SaveDir](/Config#SaveDir "wikilink")" folder) in various commonly used formats:

Export Data Formats
===================

CodeGen
-------

[NHibernate](http://en.wikipedia.org/wiki/NHibernate) file format. Planned versions: Java, Hibernate, PHP PDO, JSON, etc. So the preliminary name is codegen.

CSV
---

Comma separated values format which is often used by spreadsheets or various other programs for export/import.

CSV for Microsoft Excel
-----------------------

This is just preconfigured version of [CSV](/#CSV "wikilink") export which can be imported into most english versions of Microsoft Excel. Some localised versions (like "Danish") are expecting ";" instead of "," as field separator.

Microsoft Excel 97-2003 (XLS) - removed
---------------------------------------

This export option was removed due to license issues with the PHPExcel library. You can still use the [CSV for Microsoft Excel](/#CSV_for_Microsoft_Excel "wikilink") export format.

Microsoft Excel 2007 (XLSX) - removed
-------------------------------------

This export option was removed due to license issues with the PHPExcel library. You can still use the [CSV for Microsoft Excel](/#CSV_for_Microsoft_Excel "wikilink") export format.

Microsoft Word 2000
-------------------

If you're using Microsoft Word 2000 or newer (or compatible such as OpenOffice.org), you can use this export.

JSON
----

JSON (JavaScript Object Notation) is a lightweight data-interchange format. It is easy for humans to read and write and it is easy for machines to parse and generate. It is based on a subset of the JavaScript Programming Language, [<http://www.ecma-international.org/publications/files/ECMA-ST/Ecma-262.pdf> Standard ECMA-262 3rd Edition - December 1999](/http://www.ecma-international.org/publications/files/ECMA-ST/Ecma-262.pdf_Standard_ECMA-262_3rd_Edition_-_December_1999 "wikilink").

LaTeX
-----

If you want to embed table data or structure in LaTeX, this is right choice for you.

LaTeX is a typesetting system that is very suitable for producing scientific and mathematical documents of high typographical quality. It is also suitable for producing all sorts of other documents, from simple letters to complete books. LaTeX uses TeX as its formatting engine. Learn more about TeX and LaTeX on [the Comprehensive TeX Archive Network](http://www.ctan.org/) (also see the [short description](http://www.ctan.org/what_is_tex.html) of TeX).

The output needs to be embedded into a LaTeX document before it can be rendered. See an [example LaTeX document](/example_LaTeX_document "wikilink").

MediaWiki
---------

Both tables and databases can be exported in the MediaWiki format, which is used by Wikipedia to display tables. It can export structure, data or both, including table names or headers.

OpenDocument Spreadsheet
------------------------

Open standard for spreadsheet data, which is being widely adopted. Many recent spreadsheet programs, such as LibreOffice, OpenOffice or Google Docs can handle this format. Additionally, some versions of Microsoft Excel can be adapted to use the OpenDocument Formats through helpers like [<http://odf-converter.sourceforge.net/>](/http://odf-converter.sourceforge.net/ "wikilink").

OpenDocument Text
-----------------

New standard for text data which is being widely addopted. Most recent word processors (such as OpenOffice.org, AbiWord or KWord) can handle this.

PDF
---

For presentation purposes, non editable PDF might be best choice for you.

PHP Array
---------

You can generate a php file which will declare a multidimensional array with the contents of the selected table or database.

SQL
---

Export in [SQL](/SQL "wikilink") can be used to restore your database, thus it is useful for backing up.

The option 'Maximal length of created query' seems to be undocumented. But experiments has shown that it splits large extended INSERTS so each one is no bigger than the given number of bytes (or characters?). Thus when importing the file, for large tables you avoid the error "Got a packet bigger than 'max_allowed_packet' bytes". See <http://dev.mysql.com/doc/refman/5.0/en/packet-too-large.html>

Texy!
-----

[Texy!](http://texy.info/) markup format. You can see example [on Texy! demo](http://texy.info/en/try/4q5we).

XML
---

Easily parsable export for use with custom scripts.

NOTE: The XML schema used has changed as of version 3.3.0

YAML
----

YAML is a data serialization format which is both human readable and computationally powerful ( <http://www.yaml.org> ).

Data Options
============

**Complete inserts** adds the column names to the SQL dump. This parameter improves the readability and reliability of the dump. Adding the column names increases the size of the dump, but when combined with Extended inserts it's negligible.

**Extended inserts** combines multiple rows of data into a single INSERT query. This will significantly decrease filesize for large SQL dumps, increases the INSERT speed when imported, and is generally recommended.

[Source](http://www.scriptalicious.com/blog/2009/04/complete-inserts-or-extended-inserts-in-phpmyadmin/) [Category:Feature](/Category:Feature "wikilink")