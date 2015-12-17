The server relies upon a service adapter to perform a specific operation.  The operation can be implemented by multiple service adapters. If multiple services are available they are called in random order.  By using multiple service adapters the server is fault tolerant and can use another service for the same operation (in most cases).

Available services and their configuration (options) is `tenant` specific.  [Permission](Permissions#service) to `use` the service must available.

The following service types (use) are built-in, see [lib/services](https://github.com/richardschneider/yappy/tree/master/lib/service) for the implementations.

- `fxrates` get the foreign exchange rates
- `translation` get a language translation for a phrase 
- `authentication` authenticate a user

### Options

Each service is configured with a default set of options.  The options typically include an `url` and `apikey`.  The `tenant` is allowed to enable/disable the service and to change the options.  When the service is invoked, its tenant specific options are passed as the last argument.
 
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
