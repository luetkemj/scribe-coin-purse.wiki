# parser(exp, config)

## Description
Returns an array of objects describing each denomination value pair found within *exp*.

## Usage

parser(exp, config)

 * **exp** {string} _required_
   * A string containing value denomination pairs

 * **config** {object} _optional_
   * an object containing configuration options
   * default value: { [denominations](https://github.com/luetkemj/scribe-coin-purse/wiki/config#denominations) }

 * @return {array}
```javascript
[
  {
    match: String, // the match found
    value: String, // the value in the found match
    denomination: String, // the denomination in the found match
  },
  ...
]
```

## Example
```javascript
const val = parser('This sword is worth 20gp');

val === { match: '20gp', value: '20', denomination: 'GP' };
```
