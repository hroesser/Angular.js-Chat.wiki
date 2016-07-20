### Directive speaker

visual appearance

![muted sound](https://github.com/hroesser/Angular.js-Chat/blob/master/screenshots/wiki/speaker-mute.png)
muted
![play sound](https://github.com/hroesser/Angular.js-Chat/blob/master/screenshots/wiki/speaker-play.png)
play

The app features a HTML5 audio player for a single chatsound:
```html
<audio id="chatAudio" width="1" height="1">
	<source src="../sound/chat.ogg" type="audio/ogg" />
	Your browser does not support HTML5 audio.
</audio>
```
the sound can be set off by a directive (ang.directives.js):
```html
<!-- 
*** Directive 'speaker'
*** toggles chat sound on/off, changes visual appearance
*** see 'ang.directives.js'
-->
<div speaker callback-controller="toggleSound(switchTo)" sound="{{soundInit}}" ></div>
```
where `sound="{{soundInit}}"` determines the default val (on/off). It cant simply be set by $scope from main ctrl.

script code:
```javascript
//	<div speaker callback-controller="toggleSound(switchTo)" sound="on" ></div>
.directive('speaker', function()	{
	return {
	    restrict: 'A',
	   	link: link,
		scope: { 
			callCtrlFn: '&callbackController'
		},
		template: '<div class="sound" >'
				+'<span id="speaker" ng-click="toggleSnd()" class="sound-on" title="mute"></span>'
				+'</div>',

	}   
	function link( scope, elem, attrs ) {
	    scope.toggleSnd  = function() {
			//	call the main controller d-on t object
			var rootElem 	= elem;
			var mySpan 		= rootElem.children(0).children(0) ; // fetches <span id="speaker" ..>
			var curClass 	= mySpan.attr("class");  // should 'sound-on" 'YUP
			var curSoundState = rootElem.attr("sound");  // !! not from <span>  

			if (curSoundState == 'on')	{	// Muting
				mySpan.attr('class','sound-off') ;
				mySpan.attr('title','play') ;
				rootElem.attr('sound','off');
				scope.callCtrlFn( {switchTo: 'mute' });  // call callback fn in <div speaker> which calls ctrl. fn
				console.log('## dir: togl sound OFF cc '+ curClass  + ' st '  + curSoundState	);
			} else {
				mySpan.attr('class','sound-on') ;	// sw. Sound ON 
				mySpan.attr('title','mute') ;
				rootElem.attr('sound','on');
				scope.callCtrlFn( {switchTo: 'play' });
 				console.log('## dir: togl sound ON cc '+ curClass  + ' st  ' + curSoundState	);
			}
	    }
    }
})
```
In the link fn. the style of the speaker symbol changes instantly. The interesting part is the callback Ctrl:
```javascript
scope: { 
	callCtrlFn: '&callbackController'
}
```
it calls the fn `toggleSound(switchTo)` in `index.html` (this part is so often misunderstood): 
```html
<div speaker callback-controller="toggleSound(switchTo)" sound="{{soundInit}}" ></div>
```
and THIS finally calls the main ctrl fn.
```javascript
$scope.toggleSound = function(switchTo) {
	soundService.toggleSoundState(switchTo);
}
```
which drives the sound service. In the sound service it's set whether to play chat sound or not. A service design is also useful when you decide to play different sound for different actions (join, leave, public/private mess...)