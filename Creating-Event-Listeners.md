This page explains how to create your own event listeners for your **AthenaBot plugin**.

---

## 1. Setting up the Event File
1. Copy the event template
```js
const event = require('../../../../main/discord/core/events/event.js');
const { Events } = require('discord.js');

module.exports = class startUp extends event {
	constructor(heart) {
		super(heart, { name: 'startUp', event: { discord: Events.ClientReady, bypassManager: false, dm: false, bypassRestrictions: true, permissionLevel: null } });
	}

	execute(client) {
		this.heart.core.console.log(this.heart.core.console.type.log, 'The bot is ready now :)');
	}
};
```

2. Create a new event file within your `/plugins/<plugin_name>/src/events/` directory.
3. The name of the file must follow this format: `<event_name>.js`. Please note that in this case, the event name does not match the Discord event. Try to find a unique event name.

### Parameters
* **name:** A unique identifier for the event. 
* **discord:** The corresponding `discord.js` event name. `(!)` Make sure that `name` is **not** the same as the Discord event name.  
* **bypassManager:** Avoid setting this to `true` unless you are certain of the consequences.
* **dm:** Applicable only for `Discord.interactionCreate` events. Determines whether the interaction should also fire in DMs. If set to `true`, the command will bypass permission restrictions and runs on a different cooldown handler. 
* **bypassRestrictions:** Must be kept as `true`.
* **permissionLevel:** Applicable only for `Discord.interactionCreate` events. The required permission level to execute the button/modal/component interaction. Works the same way as the permission configuration. Set to `null` to allow everyone to execute this component interaction. If an invalid permission level is provided, Athena will automatically restrict access. It’s recommended to make this configurable in your plugin’s configuration file, similar to Athena’s permission system.