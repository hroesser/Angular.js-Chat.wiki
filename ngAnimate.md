List elements are animatable. First you have to include the script:
```javascript
<script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.5.6/angular-animate.js"></script>
```
then inject the Module ngAnimate in your app:
```javascript
angular.module('chatApp', [
	'ngAnimate',
	'...',
]);
```
now you apply a chained CSS definition to the loop element to be animated. To a newly added item in the list, angular will apply a class definition to it for a short time: `ng-enter`. The same to a removed or changed: `ng-leave, ng-move` 

just add a desired CSS definition _(public/css/style.css)_. In this case, a transition from orange to white, for chat and server messages:

![CSS](https://github.com/hroesser/Angular.js-Chat/blob/master/screenshots/wiki/animate-style.png)

CSS Definition

