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

Our experiment is controlled via a collection of Labrad servers running on all three machines.  The Labrad Manager orchestrates all communication between the various servers.  The _Labrad_tools_ package is written in python and communicates with the Labrad Manager using the [pylabrad](https://github.com/labrad/pylabrad) library.  The bulk of the servers running on these two machines

