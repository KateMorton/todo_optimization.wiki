***
###### template.js
***
_htmlEscapes Object_
* Set up an object containing characters potentially input by user which need to be escaped.
```
var htmlEscapes = {
	'&': '&amp;',
	'<': '&lt;',
	'>': '&gt;',
	'"': '&quot;',
	'\'': '&#x27;',
	'`': '&#x60;'
};
```
_escapeHtmlChar function_
* Returns the paremeter argument as it s escaped value. Takes one parameter _chr_ as a `string`.
```
var escapeHtmlChar = function (chr) {
   return htmlEscapes[chr];
};
```

_escape function_
* Checks the user input string for unescaped characters and replaces with the escaped versions if any are present. Takes parameter _string_ as a string.
```
var reUnescapedHtml = /[&<>"'`]/g; //regex pattern to check for unescaped characters.
var reHasUnescapedHtml = new RegExp(reUnescapedHtml.source); 
var escape = function (string) {
   return (string && reHasUnescapedHtml.test(string))
   ? string.replace(reUnescapedHtml, escapeHtmlChar) 
   : string;
};
```
