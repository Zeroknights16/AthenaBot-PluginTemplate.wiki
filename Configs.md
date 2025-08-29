This page explains how to work with the internal **Config API**.

## Config API
This is one of the simplest parts of the documentation. There isn’t much you need to do with configs directly, but here’s how to import one:  

```js
// Plugin Configs
const config = this.heart.core.discord.core.config.manager.get('<config_name>').get();

// Common Config
const commonConfig = this.heart.core.config.common.get()
````

This will return:

* `null` → if the config could not be found.
* `config_json` → if the config was found.