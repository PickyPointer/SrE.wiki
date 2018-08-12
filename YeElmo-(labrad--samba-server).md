# Initial installation of Debian

1.  Download the Debian installation iso

2.  Install the ISO on a USB stick (from Ubuntu computer).  Be VERY careful that you use the correct path for the USB drive, as this command could overwrite an important hard drive if the wrong path is used.

```bash
>> sudo dd if=<path to iso> of=<path to usb drive> bs=1M
>> sync
```

3.  Install Debian on YeElmo using the USB.  Set up the username as srgang and use the usual user password.  When the computer restarted the desktop environment initially wouldn't load.  Ross did the following:

```bash
>> su
>> sudo apt-get install gnome-shell
>> systemctl disable gdm
>> reboot
```

4.  Initially, Debian needs a bit of configuring before we can make any progress.  The first thing we did was install sudo, configure the sudoers file using visudo, and add ourself to the sudo group.  We found that this didn't take effect until we rebooted the computer:

```bash
>> su
>> apt-get install sudo
>> visudo   #If commented, uncomment the line:  %sudo   ALL=(ALL:ALL) ALL
>> usermod -aG sudo srgang
>> reboot
```

5.  Now we can install some software.  Install python-dev, pip, git, pylabrad, and ipython:

```bash
>> sudo apt-get install python-dev
>> sudo apt-get install python-pip
>> sudo apt-get install git
>> sudo pip install pylabrad
>> sudo pip install ipython
>> sudo pip2 install service_identity 
```

6.  Mount the Z drive at /home/srgang/yedata.  First install:

```bash
>> sudo apt-get install cifs-utils
>> mkdir /home/srgang/yedata
```

And add the following line to /etc/fstab

```bash
//yedata.colorado.edu/Sr /home/srgang/yedata cifs credentials=/home/srgang/.yesrdata_credentials,uid=1000,gid=10 0 0
```

And create the credentials file /home/srgang/.yesrdata_credentials:

```bash
username=srgang
password=<usual with ! at end>
```

Finally mount the Z drive:

```bash
>> sudo mount -a
```

# Installing and configuring the labrad manager and labrad node