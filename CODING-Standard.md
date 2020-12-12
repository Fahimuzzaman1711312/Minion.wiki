# HTML Coding Standards
### Write valid HTML
All HTML code must be valid and well formed. You must validate it against the HTML specification pertaining to the project you are working on. Unless another specification is requested or needed, use HTML5 Document Type Definition:
<!DOCTYPE HTML>
***


###  Files
This section describes the format and naming convention of HTML files.
File Format
1.	Character encoding MUST be set to UTF-8 without BOM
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


