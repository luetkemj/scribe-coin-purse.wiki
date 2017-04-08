# values(copperValue, config)

## Description
Returns each total denomination value within given copperValue

## Usage

total(array, config)

 * **array** {array} _required_
   * An array of strings containing value denomination pairs
 
* **config** {object} _optional_
   * an object containing configuration options
   * default value: { [denominations](https://github.com/luetkemj/scribe-coin-purse/wiki/config#denominations) }

 * @return {number}

## Example: 
```javascript
values(1161) =>
{
  CP: 1161,
  SP: 116,
  EP: 23,
  GP: 11,
  PP: 1,
}
```