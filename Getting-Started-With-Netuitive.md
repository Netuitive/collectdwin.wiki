## Setup
 
1. Go to [releases](../releases) and download the latest version of the MSI for your environment
2. Execute the MSI installer. This will create a CollectdWin service.
3. Using a text editor open the configuration file found in one of these folders (depending on whether the 64bit or x86 version is installed):
    * C:\Program Files\CollectdWin\CollectdWinService.exe.config (64 bit)
    * C:\Program Files (x86)\CollectdWin\CollectdWinService.exe.config (32 bit)

4. Find the 'WriteNetuitive' configuration line
      
         <WriteNetuitive Url="https://api.app.netuitive.com/ingest/{apikey}" />

5. Replace {apikey} with the API key with your key generated in Netuitive.
6. If you have a web proxy you may need to configure the agent to use it - see [Proxy Configuration](Proxy-Configuration)
7. Restart the CollectdWin service for changes to take effect. After a few minutes you should see metrics arriving in Netuitive. 

## Next steps
The default metrics sent to Netuitive are listed [here](Windows-Performance-Default-Counters).
To learn more about adding more system counters or metrics for other applications see [Windows Performance Counters](Windows-Performance-Counter-plugin).
To send additional server information as element attributes see [Windows Attributes](Windows-Attributes-plugin)

Troubleshooting tips can be found [here](Home#troubleshooting).

