This page explains how to work with the **internal Plugin API**.

## Plugin API

### Dependencies
When integrating with other plugins and their handlers, you should first verify that the plugin is loaded. If the plugin is not loaded, attempting to fetch its handler will return `null`.  You can check if a plugin is loaded with the following code:  

```js
const isLoaded = this.core.discord.core.plugin.manager.isLoaded('<pluginName>');
````

This returns: 
* `true` → if the plugin is loaded and available.
* `false` → if the plugin is not loaded.
