This page explains how to work with the internal **Emoji API**.

## Emoji API
Athena provides a large set of custom emojis that you can use in your plugins. A complete list of these emojis can be found in the [Discord Developer Portal](https://discord.com/developers/applications).

All custom emojis are available in embeds rendered with `.resolveEmbed()`. You can use them with the following placeholder format: ``%custom_emoji_<number>%``. The `<number>` corresponds to the emoji ID shown in the Discord Developer Portal.

If you want to use an emoji outside of embeds (e.g., in **buttons** or **messages**), you can retrieve the full emoji and use it directly, like this:  
```js
const emoji = this.heart.core.discord.core.emoji.manager.getEmoji('<emoji_number>');

// Example
const testEmoji = this.heart.core.discord.core.emoji.manager.getEmoji(10);
interaction.reply({ content: `${testEmoji}, Hey there!` });
```