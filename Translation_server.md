---
title: Translation server
permalink: /Translation_server/
---

About l10n.cihar.com
--------------------

The translation server at <http://l10n.cihar.com/> runs [Weblate](http://weblate.org/) and allows people to contribute to translations using easy to use web based interface. All changes are automatically done in all branches and commited to Git repository with correct authorship.

Merging changes
---------------

In case it is possible to merge translations automatically to official repository and you have privileges for that, you can push changes back to phpMyAdmin's Git repository.

Git repository
--------------

All repositories are also exported using git server:

[`git://l10n.cihar.com/phpmyadmin-master.git`](git://l10n.cihar.com/phpmyadmin-master.git)
[`git://l10n.cihar.com/phpmyadmin-4-0.git`](git://l10n.cihar.com/phpmyadmin-4-0.git)
[`git://l10n.cihar.com/phpmyadmin-documentation.git`](git://l10n.cihar.com/phpmyadmin-documentation.git)

Merging different branches
--------------------------

See [Git\#Merging_translations](/Git#Merging_translations "wikilink").

Conflict resolution
-------------------

In case po files can not be automatically merged, you need to manually fix possible conflicts:

`git remote add weblate `[`git://l10n.cihar.com/phpmyadmin-master.git`](git://l10n.cihar.com/phpmyadmin-master.git)
`git remote update weblate`
`git checkout origin/master`
`git merge weblate/master`
`# Fix merge conflicts`
`git commit`
`git push`

[Category:Devel](/Category:Devel "wikilink") [Category:Translating](/Category:Translating "wikilink")