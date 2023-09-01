# ESXi Installation via USB

1. Plug an installer USB into the server  
2. Access the server via local IP address (provided in this case by SuperMicro Assignments page)  
> * The Username and Password for the lab were provided via email  
3. Launch via iKVM/HTML 5  
4. Reboot the server by going to Power Control -> Set Power Off -> Set Power On  
5. Once the system is rebooting, press F11 to enter the boot menu and select the USB device that has been plugged in  
6. Select the smaller of the two drives to install ESXi on.  
7. Set root password and record it, and then continue with the install.  
> * Remember to switch the boot drive to the drive you installed ESXi on after you remove the Install USB

# Configuring Datastores

You should now be accessing ESXi via a browser using your ESXi IP address.  
Go into the storage menu and make sure there are two datastores: one named "datastore1-superX" and one named "datastore2-superX".  
> _In this case, X is the number of your super_  
Within Datastore 2, create a folder called "ISOs".  
Enter the ISOs folder and upload ISO files for xubuntu and pfsense.  
> _These were found within the Cyber Local X Drive in the lab environment_  

# Create VSwitch
Under Networking, navigate to the "Virtual switches" page.  
There should already be one switch, vSwitch0. For now we will leave this alone.  
To add a vSwitch, click "Add standard virtual switch".  
Create a vSwitch named 350-Internal.  
Return to the "Port groups" page within networking.  
Add a port group, name it 350-internal, and select the 350-internal vSwitch as its switch.

# Create pfSense Firewall and LAN Management workstation
## pfSense Install  
Under Virtual Machines, create a new VM  
* Name the VM pfSense  
* Set Compatibility to ESXi 6.5  
* Guest OS Family should be Other  
* Guest OS Version should be FreeBSD (64-bit)  
* Store on datastore2  
* Add a second network adapter, one should be pointing to VM Network and the other should be 350-Internal  
* Memory should be 2 GB  
* Under "Hard disk 1", select Thin Provision  
* For CD/DVD Drive, set it to the pfsense ISO form earlier  
Install pfSense on the VM using default settings  
Before rebooting with the install, Power Off the VM, edit it, and change the CD/DVD Drive to "Host Device"  

