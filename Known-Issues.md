Issues:

The collision detection code still does not quite work as intended. It is detecting collision constantly. This led to the state switching back and forth from the game state to the potential scoring state. As of now, we are still revising so that collision of the snake on itself works properly. Since collision is still a work in progress, the code for it have not been adapted to a separate vhdl file; it is within the top level code.

There is also another issue with how the game was designed. The drawing of the growing snakes and the game itself can last no longer than a set amount of time (150 seconds) as the position of the snake is stored in integer arrays with 750 elements. If it goes over the limit, the position is cleared out one by one sequentially. The code written for the drawing of the snake only last until the 400 th entry. Thus, no blocks will be drawn if the player start the game 80 seconds after the code is uploaded. Besides this, there are no known issues or bugs we did not resolve.

Possible Solutions: 

We are currently working out the logic required for collision detection. We have a few           promising approach that we will be trying to implement to our game. I may be a good idea to slightly revise the clock used for the collision detection as the current clock may be too fast that the comparison loops around and detect the current position and triggering the collision.
