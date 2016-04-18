
Would be great to explain what this trick is and why it's not exact in InnoDB tables.

It's done using `SHOW` `TABLE` `STATUS` rather than executing a `COUNT(*)` query, as that would have a large impact on performance.