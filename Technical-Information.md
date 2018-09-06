The ToDo app is written in the Model View Controller (MVC) pattern where the apps code base is separated into three different categories: 

* The Model category is located in the `model.js` file and concerns the data being processed by the app, `model.js` contains functions to interact with the data storage location (in this case local storage) in order to create, read, update, remove and keep a count of data items in the store.

* The View category is contained in the `view.js` file and concerns the display of the data in the browser window, `view.js` contains and functions which deal with the updating and rendering of the display as the user interacts with the user interface.

* The Controller category is contained in the `controller.js` file and is the link between the Model and the View. The controller manages the flow of data from the Model and updates the View when the data is changed, `controller.js` contains functions which allow these interactions for happen.

Along side `model.js`, `view.js` and `controller.js` there are additional files:

* `store.js` sets up the local storage and has functions which are called within the functions which are contained in `model.js`. 
* `template.js` provides the view layout for each list item in the ToDo app and displays the *item count* tally and *clear completed* button if required.
* `helper.js` sets up the functions required for `view.js` to interact and manipulate the DOM. 
* `app.js` sets up the ToDo list, creates a new ToDo object and sets the view.

### Detailed Breakdown
#### Model Category
###### store.js

_Store Object_

* Create a new local storage object, will create an empty list collection if no collection already exists. Takes parameters, _name_ as a `string` and _callback_ as a `function`.
```
function Store(name, callback) {
   callback = callback || function () {};

   this._dbName = name;

   if (!localStorage[name]) {
     var data = {
            todos: []
	};

      localStorage[name] = JSON.stringify(data);
   }

   callback.call(this, JSON.parse(localStorage[name]));
}
```
_find function_

* Find a list item based on a query. Takes parameters _query_ as an list item `object` _callback_ as a `function`. The callback function will trigger when the query has been completed. Returns true if a match is found.
```
Store.prototype.find = function (query, callback) {
   if (!callback) {
      return;
   }

   var todos = JSON.parse(localStorage[this._dbName]).todos;

   callback.call(this, todos.filter(function (todo) {
      for (var q in query) {
         if (query[q] !== todo[q]) {
	    return false;
	 }
      }
      return true;
   }));
};
```
_findAll function_

* Retrieve all data from the database. Takes one parameter _callback_ as a `function`.
```
Store.prototype.findAll = function (callback) {
   callback = callback || function () {};
   callback.call(this, JSON.parse(localStorage[this._dbName]).todos);
};
```
_save function_
* Save or update a list item to the database. If item does not already exist a new item will be created. If item already exists it will be updated. Takes parameters _updateData_ as an `object`, _callback_ as a `function` and _id_ as a `number`.
```
Store.prototype.save = function (updateData, callback, id) {
   var data = JSON.parse(localStorage[this._dbName]);
   var todos = data.todos;

   callback = callback || function () {};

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

   // If an ID was actually given, find the item and update each property
   if (id) {
      for (var i = 0; i < todos.length; i++) {
         if (todos[i].id === id) {
            for (var key in updateData) {
	       todos[i][key] = updateData[key];
            }
            break;
         }
       }

       localStorage[this._dbName] = JSON.stringify(data);
       callback.call(this, todos);

    } else {

      // Assign an ID
       updateData.id = parseInt(newId);
    
       todos.push(updateData);
      localStorage[this._dbName] = JSON.stringify(data);
      callback.call(this, [updateData]);
    }
};
```
_remove function_
* remove and item from store based on its id. Takes paramters _id_ as a `number` and _callback_ as a `function`.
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
_drop function_
* Drop all storage and start from fresh. Takes parameter _callback_ as a `function`.
```
Store.prototype.drop = function (callback) {
   var data = {todos: []};
   localStorage[this._dbName] = JSON.stringify(data);
   callback.call(this, data.todos);
};
```
###### model.js

_Model Object_
* create a new model object and link with storage. Takes one parameter _storage_ as an `object.
```
function Model(storage) {
   this.storage = storage;
}
```

_create function_
* Create a new todo model. Takes parameters _title_ (the todo list item) as a `string` and _callback_ as a `function` to be triggered with-in the storage `save()` function once the model is created.
```
Model.prototype.create = function (title, callback) {
   title = title || '';
   callback = callback || function () {};

   var newItem = {
      title: title.trim(),
      completed: false
   };

    this.storage.save(newItem, callback);
};
```


