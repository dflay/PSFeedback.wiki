The directions here describe how to run the GUI on the g2field-fe2 machine. 

## General Operation 

To run the GUI, run `python yoko_gui.py`.  This will start up the GUI.  Before starting a run,
enter the IP address of the Yokogawa device, and click **Connect**.  If successful,
a status message will display saying that you are connected.  Otherwise, an error will be displayed.
From here, enter a setpoint in the setpoint field, and click **Apply**.  To start a run,
click **Start Run**.  To stop a run, click **Stop Run**.  

### Features 

- **PID Parameters**: The PID parameters may be adjusted by clicking **Set Parameters...**.  Once set, click **OK**.  

- **Setpoint**: To change the set point value, enter a new value (in mA), and click **Apply**. 

- **Modes**: There are two operational modes: **Manual** and **Automatic**.  Manual mode tells the Yokogawa to use the set point value without PID feedback as its current output.  Automatic mode will tell the Yokogawa to use the fixed probe data combined with the PID loop and the set point value to determine what to set the current output to be. 

