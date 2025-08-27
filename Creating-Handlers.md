This page explains how to create your own handlers for your **AthenaBot plugin**.

---
## 1. Setting up the Handler File
1. Copy the handler template
```js
const handler = require('../../../../main/discord/core/handler/handler.js');

module.exports = class testHandler extends handler {
	constructor(heart) {
		super(heart, 'test');
		this.api = ''
	}

	setAPI(url) {
		if (!url) return false;

		this.api = url;
		return true;
	}

	getAPI() {
		if (!url) return null;
		return this.api;
	}
};
```

2. Create a new handler file within your `/plugins/<plugin_name>/src/handler/` directory.
3. The name of the file must follow this format: `<handler_name>.js`
4. At the `load()` function of your plugin's `main.js` file you must register the handler.
```js
load() {
	const testHandler = require('./src/handler/<handler_name>.js');
	this.heart.core.discord.core.handler.manager.register(new testHandler(this.heart));

	/* Your code */
}
```

### Parameters
* **<'test'>**: A unique identifier for the handler.

ㅤ


## 2. Working with Handlers