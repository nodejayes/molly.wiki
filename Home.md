# Molly User Documentation

There are always 2 steps to do to use Molly. First, type script classes have to be created and decorated and then a server instance has to be configured.

```typescript
import {BaseTypes, collection, ExpressServer, validation} from 'molly';

// Define a Class and decorate it
// this Decoration defines a MongoDb Collection with CRUD Support
@collection({
  allow: 'CUD'
})
class User {
  // this Decoration defines a Validation Rule for the Property _id
  // it must be a MongoDb Object Id as String
  @validation({type: BaseTypes.mongoDbObjectId})
  _id?: string;
  @validation({type: BaseTypes.stringDefaultLength})
  name: string;
  @validation({type: BaseTypes.hexadecimal})
  password: string;
  @validation({type: BaseTypes.integer.min(0).max(120)})
  age: string;
}

// get a Instance of the WebServer
const SERVER = new ExpressServer();
// Configure the WebServer and start them
SERVER.start({
  binding: 'localhost',
  port: 8086,
  mongoUrl: 'mongodb connection url',
  mongoDatabase: 'database name',
  mongoAuthDatabase: 'admin database', // for Authentication only and admin is default
  mongoReplicaSet: 'name of the replica set',
  clear: true,
  models: [User], // register the defines Models
});
```

| Feature               | Usage           |
|-----------------------|-----------------|
| Configure Server      | comming soon... |
| Model Definition      | comming soon... |
| Extend Classes        | comming soon... |
| Operations            | comming soon... |
| Swagger Documentation | comming soon... |
| Websocket Usage       | comming soon... |
| JSON Schema Support   | comming soon... |
| Transactions          | comming soon... |