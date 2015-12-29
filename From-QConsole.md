This code is equivalent to /initialize.xqy endpoint.  
How to initialize XQuerrail application from QConsole execute:  


```xquery
xquery version "1.0-ml";
import module namespace app = "http://xquerrail.com/application" at "/main/node_modules/xquerrail2.framework/dist/_framework/application.xqy";
import module namespace config = "http://xquerrail.com/config" at "/main/node_modules/xquerrail2.framework/dist/_framework/config.xqy";
declare variable $APP := ();
config:refresh-app-cache($APP)

```