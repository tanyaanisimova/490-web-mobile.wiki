#Google Knowledge Graph API

#Snake Game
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

##Resources 
* https://medium.com/@zackargyle/building-snake-with-angularjs-d3035e8be985
* https://github.com/SamirHodzic/ngx-snake

#Online Course Enrollment Website