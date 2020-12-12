# HTML Coding Standards
### Write valid HTML
All HTML code must be valid and well formed. You must validate it against the HTML specification pertaining to the project you are working on. Unless another specification is requested or needed, use HTML5 Document Type Definition:
<!DOCTYPE HTML>
***


###  Files
This section describes the format and naming convention of HTML files.
File Format
1.	Character encoding MUST be set to UTF-8 without BOM|
	`Sublime.app → File › Save with Encoding › UTF-8`
2.	Line endings MUST be set to Unix (LF)
 	 `Sublime.app → View › Line Endings › Unix`
***

### Filename
1.	Letters MUST be all lowercase
	`e.g. sidebar.html, sidebar.php`
2.	Words MUST be separated with a hyphen
	`e.g. social-media-widget.html, social-media-widget.php`
***

### Document
This section showcases the main elements required in a complete HTML file.
1.	Doctype MUST be specified and SHOULD be HTML5
	`e.g. <!DOCTYPE html>`
2.	Language MUST be defined in the html element
	`e.g. <html lang="en">`
3.	Character encoding MUST be defined as early as possible
	`e.g. <meta charset="utf-8">`
4.	Viewport MUST be included
	`e.g. <meta name="viewport" content="width=device-width, user-scalable=no">`
5.	Head and body elements MUST be included
	`e.g. <head></head><body></body>`

***

### Comments
This section describes how comments should be formatted and used.
1.	Single-line comments MUST be on one line and text inside MUST be surrounded by spaces
	`e.g. <!-- This is a comment -->`
2.	Multi-line comments MUST start and end on their own line and text MUST NOT be indented
	`i.e. <!-- ↵ Line number one ↵ Line number two ↵ -->`
3.	Closing tag comments SHOULD include the class or ID symbol and name
`e.g. </div><!-- #main-wrapper -->`
4.	Sensitive information MUST NOT be placed in a comment
	`e.g. <!-- Sends email to user@domain.com -->`

***

### Formatting
This section outline various, general formatting rules related to whitespace and text.
1.	Line indentation MUST be accomplished using tabs
	`i.e. <ul> ↵ ⇥ <li>`
2.	Direct child elements within html, body, style or script element MUST NOT be indented
	`i.e. <body> ↵ <h1></h1> ↵ </body>, <head> ↵ ⇥ ... </head>`
3.	Block, list and table elements MUST start on a new line and their children MUST be indented
	`i.e. <div> ↵ ⇥ <h1>, <table> ↵ ⇥ <th>`

4.	Trailing whitespace MUST NOT be present
	`i.e. no <p></p> · · ↵`
5.	Elements and attributes MUST be all lowercase
	`e.g. <a href="" title="">, <link rel="stylesheet" href="">`z
***

### Block, List and Table Elements
Block, list and table elements MUST start on a new line and their children MUST be indented.
Nested elements\
Nested elements must be nested appropriately - for example:

> `<div>`
>   `<p>Some text</p>`
> `</div>`


The <p> tag and its corresponding closing tag, </p>, are both nested inside the <div> and </div> tags.
Elements and Attributes.

This section addresses how to utilize elements and attributes.
1.	Self-closing elements MUST NOT be closed
	`e.g. <br>, <link rel="stylesheet" href="">`
2.	Optional open/close tags MUST be included
	`e.g. <ul><li></li></ul>`
3.	Attribute values MUST be wrapped in double quotation marks
	`e.g. <a href="" title="">Link</a>`
4.	Attribute booleans SHOULD NOT include a value
	`e.g. <input type="text" name="" autofocus>`
5.	Type and language attribute MUST be omitted on script tags
	`e.g. <script src=""></script>`
6.	Type attribute MUST be omitted on link and style tags
	`e.g. <style src=""></script>`
7.	Protocol SHOULD be omitted
	`e.g. <link href="//style.css" rel="stylesheet">`
### Self-closing Elements

All tags must be properly closed. For tags that can wrap nodes such as text or other elements, termination is a trivial enough task. For tags that are self-closing, the forward slash should have exactly one space preceding it:
	* `<br />`
###  Attributes and Tags
All tags and attributes must be written in lowercase. Additionally, attribute values should be lowercase when the purpose of the text therein is only to be interpreted by machines. For instances in which the data needs to be human readable, proper title capitalization should be followed.
* > For machines:
	`<meta http-equiv="content-type" content="text/html; charset=utf-8" />`
* > For humans:
	`<a href="http://example.com/" title="Description Here">Example.com</a>`

### Indentation
As with PHP, HTML indentation should always reflect logical structure. Use tabs and not spaces.
When mixing PHP and HTML together, indent PHP blocks to match the surrounding HTML code. Closing PHP blocks should match the same indentation level as the opening block.

***

# PHP Coding Standard

### Opening and Closing PHP Tags
When embedding multi-line PHP snippets within a HTML block, the PHP open and close tags must be on a line by themselves.
* Correct (Multiline):

`1. 	function foo() {`
`2.     ?>`
`3.         <div>`
`4.         <?php`
`5.         echo bar(`
`6.             $baz,`
`7.             $bat`
`8.         );`
`9.         ?>`
`10.         </div>`
`11.     <?php`
`12. }`
* Correct (Single Line):
	`<input name="<?php echo esc_attr( $name ); ?>" />`


***

#No Shorthand PHP Tags
Important: Never use shorthand PHP start tags. Always use full PHP tags.

1. `	<?php ... ?>`
2. `<?php echo $var; ?>`

***

### Indentation
Your indentation should always reflect logical structure. Use real tabs and not spaces, as this allows the most flexibility across clients.
* Exception: if you have a block of code that would be more readable if things are aligned, use spaces:
1. [tab]$foo   = 'somevalue';
2. [tab]$foo2  = 'somevalue2';
3. [tab]$foo34 = 'somevalue3';
4. [tab]$foo5  = 'somevalue4';
5. For associative arrays, each item should start on a new line when the array contains more than one item:
6. 	$query = new WP_Query( array( 'ID' => 123 ) );

***

### Brace Style
Braces shall be used for all blocks in the style shown here:
1. 	if ( condition ) {
2.     action1();
3.     action2();
4. } elseif ( condition2 && condition3 ) {
5.     action3();
6.     action4();
7. } else {
8.     defaultaction();
9. }

***

### Use elseif, not else if
else if is not compatible with the colon syntax for if|elseif blocks. For this reason, use elseif for conditionals.

***

 ### Declaring Arrays
Using long array syntax `( array( 1, 2, 3 ) ) `for declaring arrays is generally more readable than short array syntax `( [ 1, 2, 3 ] )`, particularly for those with vision difficulties. Additionally, it’s much more descriptive for beginners.
Arrays must be declared using long array syntax.

***

 ### Closures (Anonymous Functions)
Where appropriate, closures may be used as an alternative to creating new functions to pass as callbacks. For example:

1. 	$caption = preg_replace_callback(
2.     '/<[a-zA-Z0-9]+(?: [^<>]+>)*/',
3.     function ( $matches ) {
4.         return preg_replace( '/[\r\n\t]+/', ' ', $matches[0] );
5.     },
6.     $caption
7. );

***

###  Multiline Function Calls
When splitting a function call over multiple lines, each parameter must be on a seperate line. Single line inline comments can take up their own line.
Each parameter must take up no more than a single line. Multi-line parameter values must be assigned to a variable and then that variable should be passed to the function call.
{ ...

### Formatting SQL statements
When formatting SQL statements you may break it into several lines and indent if it is sufficiently complex to warrant it. Most statements work well as one line though. Always capitalize the SQL parts of the statement like UPDATE or WHERE.
Functions that update the database should expect their parameters to lack SQL slash escaping when passed. Escaping should be done as close to the time of the query as possible, preferably by using `$wpdb->prepare()`


`$wpdb->prepare() `is a method that handles escaping, quoting, and int-casting for SQL queries. It uses a subset of the sprintf() style of formatting. 

***

### Database Queries
Avoid touching the database directly. If there is a defined function that can get the data you need, use it. Database abstraction (using functions instead of queries) helps keep your code forward-compatible and, in cases where results are cached in memory, it can be many times faster.
***

### Naming Conventions
Use lowercase letters in variable, action/filter, and function names (never camelCase). Separate words via underscores. Don’t abbreviate variable names unnecessarily; let the code be unambiguous and self-documenting.

### Ternary Operator
Ternary operators are fine, but always have them test if the statement is true, not false. Otherwise, it just gets confusing. (An exception would be using ! empty(), as testing for false here is generally more intuitive.)
The short ternary operator must not be used.
For example:


`> 1. 	// (if statement is true) ? (do this) : (else, do this);`
`> 2. $musictype = ( 'jazz' === $music ) ? 'cool' : 'blah';`
`> 3. // (if field is not empty ) ? (do this) : (else, do this);`
`> 4. Top ↑`
`> 5. Yoda Conditions #Yoda Conditions`


`> 6. 	if ( true === $the_force ) {`
`> 7.     $victorious = you_will( $be );`
`> 8. }`

### Error Control Operator 
As noted in the PHP docs:
PHP supports one error control operator: the at sign (@). When prepended to an expression in PHP, any error messages that might be generated by that expression will be ignored.
While this operator does exist in Core, it is often used lazily instead of doing proper error checking. Its use is highly discouraged, as even > the PHP docs also state:
> Warning: Currently the “@” error-control operator prefix will even disable error reporting for critical errors that will terminate script execution. Among other things, this means that if you use “@” to suppress errors from a certain function and either it isn’t available or has been mistyped, the script will die right there with no indication as to why.
***


# CSS Coding Standard

### Formatting
All CSS documents must use two spaces for indentation and files should have no trailing whitespace. Other formatting rules:
* 	Use soft-tabs with a two space indent.
* 	Use double quotes.
* 	Use shorthand notation where possible.
* 	Put spaces after : in property declarations.
* 	Put spaces before { in rule declarations.
* 	Use hex color codes #000 unless using rgba().
* 	Always provide fallback properties for older browsers.
* 	Use one line per property declaration.
* 	Always follow a rule with one line of whitespace.
* 	Always quote url() and @import() contents.
* 	Do not indent blocks.

### Naming
All ids, classes and attributes must be lowercase with hyphens used for separation.
1. `> /* GOOD */`
2. `> .dataset-list {}`

1. `> /* BAD */`
2. `> .datasetlist {}`
3. `> .datasetList {}`
4. `> .dataset_list {}`
***

### Comments
Comments should be used liberally to explain anything that may be unclear at first glance, especially IE workarounds or hacks.
* .prose p {
*   font-size: 1.1666em /* 14px / 12px */;
*}


### Modularity and specificity
Try keep all selectors loosely grouped into modules where possible and avoid having too many selectors in one declaration to make them easy to override.
1. > `/* Avoid */`
2. > `ul#dataset-list {}`
3. > `ul#dataset-list li {}`
4. > `ul#dataset-list li p a.download {}`
5. > `Instead here we would create a dataset “module” and styling the item outside of the container allows you to use it on it’s own e.g. on a dataset page:`
6. > `.dataset-list {}`
7. > `.dataset-list-item {}`
8. > `.dataset-list-item .download {}`



