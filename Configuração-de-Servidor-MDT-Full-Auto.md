## Instalação Inicial
Primeiramente instale o Windows Server e faça a configuração inicial e atualize o servidor via Windows update.
[(Nesse Link.)](https://github.com/Vastier/sysadm/wiki/Instala%C3%A7%C3%A3o-e-configura%C3%A7%C3%A3o-inicial-do-Windows-Server-2016)

O Windows server vem em inglês logo todos os comandos estarão em inglês.

(Por preferência pessoal o MDT não será integrado ao AD.)

Primeiramente precisamos instalar os Aplicativos que iremos usar: 

### MDT
Entre em [Microsoft Deployment Toolkit Documentation](https://docs.microsoft.com/en-us/configmgr/mdt/) e baixe o MDT e instale o mesmo com as configurações padrões.

### ADK
Entre em [Download Windows ADK](https://docs.microsoft.com/pt-br/windows-hardware/get-started/adk-install#winADK), baixe e instale os arquivos necessários (Windows ADK + Windows PE Add-on + WSIM Update no momento de escrita desse artigo), na tela de seleção do que instalar marque **Deployment Tools**, **Windows Preinstallation Environment (Windows PE)**, and **User State Migration Tool (USMT)** como na imagem.

![Install Windows ADK on the MDT server (Image Credit: Russell Smith)](https://www.petri.com/wp-content/uploads/sites/3/2016/11/Figure1-6.png)

### WDS
No Server Manager vá em **Manage** no canto superior direito, em seguida em **Add Roles and Features**,  **Next**, Escolha a opção **Role-based or feature-based installation**, dê **Next** na seleção de servidor, Selecione o **Windows Deployment Services** e clique em **Add Features** para instalar as dependências do mesmo, clique nos próximos **Next** até a última página, finalmente clique em **Install** e espere terminar.


## Configuração

### Criar Deployment Share no MDT

* Faça login no Windows Server com uma conta do domínio que tenha permissões de administrador local.

* Clique em **Iniciar** na Área de Trabalho e clique em **Deployment Workbench** (caso não esteja nos itens recentes está na pasta **Microsoft Deployment Toolkit**).

* No 













Fontes:

https://www.petri.com/deploy-windows-10-using-mdt-wds-part-1-create-mdt-deployment-share
https://www.petri.com/deploy-windows-10-using-mdt-wds-part-2-install-wds-boot-pxe-client
https://www.petri.com/deploy-windows-10-using-mdt-wds-part-3-deploy-windows-10-pxe-enabled-boot-client

https://docs.microsoft.com/en-us/configmgr/mdt/

https://docs.microsoft.com/en-us/configmgr/mdt/samples-guide#creating-a-highly-scalable-lti-deployment-infrastructure


