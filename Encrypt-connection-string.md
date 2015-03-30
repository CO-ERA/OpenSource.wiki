Prerequisite: Create a self signed certificate using cmd shell commands.

1. Dowload PKCS12 Protected Configuration Provider
2. Add reference to PKCS12; set Copy Local = true
3. Add Custom provider to web.config, and set value for thumbprint  = ssl certificate thumbprint
4. Open Developer Command Prompt for VS2013
5. Navigate to web.cofig folder
6. Execute aspnet_regiis -pef "connectionStrings" "." -prov "CustomProvider"
7. Move the connectionstrings to final web.<env>.config and add xdt:Transform="Replace"


Resources:

Further reading:
[SQL Azure security guidelines](https://msdn.microsoft.com/en-us/library/azure/ff394108.aspx)
[Encrypt connection string with PKCS12 Custom Protected Configuration Provider](http://social.technet.microsoft.com/wiki/contents/articles/2951.windows-azure-sql-database-connection-security.aspx#comment-4847)