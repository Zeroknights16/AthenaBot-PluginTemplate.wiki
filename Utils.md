This page explains how to work with the internal Utils API.

## Utils API
To fetch the util manager add the following snippet:
```js
const utils = this.heart.core.util.util;
```

### Functions

* ``.secureEval(string)`` -  Securely evaluate a string by removing non-numeric characters.