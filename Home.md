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
See description in the overview in the right bar
Nevertheless, further directives would make pretty much sense here. For example the input/loginbar which is yet seperated and set on/off by jQuery. You can unify them in a single directive. 

## services
I designed four Services
 - soundService 
 - userService
 - handlerChatMessages
 - handlerServerMessages
 - handlerUserlist

###

## issues

## server app
