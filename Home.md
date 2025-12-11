
# **Breakout on DE1-SOC FPGA**

This project, developed for ECE 287, is a Verilog-based recreation of the classic Atari game Brick Breaker. The game logic and graphics control are implemented in Verilog, while real-time input handling and video output are driven by the DE1-SoC FPGA development board. The board's keys are used as inputs, and it's VGA output is used for simulation. 


-----------------------------------------------------------------------------------------------------------------------------------------------------------

## **Background**
The game renders a 640 × 480 VGA image, with (0,0) at the top left of the screen. The screen is continuously updated through VGA timing requirements:
* Moving objects such as the paddle and the block, run at a 60hz minimum refresh rate to smooth out motion.
* Horizontal sync and vertical sync are controlled by the vga_driver module.
* Objects are contained by coordinates x and y (top left corner of box) as well as width and height.


### As the VGA controller scans each pixel, it determines:
* Whether the pixel lies inside the bounds of paddle (paddle_x + paddle_width and paddle_y + paddle_height)
* Whether it matches the ball’s current coordinates (ball_x and ball_y)
* Whether it belongs to a brick
* Or if it should be part of the background 

This real-time evaluation enables the entire game to be drawn using pure combinational and sequential logic—no frame images or sprites are stored.

## **Game Object Rendering**

Objects are rendered using coordinate comparisons:
* Paddle: X movement controlled by user (Keys 1 and 0 on DE1)
* Ball: Moves using Vx/Vy direction vectors
* Blocks: Stored in a grid (doesn't change unless ball comes into contact)
* Boarders: Hardcoded Boundary, will reflect when ball collides 

Our game additionally uses blocks to create a win and loss state depending on the game state

* Lose Screen: Pattern creates "YOU LOSE"
* Win Screen: Pattern creates "YOU WIN"

### Input Handling 

The DE1-SOC board provides inputs to do control objects and modules. 
* Key[0]: Moves paddle right
* Key[1]: Moves paddle left
* SW[0]: Reset / on and off.
* SW[1]: Makes ball movement twice as fast (hard mode).

### Movement Mechanics
* Paddle movement: Checks 120 times per second (120hz) using a tick count to smooth movement
* Ball movement: Uses a faster tick count (90Hz) to make the ball faster. 


### Style and Gameplay Additions
* Color by column: Uses hex codes in block module to give each column of boxes an each individual color.
* Paddle Color: Uses hex code to give the paddle a grey tint.
* Paddle aiming: Allows user to aim the ball depending on which side it hits
* Score: Tracks the score of the user on the seven segment display


***

## Module Explanation 
* vga_driver.v: Driver from instructor Dr. Jamieson to display VGA output
* game.v: connects all signals from modules and does some minor computing. 
* blocks.v: module to define block shape, size and positions.
* collision.v: Defines parameters of walls, paddle, and blocks for collision. It also handles the logic for collision (advanced reflection).
* life.v: Life module to define alive and nonalive states for blocks. 
* paddle.v: defines paddle size and shape, along with its movement. 
* the_ball.v: defines the ball along with its movement, handles the way the ball interacts with other game components. 
* win.v: Displays win screen after the user breaks all blocks. 
* lose.v: Displays lose screen if user loses (ball misses paddle).
* seven_segment: Defines seven segment display on De1-SOC
* score: Logic that adds score to the seven segment display when the ball collides with bricks. 

# Finished Game 
The final play state of the Game is shown below
![A picture showing our play state, 5 columns of blocks, a paddle, and a ball](https://github.com/paxtonbj/Brick_Breaker_287/blob/main/IMG_4035.jpeg)

* The Win screen can be seen below 
![alt](https://github.com/paxtonbj/Brick_Breaker_287/blob/main/IMG_1853.jpeg)

* The lose screen can be seen below
![alt](https://github.com/paxtonbj/Brick_Breaker_287/blob/main/IMG_4044%20(1).jpeg)

* A picture of the score being utilized can be shown below 
![alt](https://github.com/paxtonbj/Brick_Breaker_287/blob/main/IMG_4039%20(1).jpeg)

Additionally, a video of the project is uploaded
[Project Demo](https://youtu.be/Zgeo0siJMsc)

## Win Screen 




***
## Detailed Implementation 
* This snippet is the tick logic for the ball (90 Hz)

![A detailed snippet of our tick logic in the "the_ball" module](https://github.com/paxtonbj/Brick_Breaker_287/blob/main/image.png)

* This snippet is the tick logic for the paddle (120 Hz)

![A detailed snippet of our tick logic in the "paddle" module](https://github.com/paxtonbj/Brick_Breaker_287/blob/main/image%20(2).png)

* This snippet shows are paddle collision, most collision for the overall game follows this same logic. 

![A detailed snippet of our collision paddle logic, this took 2 weeks to implement](https://github.com/paxtonbj/Brick_Breaker_287/blob/main/image%20(3).png)

* This snippet shows the logic for aiming the ball depending on which side it hits 

![A detailed snippet showing complex logic for aiming. ](https://github.com/paxtonbj/Brick_Breaker_287/blob/main/image%20(5).png)

* This snippet shows the score logic to add 10 to the seven segment display upon collision.
![A detailed snippet shows an array of if statements used to determine the score](https://github.com/paxtonbj/Brick_Breaker_287/blob/main/image%20(4).png)

## Implementation Challenges 

### Error when ball hits wall(s)
Our first big problem was having the ball collide with the right and left wall, it would simply go through and loop back. 
To fix this we had to continuously rework our collision and ball module to make sure it was checking and more importantly receiving the parameters. 
[It can be seen here](https://github.com/paxtonbj/Brick_Breaker_287/blob/main/2DF8D275-F202-4841-B1B1-B2A3FCBAF188.mp4)

The video shows the ball going through the bottom (which is correct) but then loops back and goes through the right wall, then the left wall. Funny enough, this bug took 2 weeks to fix. 

### Error hitting the sides of the blocks
In those cases when the ball hits the side of the blocks, it would go through it and delete more blocks instead of reflecting
To fix this, we had to rework the detection and ball module so it could register the side.

[You can see this happen here](https://github.com/paxtonbj/Brick_Breaker_287/blob/main/2E6A4C2D-8718-40BD-A392-48E76010FEBE.mp4)

The video shows the blocks working correctly until it hits the sides and shows our error. 

### Win and Loss state errors
We ran into problems creating the correct patterns for our loss and win states (shown below)
![A heavily distorted "You Lose" pattern](https://github.com/paxtonbj/Brick_Breaker_287/blob/main/IMG_4029.jpeg)


We fixed this by drawing out the individual blocks to implement them into our module (shown below)

![A detailed picture of the "You Lose" blocks drawn](https://github.com/paxtonbj/Brick_Breaker_287/blob/main/IMG_4030.jpeg)


***
##  Conclusion
This project successfully demonstrates game functionality on a FGPA, implementing several vital game functions. 

Key functions: 
* Collison detection.
* Object reflection.
* Score registration.
* Animated movement (that can be changed by user).
* VGA sync and Timing.
* User input.
* Win/Lose conditions. 
* FGPA input 

Overall time spent: 65-70 hours

This project succeeds in managing an array of constraints and while continuously displaying smooth movement. This shows the diversity the FPGA platform has and how can excel at a multitude of problems and tasks. The documents shown in this report can be valuable information for anyone wanting to implement a more advanced version or anything similar on a FGPA board.

Thank you for reading!
***

## Future Improvements To Current Design
1. Different levels with more blocks or different pattern of blocks
2. Powerups dependent on block collision 
3. Animated start and end screens
4. Sound implementation / music


***

## Citations and References:

VGA driver adapted from: 
* Dr. Peter Jamieson: https://drpeterjamieson.com/ 🥇 

AI Assistance: Portions of the explanation and report structure were refined with the help of ChatGPT (OpenAI), and Claude (Anthropic) used for writing clarity, organization and topic explanation. 

Wiki design inspired by:
* Danish Malik: https://github.com/malik21112/Gaussian-Blur/wiki#problem-description

Seven segment display module created when doing lab work.

