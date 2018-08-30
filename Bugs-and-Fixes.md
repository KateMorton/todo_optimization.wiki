### Bugs
Two bugs were present in the code base. *Bug One* prevented a list item from being added, *Bug Two* caused the potential for duplicate id numbers to be produced.

##### Bug One

The code in controller.js to add an item function is presented in the controller object as follows:
```
self.view.bind('newTodo', function (title) {
   self.addItem(title);
});
```
When `addItem()` is declared is is written with an additional *d* as a typing error:
```
Controller.prototype.adddItem = function (title) {
   var self = this;

   if (title.trim() === '') {
      return;
   }

   self.model.create(title, function () {
      self.view.render('clearNewTodo');
      self._filter(true);
   });
};
```
This has been corrected:
```
Controller.prototype.addItem = function (title) {
   var self = this;

   if (title.trim() === '') {
      return;
   }

   self.model.create(title, function () {
      self.view.render('clearNewTodo');
      self._filter(true);
   });
};
```
##### Bug Two

With in the store.js file the code to generate an id number for each list item was written as below:
```
// Generate an ID
var newId = ""; 
var charset = "0123456789";

for (var i = 0; i < 6; i++) {
   newId += charset.charAt(Math.floor(Math.random() * charset.length));
}
```
This code does not check for id numbers which already exist. The code was amended as below to resolve this issue.
```
// Generate an ID
var newId = ""; 
var dupId = true;
var charset = "0123456789";

while(dupId){   
   for (var i = 0; i < 6; i++) {
   newId += charset.charAt(Math.floor(Math.random() * charset.length));
   }

   //if no items already on list set dupId to false
   if(todos.length === 0){
      dupId = false;
   };
		
   //check id not already in use
   for (var i = 0; i < todos.length; i++) {
     newId === todos[i].id ? (dupId = true) : (dupId = false);
   }
}
```
### Optimisation

The following sections of code were re-written to be more efficient:
##### With-in file model.js
###### original code
```
this.storage.findAll(function (data) {
   data.forEach(function (todo) {
     if (todo.completed) {
        todos.completed++;
      } else {
         todos.active++;
      }
      todos.total++;
   });
   callback(todos);
});
```
If statement has been replaced with ternary operator to shorten code.
###### updated code
```
this.storage.findAll(function (data) {
   data.forEach(function (todo) {
      todo.completed ? todos.completed++ : todos.active++
      todos.total++;
   });
   callback(todos);
});
```
##### With-in file store.js
###### original code
```
Store.prototype.remove = function (id, callback) {
   var data = JSON.parse(localStorage[this._dbName]);
   var todos = data.todos;
   var todoId;
		
   for (var i = 0; i < todos.length; i++) {
      if (todos[i].id == id) {
         todoId = todos[i].id;
      }
   }

   for (var i = 0; i < todos.length; i++) {
      if (todos[i].id == todoId) {
         todos.splice(i, 1);
     }
   }

   localStorage[this._dbName] = JSON.stringify(data);
   callback.call(this, todos);	
};
```
The first `for` loop has been removed as it is not required to loop through the todos list to find the matching id and assign it to the `todoId` variable. The `id` parameter in the argument can be used directly to check if the id exists in the todos list.
###### updated code
```
Store.prototype.remove = function (id, callback) {
   var data = JSON.parse(localStorage[this._dbName]);
   var todos = data.todos;
				
   for(var i = 0; i < todos.length; i++){
      if(todos[i].id == id){
         todos.splice(i, 1);
      }
   }

   localStorage[this._dbName] = JSON.stringify(data);
   callback.call(this, todos);
};
```
##### With-in file template.js
###### original code
```
Template.prototype.show = function (data) {
   var i, l;
   var view = '';

   for (i = 0, l = data.length; i < l; i++) {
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
It is unnecessary to assign `data.length` to a variable, subsequently the variable `l` is not required. It is also unnecessary to declare the variable `i` outwith the for loop, it is preferable to declare it locally with in the loop parentheses. 
###### updated code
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




