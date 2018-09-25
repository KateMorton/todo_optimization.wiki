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
* Returns the paremeter argument as its escaped value. Takes one parameter _chr_ as a `string`.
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
* Sets up the default template to display the list items, along with a delete button. Each list item has a `data-id` attribute, a `class` to set display based on whether the item is completed or not and a `check-box` to toggle between completed and not completed.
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
* Update text with-in the _clear completed button_. Sets text to _clear completed_ if there are one or more completed todos or sets text to and empty string if no todos are completed. Takes parameter _completedTodos_ as a `type` and returns a `string`.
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
_window.qs and window.qsa functions_
* Get an element by its css selector. Takes parameters _selector_ (the css selector required) and _scope_ (the location of the css selector). Returns the css selector.
```
window.qs = function (selector, scope) {
   return (scope || document).querySelector(selector);
 };

window.qsa = function (selector, scope) {
   return (scope || document).querySelectorAll(selector);
};
```
_window.$on function_
* Adds an event listener wrapper. Takes parameters _target_ (the element the action has occurred on), _type_ (the type of event, click, change etc), _callback_ as a `function` and _useCapture_ as a `boolean`.
```
window.$on = function (target, type, callback, useCapture) {
   target.addEventListener(type, callback, !!useCapture);
};
```
_window.$delegate function_
* Add a handler event for all elements which match the css selector value stated with in the parameter. Takes parameters _target_ (the element the action has occurred on), _selector_ (the css selector of the target), _type_ (the type of event, click, change etc) and _handler_ as a `function`.
```
window.$delegate = function (target, selector, type, handler) {
   function dispatchEvent(event) {
      var targetElement = event.target;
      var potentialElements = window.qsa(selector, target);
      var hasMatch = Array.prototype.indexOf.call(potentialElements, targetElement) >= 0;

      if (hasMatch) {
         handler.call(targetElement, event);
       }
   }

   // https://developer.mozilla.org/en-US/docs/Web/Events/blur /
   var useCapture = type === 'blur' || type === 'focus';

   window.$on(target, type, dispatchEvent, useCapture);
};
```
_window.$parent function_
* Find the elements parent node from the given tag name. Takes parameters _element_ (the element to find the parent of) and _tagName_ (the parents tag name). Returns the parent node.
```
window.$parent = function (element, tagName) {
   if (!element.parentNode) {
     return;
   }
   if (element.parentNode.tagName.toLowerCase() === tagName.toLowerCase()) {
      return element.parentNode;
   }
   return window.$parent(element.parentNode, tagName);
};
```
***
###### view.js
***
_View object_
* Using the _qs_ function from helper.js, assigns selected static classes to the appropriate variables, plus assigns the key codes for enter and escape. Takes parameter _template_ as an `object`.
```
function View(template) {
   this.template = template;

   this.ENTER_KEY = 13;
   this.ESCAPE_KEY = 27;

   this.$todoList = qs('.todo-list');
   this.$todoItemCounter = qs('.todo-count');
   this.$clearCompleted = qs('.clear-completed');
   this.$main = qs('.main');
   this.$footer = qs('.footer');
   this.$toggleAll = qs('.toggle-all');
   this.$newTodo = qs('.new-todo');
}
```
__removeItem function_
* Removes list item from the display. Takes parameter _id_ as a number.
```
View.prototype._removeItem = function (id) {
  var elem = qs('[data-id="' + id + '"]');

   if (elem) {
      this.$todoList.removeChild(elem);
  }
};
```
__clearCompletedButton function_
* Toggles the _clear completed_ button if list has completed items or no completed items. Takes parameters _completedCount_ as a `number` and _visible_ as a `boolean`.
```
View.prototype._clearCompletedButton = function (completedCount, visible) {
   this.$clearCompleted.innerHTML = this.template.clearCompletedButton(completedCount);
   this.$clearCompleted.style.display = visible ? 'block' : 'none';
};
```
__setFilter function_
* Highlight the filter of the current page in the display. Takes parameter _currentPage_ as a `string`. 
```
View.prototype._setFilter = function (currentPage) {
   qs('.filters .selected').className = '';
   qs('.filters [href="#/' + currentPage + '"]').className = 'selected';
};
```
__elementComplete function_
* Toggles the completed check box for a list item. Takes parameters _id_ as a `number` and _completed_ as a `boolean`.
```
View.prototype._elementComplete = function (id, completed) {
   var listItem = qs('[data-id="' + id + '"]');

   if (!listItem) {
      return;
   }

    listItem.className = completed ? 'completed' : '';

    // In case it was toggled from an event and not by clicking the checkbox
    qs('input', listItem).checked = completed;
};
```
__editItem function_
* Creates an input element an appends to the list item in order to edit the list item title. Takes parameters _id_ as a `number` and _title_ as a `string`.
```
View.prototype._editItem = function (id, title) {
   var listItem = qs('[data-id="' + id + '"]');

   if (!listItem) {
      return;
   }

   listItem.className = listItem.className + ' editing';

   var input = document.createElement('input');
   input.className = 'edit';

   listItem.appendChild(input);
   input.focus();
   input.value = title;
};
```
__editItemDone function_
* Removes the input element from the list item and appends the edited title to the list item. Takes parameters _id_ as a `number` and _title_ as a `string`.
```
View.prototype._editItemDone = function (id, title) {
   var listItem = qs('[data-id="' + id + '"]');

   if (!listItem) {
     return;
   }

   var input = qs('input.edit', listItem);
   listItem.removeChild(input);

   listItem.className = listItem.className.replace('editing', '');

   qsa('label', listItem).forEach(function (label) {
      label.textContent = title;
   });
};
```
_render function_
* Renders the given functions to `this` (list item view). Takes parameters _viewCmd_ as a `function` and _parameter_ as the list item. Creates a _viewCommands_ object in which the functions are bound to `this`. The _viewCmd_ parameter is used as the key in the _viewCommands_ object.
```
View.prototype.render = function (viewCmd, parameter) {
   var self = this;
   var viewCommands = {
      showEntries: function () {
         self.$todoList.innerHTML = self.template.show(parameter);
      },
      removeItem: function () {
        self._removeItem(parameter);
      },
      updateElementCount: function () {
        self.$todoItemCounter.innerHTML = self.template.itemCounter(parameter);
      },
      clearCompletedButton: function () {
         self._clearCompletedButton(parameter.completed, parameter.visible);
      },
      contentBlockVisibility: function () {
         self.$main.style.display = self.$footer.style.display = parameter.visible ? 'block' : 'none';
      },
      toggleAll: function () {
         self.$toggleAll.checked = parameter.checked;
      },
      setFilter: function () {
         self._setFilter(parameter);
      },
      clearNewTodo: function () {
        self.$newTodo.value = '';
      },
      elementComplete: function () {
        self._elementComplete(parameter.id, parameter.completed);
      },
      editItem: function () {
         self._editItem(parameter.id, parameter.title);
      },
      editItemDone: function () {
         self._editItemDone(parameter.id, parameter.title);
      }
   };
   viewCommands[viewCmd]();
};
```
__itemId function_
* Target the parent <li> element of the list item and returns its _id_ as a `number`. Takes parameter _element_ as a `string`.
```
View.prototype._itemId = function (element) {
   var li = $parent(element, 'li');
   return parseInt(li.dataset.id, 10);
};
```
__bindItemEditDone function_
* Contains event handler for list item edit function input. Calls handler function to update data item with new title value and blurs input on _Enter_ keypress. Takes parameter _handler_ as a `function`.
```
View.prototype._bindItemEditDone = function (handler) {
   var self = this;
   $delegate(self.$todoList, 'li .edit', 'blur', function () {
      if (!this.dataset.iscanceled) {
         handler({
           id: self._itemId(this),
           title: this.value
         });
      }
   });

   $delegate(self.$todoList, 'li .edit', 'keypress', function (event) {
      if (event.keyCode === self.ENTER_KEY) {
        // Remove the cursor from the input when you hit enter just like if it
        // were a real form
        this.blur();
      }
   });
};
```
__bindItemEditCancel function_
* Event handler to cancel out of edit mode if escape key is pressed. Take parameter _handler_ as a function. Calls handler function which retains original data values of list item.
```
View.prototype._bindItemEditCancel = function (handler) {
   var self = this;
   $delegate(self.$todoList, 'li .edit', 'keyup', function (event) {
      if (event.keyCode === self.ESCAPE_KEY) {
         this.dataset.iscanceled = true;
	 this.blur();

	  handler({id: self._itemId(this)});
	}
   });
};
```
_bind function_
* Calls the relevant handler function dependent on the event actioned. Takes parameters _event_ as an `event` and _handler_ as a `function`.
```
View.prototype.bind = function (event, handler) {
   var self = this;
   if (event === 'newTodo') {
      $on(self.$newTodo, 'change', function () {
         handler(self.$newTodo.value);
      });

    } else if (event === 'removeCompleted') {
       $on(self.$clearCompleted, 'click', function () {
          handler();
       });

    } else if (event === 'toggleAll') {
       $on(self.$toggleAll, 'click', function () {
          handler({completed: this.checked});
       });

     } else if (event === 'itemEdit') {
        $delegate(self.$todoList, 'li label', 'dblclick', function () {
          handler({id: self._itemId(this)});
        });

     } else if (event === 'itemRemove') {
         $delegate(self.$todoList, '.destroy', 'click', function () {
            handler({id: self._itemId(this)});
         });

     } else if (event === 'itemToggle') {
         $delegate(self.$todoList, '.toggle', 'click', function () {
            handler({
	       id: self._itemId(this),
	       completed: this.checked
	    });
         });

     } else if (event === 'itemEditDone') {
          self._bindItemEditDone(handler);

     } else if (event === 'itemEditCancel') {
           self._bindItemEditCancel(handler);
     }
};
```
### Next: [Controller](https://github.com/KateMorton/todo_optimization/wiki/Controller)




