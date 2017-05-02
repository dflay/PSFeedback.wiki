## Initialization

To get started, we first have to configure the parameter file that the main program will utilize to set the Yokogawa current output.  Run the program `psfb_set_par.py` with the desired commands.  The options are:

- **setpoint:** The set point in mA 
- **mode:** Manual mode (0) or automatic mode (1).  Manual mode will use the set point only, and no PID loop calculations will be conducted; automatic mode will use the fixed probe input with PID loop calculations to keep the value close to the set point.  
- **sim:** Operational mode (0) or simulation mode (1).  Operational mode will talk to the Yokogawa, and possibly utilize input from the fixed probes (see **mode** above).  Simulation mode will use a random number generator and bypass communication with the Yokogawa.  
- **p:** The proportional term in the PID loop
- **i:** The integral term in the PID loop
- **d:** The derivative term in the PID loop
- **status:** Idle (0) or operational (1).  Useful for stopping the output of the Yokogawa, but not disconnecting from the device
- **kill:** Passing the value 1 with this flag will disable output on the Yokogawa, set the current to zero, and quit the main program.  When re-starting the main program, use the flag `--kill 0` to allow operation of the Yokogawa. 

