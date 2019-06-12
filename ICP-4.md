# Todo Task

*Given css style sheet and outline of angular JS app. Had to figure out how to use the provided CSS to structure the html to work properly and modify the controller to add items to the list, mark items as done and delete items from the list. 
*checks to see if element is already in todo list and that it is not empty before adding to prevent weird bugs and behavior where multiple elements have the same index because the completed and trash buttons work by index and it would return the first instance of the item

*had to hide the trash div and remove the hidden class when the task was marked as complete because I could not get the html to properly compile if I added in the new delete div with the directive ng-click(it would not call the function).