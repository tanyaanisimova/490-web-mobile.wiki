# Todo List Task
* We were given a functional todo list web page where you can add tasks to the todo list and mark items in the list as done. There is a span at the bottom of the list that keeps track of the total number of pending and completed tasks in the list. We had to change the functionality so that you could mark items as done or pending or delete them from the list. All new items added default to pending. 

<kbd><img alt="Original Todo List" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/ICP%203/documentation/todo-original.png"/></kbd>

## Methodology
* The main change that we had to make was to change the pending/done div to a dropdown to be able to select from multiple actions. This meant that when the list items were added with jQuery, they needed to include an id for the list item to be able to perform actions on them. Also, we included drop-downs that have an id and an onChange event that calls the update function (shown below). We originally tried to use the onSelect event, but it did not call the function, so we changed to the onChange event. Each option (pending, done and delete) were given a value so that the function would be able to get the value to know which action to perform on the item. 
 
<kbd><img alt="Todo List Update Function" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/ICP%203/documentation/todo-update-function.png"/></kbd>
* The update function was the most important addition we made. It gets the list item and the new value of the dropdown using the index that is passed in. Based on the value of the select element, it either changes the pending/completed classes accordingly or removes the list item. 

## Results

* This is the new todo list UI.
<kbd><img alt="Modified Todo List" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/ICP%203/documentation/todo.png"/></kbd>

* The add new item and showing the totals functionalities and were preserved. 
<kbd><img alt="Add Item to Todo List" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/ICP%203/documentation/todo-add.png"/></kbd>

* We added a dropdown where users can pick which action they want to perform on the item.
<kbd><img alt="Todo List Dropdown" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/ICP%203/documentation/todo-select.png"/></kbd>

* Users are now able to delete items from the list. 
<kbd><img alt="Deleted Item from Todo List" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/ICP%203/documentation/todo-deleted.png"/></kbd>