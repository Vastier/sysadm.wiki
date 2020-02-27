
### Desabilite o serviço MapsBroker.
Win+R, services.msc, Enter, desabilite o serviço 'Downloaded Maps Manager'.
É usado para baixar Mapas (provavelmente do/para o Bing) e gera erro no Windows 2016 ou não inicia. (mesmo não sendo usado.)


### Desabilitar o OneSyncSvc
Win+R, regedit, enter, e edite as seguintes entradas:

`HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\OneSyncSvc `

`HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\OneSyncSvc_(random letters/numbers)`

E mude o valor de Start de 2 para 4.
Quando desabilitar o serviço ai OneSyncSvc, também desabilitará o outro ao reiniciar.
O serviço é usado pelo OneDrive e pela Conta da Microsoft para syncar.

### Desabilitar os serviços Xbox Live.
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