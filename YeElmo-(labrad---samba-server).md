# Initial installation of Debian

1.  Download the Debian installation iso

2.  Install the ISO on a USB stick (from Ubuntu computer).  Be VERY careful that you use the correct path for the USB drive, as this command could overwrite an important hard drive if the wrong path is used.

```bash
>> sudo dd if=<path to iso> of=<path to usb drive> bs=1M
>> sync
```

3.  Install Debian on YeElmo using the USB.

4.  Initially, Debian needs a bit of configuring before we can make any progress.  
