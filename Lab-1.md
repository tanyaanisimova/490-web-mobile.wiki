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