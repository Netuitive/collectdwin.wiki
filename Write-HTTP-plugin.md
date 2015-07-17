## Write HTTP plugin
The Write HTTP plugin is a rudimentary implementation of the collectd Write HTTP plugin. 
Metrics are posted to the target URL in the JSON format as described [here](https://collectd.org/wiki/index.php/Plugin:Write_HTTP).

## Configuration
```xml
<WriteHTTP Url="http://somewhere:port/etc"/>
```

Name |Description
----|------------
Url | Target HTTP url
