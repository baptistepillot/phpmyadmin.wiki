---
title: User interface
permalink: /User_interface/
---

This page establishes some of the expectations for when we interact with the user. See also the [English styleguide](/English_styleguide "wikilink") for information about how we use the English language.

Testing user input
------------------

Where possible, we test for valid user input before submitting a form. For instance, on the `Create` `database` page, we check that a database name was provided before submitting the form.

Missing but required form fields should be highlighted in red after the first submission attempt (as seen on the `Create` `database` or `Add` `user` pages).[thumb](/File:Required_field.png "wikilink")

Waiting for server
------------------

Any time we submit an AJAX request to the server and are waiting for a response, we should display the throbber.

Dialogs
-------

Before doing anything destructive (such as DROP DATABASE or TRUNCATE), we should prompt the user.

Confirmation dialogs and informational messages should use the standard interface we've implemented (`PMA_ajaxShowMessage`). [thumb](/File:AJAX_confirmation.png "wikilink")

[Category:Devel](/Category:Devel "wikilink")