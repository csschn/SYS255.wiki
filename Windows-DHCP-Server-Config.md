* Add DHCP Server and DHCP server tools roles and features to windows server
* Add remote management tools to ad server
* Configure server by using commands:
> * Install-WindowsFeature DHCP -IncludeManagementTools
> * dism.exe /Online /enable-feature /featurename:DHCPServer
> * open ports 68 and 67 in firewall
* Can create scope from ad through DNS manager

