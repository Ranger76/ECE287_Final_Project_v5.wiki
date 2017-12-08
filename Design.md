Design 

Top Level Block Diagram

![](https://github.com/Ranger76/ECE287_Final_Project_v5/blob/master/ECE287_Final_Project_v5_Top_Level.png)

The block diagram seen here is the top level block of our system design. The native 50 MHz clock (CLK) on the DE2-115 board is used by the block to carry out the operation of the system. The reset (RST) is assigned to a switch to reset the game to the original state. The buttons (KEYS[3..0) on the DE2-115 board are used as inputs to change the direction of the snake. The switches (S[2..0]) were implemented for quick testing of the code while it was being developed. The given inputs in then used by the code within the block to output desired RGB signals (RGB[2..0]) for the VGA output port and sent to the monitor. The clock used for the VGA (VGA_CLK) is a virtual clock made within the code for the VGA output port. The HSYNC and VSYNC signal are sent to the VGA output port to ensure the correct RGB signal is sent to each pixel.
 
Packages are used within the code at the top level block to carried procedures written is separate vhdl files. These packages includes the procedure for the drawing of the pixels and the 2 controller types. Global signals and signal types were used for easy access throughout the packages developed.

VGA Block Diagram

![](https://github.com/Ranger76/ECE287_Final_Project_v5/blob/master/ECE287_Final_Project_v5_vga_driver.png)

The vga_driver code for the VGA port was retrieved from a tutorial video on YouTube. The code was slightly altered such that it works with our system. The vga_driver code is connected to our main file as a component. Most input and output signals here are similar to the one on the top level block as both of them share the same signals. The differences comes from the RGB_DRAWING_CONT[2..0] signals where these are separate RGB signals that can be assigned to the actual RGB signal output to the VGA output port. This allowed easy transition from frame to frame. The videoOn_Draw, X_Pos, and Y_Pos  signals are signals sent back to the top level block for operations carried out for the game.

