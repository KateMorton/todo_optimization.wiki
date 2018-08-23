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