## Getting started with Netuitive
 
1. Go to [releases](../releases) and download the latest version of the MSI for your environment
2. Execute the MSI installer. This will create a CollectdWin service.
3. Using a text editor open the configuration file found in one of these folders (depending on whether the 64bit or x86 version is installed):
    * C:\Program Files\CollectdWin\CollectdWinService.exe.config (64 bit)
    * C:\Program Files (x86)\CollectdWin\CollectdWinService.exe.config (32 bit)

4. Find the 'WriteNetuitive' configuration line
      
         <WriteNetuitive Url="https://api.app.netuitive.com/ingest/{apikey}" />

5. Replace {apikey} with the API key with your key generated in Netuitive.
6. Restart the CollectdWin service for changes to take effect. After a few minutes you should see metrics arriving in Netuitive. 

## Next steps
The default 





All the configuration elements for CollectdWin should be within CollectdWinConfig section

### General settings

<GeneralSettings Interval="30" Timeout="120" StoreRates="false" Hostname=""/>

| Name  | Required? | Default | Description  | 
|---|---|---|---|
| Interval | Yes | 60 | Metric collection frequency (seconds)  |
| Hostname | No | Blank | Leave blank to use machine name |
| StoreRates | Yes | False | If True, COUNTER, DERIVE and ABSOLUTE values sources are converted to GAUGE values)|
| Timeout | Yes | 120 | If StoreRates is True, metrics that are not updated within this period are removed from the internal cache |

### Plugins

Enable the plugins you want in the PluginRegistry section. Be sure also to disable the ones you don't want.
See [Plugins](Plugins) 
 

## Troubleshooting
Logs are written to C:\ProgramData\CollectdWin\CollectdWin.log by default.
Errors are written to the Event Log.
You can adjust the log file level by editing this line near the end of the configuration file:
     
      <logger name="*" writeTo="default" minlevel="[Trace/DebugInfo/Warn/Error/Fatal]" />
