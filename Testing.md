The following tests were added to ControllerSpec.js:

##### Testing for: Showing list items on start up.
```
it('should show entries on start-up', function () {
   var todo = {title: 'my todo'};
   setUpModel([todo]);
   subject.showAll();
   expect(view.render).toHaveBeenCalledWith('showEntries', [todo]);
});
```
##### Testing for: Showing only all active entries.
```
it('should show active entries', function () {
   var todo = {title: 'my todo'};
   setUpModel([todo]);
   subject.showActive();
   expect(view.render).toHaveBeenCalledWith('showEntries', [todo]);
});
```
##### Testing for: Showing only all completed entries.
```
it('should show completed entries', function () {
   var todo = {title: 'my todo'};
   setUpModel([todo]);
   subject.showCompleted();
   expect(view.render).toHaveBeenCalledWith('showEntries', [todo]);
});
```
##### Testing for: "All" filter should be highlighted by default.
```
it('should highlight "All" filter button by default', function () {
   var todo = {title: 'my todo'};
   setUpModel([todo]);
   subject._updateFilterState('');
   expect(view.render).toHaveBeenCalledWith('setFilter', '');
});
```
##### Testing for: "Active" filter button highlighted in Active view.
```
it('should highlight "Active" filter when switching to active view', function () {
   var todo = {title: 'my todo'};
   setUpModel([todo]);
   subject._updateFilterState('Active');
   expect(view.render).toHaveBeenCalledWith('setFilter', 'Active');
});
```
##### Testing for: Toggling all todo's to complete
```
it('should toggle all todos to completed', function () {
   var todo = {id: 42, title: 'my todo', completed: false};
   setUpModel([todo]);
   subject.setView('');
   subject.toggleAll(true);
   expect(model.read).toHaveBeenCalled()			
});
```
##### Testing for: View to be updated after toggleAll.
```
it('should update the view', function () {
   var todo = {id: 42, title: 'my todo', completed: false};
   setUpModel([todo]);
   subject.setView('');
   subject._updateCount();
   expect(view.render).toHaveBeenCalledWith('updateElementCount', 1);
   expect(view.render).toHaveBeenCalledWith('clearCompletedButton', {
      completed: 0,
      visible: false
   });
});
```
##### Testing for: Adding a new todo to the model.
```
it('should add a new todo to the model', function () {
   var todo = {title: 'my todo'};
   setUpModel([todo]);
   subject.setView('');
   subject.addItem('my todo');
   expect(model.create).toHaveBeenCalled();
});
```
#### Testing for: Removing a todo from the model.
```
it('should remove an entry from the model', function () {
   var todo = {id: 42, title: 'my todo', completed: false};
      setUpModel([todo]);
      subject.setView('');
      subject.removeItem(42);
      expect(model.remove).toHaveBeenCalled();
});
```