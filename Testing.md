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