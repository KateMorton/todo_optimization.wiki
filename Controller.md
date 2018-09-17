***
###### controller.js
***
_Controller Object_
* Creates a controller `object`. Takes parameters _model_ and _view_ as `objects`.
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
* Triggers an event whenever the user wants to add a new todo. Takes parameter _title_ as an `object` which is passed in to the parameter of the _model.create_ function along side a `function` parameter which calls the _view.render()_ function with its parameter set to `string`, _clearNewTodo_, and the _filter()_ function with its parameter set to `boolean` _true_.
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