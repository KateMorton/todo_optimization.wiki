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
* Checks the user input string for unescaped characters and replaces with the escaped versions if any are present. Takes parameter _string_ as a string. Returns the escaped string
```
var reUnescapedHtml = /[&<>"'`]/g; //regex pattern to check for unescaped characters.
var reHasUnescapedHtml = new RegExp(reUnescapedHtml.source); 
var escape = function (string) {
   return (string && reHasUnescapedHtml.test(string))
   ? string.replace(reUnescapedHtml, escapeHtmlChar) 
   : string;
};
```
_Template object_
* Sets up the default template to display the list items, with a delete button. Each list item has a `data-id` attribute, a `class` to set display based on whether the item is completed or not and a `check-box` to toggle between completed and not completed.
```
function Template() {
   this.defaultTemplate
   = '<li data-id="{{id}}" class="{{completed}}">'
   + '<div class="view">'
   + '<input class="toggle" type="checkbox" {{checked}}>'
   + '<label>{{title}}</label>'
   + '<button class="destroy"></button>'
   + '</div>'
   + '</li>';
}
```
_show function_
* Loop through the data and create a `<li>` template for each item on the list, inserting the required values from each item object into the corresponding template fields. Takes parameter _data_ as an `object` and returns the view as a `string` containing the `<li>` HTML element.

```
Template.prototype.show = function (data) {
		
var view = '';

for (var i = 0; i < data.length; i++) {
   var template = this.defaultTemplate;
   var completed = '';
   var checked = '';

   if (data[i].completed) {
      completed = 'completed';
      checked = 'checked';
   }

   template = template.replace('{{id}}', data[i].id);
   template = template.replace('{{title}}', escape(data[i].title));
   template = template.replace('{{completed}}', completed);
   template = template.replace('{{checked}}', checked);

    view = view + template;
   }

   return view;
};
```
_itemCounter function_
* Display the total number of active list items stored. Takes parameter _activeTodos_ as a `number` and returns a `string` containing the count.
```
Template.prototype.itemCounter = function (activeTodos) {
   var plural = activeTodos === 1 ? '' : 's';

   return '<strong>' + activeTodos + '</strong> item' + plural + ' left';
};
```
_clearCompletedButton_
* Update text with in the _clear completed button_. Sets text to _cLear completed_ if there are one or more completed todos or sets text to and empty string if no todo are completed. Takes parameter _completedTodos_ as a `type` and returns a `string`.
```
Template.prototype.clearCompletedButton = function (completedTodos) {
   if (completedTodos > 0) {
      return 'Clear completed';
   } else {
      return '';
   }
};
```
***
###### helper.js
***
_window.qs and window.qsa functions _
* Get an element by its css selector. Takes parameters _selector_ (the css selector required) and _scope_(the location of the css selector). Returns the css selector.
```
window.qs = function (selector, scope) {
   return (scope || document).querySelector(selector);
 };

window.qsa = function (selector, scope) {
   return (scope || document).querySelectorAll(selector);
};
```



