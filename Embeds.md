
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

ㅤ

### Warning Embeds
Warning embeds are the correct way to inform the command or interaction executor that they cannot proceed. Typical use cases include:  
- The user does not have permission to use a panel.  
- The command can only be executed in ticket channels.  
- Any other situation where the command cannot be executed.   
ㅤ

To generate an warning embed, use the following snippet:  
```js
const warnEmbed = this.heart.core.util.discord.generateWarnEmbed(`${userMention(interaction.user.id)}, this command can only be run in tickets!`);
interaction.reply({ embeds: [warnEmbed] });
````

The function `.generateWarnEmbed()` returns an [EmbedBuilder](https://discord.js.org/docs/packages/builders/main/EmbedBuilder:Class) instance.
The text you pass in will be included as the **description** of the warning embed preset.

ㅤ

### Other Embeds
Not every message should be an error or warning. This embed type is used for general information, notifications, or any other messages that don’t fall under the **Error** or **Warning** categories. Let's take a look at the following snippet: 
```js
const embedConfiguration = {
     // Embed JSON representation
     title: "Test",
     description: "Hello World, I'm testing my first placeholder here %test%. The command was executed by %userId%",
     color: "red", // html color codes work as well

     // Custom options
     defaultFooter: true,
     defaultTimestamp: true,
     guildIcon: true,
     userIcon: true, // Only use one of these
}

const placeholders = {
     'test': 'Placeholder 1',
     'userId': interaction.user.id,
}
const embed = this.heart.core.util.discord.resolveEmbed(embedConfiguration, placeholders, interaction.guild, interaction.member);
interaction.reply({ embeds: [embed] });
```

The **embed configuration** is the most important part. It follows the official **Embed JSON representation** that you’re already familiar with.  This works just like the configuration in our `language` file. If you need help understanding the JSON representation, you can use an online embed builder like this one [here](https://embed.dan.onl/).  

Athena provides **four additional custom fields** to extend the embed functionality:
* ``defaultFooter:`` If set to true, the time when the embed is generated will be set as timestamp
* ``defaultFooter:`` If set to true, the default footer text from your common.json config will be used, e.g. ``Iynx Discord Bot``
* ``guildIcon:`` If set to true & the guild instance is provided to the ``.resolveEmbed()`` function, the guild icon will be displayed in the embed's thumbnail.
* ``userIcon:`` If set to true & the user instance is provided to the ``.resolveEmbed()`` function, the user's avatar will be displayed in the embed's thumbnail.

ㅤ  
But that’s not all! As you can see in the snippet above, the **second parameter** of our function is for **placeholders**. This parameter is an object (it can also be an empty object if no placeholders are needed) with the following structure: ``<placeholder_name>: <placeholder_value>``. 
Placeholders can be used in your embed by writing `%placeholder_name%` in any of its fields (title, descriptions, image link, ...). This is extremely useful if you want to make your messages configurable via your configuration file. There are no limits to the number of placeholders you can setup and use.  

Athena also provides additional **default placeholders** that work in every embed that are rendered using `.resolveEmbed()`:
* `%custom_emoji_<number>%` - A list of custom emojis. These can be found at the Discord Developer portal
* `%user%` - Username
* `%user_display%` - Displayname
* `%user_id%` - User ID
* `%user_mention%` - User mention
* `%user_icon%` - User avatar
* `%user_created%` - User creation date
* `%user_created_formatted%` - User creation date formatted
* `%user_joined%` - User join date
* `%user_joined_formatted%` - User join date formatted
* `%guild%` - Guild name
* `%guild_id%` - Guild ID
* `%guild_icon%` - Guild icon
* `%random_int_<max_number>%` - Random integer
* `%random_string_<length>%` - Random string
* `%current_date%` - Current date ('YYYY-MM-DD)
* `%current_time%` - Current time formatted, (HH:mm)
* `%current_time_seconds%` - Current time formatted, (HH:mm:ss)
* `%current_datetime%` - Current date and time formatted, (YYYY-MM-DD HH:mm)
* `%current_iso%` - Current date in ISO format (2025-06-02T00:00:00Z)

``(!)`` All `%user_...%` placeholders only work if a **user instance** is provided to the `.resolveEmbed()` function. The same applies for `%guild_...%` placeholders and a **guild instance**. If a user or guild is not available set these to `null`. Be aware that the associated placeholders will not be replaced in this case.