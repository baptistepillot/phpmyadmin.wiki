---
title: Git migration
permalink: /Git_migration/
---

This page describes migration of Git repositories to [github](https://github.com/phpmyadmin).

-   Register github account and send information about username to [Michal](mailto:michal@cihar.com).
-   Wait until all people are added to the github project and final switch date is announced.
-   Change your repositories to use github instead of sourceforge.net for all your repositories (just change the last part for other repos):

`git remote set-url origin git@github.com:phpmyadmin/phpmyadmin.git`

-   For read only repositories it would be:

`git remote set-url origin `[`git://github.com/phpmyadmin/phpmyadmin.git`](git://github.com/phpmyadmin/phpmyadmin.git)

-   You're done :-).

### Details

You generally don't need these recipes, these are just to prevent me forgetting them until the migration is done. --[Nijel](/User:Nijel "wikilink") 10:52, 5 February 2012 (CET)

Pushing all branches from origin to github:

`git branch -r | grep origin/ | grep -v HEAD | sed 's@.*/@@' | while read b ; do git checkout $b ; git push github $b:$b ; done`

Do not forget to push tags:

`git push --tags github`

[Category:Devel](/Category:Devel "wikilink")