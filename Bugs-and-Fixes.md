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


