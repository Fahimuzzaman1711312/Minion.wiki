[phpDocumentor](https://www.phpdoc.org)
phpDocumentor is a documentation generator for PHP projects. This includes, but is not limited to, API documentation. The main focus is on enriching the generated documentation with additional details like code coverage, complexity information and more.<br>
So, we use "phpDox" for our documentation tool for this project.
## Requirements
* PHP Version 7.1+ (For PHP 5.5+, use phpDox 0.11.2)<br>
       * ext/dom<br>
       * ext/xsl<br>
       * ext/iconv and [libiconv version >= 2.12](http://www.gnu.org/savannah-checkouts/gnu/libiconv/documentation/libiconv-1.15/iconv.1.html)<br>
* PHPParser [PHP Parser API](https://github.com/nikic/PHP-Parser)
* [fDOMDocument](https://github.com/theseer/fDOMDocument)
* [DirectoryScanner](https://github.com/theseer/DirectoryScanner)
* [fXSL](https://github.com/theseer/fXSL)
* [PHP_Timer](https://github.com/sebastianbergmann/php-timer)
## Phar Installation
phpDox is shipping as a selfcontained executable phar archive. You can grab your copy from the [releases](https://github.com/theseer/phpdox/releases/tag/0.12.0)        section or install using [phive](https://phar.io) <br>

`phive install phpdox` <br>
You can now execute phpdox on the command line: <br>
`tools/phpdox --version`<br>
## Composer Installation

Additionally, phpDox can be installed via composer:<br>

`composer require --dev theseer/phpdox` <br>
You can now execute phpdox on the command line:<br>
`vendor/bin/phpdox --version`
## Usage Examples
You can run phpDox like this:

`phpdox --help` <br>
As of version 0.4 phpDox requires an xml configuration file. In case a project you want to generate documentation for does not come with one, you can create it by calling<br>

`phpdox --skel > phpdox.xml.dist`<br>
Sample invocation to parse and generate output based on the default phpdox.xml configuration file<br>

`phpdox`<br>
or you can tell phpdox what configuration file to use by calling switch --file or in short
`<br>`
`phpdox -f path/to/phpdox.xml`<br>



### Source Code Documentation Example:
![Code Example:](https://github.com/Fahimuzzaman1711312/Minion/blob/main/Screenshot%202021-01-13%20at%203.37.36%20AM.png)

you can also watch videos from here : [Learn how to add format to text on PHPdocx ](https://www.youtube.com/watch?v=9jdiXthVfcI&t=2s)





