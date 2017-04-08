# copperValue(exp, config)

## Description
Returns the total copper value of exp.

## Usage

copperValue(exp, config)

 * **exp** {string} _required_
   * [A string with value denomination pairs in it to be parsed]
 * **config** {object} _optional_
   * an object containing configuration 
```javascript
[
  {
    name: 'copper',
    abrv: 'CP',
    copperValue: 1,
  },
  {
    name: 'silver',
    abrv: 'SP',
    copperValue: 10,
  },
  {
    name: 'electrum',
    abrv: 'EP',
    copperValue: 50,
  },
  {
    name: 'gold',
    abrv: 'GP',
    copperValue: 100,
  },
  {
    name: 'platinum',
    abrv: 'PP',
    copperValue: 1000,
  },
]
```
 * @return {number} [total copper value of exp]