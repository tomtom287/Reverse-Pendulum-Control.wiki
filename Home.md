Reverse-Pendulum-Control 

Description of problem 

This project implements the reverse pendulum problem on an FPGA, displaying the pendulum using a VGA. The pendulum's motion is influenced by gravity and counteracted by the motion of the horizontal line. The project involves using control mechanisms (unity feedback control) in order to stabilize the pendulum upright. 

Background

The system dynamics are modeled through two coupled differential equations, defining the angular acceleration and the linear acceleration of the entire pendulum/horizontal plate assembly. initially, all variables are set to 0 in the INITIALIZE state, except for the initial angular position. the FPGA and the pendulum_problem module computes these values iteratively to simulate the pendulum's motion. To solve for angular velocity, it adds the current value of acceleration multiplied by a delta time (0.1 seconds) added to the previous value of velocity.  A similar algorithm was used to solve for angular position, linear velocity and linear position. Below is an image of differential equations that represent the dynamics of this system. 

[CamScanner 12-11-2024 22.43 3.pdf](https://github.com/user-attachments/files/18132511/CamScanner.12-11-2024.22.43.3.pdf)


Design 

The pendulum_problem module there is a Finite State Machine to start the pendulum at its upright position (START), load the switch input into the (CONVERT) and start the program (INITIALIZE). There are also other various states such as X_CALC, XD_CALC, XDD_CALC, THETADD_CALC, THETAD_CALC, THETA_CALC that calculate the angular and linear position, velocity and acceleration. The following states after that are not computational and simply check if the values of these dynamic properties are zero. If the values of any of these properties are not zero, then it continues to iterate until they equal zero. 


Most of the calculations in the pendulum_problem code are done with fixed point 16.16 representation of numbers (16 integer bits and 16 fractional bits). This does produce some inherent error, but this error is so minimal it does not largely affect the dynamics of the system. 

Initially the VGA displays an upright pendulum. This is hard coded into the display and within the vga_driver_memory_2 module. Each pixel in the pendulum is modified based on both theta and linear position output from the pendulum_problem module, whereas the pendulum is modified based on the linear position only.  

Video Demo 
This is a link to a video of the Pendulum going through one iteration of the control (essentially 0.1 second after the pendulum moves) 

https://youtube.com/shorts/WjqUBG4PCcw?feature=share

You can achieve this by turning on the switches from SW[0] to SW[4] and choose your degree displacement clockwise from the original pendulum in binary (1010, 0001 etc.). Press KEY[1], then hold KEY[3], and press KEY[1] again. When you release from KEY[3], the pendulum will displace counter clockwise to the try and level the pendulum. The limitation of this project is that it can only display the first iteration of the pendulum's movement. 

Conclusion

This FPGA-based reverse pendulum simulation is not complete, however it does effectively represent the dynamics of the pendulum's motion. The pendulum_problem module is driven by a finite state machine that performs the physics calculations for each iteration (0.1 second real time if the pendulum were moving in real life). Despite challenges with fixed point representation in hardware as well as some bugs figuring out the iteration through states, the system successfully demonstrates the dynamics of a controlled reverse pendulum (even if be only 0.1 seconds after you start the controller).




