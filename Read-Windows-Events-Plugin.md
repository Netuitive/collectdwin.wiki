## Read Windows Events plugin 
This plugin reads from the windows event logs of the server.
It is specifically intended for use with the Write Netuitive plugin and other write plugins do not process the values it collects.

Events can be configured in the ReadWindowsEvents section of the configuration:

```xml
<ReadWindowsEvents>
  <Events>
    <Event Log="System" Provider="Service Control Manager" MaxLevel="WARN" />
    <Event Log="System" Provider="Service Control Manager" MaxLevel="INFO" FilterExp="^(?!The WMI)" />
    <Event Log="Application" Provider="" MaxLevel="WARN"/>
  </Events>
</ReadWindowsEvents>
```
 Any number of <Event> entries can be added.

Value | Description
------|-----------------
Log | (Required) The windows log (e.g., Application, System, Security)
Provider | (Required) The provider of the event (this is the source field in event viewer). Can be left blank for any provider.
MaxLevel | (Required) The maximum log level to collect. In ascending order these are CRITICAL, ERROR, WARN, INFO and DEBUG
FilterExp | (Optional) A regular expression applied to the log message. Messages that don't match are disregarded