# copperValue(string, config)

## Description
Returns the total copper value of *string*.

## Usage

copperValue(string, config)

 * **string** {string} _required_
   * A string with value denomination pairs in it to be parsed
 
* **config** {object} _optional_
   * an object containing configuration options
   * default value: { [denominations](https://github.com/luetkemj/scribe-coin-purse/wiki/config#denominations) }

 * @return {number} [total copper value all value denomination pairs in string]

## Example
```javascript
const val = copperValue('This sword is worth 20gp');

val === 200;
```