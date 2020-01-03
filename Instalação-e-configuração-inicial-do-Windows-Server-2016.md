
### Disable MapsBroker Service
In services.msc disable the Downloaded Maps Manager service.
It's used do download Maps (probably for/from bing) and it gives an error on Windows 2016 or not starting. (even though it's not used.)


### Disable OneSyncSvc
In regedit edit the following entries:

`HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\OneSyncSvc 
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\OneSyncSvc_(random letters/numbers)`

And set the Start value from 2 to 4.
When you disable the parent service OneSyncSvc, it will also disable the other on reboot.
The service is used by OneDrive and by Microsoft Accout for syncing.

### Disable Xbox Live Services
"Microsoft recommends that customers disable the following services and their respective scheduled tasks on Windows Server 2016 with Desktop Experience:
Services:
Xbox Live Auth Manager
Xbox Live Game Save
Scheduled tasks:
\Microsoft\XblGameSave\XblGameSaveTask
\Microsoft\XblGameSave\XblGameSaveTaskLogon"


### If you want to know more about this:

[Guidelines for disabling System Services in Windows Server](https://github.com/MicrosoftDocs/windowsserverdocs/blob/master/WindowsServerDocs/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server.md)

[Guidance on disabling system services on Windows Server 2016 with Desktop Experience](https://docs.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server#)