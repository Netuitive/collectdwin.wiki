By default the agent does not use a proxy. 

**To determine if you have a proxy enabled:**
1. Open Internet Explorer
2. Select Internet Options > Connections > LAN Settings
3. If any of "Automatically detect settings", "Use automatic configuration script" or "Use a proxy server for your LAN" are checked then you may need to configure proxy settings to enable data posted by the agent off your server:

* Add the following to the end of the CollectdWinService.exe.config configuration file after the <startup> section and before the closing </configuration> tag:
<system.net>
  <defaultProxy enabled="true" useDefaultCredentials="true">

  </defaultProxy>
</system.net>

* within the <defaultProxy> element, add one of the options below

** Automatically detect settings **
If Automatically detect settings is checked, add the following to the end of the CollectdWinService.exe.config configuration file after the <startup> section and before the closing </configuration> tag:

<system.net>
  <defaultProxy enabled="true" useDefaultCredentials="true">
    <proxy autoDetect="true" />
  </defaultProxy>
</system.net>

** Use automatic configuration script **
If Use automatic configuration script is checked, add the following to the end of the CollectdWinService.exe.config configuration file after the <startup> section and before the closing </configuration> tag:

<system.net>
  <defaultProxy enabled="true" useDefaultCredentials="true">
    <proxy  scriptLocation="SCRIPT_URI" />
  </defaultProxy>
</system.net>

Where SCRIPT_URI is the content of the Address text box in the LAN Settings dialog box. 

** Use a proxy server for your LAN **
IF Use a proxy server for your LAN is checked, then the proxy is manually configured. Add the following to the end of the CollectdWinService.exe.config configuration file after the <startup> section and before the closing </configuration> tag:

<system.net>
  <defaultProxy enabled="true" useDefaultCredentials="true">
    <proxy  scriptLocation="SCRIPT_URI" />
  </defaultProxy>
</system.net>
<proxy 
  autoDetect="true|false|unspecified"    bypassonlocal="true|false|unspecified"   proxyaddress="uriString"  scriptLocation="uriString"   usesystemdefault="true|false|unspecified " />