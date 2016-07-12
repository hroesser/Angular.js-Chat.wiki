### Directive divUser
the directive "user" has multiple functionality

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
})``` 