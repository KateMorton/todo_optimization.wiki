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
