# Developer API – Getting Started with Plugins

This page explains how to create your own plugin for **AthenaBot** using the [Plugin Template](https://github.com/Zeroknights16/AthenaBot-PluginTemplate). The internal Developer API makes it easy to extend AthenaBot’s functionality without touching the core code.  

**WARNING:** Familiarity with `Node.js` and `discord.js` is **required to follow this documentation**!

---

## 1. Setting up your Editor
If you are using Visual Studio Code, you can enable typings for AthenaBot by creating a configuration file in the root directory. This will help you see available functions directly in your editor.

```json
{
    "compilerOptions": {
        "module": "ESNext",
        "moduleResolution": "Node",
        "target": "ES2020",
        "jsx": "react",
        "strictNullChecks": true,
        "strictFunctionTypes": true,
        "baseUrl": "./",
        "paths": {
            "*": ["types/*"],
        }
    },
    "exclude": [
        "node_modules",
        "**/node_modules/*"
    ]
}
```

ㅤ

We also use [Eslint](https://www.npmjs.com/package/eslint) to keep our codebase clean and consistent. If you want to follow the same style rules, create a file called `.eslintrc.json` in the root directory and paste the following:
```json
{
	"extends": ["eslint:recommended"],
	"env": {
		"node": true,
		"es6": true
	},
	"parserOptions": {
		"ecmaVersion": 2020
	},
	"rules": {
		"brace-style": ["error", "stroustrup", { "allowSingleLine": true }],
		"comma-dangle": ["error", "always-multiline"],
		"comma-spacing": "error",
		"comma-style": "error",
		"curly": ["error", "multi-line", "consistent"],
		"dot-location": ["error", "property"],
		"handle-callback-err": "off",
		"indent": ["error", "tab"],
		"max-nested-callbacks": ["error", { "max": 4 }],
		"max-statements-per-line": ["error", { "max": 2 }],
		"no-console": "off",
		"no-empty-function": "error",
		"no-floating-decimal": "error",
		"no-inline-comments": "off",
		"no-lonely-if": "error",
		"no-multi-spaces": "error",
		"no-multiple-empty-lines": ["error", { "max": 2, "maxEOF": 1, "maxBOF": 0 }],
		"no-shadow": ["error", { "allow": ["err", "resolve", "reject"] }],
		"no-trailing-spaces": ["error"],
		"no-var": "off",
		"object-curly-spacing": ["error", "always"],
		"prefer-const": "error",
		"quotes": ["error", "single"],
		"semi": ["error", "always"],
		"space-before-blocks": "error",
		"space-before-function-paren": ["error", {
			"anonymous": "never",
			"named": "never",
			"asyncArrow": "always"
		}],
		"space-in-parens": "error",
		"space-infix-ops": "error",
		"space-unary-ops": "error",
		"spaced-comment": "error",
		"yoda": "error"
	}
}
```

ㅤ

## 2. Downloading the Plugin Template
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
│   │   │   ├── configs/
│   │   │   └── dashboard/
│   │   └── src/
│   │       └── dashboard/
```

ㅤ
## 3. Understanding the Plugin Template
### Main File
Below you can see the entry point of your plugin. This example was taken from the template itself. We'll be going step by step through the whole `main.js` file.


```js
const plugin = require('../../main/discord/core/plugins/plugin.js');
const testHandler = require('./src/handler/test.js');

module.exports = class test extends plugin {
	constructor(heart) {
		super(heart, { name: 'test', author: 'Zeroknights', version: '1.0.0', requiredAthenaVersion: '2.2.0', priority: 0, dependencies: ['core'], softDependencies: [], nodeDependencies: [], channels: [], dashboard: { cannotDisable: false } });
	}

	async preLoad() {
		this.heart.core.console.log(this.heart.core.console.type.startup, 'The plugin is pre-loading now...');
		const helloConfig = new this.heart.core.discord.core.config.interface(
			this.heart,
			{ name: 'hello', plugin: this.getName(), dashboardConfigurable: true },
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
					dashboard_panels: undefined,
					alert_rules: undefined,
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

### Class Constructor
```js
super(heart, { name: 'test', author: 'Zeroknights', version: '1.0.0', requiredAthenaVersion: '2.2.0', priority: 0, dependencies: ['core'], softDependencies: [], nodeDependencies: [], channels: [], dashboard: { cannotDisable: false } });
```
* **Name:** Your plugin name. Make sure this is a unique plugin name.
* **Author:** Your username.
* **Version:** Your plugin version.
* **RequiredAthenaVersion:** Specifies the minimum AthenaBot version needed for the plugin. If the bot’s version does not meet this requirement, the plugin will be automatically disabled.
* **Priority:** The higher the number, the earlier your plugin will be loaded. This is useful if your plugin is a dependency of another plugin and needs to be loaded first. Be careful though, as incorrect usage can break the bot.
* **Dependencies:** List of plugin dependencies required for this plugin to run. All plugins depend on the core plugin. If one of the listed plugins is not added to the bot, this plugin will be skipped.
* **softDependencies:** List of optional plugin dependencies. These add extra features if the dependency is enabled. If the dependency is not found, nothing will happen.
* **nodeDependencies:** List of Node.js dependencies that will be installed before loading this plugin. Node dependencies are packages installed using ``npm install <package_name>``. Please make sure not to import this dependency at the top level within the main.js file otherwise your plugin will fail to load.
* **channels:** List of channels that your plugin interacts with. All channels listed here can be configured via Athena's `/setup` command. This system replaces manual channel configuration in your config files (e.g. for logs), similar to how it works in Athena. To register a new channel, add an object to the array like this:
```js
{ 'name': 'hello_world', 'description': 'Test Description' }
```
The channel ID set by the user can then be retrieved using: 
```js
const channelId = this.heart.core.database.config.getChannel('<your_channel_name>');
const channelId = this.heart.core.database.config.getChannel('hello_world')
```
This method returns ``null`` or an empty string (``''``) if no channel has been configured by the user.
* **dashboard.cannotDisable:** If set to ``true``, the plugin cannot be disabled at the dashboard.

ㅤ
### Config Constructor
If your plugin does not offer a config you can delete the following code snippet from your plugin template.
```js
const helloConfig = new this.heart.core.discord.core.config.interface(
1	this.heart,
2	{ name: 'hello', plugin: this.getName() },
3	{
4		config: {
5			bot_name: undefined,
6			bot_id: undefined,
7			bot: undefined,
8			permissions: {
9				test_command: undefined,
10				info_command: undefined,
11				ticket_inactivity_event: undefined,
12			},
13			dashboard_panels: undefined,
14			alert_rules: undefined,
15		}
16	},
17 );
const loadHelloConfig = await this.heart.core.discord.core.config.manager.load(helloConfig);
if (!loadHelloConfig) {
	this.setDisabled();
	this.heart.core.console.log(this.heart.core.console.type.error, `Disabling plugin ${this.getName()}...`);
	return;
}
```
* **Line 1:** Always keep the `heart` object for the config manager. (Leave this as it is)
* **Line 2:** ``name`` is the config name. In this example, your config is called ``hello``. The default config must be placed in the `/plugins/<plugin_name>/data/configs/` directory. The file name must follow this format: ``en-<config_name>.json5``. Example: ``en-hello.json5``. You can find the default config file in your plugin template.
* **Line 3-17:** This is the important part. It defines the structure of your plugin configuration file. Let's take a look at the default config in the plugin template.

``(!)`` **Important:** Your configuration file must start with a top-level ``config`` object.
```js
{
    // You can comment here,
    config: {
        // here
        bot_name: "Athena",
        // or here
        bot_id: "22354373457231251362",
        // and even here
        // 
        //
        //
        // or here :)
        bot: true,
        

        // Permission configuration. The following configuration works exactly like the
        // permission configuration in your permission config file. All permission levels
        // that are available over there can be used here.
        permissions: {
            test_command: 'everyone',
            info_command: 'member',
            ticket_inactivity_event: 'everyone',
        },

		dashboard_panels: [{
			name: 'Welcome',
			channel_id: '000000000000000000',
			enabled: true,
			tags: ['intro', 'rules']
		}],

		alert_rules: {
			raid_protection: [{
				role_id: '000000000000000000',
				threshold: 5,
				enabled: true,
				notes: ['Auto lock enabled']
			}]
		},
    }
}
```
ㅤ

This configuration structure is almost identical to the one you defined in your main.js file. The only differences are:
* Default values replace any previously `undefined` values.
* The default config includes comments for better readability.

ㅤ

When a new plugin version is loaded, AthenaBot automatically updates configuration files. Here’s how it works:
* Athena first loads the edited configuration file from the `/configuration` directory.
* It then compares the structure of this file with the configuration you defined in your `main.js`.
* If some entries (e.g., `config.permissions.test_command`) are missing but should exist according to the defined structure, Athena adds them to the file.
* If an update is triggered, comments in the config are refreshed as well.

ㅤ

What this means for your configuration file:
* Write your default configuration the way you think is best.
* Copy the entire config into your `main.js` file in the config object shown above.
* Remove all comments.
* Set any value that should be configurable to `undefined`.
* If a config option is an array, set it to `undefined` in `main.js` no matter how the inside of the array looks like.

``(!)`` **Important:** Objects inside arrays are **not automatically updated**.
```js
// Default config
example_1: ["236236236236", "32652362362376"],
example_2: [{
    "name": "Test",
    "id": "2653672472347"
}],

// In main.js
example_1: undefined,
example_2: undefined,
```

ㅤ
### Framework
AthenaBot provides a powerful framework that takes much of the heavy lifting off your shoulders. While this becomes highly beneficial once you get used to it, it can feel overwhelming at first. Don’t get discouraged if something doesn’t work right away, take a break and feel free to open a ticket in our Support Discord.

ㅤ

## 4. Well done!
You now understand how Athena’s basic plugin initialization works. Take a well deserved break! On the following pages, you’ll learn how to work with commands, events, schedules, handlers, and our custom API.

---