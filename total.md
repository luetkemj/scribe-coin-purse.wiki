# total(array, config)

## Description
Returns the total copper value of all expressions in *array*

## Usage

total(array, config)

 * **array** {array} _required_
   * An array of strings containing value denomination pairs

* **config** {object} _optional_
   * an object containing configuration options
   * default value: { [denominations](https://github.com/luetkemj/scribe-coin-purse/wiki/config#denominations) }

 * @return {number}

 ## Example
 ```javascript
 const val = total(['1CP', '1CP']);

 val === 2;
 ```
