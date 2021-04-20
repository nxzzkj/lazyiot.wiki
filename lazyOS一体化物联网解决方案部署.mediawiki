目前整个解决方案采用vs2017进行编译，编译后的所有程序放置在系统目录下的Publish,在Publish目录下包含IOCenter和IOStation 两个文件夹。
IOCenter 是中心服务器的应用程序 IOStation 是采集站的应用程序，在该程序下包含三个exe可执行文件：IOManager.exe 采集站工程管理器,IOMonitor.exe负责采集站上的数据采集与转存，ScadaFlowDesign.exe是组态设计器。

服务器端部署：
 1 首先编译发布web端程序，发布工程中Scada.WebServer/UI/SCADA.Web,王者工程，将发布的文件拷贝到要部署的电脑或者是服务器上。
 2 在发布的电脑上安装iis7以上版本，.net4.5 版本，部署web工程
 3 打开部署电脑的web工程目录，在该目录下有ScadaCenterServer文件（如果没有请建立同名的文件夹），打开后将publish目录下的IOCenter文件里的所有文件拷贝到ScadaCenterServer文件夹内（全部拷贝）。
 4 设置ScadaCenterServer文件夹下的IOProject\IOCenterServer.station的权限，分配networkservices,eveny 权限给IOCenterServer.station文件。
 5 在谷歌或者360极速浏览器下输入对应的网址，打开网站，账号和密码:admin/123456 如果输入密码成功则表示web和服务器端程序部署成功，如果登录失败说明IOCenterServer.station文件没有设置权限
 6 执行ScadaCenterServer/ScadaCenterServer.exe 文件启动中心服务器 登录账号admin/密码123456
采集站部署：
 1 首先将Publish/IOStation整个文件夹拷贝到您要部署的服务器上，如果采集站服务器和中心服务器是同一台机器，则直接启动IOMonitor.exe可执行文件。
 2 执行IOManager.exe文件进行IO工程的管理和编辑工作，在这里可以建立通讯，IO 采集点，
 3 当IOManager工程都编辑成功并发布了，则进行组态设计，点击ScadaFlowDesign.exe 文件打开设计器
 4 采集站上的所有IP地址是您部署的服务器的IP地址，登录账号admin/密码123456。
 5 如果要部署多个采集站，则将Publish/IOStation 文件拷贝到对应的采集站服务器上，然后进行io工程编辑和io工程管理,同时发布IO采集站工程