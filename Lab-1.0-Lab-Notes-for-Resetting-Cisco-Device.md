## [Module 1](https://github.com/sophialevasseur/NET-330/wiki/Module-1)
# Resetting Password on a Cisco 1841 Router

### Devices, Hardware, & Software Used:
* Console Cable
  * rj45 connector (serial cable)
  * usb cable
* Cisco 1841 Router
* PuTTY.exe

### Advice for someone who hasn't done this before: 
* Watch a video first and look into documentation before starting for an easy reset. 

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
2. Type `reset` to reboot the router with a blank configuration. 

## Loading the config and changing the password
1. On the reboot, when the router asks if you want to use the initial setup type `no`. 
2. To get to the Router prompt press enter, then type `enable` to enter EXEC mode.
3. To load original settings and user config run `copy startup-config running-config`.
4. Enter global configurations mode by typing `configure terminal`.
5. Change your password with `enable secret new-password`

## Restore Boot Register and Save
1. Switch the config so it doesnt ignore the startup `config-register 0x2102`. 
     * If this is skipped it will just boot up as a new router. 
2. Save new config by typing `write memory`.


# Resources
* [how to reset cisco router 1841 password
](https://community.cisco.com/t5/switching/how-to-reset-cisco-router-1841-password/td-p/2065749)
* [Connect PuTTY with Cisco Router using Console Cable | Change PuTTY Text Color/ Font Size (CCNA)
](https://www.youtube.com/watch?v=WQeAe8_vbLI&t=27s)
* [How to Password Reset a New Cisco Switch or Router
](https://www.youtube.com/watch?v=VS3Fre1WcYc)

