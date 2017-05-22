# Draft of Node.JS META API library

**Modules**

- api-shared (parser, validators, interface classes, base API interface without transport)
- api-http (api-shared + http transport)
- api-mqtt (api-shared + MQTT transport + WebSocket support?)

## API over HTTP usage

```javascript
var Api = require("meta-api-http");

var myApi = new Api({
	"credentials|settings|etc": {},
	"updateModel": true //If to automatically update resource model - default value
});

/*
 * Raw access - without reading and parsing schema
 */
var rawContacts = myApi.resource("http://myservice.tld/api/contacts");

rawContacts.get().then(function(res){
	//Fetch collection records
});

rawContacts.set(data).then(function(res){
	//Update collection if supported
});

rawContacts.delete().then(function(res){
	//Delete collection
});

rawContacts.live(callback).then(function(res){
	//Invoke callback when collection change
});

rawContacts.lock().then(function(res){
	//Lock collection
});

rawContacts.unlock(lock).then(function(res){
	//Unlock collection
});

rawContacts.invoke('create', data).then(function(res){
	//Invoke collection action $create
});

//Returns parent resource (in this case url is 'http://myservice.tld/api')
//previous(), next() or rel() methods are not available in raw wrapper because schema is not fetched
rawContacts.parent();

//Create wrapper for another resource using relative path
rawContacts.resource("./42");

/*
 * Raw access with interface specified
 */

//Returns collection object with proper methods but without data model and meta data
var contactCollection = myApi.resource("http://myservice.tld/api/contacts", "@meta.collection");

/*
 * Resource access with schema resolution
 */
myApi.resource("http://myservice.tld/api/contacts").resolve({
	fetch: true,
	updateModel: true
}).then(function(resource){

	//Resource is smarter object with all meta data including data model and proper interface
	//Resource itself acts as dynamic model object
	//If fetch option is true then API will automatically load data

	//Schema
	resource.schema; //Original schema document

	//Model
	resource.validate(data);
	resource.getValue(path);
	resource.setValue(path, value);
	resource.getAttribute(path);
	resource.getProperty(path);
	resource.updateModel(); //Recalculates model expressions manually - not necesary if updateModel config property is true

	//We also have shorthands
	resource.value(path); //Same as getValue(path)
	resource.attr(path); //Same as getAttribute(path);
	resource.prop(path); //Same as getProperty(path);

	//Get resource data
	resource.get().then(function(res){
		//This method also stores returned data into model
	});
	
	//Save resource data
	resource.set(data).then(function(res){
		//If data argument is not provided then current model state will be send to the server
		//This method also updates resource data model
	});
	
	//Other methods
	resource.delete().then(callback);
	resource.live(callback).then(callback);
	resource.lock().then(callback);
	resource.unlock(lock).then(callback);

	//Invoke action
	resource.invoke('create', data).then(function(res){
		//Method response
	});

	//Navigation
	resource.parent(); 		//Return wrapper to parent resource
	resource.previous(); 		//Return wrapper to previous resource if provided in schema
	resource.next(); 		//Return wrapper to next resource if provided in schema
	resource.rel('invoices');	//Return wrapper to 'invoices' related resource

	//Relative resource wrapper
	resource.resource("./42");
	resource.resolve("./42");

});

//We have also shorthand for resolving full resource
myApi.resolve("http://myservice.tld/api/contacts", {
	fetch: true,
	updateModel: false //In this case model expressions will not be processed automatically
}).then(function(resource){
	//...
});

/*
 * API call resource structure
 */
var res = {
	resource: resourceObject,
	contentType: "application/x-meta.api+json",
	status: 200,
	headers: {},
	body: { prop: "value" }, //or
	body: new Buffer(), //Or
	body: "text"
};
```

## API over MQTT usage

```javascript
var Api = require("meta-api-mqtt");

var myApi = new Api({
	host: "mqttbroker.tld",
	port: 1883,
	username: "test",
	password: "test"
});

//All other calls are the same as using HTTP transport
//BUT! instead of identifying resource via URL we must use MQTT topics
myApi.resolve("my/device/topic").then(function(resource){
	//...
});

//When using MQTT some specific topics must be accessible as retained messages, for example:

myApi.resolve("my/device/topic");

//Will subscribe to topic 'my/device/topic/$__schema' and will wait for first message
```

## Caching

Library should be able to cache schemas for better performance. So we need to be able to configure caching policy.