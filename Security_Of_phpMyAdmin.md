---
title: Security Of phpMyAdmin
permalink: /Security_Of_phpMyAdmin/
---

A web application like phpMyAdmin can be vulnerable to a number of attacks. Even though the team does it's best to code securely things happen...we're human.

On this page we try to differentiate between the different threats. And explain how phpMyAdmin sees these.

Think you have found an issue, please contact the security team via <security@phpmyadmin.net>

Technical kinds of vulnerability
--------------------------------

### XSS - Cross Site Scripting

The most common threat is [XSS](/XSS "wikilink")

General description: [:wikipedia:Cross-site_scripting](/:wikipedia:Cross-site_scripting "wikilink")

When phpMyAdmin shows a piece of user data, e.g. something inside a user's database, all html special chars have to be escaped. When this escaping is missing somewhere a malicious user might fill a database with specially crafted content to trick an other user of that database into executing something. This could for example be a piece of JavaScript code that would do any number of nasty things.

phpMyAdmin tries to escape all userdata before it is rendered into html for the browser.

### SQL injection

General description: [:wikipedia:Sql_injection](/:wikipedia:Sql_injection "wikilink")

As the whole purpose of phpMyAdmin is to preform sql queries, this is not our first concern. SQL injection is sensitive to us though when it concerns the mysql control connection. This controlconnection can have additional privileges which the logged in user does not poses. E.g. access the [Configuration storage](/Configuration_storage "wikilink").

User data that is included in (administrative) queries should always be run through PMA_Util::backquote()

### CSRF - Cross site request forgery

General description: [:wikipedia:Cross-site_request_forgery](/:wikipedia:Cross-site_request_forgery "wikilink")

An attacker would trick a phpMyAdmin user into clicking on a link to provoke some action in phpMyAdmin. This link could either be sent via email or some random website. If successful this the attacker would be able to perform some action with the users privileges.

To mitigate this phpMyAdmin requires a token to be sent on sensitive requests. The idea is that an attacker does not poses the currently valid token to include in the presented link.

The token is regenerated for every login, so it's generally valid only for limited time, what makes it harder for attacker to obtain valid one.

When are security updates released?
-----------------------------------

When notified of a problem the security team does it's best to quickly come up with a patch.

TODO: specify the levels we also use in advisories

### Critical

For critical issues it can be necessary to immediately make a release.

These releases usually contain only security fixes and use four digit version number.

### Minor

When an issue is deemed minor no special release is made, the fix will be included in the next stable release. The Changelog would describe the fix and should include the \[security\] prefix.

Process
-------

### The security coordinator

-   is the official voice of communication for security issues
    -   acknowledges issues with the reporters
    -   requests CVE ids
    -   communicates the outcome to the reporters when fixes are released

<!-- -->

-   ensures that all issues have been answered

### The security team

-   communicates on the private security mailing list only
-   verifies issues
-   prepares and test fixes
-   discusses the target version for fixes

### Tracking issues

Tracking of security issues happens in the phpmyadmin-security repository:

-   Every issue is created once the report is received
-   Anybody working on that can assign it to himself
-   Once the issue is fixed in the security repos (all branches), it gets resolved label
-   Once the security release is out, the issue is closed

The tracker is here: <https://github.com/phpmyadmin/phpmyadmin-security/issues>

### Preparing fixes

Preparation takes place in the [Git_Security](/Git_Security "wikilink") repository, and is internally communicated via the security mailinglist.

### Obtaining CVE ID

If the issue has not yet assigned CVE ID, ask for one by sending mail to cve-assign@mitre.org (CC security@phpmyadmin.net), with subject "CVE id requests: phpMyAdmin" and shortly describe issues there. The description should include type of vulnerability (eg. XSS), list affected version and point to future URL of PMASA as vendor confirmation.

### Preparing for release

If the issue is not yet disclosed, the release date and possible references should be checked with reporter.

Reporter might want to include his or company name together with link in PMASA, whould should be honored.

### Releasing and disclosing

Once all changes are ready, they are pushed to public repository together with PMASA announcements and standard release process follows, see [Releasing](/Releasing "wikilink") for more details.

[Category:Security](/Category:Security "wikilink") [Category:Devel](/Category:Devel "wikilink")