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

###### image 1
![TodoListMe - Add to do](https://github.com/KateMorton/todo_optimization/blob/master/add_todo_competitor.JPG)

###### image 2
![ToDo - Add to do](https://github.com/KateMorton/todo_optimization/blob/master/add_todo.JPG)

###### Edit a List Item
To carry out this functionality it took the ToDoListMe app 44.14ms compared to the 13.97ms of the ToDo app. CPU usage increased from 1.9% to 23% and the amount of DOM nodes increased from 1656 to 1820 a total increase of 164 nodes, a 9% increase. The ToDo app used and extra 4% of CPU power and created and additional 18 DOM nodes, 301 increase to 319 (a 6% increase) to fulfil the same action.
###### Marking a List Item as Complete
This task took the ToDoListMe app 34.48ms (image 3), used an extra 22% CPU power and created and extra 141 DOM nodes. The ToDo app in comparison took 51% quicker at 16.95ms (image 4) and used and extra 6% CPU and created and additional 17 DOM nodes.

###### image 3
![ToDoListMe - clear completed to do](https://github.com/KateMorton/todo_optimization/blob/master/completed_todo-competitor.JPG)

###### image 4
![ToDo - Clear completed to do](https://github.com/KateMorton/todo_optimization/blob/master/completed_todo.JPG)

###### Delete List Item
The delete action was processed in 27.45ms (image 5) by the ToDoListMe app and 21.05ms (image 6) by the ToDo app a time difference of +23%. CPU usage was 27% and increased from 1.8% to 25.2%, the ToDo app increased CPU usage by 6% a difference of +23% between the two apps. The amount of DOM nodes created in the ToDoListMe app decrease from 1810 to 1670, a difference of 140. The ToDo app still generated more DOM Nodes with an increase of 39.

###### image 5
![ToDoListMe - DeletE to do](https://github.com/KateMorton/todo_optimization/blob/master/delete_todo_competitor.JPG)

###### image 6
![ToDo - Delete to do](https://github.com/KateMorton/todo_optimization/blob/master/delete_todo.JPG)




