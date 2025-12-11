


This project, developed for ECE 287, is a Verilog-based recreation of the classic Atari game Brick Breaker. The game logic and graphics control are implemented in Verilog, while real-time input handling and video output are driven by the DE1-SoC FPGA development board. The board's keys are used as inputs, and it's VGA output is used for simulation. 



-----------------------------------------------------------------------------------------------------------------------------------------------------------

### **Background**
The Brick Breaker game runs on a 640×480 VGA display, refreshed continuously by the FPGA. Each frame is generated pixel-by-pixel using strict VGA timing requirements, including:
* Horizontal sync, vertical sync, and active video intervals
* A 25 MHz pixel clock (derived from the DE1-SoC’s 50 MHz clock)
* Continuous scanning from the top-left to bottom-right corner of the screen

The VGA controller determines the exact color of every pixel based on the current game state—ball position, paddle movement, brick locations, and collision events.


### **Game Rendering Approach**

The VGA system draws shapes for gameplay
