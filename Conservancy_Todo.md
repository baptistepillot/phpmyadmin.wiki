---
title: Conservancy Todo
permalink: /Conservancy_Todo/
---

This pages contains a set of todo's to join the [Software Freedom Conservancy](http://sfconservancy.org/).

Schedule a meeting with Conservancy
-----------------------------------

-   **Deadline :** *mid July 2013*
-   **Status :** *pending*

Sort out remaining licensing issues
-----------------------------------

-   **Deadline :** *beginning of August 2013*
-   **Status :** *pending*

### date.js

-   The issue is resolved for future releases, the question is how to deal with old downloads we still have on our website and in Git.
-   Conservancy will get in touch with author of date.js to get permission to distribute it with older releases. (His new works are MIT licensed, so hopefully it won't be a problem.)

TODO:

-   Conservancy will try to handle this.

### minified javascript

-   Currently on jQuery and jQuery-UI are minified.
-   As our javascript is MIT / GPL mixture, it's safe to assume it's GPL licensed.
-   This means we should distribute source for minified files.
-   **Fixed:** Added non minified versions of jQuery libs to Git for master and QA_4_0.

### licensing mixture

-   Our code is mixture of GPLv2, LGPL3+, Apache, which is not compatible.
-   Relicensing to GPL3+ would solve this but it will take some time.
-   Conservancy is willing to help us with relicensing hard word (contacting contributors).

TODO:

-   Discuss licensing change on team meeting.
-   Other option is to replace libraries with incompatible licenses.

### wrong links

-   Some files contain wrong links to licenses:
    -   js/jquery/jquery.svg.js
-   **Fixed**: Documented license in README: "jQuery's license, which is where we got the files under js/jquery/ is (MIT|GPL), a copy of each license is available in this repository".

### GPL compliance for users

-   As we distribute javascript files to users, we should provide source in the ui as well.
-   There is LibreJS for that - <https://www.gnu.org/software/librejs/free-your-javascript.html>.

Draft Fiscal Sponsor Agreement (FSA)
------------------------------------

-   **Deadline :** *mid August 2013*
-   **Status :** *pending*

The [draft version](https://github.com/phpmyadmin/data/blob/master/conservancy/FSA/conservancy-phpmyadmin-fsa.tex) can be found in our git repo. It is a latex document, refer to the [Readme](https://github.com/phpmyadmin/data/blob/master/conservancy/FSA/README.md) on how to edit and generate a PDF document from it.

We should decided on a few things regarding the FSA :

### Terminology

#### Projectname

The project name that refers to the project in the FSA.

-   **Suggestion :** 'phpMyAdmin Project'

#### Signatories

Name when refering to the people signing the FSA. These can be development team members, but also any contributor to phpMyAdmin.

-   **Suggestions :**
    -   'phpMyAdmin Contributors'
    -   'phpMyAdmin Developers'
    -   'phpMyAdmin Copyright Holders'

#### Leadership body name

Name of the body that takes care of daily leadership of the project and also the point of contact for Conservancy.

-   **Suggestion :** 'phpMyAdmin Development Team'

#### Postal address

Postal address of the phpMyAdmin 'office'. Probably one of the developers' address will have to be used.

-   **Suggestion :** To be decided

### Leadership body structure

This should describe the way in which the Project wishes to interface with Conservancy; including who has authority to communicate with Conservancy regarding the Project and what is required in order for Conservancy to act on behalf of the Project.

Out of the three examples in the FSA template **Simple Self-Perpetuating Committee** matches most closely the way phpMyAdmin is currently managed.

### Leadership body members

List of people in the leadership body, most likely this will be the current development team members.

### Signatories

List of people signing the FSA, most likely this will be the current development team members, but basically any historical contributor can sign it.

### TODO

-   nijel will send to bkuhn list of signatories, initial PLC members, and Representative.

Review sponsorship agreement
----------------------------

-   **Deadline :** *mid August 2013*
-   **Status :** *pending*

We need to follow stricter rules to match 501(c)(3) requirements.

-   **Fixed**: Adjust policy to link to homepage only.

Todo:

-   Get in touch with Navicat to change their logo/links.
-   Get in touch with SQL Maestro to change link.

Transfer funds and assets
-------------------------

-   **Deadline :** *not decided*
-   **Status :** *pending*

### transfer funds

### transfer domain name registrar

### register phpMyAdmin trademark

-   Marc will give mail from Rasmus about using PHP in our name.
