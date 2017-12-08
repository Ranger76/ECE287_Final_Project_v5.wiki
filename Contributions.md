Contributions

The group members who worked on this project were Zhiyun Deng and Takdanai Tantiyartyanontha.

Zhiyun Deng worked on implementing the vga_driver code found from a video he found on YouTube. Once that was done, he worked together with Takdanai to write the code for the controller and snake growth procedure. Two type of controllers were designed with the intention of having the initial controller for testing the code of various features of the game. The second was designed specifically for the game. The snake growth utilizes the draw process found in the vga_driver code to send desired RGB signal for each pixel. Due to this, Zhiyun had to make slight alterations to the vga_driver code so that the RGB signal can be deliberately altered.

Takdanai Tantiyartyanontha design the overall structure on the how the game operates. He worked with Zhiyun to turn the code for the procedures into packages that could be called on when needed. With this setup, Takdanai managed to construct a simple FSM for the game where the game can transit between two states. The packages allowed for easy redrawing of the screen via VGA such that when collision is detected the state changes from the actual game to a potential score keeping state. The collision is still a work in progress and is being prepared as a package for easy toggling between active and inactive from state to state.
