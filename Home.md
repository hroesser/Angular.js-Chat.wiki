# Angular.js-Chat developer notes

## general
Angular.js-Chat is a HTML5 app based on Angular.js, node.js and socket.io. The Frontend is not responsive and supports newer, HTML5-ready Browsers

## application layout


## directives

### Speaker
The app features a HTML5 audio player for a single chatsound:
```html
<audio id="chatAudio" width="1" height="1">
	<source src="../sound/chat.ogg" type="audio/ogg" />
	Your browser does not support HTML5 audio.
</audio>
```
the sound can be set off by a directive:
```html
<div speaker callback-controller="toggleSound(switchTo)" sound="{{soundInit}}" ></div>
```
script code:



## services

## issues

## server app
