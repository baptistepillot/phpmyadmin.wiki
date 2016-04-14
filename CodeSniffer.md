---
title: CodeSniffer
permalink: /CodeSniffer/
---

This is just a short guide to the PHP_CodeSniffer usage. At the bottom of the page you can find links to more documentation.

Introduction
------------

[PHP_CodeSniffer](http://pear.php.net/package/PHP_CodeSniffer/) (PHPCS) is a package for syntax checking, available from [PEAR](http://pear.php.net/). It can check code against defined rules, covering anything from whitespace through doc comments to variable naming conventions and beyond.

Installing PHPCS
----------------

There are two main ways of installing PHPCS: directly, or via PEAR. The recommended way is using the PEAR repositories as it adapts to all the various platforms, and also, it is probably very familiar to all PHP developers. The alternative is to use the methods available for your system: for example, Ubuntu systems have an Aptitude package called `php-codesniffer` which installs this functionality for you. Note that PHP_CodeSniffer requires PHP version 5.1.2 or greater.

To use the PEAR method you simply need to update your PEAR repository and then type:

`$ pear install PHP_CodeSniffer`

If you want to have the latest version, you can always get it from the [PHP_CodeSniffer GitHub repo](https://github.com/squizlabs/PHP_CodeSniffer/).

Now that you have the package installed, let's take a look at how it can help you.

Using PHPCS
-----------

PHP_CodeSniffer is a command-line utility which can output varying levels of detail and evaluate one file, a whole directory, or a pattern match of target files. Its output is a list of flaws found, with an error message and line number supplied. By default, PHPCS comes pre-installed with a number of coding standard definitions. To see which definitions are available for checking, use the -i switch:

`$ phpcs -i`
`The installed coding standards are PHPCS, MySource, Squiz, PEAR and Zend`

To check a file against the PEAR coding standard, simply specify the file's location:

`$ phpcs /path/to/code/myfile.php`
`  8 | WARNING | PHP version not specified`
`  8 | ERROR   | Missing @category tag in file comment`
`  8 | ERROR   | Missing @author tag in file comment`
`  8 | ERROR   | Missing @license tag in file comment`
`  8 | ERROR   | Missing @link tag in file comment`
`123 | WARNING | Line exceeds 85 characters; contains 139 characters`
`184 | ERROR   | Line indented incorrectly; expected at least 20 spaces, found`
`    |         | 16`
`272 | ERROR   | Closing parenthesis of a multi-line IF statement must be on a`
`    |         | new line`
`272 | ERROR   | Multi-line IF statement not indented correctly; expected 12`
`    |         | spaces but found 9`

A few options that are provided by PHP_CodeSniffer when checking:

`// Check multiple files and folders`
`$ phpcs /path/to/code/myfile.inc /path/to/code/my_dir`

`//Check only certain file types`
`$ phpcs --extensions=php,inc,lib /path/to/code`

`// Ignore certain files or folders`
`//$ phpcs --ignore=*/tests/*,*/data/* /path/to/code`

`// Hide warnings`
`$ phpcs -n /path/to/code/myfile.php`

`// Print a summary report`
`$ phpcs --report=summary /path/to/code`

`// Specify a coding standard to use`
`$ phpcs --standard=PEAR /path/to/code/myfile.inc`

More details about usage can be found [here](http://pear.php.net/manual/en/package.php.php-codesniffer.usage.php/) and [here](http://pear.php.net/manual/en/package.php.php-codesniffer.advanced-usage.php/).

PMAStandard
-----------

### Installation

**Note:** On some systems it is enough to have `PMAStandard` in current working directory and not installation is required for using it within phpMyAdmin checkout. To test that simply try to use it without installation first.

A coding standard in PHP_CodeSniffer is a collection of sniff files. PhpMyAdmin uses its own standard which can be found in the [PhpMyAdmin repo](https://github.com/phpmyadmin/phpmyadmin/), more precisely the [PMAStandard](https://github.com/phpmyadmin/phpmyadmin/tree/master/PMAStandard/) folder. In order to be able to use it, it needs to either be in the directory where you execute phpcs, or you have to copy this folder inside your PHP_CodeSniffer installation dir:

`$ locate CodeSniffer.php`
`/usr/share/php/PHP/CodeSniffer.php`
`$ cp -R [path_to_phpMyAdmin]/PMAStandard  /usr/share/php/PHP/CodeSniffer/Standards/`
`$ phpcs -i`
`The installed coding standards are PHPCS, MySource, PMAStandard, Squiz, PEAR and Zend`

### Using

PMAStandard has its tuned coding style checks, such as missing @author, @copyright, @link or other tags. Let's take a look at the same example as above, but now checked with PMAStandard:

`$ phpcs --standard=PMAStandard /path/to/code/myfile.php`
`123 | WARNING | Line exceeds 85 characters; contains 139 characters`
`184 | ERROR   | Line indented incorrectly; expected at least 20 spaces, found`
`    |         | 16`
`272 | ERROR   | Closing parenthesis of a multi-line IF statement must be on a`
`    |         | new line`
`272 | ERROR   | Multi-line IF statement not indented correctly; expected 12`
`    |         | spaces but found 9`

Notice that the first errors are not displayed anymore.

If you want to see the process of creating a coding standard, take a look at [this PEAR tutorial](http://pear.php.net/manual/en/package.php.php-codesniffer.coding-standard-tutorial.php/).

Jenkins
-------

PhpMyAdmin has a [continuous integration server](http://ci.phpmyadmin.net/job/phpMyAdmin-continuous/) that runs PHPCS every 10 minutes, provided there are new commits on the master branch. This can help you by displaying a good overview of the whole project: just select "checkstyle warnings" in the left menu on the phpMyAdmin-continuous page.

But if you want to identify violations while working, rather than waiting to see the code get merged and errors being reflected on the Jenkins server page, you should install PHP_CodeSniffer on your local machine, and possibly integrate it with your IDE.

PHPCS in NetBeans or Eclipse
----------------------------

If you are using NetBeans or Eclipse as your IDE, you can integrate PHP_CodeSniffer with it. Here are two tutorials on how to install and configure the plugin for [NetBeans](http://www.amaxus.com/cms-blog/coding-standards-netbeans-php-codesniffer), and [Eclipse](http://www.websitefactors.co.uk/php/2011/10/installing-php-codesniffer-properly-in-eclipse/).

If you also want to use the PMAStandard in your IDE, you can select it from the list of available CodeSniffer Standards. If you had your IDE open while copying PMAStandard inside your installation dir (.../CodeSniffer/Standards/), then you have to restart it in order to have the new option displayed in the list.

-   For NetBeans, you can do this by accessing `Tools` `->` `Options` `->` `PHP` `->` `Code` `Sniffer` `->` `Standard` and selecting `PMAStandard` from there.
-   For Eclipse, you have to go to `Window` `->` `Preferences` `->` `PHP` `Tools` `->` `PHP` `CodeSniffer` `->` `CodeSniffer` `Standards`.

Conclusions
-----------

PHP_CodeSniffer is a very good tool to have, especially if you're attempting to code in an unfamiliar standard or working with more coding standards at a time. It's difficult to remember them all, so CodeSniffer makes your work a lot easier.

Documentation
-------------

-   Official documentation <http://pear.php.net/manual/en/package.php.php-codesniffer.php>
-   Squiz Labs blog <http://www.squizlabs.com/php-codesniffer>
-   PHPCS in NetBeans tutorial <http://www.amaxus.com/cms-blog/coding-standards-netbeans-php-codesniffer>
-   PHPCS in Eclipse tutorial <http://www.websitefactors.co.uk/php/2011/10/installing-php-codesniffer-properly-in-eclipse/>

[C](/Category:Devel "wikilink")