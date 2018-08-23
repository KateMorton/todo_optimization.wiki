## Performance Analysis of Competitor App ToDoListMe
#### Introduction
An initial analysis performed of the ToDoListMe app using Google Chrome Developer tools revealed that the advertisement on the app was causing the app to slow down significantly when Google Developer tools were open. This made it difficult to perform an accurate analysis.
 In order to conduct the performance analysis in as equal an environment as possible the source code of the ToDoListMe app was downloaded and all code relating to the advert stripped out. This code was then uploaded to GitHub and hosted on GitHub Pages (the same hosting platform as the ToDo app).

Note: Timings recorded during the analysis may not be 100% accurate due to uncontrollable external factors.

#### Performance Test
The first test consists of testing actions carried out on the app which are the same on both apps. These actions being –
* Full App Load
* Adding a new list item
* Editing a list item
* Marking a list item as complete
* Deleting a list item
* Clearing all completed list items.

###### Full App Load
ToDoListMe loaded in 1.01 seconds, this compare to the ToDo app this is 9 times slower than the ToDo app which loaded in 109ms. The main cause of the delay is the use of the jQuery cdn. At this stage the ToDoListMe app is using 5.8MB of memory, 70% more than the ToDo app at 3.4MB.
###### Add a New List Item
To carry out this functionality it took the ToDoListMe app 49.54ms (image 1) compared to the 12.89ms (image 2) of the ToDo app. CPU usage increased from 2% to 18% and an extra 152 DOM nodes were created. The ToDo app used and extra 2% of CPU power and created and additional 55 DOM nodes to fulfil the same action.
![TodoListMe - Add to do](https://github.com/KateMorton/todo_optimization/blob/master/add_todo_competitor.JPG)

![ToDo - Add to do](https://github.com/KateMorton/todo_optimization/blob/master/add_todo.JPG)


