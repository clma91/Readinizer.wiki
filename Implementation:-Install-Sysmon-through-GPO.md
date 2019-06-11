# Domain Folder
Create a folder in your domain that is accessible for every client on your domain. The SYSVOL folder would be a good choice.
![Domain Folder](https://github.com/clma91/Readinizer/blob/master/Wiki/Images/SysmonManual/domain_folder.PNG)
If another folder is used, it is important to keep the access permissions restrictive. An attacker otherwise has the option of exchanging or modifying the files, which are then distributed across the entire domain.

# Sysmon Executable
Add a Sysmon executable to the created domain folder, can be downloaded here: [Sysmon](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon)
## _(Optional)_ Change Service Name
For security reasons it is recommended to rename the Sysmon service to make it more difficult for an attacker to detect Sysmon. To do so, just change the name of the executable, for example to "DefinitelyNotSysmon.exe". This will then be the name of the service.
![DefinitelyNotSysmon](https://github.com/clma91/Readinizer/blob/master/Wiki/Images/SysmonManual/DefinitelyNotSysmon.PNG)

**Attention!** If the name of the executable is changed, the batch file has to be adjusted as well.

# Sysmon Configuration File
The Sysmon configuration is used to make deployment easier and to filter captured events. To get started, a Sysmon sample configuration from SwiftOnSecuirty can be used: [SwiftOnSecurity](https://github.com/SwiftOnSecurity/sysmon-config).

# Batch File
The batch file is the logical component of the deployment. It checks if Sysmon is already installed and if the service is running or not. This is the code contained in the batch file.
```
@echo off

    SC QUERY Sysmon > NUL
    IF ERRORLEVEL 1 GOTO MissingInstallSysmon
    ECHO Exists

    FOR /F "TOKENS=3 DELIMS=: " %%S in ('SC QUERY "Sysmon" ^| FINDSTR "STATE"') DO (
      IF /I "%%S" NEQ "RUNNING" ( 
      ECHO Sysmon is not running
      net start Sysmon
      GOTO EOF)
    
      ECHO Sysmon is running

     )
    GOTO EOF
    
    :MissingInstallSysmon
    ECHO Is missing, sysmon is beeing installed
    IF NOT EXIST "C:\sysmon" (mkdir "C:\sysmon" & copy /v "\\domain.com\SYSVOL\domain.com\sysmon\config.xml" "C:\sysmon\config.xml")
    "\\domain.com\SYSVOL\domain.com\sysmon\sysmon.exe" -accepteula -i C:\sysmon\sysmon-config.xml
    GOTO EOF
    
    :EOF
    END && EXIT
```

## What it does...
### Check if service exists
```
SC QUERY Sysmon > NUL
    IF ERRORLEVEL 1 GOTO Missing
    ECHO Sysmon exists
```
This piece of code checks if the service with the name Sysmon exist. If the service is not found, the errorlevel is set to 1 and the "Missing" code is executed. If the service is found, the errorlevel is set to 0 and the message Sysmon exists will display. The code continues to run and will check, as in the sector "Check the status of the service" shows, the status of the service.

### Check the status of the service
``` 
FOR /F "TOKENS=3 DELIMS=: " %%S in ('SC QUERY "Sysmon" ^| FINDSTR "STATE"') DO (
      IF /I "%%S" NEQ "RUNNING" ( 
      ECHO Sysmon is not running
      net start Sysmon
      GOTO EOF)

      ECHO Sysmon is running
     )
    GOTO EOF
```

First the properties of the service are loaded and the property with the name "State" is searched. They are then provided with tokens and the third token, which contains the state, is compared with the string "Running". If the service exists, but is not yet running, the service is started with the command "net start Sysmon" and then the batch file is terminated. Otherwise the service is running and the batch file is terminated directly.

### Service is missing and needs to be installed
```
:MissingInstallSysmon
ECHO Is missing, sysmon is beeing installed
IF NOT EXIST "C:\sysmon" (mkdir "C:\sysmon" & copy /v "\\domain.com\SYSVOL\domain.com\sysmon\config.xml" "C:\sysmon\config.xml")
    "\\domain.com\SYSVOL\domain.com\sysmon\sysmon.exe" -accepteula -i C:\sysmon\config.xml
    GOTO EOF
```
First it is checked whether the directory "C:\sysmon" exists. If this is not the case, this directory is created. The XML file "sysmon-configuration" is then copied into that directory. Subsequently the "Sysmon.exe" file is executed and Sysmon is installed with the defined configuration from the copied "sysmon-config" file.

# Group Policy Object
Create a new Group Policy on your domain controller and link it to your domain. Right click on the newly created GPO and choose _Edit_. Then navigate to **Computer Configuration} --> Preferences -->  Control Panel Setting**. Right click on Scheduled Tasks or inside the Scheduled Tasks window, select _New_ and choose _Scheduled Task (At least Windows 7)_.
![Scheduled Task](https://github.com/clma91/Readinizer/blob/master/Wiki/Images/SysmonManual/scheduled_task_create.png)

Now configure the general settings, give the task a name and choose a user which will execute the task. We recommend to use the user *System*, to install or start the Sysmon service administrator rights are needed. Set "Configure for:" to "Windows 7, Windows Server 2008R2", this setting also worked with Windows 10 and Windows Server 2016 during our tests.
![New Task](https://github.com/clma91/Readinizer/blob/master/Wiki/Images/SysmonManual/new_task.PNG)

Change to the tab **Trigger**. Click on _New_ to generate a new Trigger for the task. With this settings it is checked once a day if Sysmon is installed or if there is an update.
![Trigger](https://github.com/clma91/Readinizer/blob/master/Wiki/Images/SysmonManual/trigger.PNG)

On the tab **Action** it is defines what to do. Click on _"New"_, set the _"Action"_ to **Start a program** and enter the path to the sysmon-install.bat file on the domain folder.
![Action](https://github.com/clma91/Readinizer/blob/master/Wiki/Images/SysmonManual/action.PNG)

_(Optional)_ Enable the _Allow task to be run on demand_ to manually trigger the task on an computer. This makes testing easier.
![On demand](https://github.com/clma91/Readinizer/blob/master/Wiki/Images/SysmonManual/ondemand.PNG)
