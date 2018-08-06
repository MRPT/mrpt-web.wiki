# MRPT-WEB v1.0 Protocol

This document contains the mrpt-web v1.0 protocol. The protocol describes the operations performed by the library, their structure and semantics. 

The mrpt-web server (CModularServer) is websocket-server independent. The websocket-server is added to mrpt-web server through a method (addConnector).

The mrpt-web server is derived from mrpt::web::ProcedureInvokationBase and messages used for transport are JSON objects which follow the mrpt-1.0 specification.

## 1. The mrptweb transport
A mrptweb message should have the following structure: 
```javascript
{
 "op" : "MethodName",
 "params" : {},
 "v" : "1.0",
 "id" : "depends on the operation"
}
```
<b>Notes:</b>
* If an id is provide with a message to the server, then related response messages will typically contain that id as well.
* Field "op" can carry method name to be any string but when using RPC PubSub,
  the following method names are reserved:
   * "Publisher.advertise"
   * "Publish"
   * "Publisher.unadvertise"
   * "Subscriber.subscribe"
   * "Subscriber.unsubscribe"
   Refrain from using these.

## 2. The mrptweb protocol
 <b>Operations</b>
* advertise : advertise that you are publishing a topic (Method to be used) 
```javascript
{
"v" : "1.0",
"id" : "something",
"op" : "Publisher.advertise",
"params" : {"topic":"TopicName","type":"ClassName"}
}
```
  Response Object : contains confirmation whether the topic has been successfully created 
* publish : publish the message on a given topic (Notification to be used)</li>
```javascript
{
"v" : "1.0",
"id" : "something",
"op" : "Publish",
"params" : {"topic":"TopicName","message":{}}
}
```
* unadvertise : advertise that you are publishing a topic (Method to be used) 
```javascript
{
"v" : "1.0",
"id" : "something",
"op" : "Publisher.unadvertise",
"params" : {"topic":"TopicName"}
}
```
  Response object : contains confirmation whether the advertiser has been successfully stopped.
* subscribe : a request to subscribe to a topic (Method to be used) 
```javascript
{
"v" : "1.0",
"id" : "something",
"op" : "Publisher.subscribe",
"params" : {"topic":"TopicName","queue_length": 100,"throttle_rate":10}
}
```
  Response object : contains whether the subscription was succesful or not
* unsubscribe : a request to unsubscribe from a topic (Method to be used)
```javascript
{
"v" : "1.0",
"id" : "something",
"op" : "Publisher.unsubscribe",
"params" : {"topic":"TopicName"}
}
```
  Response object : contains whether the subscription has been successfully canceled or not.
* method call (service call) : a rpc to the mrptweb server
```javascript
{
"v" : "1.0",
"id" : "something",
"op" : "SomeOtherMethodName",
"params" : {"param1":val1,"param2": val2}
}
```
## 3. Package Structure
.............