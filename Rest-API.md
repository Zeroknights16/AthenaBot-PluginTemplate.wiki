This page explains how to create and use custom HTTP API routes for your AthenaBot plugin.

# Rest API
## Running API Calls
```js
const result = await axios.get('https://<web_api_base_ip>/api/status', { headers: { 'Authorization': '<web_api_auth_key>' } });
```

Depending on the restrictions configured for each API route, the **IP address** of the incoming request may need to be whitelisted in your Web API configuration.

ㅤ

## Adding Custom API Routes
API routes allow your plugin to expose endpoints such as GET, POST, PUT, or DELETE that can be accessed via HTTP requests.

ㅤ
### 1. Setting up the Route File

* Create a new route file inside your plugin directory: ``/plugins/<plugin_name>/src/routes/``
* The file name can be anything, but it’s recommended to match the route name (e.g. hello.js).
> The Web API plugin must be enabled and running for routes to work. If the Web API plugin fails to load, is disabled, or if the plugin that owns the route gets disabled, the route will automatically become unavailable.

ㅤ
### 2. Configuration Options

* **name:** A unique identifier for the route.
* **path:** The endpoint path where the route will be accessible. Do **not include** `http://` or the `domain name`.
> `path: 'api/hello'` -> `http(s)://<your-domain>/api/hello`
* **type:** The HTTP method the route should respond to. Available types: `get`, `post`, `put`, `delete`
* **ip:** If enabled, all incoming requests must originate from a whitelisted IP address.
* **key:** If enabled, all incoming requests must include a valid authentication key in the request headers.

ㅤ
### 3. Handling Requests
Each route must implement an asynchronous `execute(req, res)` method. This method is called whenever a request hits the registered endpoint. You can access: 
* Request data via [req](https://expressjs.com/en/api.html#req)
* Response helpers via [res](https://expressjs.com/en/api.html#res)

Athena provides helper methods such as `this.generateSuccessResponse()` or `this.generateErrorResponse()` to ensure consistent API responses across plugins.

ㅤ
### 4. Example Route
The following example registers a **GET** endpoint at `/api/hello` and returns a simple JSON response.
```js
const routeManager = require('../../../web_api/src/route.js');

module.exports = class hello extends routeManager {
	constructor(heart) {
		super(heart, { name: 'hello', path: 'api/hello', type: 'get' }, { ip: false, key: false });
	}

	async execute(req, res) {
		res.status(200).send(this.generateSuccessResponse({ message: 'Hello world!' }));
	}
};
```