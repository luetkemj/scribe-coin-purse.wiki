# config

Most functions accept a config object.

Supported config values:

denominations

## denominations

An array of denomination objects

Schema:

```javacript
  {
    name: String,
    abrv: String, (must be two letters)
    copperValue: Number,
  }
```

Default:

```javacript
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
