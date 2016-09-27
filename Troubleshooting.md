# Troubleshooting Common Problems

## Unable to Connect to COM Ports
If you are unable to connect to the COM ports, there are a few things that can be done to determine the cause.  First, power cycle the system and see if that fixes the issue.  If not, determine if the Windows system has detected the COM ports.  

- navigate to the "device manager" (press the windows key, then type it in)
- look under the Ports (COM & LPT) To see if any serial ports appear there.  You can power cycle the system to see if two COM ports appear and disappear.

Once you have detected which COM ports they are, you can download 'putty', or another serial port polling tool and connect to the COM ports and look at the data coming in. Any Baud rate will work to connect.  Ensure that the data is coming in as a stream of CSV data.  If no data is being sent, then there may be a connection issue to the accelerometers.  Ensure that the connectors are plugged in to their corresponding colors.  

## ADD OTHER COMMON PROBLEMS BELOW