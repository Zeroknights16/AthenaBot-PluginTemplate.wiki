This page explains how to create your own Mongodb models for your **AthenaBot plugin**.

---
## 1. Setting up the MongoDB Model File
1. Copy the model template
```js
const modelBuilder = require('../../../../main/core/database/modelBuilder.js');

module.exports = class testModel extends modelBuilder {
	constructor() {
		super('test', {
			version: Number,
			guildId: String,
			id: String,
		});
	}
};
```

2. Create a new model file within your `/plugins/<plugin_name>/src/models/` directory.
3. The name of the file must follow this format: `<model_name>.js`

### Parameters
* **<'test'>:** A unique identifier for the model. 
* **<'object'>:** This follows the same model definition approach you may already know from **Mongoose**. For more details, check out their [documentation](https://mongoosejs.com/docs/schematypes.html).

ㅤ

## 2. Importing Models
Add the following snippet to your code to import any MongoDB model. 
```js
const model = this.heart.core.database.getModel('<model_name>').getModel();
```

This returns a **Mongoose model instance**. With this instance, you can search, delete, insert, or modify datasets. For more details on working with models, check out the official [Mongoose documentation](https://mongoosejs.com/docs/models.html) or look for tutorials on YouTube.

```js
const model = this.heart.core.database.getModel('<model_name>').getModel();
const docs = await model.find(); // Fetch all docs
for (let i = 0; i < docs.length; i++) {
	const testDoc = docs[i];
	if (i % 2 == 0) continue;

	await testDoc.deleteOne(); // Delete the test doc
}
```