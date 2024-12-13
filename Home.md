Reverse-Pendulum-Control 

Description of problem 

This project implements the reverse pendulum problem on an FPGA, displaying the pendulum using a VGA. The pendulum's motion is influenced by gravity and counteracted by the motion of the horizontal line. The project involves using control mechanisms (unity feedback control) in order to stabilize the pendulum upright. 

Background

The system dynamics are modeled through two coupled differential equations, defining the angular acceleration and the linear acceleration of the entire pendulum/horizontal plate assembly. initially, all variables are set to 0 in the INITIALIZE state, except for the initial angular position. the FPGA and the pendulum_problem module computes these values iteratively to simulate the pendulum's motion.

Design 

The pendulum_problem module there is a Finite State Machine to start the pendulum at its upright position (START), load the switch input into the (CONVERT) and start the program (INITIALIZE). There are also other various states such as X_CALC, XD_CALC, XDD_CALC, THETADD_CALC, THETAD_CALC, THETA_CALC that calculate the angular and linear position, velocity and acceleration. The following states after that are not computational and simply check if the values of these dynamic properties are zero. If the values of any of these properties are not zero, then it continues to iterate until they equal zero. 

Initially the VGA display an upright pendulum. This is hard coded into the display and within the vga_driver_memory_2 module. Each pixel is modified based on the output (both theta and linear position) from the pendulum_problem module.  



Conclusion





