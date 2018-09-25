***
###### **store.js**
***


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
* remove an item from store based on its id. Takes paramters _id_ as a `number` and _callback_ as a `function`.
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
***
###### **model.js**
***


_Model Object_
* create a new model object and links with storage. Takes one parameter _storage_ as an `object.
```
function Model(storage) {
   this.storage = storage;
}
```

_create function_
* Create a new todo model with values, _title_ and _completed_, the _completed_ value is set to false by default. Takes parameters _title_ (the todo list item) as a `string` and _callback_ as a `function` to be triggered with-in the storage `save()` function once the model is created.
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
_read function_
* Return a model held in storage. If no query is give all data will be returned, if a `string` or `number` is given it will be used as an id to find the model. An `object` can also be used as a query. Takes parameters _query_ as a `string`, `number` or `object` and _callback_ as a `function`. Uses storage functions `findAll()` and `find` to query the database.
```
Model.prototype.read = function (query, callback) {
   var queryType = typeof query;
   callback = callback || function () {};

   if (queryType === 'function') {
      callback = query;
      return this.storage.findAll(callback);
    } else if (queryType === 'string' || queryType === 'number') {
      query = parseInt(query, 10);
      this.storage.find({ id: query }, callback);
    } else {
      this.storage.find(query, callback);
    }
};
```
_update function_
* Update model by calling the `storage.save()` function. Takes parameters _id_ as a `number`, _data_ as an `object` and _callback_ as a `function`. These parameters are fed into the parameters of the `storage.save()` function.
```
Model.prototype.update = function (id, data, callback) {
   this.storage.save(data, callback, id);
};
```
_remove function_
* Remove a model from storage by calling the `storage.remove()` function. Takes parameters _id_ as a `number` and _callback_ as a `function` which are fed into the `storage.remove()` function.
```
Model.prototype.remove = function (id, callback) {
   this.storage.remove(id, callback);
};
```
_removeAll function_
* Removes all data from storage by calling the `storage.drop()` function. Takes parameter _callback_ as a `function` which is fed into `storage.drop()`. 
```
Model.prototype.removeAll = function (callback) {
   this.storage.drop(callback);
};
```
_get_count function_
* Returns a count of all the list items. Takes parameter _callback_ as a function. Calls the `storage.findAll()` function.
```
Model.prototype.getCount = function (callback) {
   var todos = {
           active: 0,
	   completed: 0,
	   total: 0
	};

   this.storage.findAll(function (data) {
      data.forEach(function (todo) {
				
         todo.completed ? todos.completed++ : todos.active++

	  todos.total++;
      });
      callback(todos); 
   });
}
```

### Next : [View](https://github.com/KateMorton/todo_optimization/wiki/View)