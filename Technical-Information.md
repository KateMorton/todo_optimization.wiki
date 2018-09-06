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
#### Model
###### store.js

_Storage Object_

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
_Find Function_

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
_Find All Function_

* Retrieve all data from the database. Takes one parameter as a callback function.
```
Store.prototype.findAll = function (callback) {
   callback = callback || function () {};
   callback.call(this, JSON.parse(localStorage[this._dbName]).todos);
};
```
