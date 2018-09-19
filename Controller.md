***
###### controller.js
***
_Controller Object_
* Creates a controller `object`. Takes parameters _model_ and _view_ as `objects`. Binds the event handlers declared in View object to the functions set with in the Controller object.
```
function Controller(model, view) {
   var self = this;
   self.model = model;
   self.view = view;

   self.view.bind('newTodo', function (title) {
      self.addItem(title);
   });

   self.view.bind('itemEdit', function (item) {
      self.editItem(item.id);
   });

   self.view.bind('itemEditDone', function (item) {
      self.editItemSave(item.id, item.title);
   });

   self.view.bind('itemEditCancel', function (item) {
      self.editItemCancel(item.id);
   });

   self.view.bind('itemRemove', function (item) {
      self.removeItem(item.id);
   });

   self.view.bind('itemToggle', function (item) {
      self.toggleComplete(item.id, item.completed);
   });

   self.view.bind('removeCompleted', function () {
      self.removeCompletedItems();
   });

   self.view.bind('toggleAll', function (status) {
      self.toggleAll(status.completed);
   });
}
```
_setView function_
* Loads the initial view dependent on the page requested. Takes parameter _locationHash_ as a `string`.
```
Controller.prototype.setView = function (locationHash) {
   var route = locationHash.split('/')[1];
   var page = route || '';
   this._updateFilterState(page);
};
```
_showAll function_
* Shows all stored list items on page load. Calls the _model.read()_ function, which in turn calls the _view.render()_  function with _showEntries_ and _data_ as parameters.
```
Controller.prototype.showAll = function () {
   var self = this;
   self.model.read(function (data) {
      self.view.render('showEntries', data);
   });
};
```
_showActive function_
* Renders the display with all active list items. Calls the _model.read()_ function containing an `object` parameter _{completed: false}_ and a function parameter with its own parameter _data_ which calls the _view.render()_ function with parameters _showEntries_ and _data_.
```
Controller.prototype.showActive = function () {
   var self = this;
   self.model.read({ completed: false }, function (data) {
      self.view.render('showEntries', data);
   });
};
```
_showCompleted_
* Renders the display with all completed list items. Calls the _model.read()_ function containing an `object` parameter _{completed: true}_ and a function parameter with its own parameter _data_ which calls the _view.render()_ function with parameters _showEntries_ and _data_.
```
Controller.prototype.showCompleted = function () {
   var self = this;
   self.model.read({ completed: true }, function (data) {
     self.view.render('showEntries', data);
   });
};
```
_addItem function_
* Triggers an event whenever the user wants to add a new todo. Takes parameter _title_ as an `object` which is passed in to the parameter of the _model.create()_ function along side a `function` parameter which calls the _view.render()_ function with its `string` parameter set to _clearNewTodo_. Also calls the _filter()_ function (detailed further down) with its parameter set to `boolean`, _true_.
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
_editItem function_
* Triggers the edit item mode. Takes parameter _id_ as a `number` which is passed to the _model.read()_ function, along side its `function` parameter, with parameter _data_. This function calls the _view.render()_ function with `string` parameter _editItem_ and `object` parameter _{id: id, title: data[0].title}_.
```
Controller.prototype.editItem = function (id) {
   var self = this;
   self.model.read(id, function (data) {
      self.view.render('editItem', {id: id, title: data[0].title});
   });
};
```
_editItemSave_
*
```
Controller.prototype.editItemSave = function (id, title) {
   var self = this;

   while (title[0] === " ") {
      title = title.slice(1);
   }

   while (title[title.length-1] === " ") {
      title = title.slice(0, -1);
   }

   if (title.length !== 0) {
      self.model.update(id, {title: title}, function () {
         self.view.render('editItemDone', {id: id, title: title});
         });
      } else {
	 self.removeItem(id);
      }
};
```
_editItemSave function_
* Completes the list item editing. Takes parameters _id_ and _title_ which are passed on to the _model.update()_ function, which in turn is passed on to the _view.render()_ function.
```
Controller.prototype.editItemSave = function (id, title) {
   var self = this;

   while (title[0] === " ") {
      title = title.slice(1);
   }

   while (title[title.length-1] === " ") {
      title = title.slice(0, -1);
   }

   if (title.length !== 0) {
      self.model.update(id, {title: title}, function () {
         self.view.render('editItemDone', {id: id, title: title});
      });
   } else {
      self.removeItem(id);
   }
};
```
_editItemCancel function_
* Cancels the list item editing mode and returns the data to its original state. Takes parameter _id_ which is passed to the _model.read()_ function and in turn passed to the _view.render()_ function.
```
Controller.prototype.editItemCancel = function (id) {
   var self = this;
   self.model.read(id, function (data) {
      self.view.render('editItemDone', {id: id, title: data[0].title});
   });
};
```
_removeItem function_
* Remove a list item from storage and the view based on its _id_. Calls the _model.read()_ function, takes parameter _id_ which is passed to the _model.remove()_ function and in turn to the _view.render()_ function.
```
Controller.prototype.removeItem = function (id) {
   var self = this;
   var items;
   self.model.read(function(data) {
      items = data;
   });

   self.model.remove(id, function () {
      self.view.render('removeItem', id);
   });

   self._filter();
};
```
_removeCompletedItems_
* Removes all completed items from the storage and the DOM. Calls the _model.read()_ function, which in turn calls the _removeItem()_ function.
```
Controller.prototype.removeCompletedItems = function () {
   var self = this;
   self.model.read({ completed: true }, function (data) {
     data.forEach(function (item) {
        self.removeItem(item.id);
     });
   });

   self._filter();
};
```
_toggleComplete function_
* Updates a list items completed state in storage based on its _id_ and whether its associated check box is checked or not checked. Takes parameters _id_ as a `number`, _completed_ as a `object` and _silent_ as a `boolean` or `undefined`. Calls the _model.update()_ and _view.render()_ functions using the _id_ and _completed_ parameters. If _silent_ is false the todo items are refiltered.
```
Controller.prototype.toggleComplete = function (id, completed, silent) {
   var self = this;
   self.model.update(id, { completed: completed }, function () {
      self.view.render('elementComplete', {
          id: id,
          completed: completed
      });
   });

   if (!silent) {
     self._filter();
   }
};
```
_toggleAll function_
* Toggles all list items completed state on or off. Takes parameter _completed_ as an `object`. Calls the _model.read()_ function using the _completed_ parameter. Loops through each list data item and calls the _toggleComplete()_ function.
```
Controller.prototype.toggleAll = function (completed) {
   var self = this;
   self.model.read({ completed: !completed }, function (data) {
      data.forEach(function (item) {
         self.toggleComplete(item.id, completed, true);
      });
   });

   self._filter();
};
```
__updateCount function_
* Updates the elements of the DOM which change when the number of remaining todos changes. Calls the _model.getCount_ and the _view.render_ functions.
```
Controller.prototype._updateCount = function () {
   var self = this;
   self.model.getCount(function (todos) {
      self.view.render('updateElementCount', todos.active);
      self.view.render('clearCompletedButton', {
         completed: todos.completed,
         visible: todos.completed > 0
      });

    self.view.render('toggleAll', {checked: todos.completed === todos.total});
       self.view.render('contentBlockVisibility', {visible: todos.total > 0});
    });
};
```
__filter function_
* Re-filters the todo items based on the active route. Takes parameter _force_ as a `boolean` or `undefined`. Calls the _updateCount()_ function and the _show()_ function based on the current active route.
```
Controller.prototype._filter = function (force) {
   var activeRoute = this._activeRoute.charAt(0).toUpperCase() + this._activeRoute.substr(1);

   // Update the elements on the page, which change with each completed todo
   this._updateCount();

   // If the last active route isn't "All", or we're switching routes, we
   // re-create the todo item elements, calling:
   // this.show[All|Active|Completed]();
   if (force || this._lastActiveRoute !== 'All' || this._lastActiveRoute !== activeRoute) {
      this['show' + activeRoute]();
   }

   this._lastActiveRoute = activeRoute;
};
```
__updateFilterState function_
* Updates which filter is highlighted based on the current page. Takes parameter _currentPage_ as a `string`. Calls the __filter()_ function and the _view.render()_ function.
```
Controller.prototype._updateFilterState = function (currentPage) {
   // Store a reference to the active route, allowing us to re-filter todo
   // items as they are marked complete or incomplete.
   this._activeRoute = currentPage;

   if (currentPage === '') {
      this._activeRoute = 'All';
   }

   this._filter();

   this.view.render('setFilter', currentPage);
};
```
### Next: [Todo](https://github.com/KateMorton/todo_optimization/wiki/Todo) 
