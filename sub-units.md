# subUnits(coppers, config)

## Description
Takes a copper value and returns and object containing each denomination and their value.

*ex* 1161 would return 
```javascript
{
  CP: 1,
  SP: 1,
  EP: 1,
  GP: 1,
  PP: 1,
}
```

## Usage

subUnits(coppers, config)

 * **exp** {number} _required_
   * A number representing the total copper value to be parsed
 
* **config** {object} _optional_
   * an object containing configuration options
   * default value: { [denominations](https://github.com/luetkemj/scribe-coin-purse/wiki/config#denominations) }

 * @return {object} [contains a key for each denomination in denominations]
```javascript
{
  CP: 0, // Number
  SP: 0, // Number
  EP: 0, // Number
  GP: 0, // Number
  PP: 0, // Number
}
```