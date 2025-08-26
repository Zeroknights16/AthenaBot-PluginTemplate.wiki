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