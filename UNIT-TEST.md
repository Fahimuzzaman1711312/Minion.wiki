`unittest` 
# Uint Testing Framework <br>
[PHPUnit Testing Module ](https://docs.moodle.org/dev/PHPUnit)


## Overview
PHPUnit is a [unit testing framework ](https://en.wikipedia.org/wiki/Unit_testing) for the [PHP programming language ](https://en.wikipedia.org/wiki/PHP). It is an instance of the [xUnit](https://en.wikipedia.org/wiki/XUnit)
architecture for unit testing frameworks that originated with [SUnit](https://en.wikipedia.org/wiki/SUnit) and became popular with [JUint](https://en.wikipedia.org/wiki/JUnit) . PHPUnit was created by Sebastian Bergmann and its development is hosted on [GitHub](https://en.wikipedia.org/wiki/GitHub).
***

## Installation 
* Install Composer <br>
[Instructions for installing composer on all platforms ](https://getcomposer.org/download/) <br>
Install the composer.phar file to your moodle folder.

* Execute Composer installer<br>
`cd /your/moodle/dirroot `            `php composer.phar install` <br> <br>
(If that gives  connection problems try...)<br>
`php composer.phar install --prefer-source`<br> <br>

Detailed instructions:<br>
* [Composer documentation ](https://getcomposer.org/doc/00-intro.md) <br> <br>

Detailed instructions:<br>
* [PHPUnit installation in Windows](https://docs.moodle.org/dev/PHPUnit_installation_in_Windows)<br>
[PHPUnit installation in OS X](https://docs.moodle.org/dev/PHPUnit_installation_in_OS_X) <br> <br>
**Initialisation of test environment** <br>

Our PHPUnit integration requires a dedicated database and dataroot. First, add a new dataroot directory and prefix into your config.php, you can find examples in config-dist.php 


`$CFG->phpunit_prefix = 'phpu_'; `<br>
`$CFG->phpunit_dataroot = '/home/example/phpu_moodledata';` <br> <br>

### **LDAP**
If anyone wants to run LDAP unit tests he/she must have a working, configured LDAP environment on his/her test server. There must be a basic LDAP tree structure in place or tests will fail with "Search: No such object". Build an LDAP tree structure in a new shell prompt:
> $ ldapadd -H ldap://127.0.0.1 -D "cn=admin,dc=yourcomputer,dc=local" -W
> dn:dc=yourcomputer,dc=local<br>
> objectClass:dcObject <br>
> objectClass:organizationalUnit <br>
> dc:yourcomputer<br>
> ou:YOURCOMPUTER









To achieve this, unittest supports some important concepts in an object-oriented way:
