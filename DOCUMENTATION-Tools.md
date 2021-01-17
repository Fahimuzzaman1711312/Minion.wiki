[phpDocumentor](https://www.phpdoc.org)
phpDocumentor is a documentation generator for PHP projects. This includes, but is not limited to, API documentation. The main focus is on enriching the generated documentation with additional details like code coverage, complexity information and more.<br>
So, we use "phpDocumentor" for our documentation tool for this project.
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
phpDocumentor is shipping as a selfcontained executable phar archive. You can grab your copy from the [releases](https://github.com/theseer/phpDocumentor/releases/tag/0.12.0)        section or install using [phive](https://phar.io) <br>

`phive install phpDocumentor` <br>
You can now execute phpDocumentor on the command line: <br>
`tools/phpDocumentor--version`<br>
## Composer Installation

Additionally, phpDocumentor can be installed via composer:<br>

`composer require --dev theseer/phpDocumentor` <br>
You can now execute phpDocumentor on the command line:<br>
`vendor/bin/phpDocumentor --version`
## Usage Examples
You can run phpDocumentor like this:

`phpDocumentor --help` <br>
As of version 0.4 phpDocumentor requires an xml configuration file. In case a project you want to generate documentation for does not come with one, you can create it by calling<br>

`phpDocumentor --skel > phpDocumentor.xml.dist`<br>
Sample invocation to parse and generate output based on the defaultphpDocumentor.xml configuration file<br>

`phpDocumentor`<br>
or you can tell phpDocumentor what configuration file to use by calling switch --file or in short
`<br>`
`phpDocumentor -f path/to/phpDocumentor.xml`<br>



### Source Code Documentation Example:
![Code Example:](https://github.com/Fahimuzzaman1711312/Minion/blob/main/Screenshot%202021-01-13%20at%203.37.36%20AM.png)

you can also watch videos from here : [Learn how to add format to text on phpDocumentor ](https://www.youtube.com/watch?v=KvZE9a5wJHE)





