# Angular.js-Chat developer notes

## general
Angular.js-Chat is a HTML5 app based on Angular.js, node.js and socket.io. The Frontend is _not_ responsive and supports newer, HTML5-ready Browsers

## application layout
the App `chatApp` definition tries to obey the Angular Style Guide not to pollute the global variables namespace. 

```javascript
angular.module('chatApp', [
	'chatApp.configuration',
	'chatApp.controllers',
	'chatApp.sockethelper',
	'chatApp.services',
	'chatApp.helpers',

	'chatApp.filters',
	'chatApp.directives',
	  //'ngRoute',
	  // 3rd party dependencies
	'btford.socket-io'
]);
```
## directives
I designed two directives: 
 - speaker
 - user

See the description in the overview in the right panel.

Nevertheless, further directives would make pretty much sense here. For example the input/loginbar which is yet seperated and set on/off by jQuery. You can unify them in a single directive. 

## services (ang.services.js)
I designed four Services

### 1. soundService 
looking at the code it should be self-explaining. No rocket-science. Extensible, for example if you decide to apply additional chat sounds for different events.

### 2. userService
most likely the most important Service here. You get a mess when trying to code it in your main controller. Login status, Username, is-Private, who-he-is-private-to is handled here. 



 - handlerChatMessages
 - handlerServerMessages
 - handlerUserlist

###


## server app
