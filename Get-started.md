# Developer API – Getting Started with Plugins

This page explains how to create your own plugin for **AthenaBot** using the [Plugin Template](https://github.com/Zeroknights16/AthenaBot-PluginTemplate). The internal Developer API makes it easy to extend AthenaBot’s functionality without touching the core code.

---

## 1. Downloading the Plugin Template
1. Go to the [Plugin Template repository](https://github.com/Zeroknights16/AthenaBot-PluginTemplate).
2. Download the template files (`Code → Download ZIP` or via `git clone`).
3. Place the entire folder into your AthenaBot installation under:

```js
/plugins/
```

Your directory structure should look like this:

```js
AthenaBot/
├── backup/
├── configuration/
├── logs/
├── main/
├── node_modules/
├── plugins/
│   ├── MyFirstPlugin/
│   │   ├── main.js
│   │   ├── data/
│   │   └── src/
```


ㅤ
## 2. Understanding the template



### Main File
Below you can see the entry point of your plugin. This example was taken from the template itself. We'll be going step by step through the whole `main.js` file.


```js
const plugin = require('../../main/discord/core/plugins/plugin.js');
const testHandler = require('./src/handler/test.js');

module.exports = class test extends plugin {
	constructor(heart) {
		super(heart, { name: 'test', author: 'Zeroknights', version: '1.0.0', priority: 0, dependencies: ['core'], softDependencies: [], nodeDependencies: [], channels: [] });
	}

	async preLoad() {
		this.heart.core.console.log(this.heart.core.console.type.startup, 'The plugin is pre-loading now...');
		const helloConfig = new this.heart.core.discord.core.config.interface(
			this.heart,
			{ name: 'hello', plugin: this.getName() },
			{
				config: {
					bot_name: undefined,
					bot_id: undefined,
					bot: undefined,
					permissions: {
						test_command: undefined,
						info_command: undefined,
						ticket_inactivity_event: undefined,
					},
				}
			},
		);
		const loadHelloConfig = await this.heart.core.discord.core.config.manager.load(helloConfig);
		if (!loadHelloConfig) {
			this.setDisabled();
			this.heart.core.console.log(this.heart.core.console.type.error, `Disabling plugin ${this.getName()}...`);
			return;
		}
	}

	async load() {
		this.heart.core.console.log(this.heart.core.console.type.startup, 'The plugin is loading now...');
		this.heart.core.discord.core.handler.manager.register(new testHandler(this.heart));
	}
};
```

`(i)` The `heart` object is your access point to the Developer API (logging, configs, utils, etc.).

ㅤYouasf


---

✅ You’re now ready to build your own plugin!

---
