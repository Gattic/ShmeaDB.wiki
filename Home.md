# ShmeaDB
Welcome to the ShmeaDB wiki!

ShmeaDB is a Function as a Service library.
* We have both a request/response and an event driven actor model.
* We serialize C++ primitives and classes and send them over the wire.

## Serialization

We serialize C++ primitives and we provide an interface to serialize classes too.

## GNet Networking API

This is a basic example of creating a GServer Instance with a Service:
```
// Create GServer Instance
GNet::GServer serverInstance;

// Add services
ML_Train* ml_train_srvc = new ML_Train(&serverInstance);
serverInstance.addService(ml_train_srvc->getName(), ml_train_srvc);

// Launch the server server
serverInstance.run(localOnly);

//BLOCKING CALL HERE

// Cleanup GNet
serverInstance.stop();
```

## Services

To create a new Service, you must implement a few different functions.
These functions are:
```
shmea::GList execute(class GNet::Connection* cConnection, const shmea::GList& data)
{
    shmea::GList retList;
    return retList;
}

GNet::Service* MakeService(GNet::GServer* newInstance) const
{
   return new ML_Train(newInstance);
}

std::string getName() const
{
    return "ML_Train";
}
```

The `execute` function is the the function that runs every time we hit our actor.
When you launch a service you have to specify a `shmea::GList& data` which acts as the argument list.
You must also return a `shmea::GList retList` which is the response object that sends at the end of execution of this function. You may leave this empty to do nothing.

The `MakeService` function contains the constructor that gets called every time you launch a new service.
You can make this any constructor you wish as long as you return a proper `NameofNewService*`.

The `getName()` function must return a string representing the unique name of this service for the API.

## Sockets

At the highest level on the read side, the Sockets will give you a vector of GLists.
At the highest level on the write side, you can send a GList.
The support to choose between GTables and GLists is coming soon.

## Encryption

We use a total of three keys.
We use implicit keys.