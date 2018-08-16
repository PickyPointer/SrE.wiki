# Starting up labrad

This tutorial describes how to restart labrad assuming that everything is off.  For example, if YeElmo (labrad host) shut down for some reason one would pretty much need to restart everything.  First, if there are any labrad servers or clients running on any other machine, close them.  The YeElmo labrad manager and labrad node are currently configured to automatically start up when YeElmo is first turned on.  To check to make sure that things booted up properly, one can do the following:

Open an ipython terminal on any computer configured to run labrad (currently: YeElmo, YeBigBird, YeCookieMonster,  YeOscarTheGrouch, and YeKermit) and enter the following:  

```python
In [1]: import labrad
In [2]: cxn = labrad.connect()
```

If you are able to connect to labrad, this means that the labrad manager is running on YeElmo.  Several labrad servers are configured to start automatically on YeElmo when the labrad node is initiated.  To see which servers are started automatically, enter the following

```python
In [3]: cxn.node_yeelmo.autostart_list()
Out[3]: 
['current_controller',
 'okfpga',
 'picoscope',
 'pmt',
 'rf',
 'sequencer',
 'serial']
'''

Typically, all of the servers listed above except the sequencer start without issue.  Sometimes the sequencer won't initiallize its devices properly and requires an additional restart.  This happens when the sequencer server attempts to start and the okfpga server hasn't finished initializing the fpga devices.  Enter the following:

'''python
In [4]: cxn.sequencer.list_devices()
Out[4]: '{"active": ["abcd", "e"], "configured": ["abcd", "e", "f", "g"]}'
'''

If the "abcd" and "e" devices aren't listed as "active", the sequencer needs to be restarted as follows:

```python
In [5]: cxn.node_yeelmo.restart('sequencer')
```

Check list_devices() again to make sure that 

sudo systemctl restart labrad-manager.service