# subUnits(coppers, config)

## Description
Takes a copper value and returns and object containing each denomination and their value.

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
  CP: 0,
  SP: 0,
  EP: 0,
  GP: 0,
  PP: 0,
}
```

## Example
```javascript
const val = subUnits(1161);

val === {
  CP: 1,
  SP: 1,
  EP: 1,
  GP: 1,
  PP: 1,
};
```
