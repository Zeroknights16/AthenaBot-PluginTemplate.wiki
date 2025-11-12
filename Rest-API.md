This page explains how to work with the Rest API.

## Rest API
### Running API Calls
```js
const result = await axios.get('https://<web_api_base_ip>/api/status', { headers: { 'Authorization': '<web_api_auth_key>' } });
```

Depending on the restrictions configured for each API route, the **IP address** of the incoming request may need to be whitelisted in your Web API configuration.

ㅤ

### Adding Custom API Routes
Consider the following file as your custom API route you want to register. Make sure to import the routeManager correctly, it is located at: ``./plugins/web_api/src/route.js`` Depending on your plugin structure, you may need to adjust the import path.

```js
const routeManager = require('../route.js');

module.exports = class status extends routeManager {
    constructor(heart) {
        // If IP is set to true, all incoming requests must be sent from a whitelisted ip.
        // If key is set o true, all incoming reuqests must include the auth key in their headers.
        super(heart, { name: 'status', path: 'status', type: 'get' }, { ip: false, key: false });
    }

    async execute(req, res) {
        try {
            const auth = this.auth(req, this.heart.core.discord.core.config.manager.get('web_api').get());
            if (auth) return res.status(auth.status_code).send(auth);

            res.status(200).send(this.generateSuccessResponse({ status: 'online' }));
        }
        catch (err) {
            this.heart.core.console.log(this.heart.core.console.type.error, `An error occurred while managing api request at route ${req.route.path}`);
            new this.heart.core.error.interface(this.heart, err);
            res.sendStatus(500);
        }
    }
};
```

To register this file, add the following snippet to the ``load()`` function of your plugin in ``main.js``:
```js
const webApi = this.core.discord.core.plugin.manager.get('web_api');
webApi.registerRoute(new routeClass(this.heart));
```

And you are ready to accept incoming requests!