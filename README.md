# Pong-Game

This is a hardware-implemented Pong game designed in VHDL for FPGA platforms. It utilizes a custom VGA controller to render real-time graphics at a 640x480 @ 60Hz resolution.

## :rocket: Core Features

1) **Modular Design**: Separate entities for clock management, VGA synchronization, paddle control, and ball physics.
2) **Dual-Player Support**: Independent control inputs for Player 1 and Player 2.
Hardware Physics: Real-time collision detection between the ball, paddles, and screen boundaries.
3) **60 FPS Gameplay**: Physics and movement logic are synchronized with the Vertical Sync (Vsync) signal for smooth performance.

## :file_folder: Project Structure

1) **clock_divider.vhd**: Scales a 100MHz system clock down to a 25MHz pixel 
2) **clock.sync_generator.vhd**: Generates Hsync and Vsync pulses for standard VGA timing.
3) **paddle_control.vhd**: Manages paddle positioning based on switch/button inputs and prevents off-screen movement.
4) **ball_control.vhd**: Handles ball trajectory, wall bounces, and win conditions.
5) **top.vhd**: The top-level module that wires all components together and handles the final RGB color output.

## :hammer_and_wrench: Technical Specifications

| Parameter | Specification |
|---|---|
| FPGA Target | Artix-7 (XC7A35T-1CPG236C) |
| Clock Frequency | 100MHZ |
| Refresh Rate | 60 |
| Ball Speed | 2 pixel per frame |
| Paddle Speed | 2 pixel per frame |

## :thinking: How to run

1) Add all .vhd files to your FPGA design environment (e.g., Vivado, Quartus).
2) Assign the clk and rst pins to your board's oscillator and a pushbutton.
3) Map the p1_up/down and p2_up/down signals to switches or buttons.
4) Connect the Hsync, Vsync, and vgaRed/Green/Blue ports to your VGA connector pins.
5) Start Playing