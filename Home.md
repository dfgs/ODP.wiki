# Welcome to the ODP wiki!

## Installation guide

Double click on exe or msi file in order to run installation process  

![Setup files](/wiki1.png)

Click on `Next` button  

![Step 1](/wiki2.png)

Choose an installation folder, then click on `Next` button  

![Step 2](/wiki3.png)

Click on `Next` button in order to start installation  

![Step 3](/wiki4.png)

Click on `Close` button  to finish installation  

![Step 4](/wiki5.png)

## User guide

### Toolbar

Toolbar gives you access to the functions below:
1. Create empty new projet
2. Open an existing project
3. Save current project
4. Save current project as
5. Close current project
6. Add syslog file to current project
7. Find a session and/or a call
8. Open help window

![Toolbar](/wiki6.png)

### Create a new projet and add syslog file  
---  

Click on `New project` button in order to create empty new project  

![New project](/wiki7.png)

New project is now active, click on  `Add file` button in order to import syslog file  

![Add syslog file](/wiki8.png)

Browse and select syslog file you want to import. Click on `Open` button in order to validate your choice  
```
Note: you can select and open several files in the same time
```

![Select syslog file](/wiki9.png)

### Inspect SIP sessions
---  

You can see SIP sessions in the main tab page. All sessions have an unique ID, wich can be correlated with syslog viewer.
On the left, colored bullet shows global quality of this session.

![Session list from ODP](/wiki10.png)
![Session list from syslog viewer](/wiki11.png)

If you select a SIP session, you can see call dialogs in the bottom page. In this example, we can see two dialogs:
- The first one with Call-ID 3c0209ae60a04a42 has bad quality (red bullet)
- The second one with Call-ID 38252215110122022225754@10.0.2.11 has good quality (green bullet)

![Session list from syslog viewer](/wiki12.png)

So we can see that an issue is located on the LAN side. You can select first dialog in order to check media reports.

A SIP dialog can contain one or several media reports. In the example below you can see that issue is due to packet loss percentage. You can also check used IPs, ports, and codecs for each media report.

![Media reports](/wiki13.png)

## SBC configuration

