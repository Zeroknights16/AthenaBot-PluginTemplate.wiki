This page explains how to create your own commands for your **AthenaBot plugin**.

---
## 1. Setting up the Command File
1. Copy the command template
```js
const { SlashCommandBuilder, MessageFlags } = require('discord.js');
const command = require('../../../../main/discord/core/commands/command.js');


module.exports = class test extends command {
	constructor(heart) {
		const helloConfig = heart.core.discord.core.config.manager.get('hello').get();

		super(heart, {
			name: 'test',
			data: new SlashCommandBuilder()
				.setName('test')
				.setDescription('Test command')
				.addStringOption(option => option.setName('name').setDescription('Name').setAutocomplete(true).setRequired(true)),
			contextMenu: false,
			global: true,
			category: 'general',
			bypass: true,
			permissionLevel: helloConfig.config.permissions.test_command,
		});
	}

	async execute(interaction, langConfig) {
		try {
			const name = interaction.options.getString('name');
			interaction.reply({ content: `Hello World, ${name}!`, flags: MessageFlags.Ephemeral });
		}
		catch (err) {
			this.heart.core.console.log(this.heart.core.console.type.error, `An issue occured while executing command ${this.getName()}`);
			new this.heart.core.error.interface(this.heart, err);
			interaction.reply({ embeds: [this.heart.core.util.discord.generateErrorEmbed(langConfig.lang.unexpected_command_error.replace(/%command%/g, `/${interaction.commandName}`))], flags: MessageFlags.Ephemeral });
		}
	}

	async autocomplete(interaction) {
		try {
			await interaction.respond([{ name: 'Test', value: 'test' })]));
		}
		catch (err) {
			this.heart.core.console.log(this.heart.core.console.type.error, `An issue occurred while executing autocomplete event ${this.getName()}`);
			new this.heart.core.error.interface(this.heart, err);
		}
	}
};
```

2. Create a new command file within your `/plugins/<plugin_name>/src/commands/` directory.
3. The name of the file must follow this format: `<command_name>.js`

### Parameters
* **name:** The name of the command
* **data:** A [Discord slash command builder](https://discordjs.guide/slash-commands/parsing-options.html#parsing-options) object
* **contextMenu:** Set to `true` if this command is a context menu command; otherwise, `false`.
* **global:** Should be kept as `true`.
* **category:** Help category for the command. Keep this as `general`.
* **bypass:** Must be kept as `true`.
* **permissionLevel:** The required permission level to execute the command. Works the same way as the permission configuration. Set to `null` to allow everyone to execute this command. If an invalid permission level is provided, Athena will automatically restrict access. It’s recommended to make this configurable in your plugin’s configuration file, similar to Athena’s permission system.

ㅤ

## 2. Command Response

There are two types of interactions you may need to handle in your command file:  
* **Autocomplete interaction** – only if you have an autocomplete parameter enabled  
* **Default command interaction**

### Command Interaction
This is the standard interaction from discord.js. You can [respond](https://discordjs.guide/slash-commands/response-methods.html#command-response-methods) and handle the interaction however you like.

### Autocomplete Interaction
This is also the standard discord.js interaction. You can [respond](https://discordjs.guide/slash-commands/autocomplete.html#sending-results) and handle it however you like.  

If your command has multiple autocomplete parameters enabled, check out [this guide](https://discordjs.guide/slash-commands/autocomplete.html#handling-multiple-autocomplete-options) for handling multiple options in a single command file.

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
    interaction.reply({ embeds: [this.heart.core.util.discord.generateErrorEmbed(langConfig.lang.unexpected_command_error.replace(/%command%/g, `/${interaction.commandName}`))], flags: MessageFlags.Ephemeral });
}
```

`(!)` Athena provides custom embed builders for sending **warnings**, **errors**, and **success messages**. It is recommended to use these builders to maintain consistency across your plugin. Check the [documentation](https://github.com/Zeroknights16/AthenaBot-PluginTemplate/wiki/Internal-API) to learn how to use them effectively.