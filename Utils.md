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

* ``.generateRandom(string)`` -  
-> **returns:** 

* ``.isNumber(string)`` -  
-> **returns:** 

* ``.isEquation(string)`` -  
-> **returns:** 

* ``.getRegex(string)`` -  
-> **returns:** 

* ``.validateHex(string)`` -  
-> **returns:** 

* ``.searchAlgorithm(string)`` -  
-> **returns:** 

* ``.isPicture(string)`` -  
-> **returns:** 

* ``.validateURL(string)`` -  
-> **returns:** 