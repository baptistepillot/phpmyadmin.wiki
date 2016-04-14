---
title: Charts
permalink: /Charts/
---

This page is applicable only for phpMyAdmin versions &gt;= 4.0. For earlier version please refer to [Charts (Prior to version 4.0)](/Charts_(Prior_to_version_4.0) "wikilink")

Chart display
-------------

Since phpMyAdmin version 3.4.0, you can easily generate charts from a SQL query by clicking the "Display chart" link in the "Query results operations" area:

[<File:query_result_operations.png>](/File:query_result_operations.png "wikilink")

A window layer "Display chart" is shown in which you can customize the chart with the following options.

-   Chart type: Allows you chose the type of the chart. Supported types are bar charts, column charts, line charts, spline charts, area charts, pie charts and timeline charts (only the chart types applicable for current series selection are offered).
-   X-axis: Allows to chose the field for the main axis.
-   Series: Allows to chose series for the chart. You can chose multiple series.
-   Title: Allows specifying a title for the chart which is displayed above the chart.
-   X-axis and Y-axis labels: Allows specifying labels for axes.
-   Start row and number of rows: Allows generating charts only for a specified number of rows of the results set.

[<File:chart.png>](/File:chart.png "wikilink")

Chart implementation
--------------------

Charts in phpMyAdmin are drawn using [jqPlot](http://www.jqplot.com/) jQuery library.

Examples
--------

### Pie chart

Query results for a simple pie chart can be generated with:

`SELECT 'Food' AS 'expense', `
`   1250 AS 'amount' UNION`
`SELECT 'Accommodation', 500 UNION`
`SELECT 'Travel', 720 UNION`
`SELECT 'Misc', 220`

And the result of this query is:

| expense       | anount |
|---------------|--------|
| Food          | 1250   |
| Accommodation | 500    |
| Travel        | 720    |
| Misc          | 220    |

Choosing expense as the X-axis and amount in series:

[<File:pie_chart.png>](/File:pie_chart.png "wikilink")

### Bar and column chart

Both bar charts and column chats support stacking. Upon selecting one of these types a checkbox is displayed to select stacking.

Query results for a simple bar or column chart can be generated with:

`SELECT `
`   'ACADEMY DINOSAUR' AS 'title',`
`   0.99 AS 'rental_rate',`
`   20.99 AS 'replacement_cost' UNION`
`SELECT 'ACE GOLDFINGER', 4.99, 12.99 UNION`
`SELECT 'ADAPTATION HOLES', 2.99, 18.99 UNION`
`SELECT 'AFFAIR PREJUDICE', 2.99, 26.99 UNION`
`SELECT 'AFRICAN EGG', 2.99, 22.99`

And the result of this query is:

| title            | rental_rate | replacement_cost |
|------------------|--------------|-------------------|
| ACADEMY DINOSAUR | 0.99         | 20.99             |
| ACE GOLDFINGER   | 4.99         | 12.99             |
| ADAPTATION HOLES | 2.99         | 18.99             |
| AFFAIR PREJUDICE | 2.99         | 26.99             |
| AFRICAN EGG      | 2.99         | 22.99             |

Choosing title as the X-axis and rental_rate and replacement_cost as series:

[<File:bar_chart.png>](/File:bar_chart.png "wikilink") [<File:column_chart.png>](/File:column_chart.png "wikilink")

### Scatter chart

Scatter charts are useful in identifying the movement of one or more variable(s) compared to another variable.

Using the same data set from bar and column charts section and choosing replacement_cost as the X-axis and rental_rate in series:

[<File:scatter_chart.png>](/File:scatter_chart.png "wikilink")

### Line, spline and timeline charts

These charts can be used to illustrate trends in underlying data. Spline charts draw smooth lines while timeline charts draw X-axis taking the distances between the dates/time into consideration.

Query results for a simple line, spline or timeline chart can be generated with:

`SELECT `
`   DATE('2006-01-08') AS 'date', `
`   2056 AS 'revenue',`
`   1378 AS 'cost' UNION`
`SELECT DATE('2006-01-09'), 1898, 2301 UNION`
`SELECT DATE('2006-01-15'), 1560, 600 UNION`
`SELECT DATE('2006-01-17'), 3457, 1565`

And the result of this query is:

| date       | revenue | cost |
|------------|---------|------|
| 2016-01-08 | 2056    | 1378 |
| 2006-01-09 | 1898    | 2301 |
| 2006-01-15 | 1560    | 600  |
| 2006-01-17 | 3457    | 1565 |

[<File:line_chart.png>](/File:line_chart.png "wikilink") [<File:spline_chart.png>](/File:spline_chart.png "wikilink") [<File:timeline_chart.png>](/File:timeline_chart.png "wikilink")

History
-------

The charts implementation was started by Martynas Mickevicius during the Google Summer of Code 2010. Some of these formats were discussed in his [blog post](http://blog.2m.lt/2010/06/query-results-chart.html). That blog post is no longer accurate and is superseded by this wiki article.''

[C](/Category:Devel "wikilink")