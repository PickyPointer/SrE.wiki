# Introduction

We use a software package called [_Labrad_tools_](https://github.com/yesrgang/labrad_tools) to control our experiment.  It is based off of [Labrad](https://github.com/labrad), a software suite designed to simplify communication with and control of experimental hardware over a lab network.  

As an introduction to _Labrad_tools_ this wiki page will walk through an example of a simple experiment running the software.  This walkthrough will be somewhat superficial for the sake of clarity.  Links to other wiki pages explaining the various aspects of _Labrad_tools_ in more detail will be provided when appropriate.

# Detailed Example

In this example, we will setup a simple experiment with the goal of performing a clock scan to scan out our line.  For this purpose, Labrad will only need to communicate with three hardware devices:

1. An RF source (DDS) for steering the clock laser frequency
2. A TTL box for controlling our shutters and triggering other hardware at specific times.
3. A picoscope for reading out the fluorescence signal during our excited state fraction measurement.

We will walk through how to configure and run the appropriate labrad servers using the _Labrad_tools_ package.  

## Experimental layout

[[images/LabradSchematic.png]]

A schematic for our setup is shown above.  For the purposes of demonstrating the functionality of the _Labrad_tools_ package, we've chosen to spread this very simple experiment across three different computers.  One machine, yecookiemonster, is hosting the Labrad Manager.  The Labrad Manager is not a part of _Labrad_tools_.  Rather, it is an integral part of Labrad itself.  First, Labrad was installed on yecookiemonster and the computer was configured to start the Labrad Manager at bootup.  For more details, see the wiki page:  [[Installing the labrad manager |Installing the labrad manager]].  Note that the DDS for steering our clock frequency is plugged into yecookiemonster.  We have an additional hardware computer yeelmo which is connected to our picoscope and the ttl sequencer box.  Finally we interface with the experiment using one of our data analysis computers, yebigbird.

Our experiment is controlled via a collection of Labrad servers running on all three machines.  The Labrad Manager orchestrates all communication between the various servers.  The _Labrad_tools_ package is written in python and communicates with the Labrad Manager using the [pylabrad](https://github.com/labrad/pylabrad) library.  The servers running on these machines are of the following types:

1.  HardwareInterfaceServer:  These servers handle low-level communication with specific types of experimental hardware.  If any computer on our experiment is connected to a specific class of device, its corresponding HardwareInterfaceServer must be running on that machine.  For example, if I were to add a DDS to the yebigbird machine, the serialServer HardwareInterfaceServer must be running on that machine in order for Labrad to be able to communicate with it.  

2.  DeviceServer:  These servers handle high-level communication with a specific class of devices.  Typically, these devices are grouped in terms of functionality rather than communication protocol.  For example, the rf DeviceServer handles communication with a variety of rf frequency sources using gpib, ethernet, and serial communication.  Because the hardware interface server methods are sufficiently generic the rf server can easily communicate with any rf device provided that it is told which Hardware interface server and device to talk to (more on this later).  

3. Conductor:  This is the single most important server.  It handles reading/writing values to all devices each experimental cycle.

All of these server classes inherit from the _LabradServer_ class in pylabrad.  An example template showing how to define a child class for _LabradServer_ is shown [here](https://github.com/labrad/pylabrad/blob/master/labrad/servers/server_template.py).  The methods shown in this template class are generic functions in the _LabradServer_ class that we can overwrite when defining the child class.  For most servers discussed here in _Labrad_tools_ only the initServer method is overwritten.  This method is always called when the server is started.

We will now discuss each server class in turn and describe how they must be configured to run the desired hardware and experimental sequence.

## HardwareInterfaceServer

### serialServer

### OKFPGAServer

### picoscopeServer

