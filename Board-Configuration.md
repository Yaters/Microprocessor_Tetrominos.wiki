This game is run using many aspects of the STM32L4S5 Discovery Kit (with the ARM Cortex M4 Processor). 

** **

**Sound**

Sound is run by a DAC channel (channel 2) looping circularly over an array loaded into global memory. It is interrupt based, as multiple DMA-DAC channels was causing issues. Toggling the state pauses or resumes sound execution. Functionality for sound effects exists, but the raw wave data for the effects has not yet been extracted.

**Input**

Input is taken from a keyboard with USART over the USB connection. A/S/D are left/down/right respectively. K/; are rotate counterclockwise and clockwise respectively. Space is used as enter - to toggle between screens. 

**Graphics**

The graphics are shown by a board VGA-driver to the monitor. Values are sent at 640x350 @ 70 Hz standards, but the stored framebuffer is actually 80x350 @ 70 Hz (100x499 including porches). The blue pin is unplugged to create "yellow-scale" video. Tetrominos and letters and stored as bitmaps. The VGA pinout is shown below:
<img src="https://user-images.githubusercontent.com/43459557/166689837-348cf299-892b-4727-adfc-9db46707c472.jpg" width="400">

RGB is driven by a single 0-255 (practically 80-150 to avoid streaking) byte on DAC channel 1 (DMA-driven), HSYNC is driven by a PWM timer (33.3 kHz) slaved to the RGB pixel-clock (3.33 MHz), and VSYNC is interrupt-driven, as the PWM timer was being blocked on digital pins for an unknown reason. 

**Game Logic**

Logic is processed on every input event, and a swap framebuffer method (that changes the DMA source) ensures screen changes transfer only after updates complete. A 1ms timer inserts a down input on a variable period to recreate automatic falling. Points earned and next tetromino are displayed alongside the gameboard, and the game is lost if the foundation is within 3 blocks of the ceiling. Any move resulting in a collision has no effect, including invalid rotations. A finalized tetromino is stored in the game board before the current tetromino is updated. Next tetromino is determined by the boards Random Number Generator (RNG) using a Linear Feedback Shift Register (LFSR). 