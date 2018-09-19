***
###### app.js
***
_Todo object_
* Creates a new Todo list object prototype but declaring new `Storage`, `Model`, `Template`, `View` and `Controller` objects. Takes parameter _name_ as a `string`.
```
function Todo(name) {
   this.storage = new app.Store(name);
   this.model = new app.Model(this.storage);
   this.template = new app.Template();
   this.view = new app.View(this.template);
   this.controller = new app.Controller(this.model, this.view);
}
```
_todo_
* Declares a new `Todo` object with the name, _todos-vanillajs_.
```
var todo = new Todo('todos-vanillajs');
```
_setView function_
* Calls the _controller.setView_ function.
```
function setView() {
   todo.controller.setView(document.location.hash);
}
```