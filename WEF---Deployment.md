# Windows Event Collector
Choose a system (preferably a "Windows Server 2012R2" or above) for the WEC.


**Note:** Keep in mind that the logs should not be made accessible to all users! In the best case, a dedicated server to which only certain users have access is used as the WEC.
<br />
<br />
<br />
## Enable WinRM
To be able to receive events the Windows Remote Management Service (WinRM) must be enabled. 

Run an administrative command prompt and execute the following command: ``winrm qc``

Answer the followed two questions ``Make these changes[y/n]`` with yes.

![Enable WinRM](https://github.com/clma91/Readinizer/blob/master/Wiki/Images/WEFManual/enable-winrm.png)

Do not close the administrative command prompt yet because it is needed in a further step.
<br />
<br />
<br />
## Enable Event Forwarding
The next step is to enable "Event Forwarding". Open the "Event Viewer" either by enter ``WIN + x`` or by open "Run" (``WIN + r``) and enter ``

In the "Event Viewer" click on "Subscriptions" and confirm with yes.

![Enable Subscriptions in the Event Viewer](https://github.com/clma91/Readinizer/blob/master/Wiki/Images/WEFManual/eventvwr.png)
<br />
<br />
<br />
## Group Policy Objects for the subscribers
In order for the clients to also send their events to the configured WEC, a corresponding GPO must be defined. For the creation of this GPO, however, information is required in advance.

Use the administrative command prompt and execute the following command: `wevtutil gl security`

This command will give us the information about the "Security Event Log" where the permissions on the log are stored. Copy out `channelAccess` from `BAG:SYD...` through the last parenthesis and put it into a Notepad:

![Information about the Security Event Log](https://github.com/clma91/Readinizer/blob/master/Wiki/Images/WEFManual/securityEventLog.png)

If your output does not include `(A;;0x1;;;NS)` at the end - like depicted - append it to your temporary stored one in Notepad.
<br />
<br />
The next step is to create the actual GPO. There are two settings to be configured:

1. Register your created WEC for the clients: 
   * Edit the GPO and go to: `Computer Configuration > Policies > Admin Templates>Windows Components > Event Forwarding > Configure target subscription manager`
   * Enter: `Server=http://<FQDN-WEC>:5985/wsman/SubscriptionManager/WEC,Refresh=n`
   * Modify `<FQDN-WEC>` with the FQDN of your created WEC
   * Modify the refresh interval `Refresh=n` where `n` is in seconds (e.g. `Refresh=1800` means that every 30minutes the clients will check for new subscriptions)

![Configure GPO - Define WEC](https://github.com/clma91/Readinizer/blob/master/Wiki/Images/WEFManual/wecServer.png)