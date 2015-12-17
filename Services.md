The server relies upon a service adapter to perform a specific operation.  The operation can be implemented by multiple service adapters. If multiple services are available they are called in random order.  By using multiple service adapters the server is fault tolerant and can use another service for the same operation (in most cases).

Available services and their configuration is `tenant` specific.  [Permission](Permissions#service) to `use` the service must available.

The following service types (use) built-in, see [lib/services](https://github.com/richardschneider/yappy/tree/master/lib/service) for the implementations.

- `fxrates` get the foreign exchange rates
- `translation` get a language translation for a phrase 
- `authentication` authenticate a user

## fxrates

Get the foreign exchanges rates for a specified currency.

````javascript
function (base, currencies, options)
````

- `base` - the base currency, an alphabetic [ISO 4217 Currency code](http://www.iso.org/iso/home/standards/currency_codes.htm)
- `currencies` - the `Array` of currencies whose exchange rates are needed

Sample output
````json
{
  "source": "http://fixer.io",
  "base": "NZD",
  "date": "2015-12-16T02:00:00Z",
  "rates": {
    "USD": 0.67504,
    "CNY": 4.3669,
    "EUR": 0.61744,
    "NZD": 1
  }
}
```` 

## translation 

Get a translation in another language for a phrase.

**TODO**

## authentication 

Authenticate a user.

**TODO**
