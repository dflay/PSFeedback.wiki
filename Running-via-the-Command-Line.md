Here we describe how to run the power supply feedback system using the command line interface.  

## Initialization and Controlling the Main Program

To get started, we first have to configure the parameter file that the main program will utilize to set the Yokogawa current output.  Run the program `psfb_helper.py` with the desired commands.  The options are:

- **setpoint:** The set point in Hz 
- **setpoint_mA:** The set point in mA.
- **manual_mode:** Manual mode will use the set point only, and no PID loop calculations will be conducted;
- **auto_mode:** Automatic mode will use the fixed probe input with PID loop calculations to keep the value close to the set point.  
- **sim:** Operational mode (0) or simulation mode (1).  Operational mode will talk to the Yokogawa, and possibly utilize input from the fixed probes (see **mode** above).  Simulation mode will use a random number generator and bypass communication with the Yokogawa.  
- **p:** The proportional term in the PID loop
- **i:** The integral term in the PID loop
- **d:** The derivative term in the PID loop
- **status:** Idle (0) or operational (1).  Useful for stopping the output of the Yokogawa, but not disconnecting from the device
- **start:** Apply the start flag `python psfb_helper.py --start` to start the main program. This may be used together with the other flags if desired. The main program will be started in a separate screen. Use `screen -ls` to show available screens; it will be labeled as `ps-fdbk`. 
- **kill:** Using this flag will disable output on the Yokogawa, set the current to zero, and quit the main program. Usage: `python psfb_helper.py --kill`.   

### Example Usage of the Helper Script
`python psfb_helper.py --setpoint 57.4E+3 --p 1.3 --i 0 --d 0 --start` 

The above command applies a set point of 57,400 Hz, with P = 1.3, I = 0, and D = 0.  After all values are set, the main program will be started.

## Updating the Fixed Probe Data

To update the fixed probe data (field average in Hz), run `python psfb_helper.py --fp_avg 50145.6` for a field average of 50145.6 Hz.  To set the field average of 20.7 ppm, run `python psfb_helper.py --fp_avg_ppm 20.7`. Do not use both of these commands; use one or the other.  More functionality will be added as the integration with the fixed probe system matures. 

## Running the Main Program

After the initialization procedure has been completed, run the main program (preferably in a screen): `python psfb.py`.  To control this program, use the helper program `psfb_helper.py`, discussed above.  Data sets are segmented into runs at a time interval of 2 hours (unless interrupted by the user using the `kill` flag).  This time interval may change in the future.  

## Output

Every 200 ms, an event is read out from the Yokogawa; this consists of the current in mA, the desired set point in Hz, the P, I, and D values, and the status of the system (flags for manual or auto mode, output state of the Yokogawa, simulation/operational mode).  With each event comes a UTC timestamp in the form of an integer.  These data are printed to a *.csv and a ROOT file, in `./data/csv` and `./data/ROOTfiles`.  