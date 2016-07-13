### Directive divUser
the directive "user" has multiple functionality (ang.directives.js) 

```javascript
// <chatter div-user user="user"  callback-controller="togglePm(name,state,index)"   ></chatter>
.directive('divUser', function()		{
	return {
	    restrict: 'A',
	   	link: link,
		scope: { 
			//	now call the corresponding fn in our DIR <chatter> which calls the main controller 
			callCtrl: '&callbackController',
			user: '=user',
		},
		// ng-click calls the link fn., belongs to THIS scope
		template: '<div class="{{user.style}}" ><div class="circle-header14" ></div>'
			+'<span ng-click="toggleState(user.name,user.state,user.index)"'
			+ '>{{user.name}}</span></div>',

	}               
	function link( scope, elem, attrs ) {
	    scope.toggleState  = function(name,state,idx) {
			//	callback to THIS scope
	        scope.callCtrl({name: name, state: state, index: idx});
	    }

    }
})
``` 

![self](https://github.com/hroesser/Angular.js-Chat/blob/master/screenshots/wiki/user-self.png)

the user itself

![normal](https://github.com/hroesser/Angular.js-Chat/blob/master/screenshots/wiki/user-norm.png)

other user, normal state

The user clicks the user-item he wants to chat privatly with (PM): 

![normal](https://github.com/hroesser/Angular.js-Chat/blob/master/screenshots/wiki/user-pn.png)

PM state

to discard PM, he clicks again. The item changes to normal state. The `<input>` prefix disappears.

Definition in HTML:
```html
<chatter div-user user="user"  callback-controller="togglePm(name,state,index)"   ></chatter>
```

The directive is set to "attribute" which you can see above: `div-user`. The default appearance is set in the `template` property. 
When clicked, the appearance changes by Style changes. The callback fn `toggleState` is just for the directive itself. Via scope.callCtrl the connection to 
our main Ctrl is made: 

callCtrl: '&callbackController',
```html
<chatter div-user user="user"  callback-controller="togglePm(name,state,index)"   ></chatter>
```
`togglePm()` finally is the main Ctrl fn triggered here:

```html
// called by Directive 'divUser'
$scope.togglePm = function(user,state,index )	{
	handlerUserlist.toggleUserState(index,state,user);
	var userState = handlerUserlist.getUserByIndex(index);

	// change style and property for the participant the user starts/ends PM with
	$scope.participants.users[index].state = userState.state;
	if (userState.state == 'privateTo')  {
		// Prefix in <input> bar
		$scope.privateMessageTo = userState.name + ': ';
	}	else	 {
		$scope.privateMessageTo = '';
	}
}
```
you see here our service `handlerUserlist` which is called. It triggers further actions:

For private message, the Prefix for the `<input>` bar is set to the desired user in orange. 

![input bar](https://github.com/hroesser/Angular.js-Chat/blob/master/screenshots/wiki/input-prefix.png) 

The recipient gets this Prefix in the main chat line heap:

![output prefix](https://github.com/hroesser/Angular.js-Chat/blob/master/screenshots/wiki/output-to-prefix.png) 

The user who sends PM gets also an orange prefix in the chat line heap:

![output prefix](https://github.com/hroesser/Angular.js-Chat/blob/master/screenshots/wiki/output-prefix.png) 

