This page explains how to work with the Rest API.

## Rest API
### Running API Calls
```js
const result = await axios.get('https://<web_api_base_ip>/api/status', { headers: { 'Authorization': '<web_api_auth_key>' } });
```

Depending on the restrictions configured for each API route, the **IP address** of the incoming request may need to be whitelisted in your Web API configuration.

ㅤ

### Adding Custom API Routes