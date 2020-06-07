# ShmeaDB
Welcome to the ShmeaDB/GNet wiki!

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

### Call a New Service

```
// Run a new service
shmea::GList wData;
wData.addString("ML_Train");
wData.addString(netName);//arg0
wData.addString(testFName);//arg1
wData.addInt(importType);//arg2
serverInstance->NewService(wData, cConnection);
```

The argument requirements for a Service Call should be handled in its `execute` function.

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

### Internal Services
There are four services GNet provides.
You should not use these services as they are internal to GNet.

```
Class: Bad_Request
Packet: BAD_REQUEST\|
```
If you ever try call a service that does not exist you execute `Bad_Request` instead.

```
Class: Handshake_Client
Packet: HANDSHAKE_CLIENT|name\|
```
This is a connection request from a new client.
This is the initialization step for a `Connection`.

```
Class: Handshake_Server
Packet: HANDSHAKE_SERVER|name|encKey\|
```
This setups up security keys with the incoming connection.

```
Class: Logout_Server
Packet: LOGOUT_SERVER\|
```
This is the connection closing for the server side.

```
Class: Logout_Client
Packet: LOGOUT_CLIENT\|
```
This is the connection closing for the client side.

## Sockets

At the highest level on the read side, the Sockets will give you a vector of GLists.
At the highest level on the write side, you can send a GList.
The support to choose between GTables and GLists is coming soon.

### Writing

You write GLists to a service.
GTables are coming soon.

### Reading

TODO: Queues, vector of GLists, & how it works all the way down into read.

## Encryption

We use a total of three keys.
We use implicit keys.

## Notes

* You should use `pthread_exit(EXIT_SUCCESS);` to exit main()
* Try making a service recursively call itself and see how easy it is!