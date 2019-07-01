# Google Knowledge Graph API
* Implemented the google knowledge search API and displayed the results for the top result. Displayed the name, a url (if provided), description, detailed description, and an image for the top result. 

<kbd><img alt="Google Knowledge Search" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%201/documentation/search.png"/></kbd>

* Input and button div at top adjust to the size of your screen and always stay in a single line. 

<kbd><img alt="Google Knowledge Search Small" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%201/documentation/search-small.png"/></kbd>
<kbd><img alt="Google Knowledge Search Large" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%201/documentation/search-large.png"/></kbd>

* When the link is clicked, it takes you to it in a new tab. 
<kbd><img alt="Google Knowledge Search URL" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%201/documentation/search-url.png"/></kbd>
* We had good examples from the in class tasks about how to make http requests in angular JS with the $http directive, so it was pretty simple to modify our existing projects to make the API call and display the results. The only tricky part was handling what was returned. Most of the time the same fields get returned but occasionally there won't be a url or it will have an additional field. We decided to put the main fields into an object that is then displayed on the page. 

# Snake Game
* Snake game than can be played using the arrows on your keyboard with auto updating scores. 
* Game board created in JS and displayed with ng-repeat directive. The board is automatically updated with the snake head, body, fruit, etc. based on the state of each tile. 
<kbd><img alt="Snake Game" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%201/documentation/snake.png"/></kbd>
 
* Margins on sides adjust so game stays in middle of the screen. 
* Hover event to indicate to use that the start game div can be clicked. 
<kbd><img alt="Snake Game Small" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%201/documentation/snake-small.png"/></kbd>
<kbd><img alt="Snake Game Large" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%201/documentation/snake-large.png"/></kbd>

* Current score is updated as the player eats the fruits. At the end of the game the best score if updated if the current score is larger than the past best score. 
* Arrows to move the snake
<kbd><img alt="Snake Game Scores" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%201/documentation/snake-best-score.png"/></kbd>

* Use $timeout instead of $interval so that the speed can increase as the player scores more points. 
<kbd><img alt="Snake Game Update Function" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%201/documentation/snake-update.png"/></kbd>
* Logic was a little complicated to figure out, so I used the sources below. We could have added modes (walls, obstacles) to make it more challenging, but overall, the game works great and looks good.

## Resources 
* https://medium.com/@zackargyle/building-snake-with-angularjs-d3035e8be985
* https://github.com/SamirHodzic/ngx-snake

# Online Course Enrollment Website
* We made an online course enrollment website. The hierarchy we chose has subjects -> focus areas -> courses. Courses can be linked to other courses as pre-requisites. You are not allowed to enroll in a course where you have not completed all of the pre-requisites. Our data is stored in a mySQL database. We have auto incrementing integers as primary keys that are used to link records through foreign keys to the integers. Enrollment status is an enum that can be either: none, enrolled or completed. Assume there would be something attached to the website that would allow access to the courses and would update the database when the user completed a course. Also, this design does not support multiple users, so there would need to be changes to the database schema to allow support for multiple users. 
<kbd><img alt="MOOC Schema" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%201/documentation/mooc-db.png"/></kbd>

* Adjusts to the size of your screen
<kbd><img alt="MOOC Small" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%201/documentation/mooc-small.png"/></kbd>
<kbd><img alt="MOOC Large" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%201/documentation/mooc-large.png"/></kbd>

* All clickable elements have hover events that help cue the user to click on it. The list items change color, underline, a shadow is added and the mouse changes to to a pointer. Also in the navigation sections, the options underline and the mouse changes to a pointer. 
* There are two types of navigation in this site: tabs and breadcrumbs. The tabs show the orders/profile page and the courses page allows users to look through and select courses. The breadcrumbs help track the users progression through the hierarchy and allow the user to go back by clicking on each section. 
* Tried to get routing to work with angualrJS but we were not able to get it working in a timely manner, so decided to just make it a single page with divs that hide. 
<kbd><img alt="MOOC Navigation" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%201/documentation/mooc-nav.png"/></kbd>
<kbd><img alt="MOOC" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%201/documentation/mooc-orders.png"/></kbd>

* A message is displayed when there is nothing available in the list. 
<kbd><img alt="MOOC Navigation" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%201/documentation/mooc-empty.png"/></kbd>

* Pre-requisites are shown in green if they are completed and red if not completed. You can not enroll if any of the pre-requisites are not completed. Clicking on the pre-requisite opens up the page for that course. 
<kbd><img alt="MOOC" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%201/documentation/mooc-enroll.png"/></kbd>
<kbd><img alt="MOOC" src="https://github.com/tanyaanisimova/490-web-mobile/blob/master/Lab%201/documentation/mooc-prereq.png"/></kbd>

## Resources
* https://stackoverflow.com/questions/17838858/adding-ng-click-event-with-jquery

