This page explains how to work with the internal Utils API. It covers the most important utility functions.

## Utils API
To fetch the util manager add the following snippet:
```js
const utils = this.heart.core.util.util;
```

### Functions

* ``.secureEval(string)`` -  Securely evaluate a string by removing non-numeric characters.  
-> **returns:** The evaluated string
```js
const equation = parseInt(eval(this.heart.core.util.util.secureEval('1 * 2 + 5')));
```

ㅤ
* ``.ms(string)`` -  Convert a time string to milliseconds. Format: 12h 2m 15s 262ms   
-> **returns:** The time in milliseconds.
```js
// Returns 126000
const time = this.heart.core.util.util.ms('2m 6s'); 
```

ㅤ
* ``.ms(number)`` -  Convert a milliseconds to a time string.   
-> **returns:** The time as time string (12h 2m 15s 262ms).
```js
// Returns 1m
const time = this.heart.core.util.util.ms(60000); 
```

ㅤ
* ``.resolveTime(string)`` -   Resolve a time string to milliseconds. Format: All you can think of including the one above  
-> **returns:** The time in milliseconds.
```js
const time = this.heart.core.util.util.resolveTime('1,5h'); 
```

ㅤ
* ``await .sleep(number)`` -  Sleep for a specified amount of time in milliseconds.  
-> **returns:** A promise that resolves after the sleep time.
```js
// Stops here for 4 seconds before continuing with your code
await this.heart.core.util.util.sleep(4000);
```

ㅤ
* ``.getRandomElement(array)`` -  Get a random element from an array.  
-> **returns:** The random element.
```js
const random = this.heart.core.util.util.getRandomElement([1, 2, 3, 4]);
```

ㅤ
* ``.upperCase(string)`` -  Convert the first letter of a string to uppercase.  
-> **returns:** The modified string.
```js
// Returns 'Hello'
const random = this.heart.core.util.util.upperCase('hello');
```

ㅤ
* ``.generateRandom(number, number, array)`` -  Generate a random string.  
-> **returns:** The random string.
```js
// First number: Minimun length
// Second number: Maximum length
// Array: Available characters to generate the random string with
const id = this.heart.core.util.util.generateRandom(7, 10, ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']);
```

ㅤ
* ``.isNumber(string)`` -  Check if a string is a number.  
-> **returns:** `True` if the string is a number, `false` otherwise.
```js
// Returns true
const isNumber = this.heart.core.util.util.isNumber('2165236727247347835835845845');
```

ㅤ
* ``.isEquation(string)`` -  Check if a string is an equation.  
-> **returns:** `True` if the string is an equation, `false` otherwise.
```js
// Returns false
const isEquation = this.heart.core.util.util.isNumber('2 * 326 * 23623 + d + 326 - 23');
```

ㅤ
* ``.validateHex(string)`` -  Validate a hex color code.  
-> **returns:** `True` if the hex color code is valid, `false` otherwise.
```js
// Returns true
const isHex = this.heart.core.util.util.validateHex('#783224');
```

ㅤ
* ``.isPicture(string)`` -  Check if a file is a picture based on its extension.  
-> **returns:** `True` if the file is a picture, `false` otherwise.
```js
const isPicture = this.heart.core.util.util.isPicture(attachment.name);
```

ㅤ
* ``.validateURL(string)`` -  Validate a URL.  
-> **returns:** `True` if the URL is valid, `false` otherwise.
```js
// Returns true
const isURL = this.heart.core.util.util.validateURL('https://discord.gg/');
```