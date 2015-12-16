The server relies upon a service adapter to perform a specific operation.  The operation can be implemented by multiple service adapters. If multiple services are available they are called in random order.  By using multiple service adapters the server is fault tolerant and can use another service for the same operation (in most cases).

Available services and their configuration is `tenant` specific.  [Permission](Permissions#service) to `use` the service must available.

The following service types (use) are currently defined

- `forex` get the foreign exchange rates
- `translation` get a language translation for a phrase 
- `authentication` authenticate a user


 