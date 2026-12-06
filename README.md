# gc-opencommand-plugin-astaps-fix


This repo fix AstaPS 7.2 `gc-opencommand-plugin` issue:

```shell
java.lang.AbstractMethodError: Receiver class com.github.jie65535.opencommand.OpenCommandHandler does not define or inherit an implementation of the resolved method 'abstract void applyRoutes(io.javalin.config.RoutesConfig)' of interface emu.grasscutter.server.http.Router.
	at emu.grasscutter.server.http.HttpServer.addRouter(HttpServer.java:128)
	at emu.grasscutter.plugin.api.ServerHelper.addRouter(ServerHelper.java:108)
	at com.github.jie65535.opencommand.OpenCommandPlugin.onEnable(OpenCommandPlugin.java:87)
	at emu.grasscutter.plugin.PluginManager.lambda$enablePlugins$2(PluginManager.java:233)
	at java.base/java.util.LinkedHashMap.forEach(Unknown Source)
	at emu.grasscutter.plugin.PluginManager.enablePlugins(PluginManager.java:230)
	at emu.grasscutter.Grasscutter.main(Grasscutter.java:236)
```
Original Plugin: [gc-opencommand-plugin](https://github.com/jie65535/gc-opencommand-plugin)

