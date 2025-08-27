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

ㅤ


## 2. Event Response
It’s important to note that each event comes with its own parameters, which you’ll receive in the method header. A full list of available events and their return values can be found [here](https://gist.github.com/Iliannnn/f4985563833e2538b1b96a8cb89d72bb). Event handling works the same way as in **Discord.js**, with one exception: **interaction events**. We’ll take a closer look at those next.


### Interaction Events
To begin, let’s look at a code snippet from a command file that creates a button.
```js
const button = new ActionRowBuilder().addComponents(
	new ButtonBuilder()
		.setCustomId(`iynx:athenabot:testButton:${interaction.user.id}:${Date.now()}`)
		.setLabel('Send')
		.setEmoji(this.heart.core.discord.core.emoji.manager.getEmoji(22))
		.setStyle(ButtonStyle.Primary));
interaction.reply({ content: 'Hello World!', components: [button] });
```
The corresponding event file.
```js
const event = require('../../../../main/discord/core/events/event.js');
const { Events, MessageFlags } = require('discord.js');

module.exports = class testButton extends event {
	constructor(heart) {
		super(heart, { name: 'testButton', event: { discord: Events.InteractionCreate, bypassManager: false, dm: false, bypassRestrictions: true, permissionLevel: null } });
	}

	async execute(interaction, interactionId, langConfig) {
		try {
			interaction.reply({ content: 'You just pressed a button.' });
		}
		catch (err) {
			this.heart.core.console.log(this.heart.core.console.type.error, `An issue occured while executing event ${this.getName()}`);
			new this.heart.core.error.interface(this.heart, err);
			interaction.reply({ embeds: [this.heart.core.util.discord.generateErrorEmbed(langConfig.lang.unexpected_function_error.replace(/%function%/g, `${this.getName()}`))], flags: MessageFlags.Ephemeral });
		}
	}
};
```
Component interaction IDs (also referred to as *labels* in `discord.js`) are the unique identifiers for component interactions. They allow Athena to determine, during background checks, which event file should be executed and which configuration options should be applied. It’s important that labels follow this format: `iynx:athenabot:<interaction_name>:<additional_data>`. `<interaction_name>` must match the **event name you defined**, **not** the `discord.js` event name.  

As you may have noticed, the `Discord.interactionCreate` event includes an additional parameter that `discord.js` does not provide: **`interactionId`**. This parameter represents the interaction label, returned as an array. For example: `['iynx', 'athenabot', 'testButton', '<executor_id>', '<data>']`. This is a convenient way to store minor temporary data within Discord. In our example, the button always stores the ID of the user who created the interaction.  

Want to restrict button access so only the user who ran the command can use it? Just add a simple check to your event file:  
```js
if (interaction.user.id !== interactionId[3]) return interaction.reply({ content: 'No Access' });
```
Athena makes extensive use of this feature. For instance, if you’re building a leaderboard, you can store the current page number inside interactionId, and so on.

ㅤ

## 3. Additional Information

`(!)` Athena provides a **custom error logging system** that is deeply integrated into the framework. It features automatic error reporting, file logging, and detailed error messages. To keep this system working correctly, **do not throw errors directly** (e.g., `throw new Error`). Instead, always catch errors and handle them using Athena’s error interface.

**Example:**
```js
try {
    // Your code here
}
catch (err) {
    this.heart.core.console.log(this.heart.core.console.type.error, `An issue occurred while executing command ${this.getName()}`);
    new this.heart.core.error.interface(this.heart, err);

    // Optional interaction response (not always necessary)
    interaction.reply({ embeds: [this.heart.core.util.discord.generateErrorEmbed(langConfig.lang.unexpected_function_error.replace(/%command%/g, `/${interaction.commandName}`))], flags: MessageFlags.Ephemeral });
}
```

`(!)` Athena provides custom embed builders for sending **warnings**, **errors**, and **success messages**. It is recommended to use these builders to maintain consistency across your plugin. Check the [documentation](https://github.com/Zeroknights16/AthenaBot-PluginTemplate/wiki/Internal-API) to learn how to use them effectively.