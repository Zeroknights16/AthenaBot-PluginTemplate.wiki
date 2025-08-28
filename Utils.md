This page explains how to work with the internal Utils API.

## Utils API
To fetch the util manager add the following snippet:
```js
const utils = this.heart.core.util.util;
```

### Functions

* ``.secureEval(string)`` -  Securely evaluate a string by removing non-numeric characters.  
-> **returns:** The evaluated string

* ``.ms(string)`` -  Convert a time string to milliseconds. Format: 12h 2m 15s 262ms   
-> **returns:** The time in milliseconds.

* ``.ms(number)`` -  Convert a milliseconds to a time string.   
-> **returns:** The time as time string (12h 2m 15s 262ms).

* ``.resolveTime(string)`` -   Resolve a time string to milliseconds. Format: All you can think of including the one above  
-> **returns:** The time in milliseconds.

* ``await .sleep(number)`` -  Sleep for a specified amount of time in milliseconds.  
-> **returns:** A promise that resolves after the sleep time.

* ``.getRandomElement(array)`` -  Get a random element from an array.  
-> **returns:** The random element.

* ``.upperCase(string)`` -  Convert the first letter of a string to uppercase.  
-> **returns:** The modified string.

* ``.generateRandom(number, number, array)`` -  Generate a random string.  
-> **returns:** The random string.

* ``.isNumber(string)`` -  Check if a string is a number.  
-> **returns:** `True` if the string is a number, `false` otherwise.

* ``.isEquation(string)`` -  Check if a string is an equation.  
-> **returns:** `True` if the string is an equation, `false` otherwise.

* ``.getRegex(string)`` -  Get a regular expression object.  
-> **returns:** The regular expression object.

* ``.validateHex(string)`` -  Validate a hex color code.  
-> **returns:** `True` if the hex color code is valid, `false` otherwise.

* ``.isPicture(string)`` -  Check if a file is a picture based on its extension.  
-> **returns:** `True` if the file is a picture, `false` otherwise.

* ``.validateURL(string)`` -  Validate a URL.  
-> **returns:** `True` if the URL is valid, `false` otherwise.