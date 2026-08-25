# Resetting Password on a Cisco 1841 Router

### Devices, Hardware, & Software Used:
* Console Cable
  * rj45 connector (serial cable)
  * usb cable
* Cisco 1841 Router
* PuTTY.exe

## Hardware: 
1. Plug the serial cord into the console port on the router and the USB cord into the monitor. 
2. Flip the Router on. 

## Check the COM port number:
1. Via Windows Start, open Device Manager.
2. Expand the Ports folder to view what port you are using for the router and note that down. 

## Putty Install: 
1. Go to the Microsoft store and download PuTTY.
2. Open PuTTY and set the following settings: 
    
     > Port -> COM port number
     
     > Connection Type -> Serial

     > Serial Line -> COM#

3. Click open to start the connection to the router. 

## Disrupt the connection
1. With an active PuTTY session open, turn the router off and then back on. 
2. While the router is powering back on, hold the mode key down until fully powered on. 
3. Click the break key on the keyboard within a minute of the router being booted up to enter ROMMON prompt. 

## Change the preset startup config
1. Type `confreg 0x2142` in the ROMMON prompt to tell the device to ignore the saved startup config. 
2. Type reset to reboot the router with a blank configuration. 










# Resetting Password on a Cisco 3750 Switch
* 

# Resources
* [how to reset cisco router 1841 password
](https://community.cisco.com/t5/switching/how-to-reset-cisco-router-1841-password/td-p/2065749)
* [Connect PuTTY with Cisco Router using Console Cable | Change PuTTY Text Color/ Font Size (CCNA)
](https://www.youtube.com/watch?v=WQeAe8_vbLI&t=27s)