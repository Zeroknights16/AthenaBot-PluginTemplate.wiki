
This page explains how to work with the internal **Embed API**.

## Embed API
Embeds are a beautiful way to enhance your plugin with clean and professional-looking message designs. Athena’s API provides **three custom pre-built embed types**, which we’ll go through step by step.

ㅤ

### Error Embeds
Error embeds are primarily used inside `try-catch` blocks. You may have already seen them in earlier examples throughout this guide. To generate an error embed, use the following snippet:  

```js
const errorEmbed = this.heart.core.util.discord.generateErrorEmbed(`${userMention(interaction.user.id)}, something went wrong!`);

interaction.reply({ embeds: [errorEmbed] });
````

The function `.generateErrorEmbed()` returns an [EmbedBuilder](https://discord.js.org/docs/packages/builders/main/EmbedBuilder:Class) instance.
The text you pass in will be included as the **description** of the error embed preset.
