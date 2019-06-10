# Starting the Readinizer
Execute the Readinizer.exe as an administrator. After a few seconds the Readinizer home screen opens.
## Homescreen
![Homescreen](https://github.com/clma91/Readinizer/blob/master/Wiki/Images/UserManual/homescreen.PNG)
1. Provide the name of the domain that should be analyzed. If this field is left blank, the forest root domain is selected by default.
2. If this toggle is not activated, just the provided domain or the default domain is analyzed. If the toggle is activated all subdomains and treedomains of the provided domain are analyzed as well.
3. If this toggle is activated all reachable computers in the network are checked if the Sysmon service is running. Sysmon is a monitoring tool by Mark Russinovich. For more information check: [Sysmon](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon)
4. For security reasons it is recommended that the Sysmon service is run under a different name. This can prevent a potential attacker from detecting that Sysmon logs events. To check how many machines Sysmon is installed on, you can enter the changed service name here. Default value is Sysmon.
5. By clicking on this button the analysis will be performed with the above settings. First, information about domains, sites, organizations units and computers is loaded from the Active Directory. Then an attempt is made to contact a computer from each organization unit and read out a RSoP. A RSoP contains the active computer logging settings. These settings are then compared with the recommended settings and the result is displayed.