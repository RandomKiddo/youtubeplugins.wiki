# Frequently Asked Questions

Frequently asked questions on this repository, its contents, and running / using the plugins

___

**Q: Why is a reload recommended after I join the world?**

Long Answer: <br>
*A lot of plugins require online player intents to function properly. Once the server starts, no players are online, meaning that no players are recognized by the plugin, meaning nothing will function. After all players have joined, reloading the plugin will scrap all the current data used when the server started, and allow the plugin to notice the new players online. Some plugins just need a reload or they don't function properly.*

Simple Answer: <br>
*Plugins need information on players, which it can't find when the server starts. The reload allows it to gain the data on the players online.*

___