# Angular.js-Chat developer notes

![Angular.js Chat](https://github.com/hroesser/Angular.js-Chat/blob/master/screenshots/screen.jpg) 

## general
Angular.js-Chat is a HTML5 app based on Angular.js, node.js and socket.io. The Frontend is _not_ responsive and supports newer, HTML5-ready Browsers.

## application layout
the App `chatApp` definition tries to obey the
[Angular1 Style guide](https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md) by johnpapa
not to pollute the global variables namespace. If you're new to Ang1 or Ang2, be sure to obey it! It makes maintenance and teamwork much easier.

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
## directives (ang.directives.js)
The most discussed and, sometimes quite hard to understand parts of Angular might be directives.
I designed two: 
 - [speaker](https://github.com/hroesser/Angular.js-Chat/wiki/Directive-speaker) 
 - [divUser](https://github.com/hroesser/Angular.js-Chat/wiki/Directive-divUser) 

See the detailed description in the overview in the right panel.

Nevertheless, further directives would make sense here. For example the input/loginbar, together with the buttons, which is yet seperated and set on/off by jQuery. You can unify them in a single directive. 

## services (ang.services.js)
I designed four Services

### 1. soundService 
Looking at the code it should be self-explaining. No rocket-science. Extensible, for example if you decide to apply additional chat sounds for different events.

### 2. userService
Most likely the most important Service here. You get a mess when trying to code it in your main controller. _Login status, Username, is-Private, who-he-is-private-to_ is handled here. 

### 3. handlerChatMessages
To keep my main controller as clean as possible, I coded a handler for the chat messages as service. The chat messages are sent from the server by socket:
```javascript
socket.on('myServerMessage', function (message) { 
  //... action here
}
```
where `'myServerMessage'` defines what event is fired. It's quite similar to 4. and 5. The chat messages are put out at once to the frontend to a single `$scope` variable. In a future version, I would like to `append()` every chat message to the bottom and animate it. 

### 4. handlerServerMessages
### 5. handlerServerMessages
Same schema as 3., triggered by the `socket` send from the server. Similar to 3.

## jQuery
jQuery is used to drive the four-digit clock with date, and to show/hide the login/input bar.

## server app (server.js)
I used `node.js, socket.io express.io`. 

The interesting part might be the obj. `validChatUsers`. The app requries a valid unused chatname as login, no pwd. By connection of a client the obj. just stores the socket in a property which is simply the username. This is important, to be able to fire custom, private messages through this socket:

```javascript
validChatUsers[chatName] = socket;
```

Hermann Rösser (c) 2016
License: the MIT license 
