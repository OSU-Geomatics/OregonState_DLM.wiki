# Steps to Install DLM Software
## 0. Tell Windows How to Detect the RSD
*Note: This only needs to be done once on a computer, and does not need to be run with new releases

In order for Windows to detect the microcontrollers as COM ports, serial_install.exe must be run WITH ADMIN PRIVILEGES. There are two ways to get the exe.
- (preferred) download from [HERE](https://www.pjrc.com/teensy/td_download.html)
- download from the [latest release](https://github.com/OSU-Geomatics/OregonState_DLM/releases)

If you are on an OSU computer and do not have admin access, email IT and direct them to [this link](https://www.pjrc.com/teensy/td_download.html) and ask them to install the "windows installer".  

## 1. Download Latest software release
The latest version of the software is available [here](https://github.com/OSU-Geomatics/OregonState_DLM/releases).
- DLMc.exe is a command line tool to log data to a text file
- DLMg.exe is a GUI used to visualize and log data to a text file

Download the desired exe to your local machine.  The exes do not rely on each other, and can be run independently.

## 2. Plug in All DLM Connections Except for to the Computer
- Plug the USB cables into the Microcontroller Micro-USB ports
- Plug the USB cable into the USB hub
- Plug the accelerometer connectors into the protoboard by matching the connector colors

## 3. Plug the USB Hub into the Computer
The USB hub has "power" buttons for each available USB switch, ensure that the corresponding two power switches are powered on as shown by the LEDs.  The computer will have some pop-ups on the taskbar saying that windows is installing drivers.  Wait for this to say that it is "complete"

## 4. Cycle Power to both the USB Ports
The easiest way to cycle power is by pressing both the power buttons on and off which correspond to the USB ports connected to the protoboard.  It is important that both microcontrollers receive power at the same time in order to perform an initial "time synchronization."  

## 5. Wait 5 seconds
Wait until one microcontroller has a solid orange light, and the other has no orange light.  This is when the microcontrollers are completing their time synchronization, and are not detectable via the COM ports.

## 6. Run DLMg or DLMc executables
Choose an executable and run it.  The software is programmed to automatically detect the stream of data from the COM ports, and will print a message showing the status of the detection.  If something went wrong, check the (troubleshooting page)[link]

# Important Points
- Each microcontroller has a "reset" button on top of it.  Avoid pressing this button, as it will mess everything up
- It is really important to make sure that each microcontroller has been powered on at the same time.  If things are not working, a reset of the power will sometimes do the trick
- If serial_installer has not been run, the COM ports will not be detected and you can not acquire data from the sensors

# How to Run DLMc
![dlmc](https://cloud.githubusercontent.com/assets/7690281/18741180/8e54523c-8062-11e6-8c8b-5af9bab1cef4.png)
DLMc.exe is the command line tool.  It can be run two ways:

1) double clicking the exe, or calling it from the command line with no parameters.  This will start logging data to a file name based on the current computer time.

2) run the exe from the command line and pass in a file name as an argument.  Data will begin logging to the file name.
```
DLMc.exe test.txt
```

Press Q, then press enter to stop logging.

# How to Run DLMg
![gui](https://cloud.githubusercontent.com/assets/7690281/18741025/c9e30d3a-8061-11e6-80fb-ad987fd1dba3.png)

- Use the Legend to turn plots on and off using the checkbox
- Click the legend color buttons to select a color for that line
- Change the "scrolling dt" to determine the amount of previous data to show on the scrolling window
- Change the y limits under the settings tab
- Change the line thickness (note: can slow plotting substantially)
- The status window shows GUI status output
- The Sample Rate and plot frames per second are shown below the plot
- Use the start/restart button to start data collection
- Leave the filename unchecked if you don't want to save data
- Check the filename and navigate to a valid text file
- Click Stop to stop acquisition of data and save data, if the filename is checked
- Click "restart" to restart data collection
- Use the "Save" button if the filename was not selected, or invalid when the "stop" button was hit
- All of the data (even that not plotted) will be saved to the text file
