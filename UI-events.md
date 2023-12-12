## Deeltaak UI Events  
Definition of done:
- [x] Je hebt minstens tien interactie experimenten in code geïmplementeerd;
- [x] Alle schetsen voor interacties zijn opgenomen in je wiki;
- [x] Bij elke schets staat een korte beschrijving van de interactie; (staat bij elk event uitgelegd)
- [x] Bij elke schets staat een korte uitleg hoe je code werkt;
- [x] Je werk is te bekijken via GitHub Pages;

``` javascript
cheat sheet javascript events: 

Keyboard = (keydown, keyup, keypress)

Mouse = (click, dblclick, mouseout, mouseover, mousedown, mouseup, mouseenter, mouseleave, mousemove, contextmenu)

Form = (blur, change, focus focusin, focusout, input, invalid, reset, search, select, submit)

Drag = (drag, dragend, dragenter, dragleave, dragover, dragstart, drop)

Frame = (abort, beforeunload, error, hashchange, load, pageshow, pagehide, resize, scroll, unload)

Animation = (animationstart, animationend, animationiteration)

Clipboard = (cut, paste, copy)

Media = (loadeddata, loadedmetadata, loadstart, abort, error, pause, play, stalled, canplay, canplaythrough, durationchange, ended, suspend, timeupdate, volumechange, waiting, playing, progress, ratechange, seeking)

Miscellaneous = (transitionend, message, popstate, show, offline, online, touchcancel touchstart, storage, toggle, wheel, touched, touchmove)
```
 
Gebruikte bronnen: 
- [JavaScript events](https://omken.medium.com/javascript-events-cheat-sheet-9a4e840300b1)
- [UI Events](https://developer.mozilla.org/en-US/docs/Web/API/UI_Events)

***

## Schetsen 
<img width="400" src="https://github.com/EBok1/fix-the-flow-ui-events/assets/144004887/f378d4ba-f787-4a5b-b621-7f6ea796e46c">

### Event 1
'Knop' Frontend <br>
Ik heb hier gebruik gemaakt van het event 'click'. <br>
Wanneer je op het woord klikt veranderd het van kleur. <br>
click -> color change 
``` javascript 
let changeColor = document.querySelector('a:nth-of-type(1)')
changeColor.addEventListener('click', colorChange)
function colorChange() { 
  changeColor.classList.toggle('color')
}
```
Met de querySelector spreek je het gedeelte aan uit je html code wat je een functie wilt geven. <br> 
De addEventListener luistert naar een event in dit geval 'click', als de addEventListener luistert wordt er een functie uitgevoerd. <br>
In de function zet je jouw gemaakte css class, deze wordt toegepast wanneer het event wordt uitgevoerd. 

### Event 2
'Knop' Design <br>
Ik heb hier gebruik gemaakt van het event 'dblclick'. <br>
Wanneer je dubbel op het woord klikt wordt deze wazig (blur). <br>
dblclick -> blur
``` javascript 
let blurEffect = document.querySelector('a:nth-of-type(2)')
blurEffect.addEventListener('dblclick', blur)
function blur() {
  blurEffect.classList.toggle('blur')
}
```
Met de querySelector spreek je het gedeelte aan uit je html code wat je een functie wilt geven. <br> 
De addEventListener luistert naar een event in dit geval 'dblclick', als de addEventListener luistert wordt er een functie uitgevoerd. <br>
In de function zet je jouw gemaakte css class, deze wordt toegepast wanneer het event wordt uitgevoerd. 

### Event 3
'Knop' & <br>
Ik heb hier gebruik gemaakt van het event 'mouseenter'. <br>
Wanneer je met je muis op het element staat zal het woord op en neer springen. <br> 
mouseenter -> jump
``` javascript 
let jumpAction = document.querySelector('a:nth-of-type(3)')
jumpAction.addEventListener('mouseenter', jumpUp)
function jumpUp() {
  jumpAction.classList.toggle('jumper')
}
```
Met de querySelector spreek je het gedeelte aan uit je html code wat je een functie wilt geven. <br> 
De addEventListener luistert naar een event in dit geval 'mouseenter', als de addEventListener luistert wordt er een functie uitgevoerd. <br>
In de function zet je jouw gemaakte css class, deze wordt toegepast wanneer het event wordt uitgevoerd. 

### Event 4 
'Knop' Development <br>
Ik heb hier gebruik gemaakt van het event 'keydown'. <br>
Wanneer je een toets naar beneden drukt zal het woord 20 graden (rechts) draaien. <br>
keydown -> rotate 
``` javascript 
let development = document.querySelector('a:nth-of-type(4)')
development.addEventListener('keydown', develop)
function develop() { 
  development.classList.toggle('rotate')
}
```
Met de querySelector spreek je het gedeelte aan uit je html code wat je een functie wilt geven. <br> 
De addEventListener luistert naar een event in dit geval 'keydown', als de addEventListener luistert wordt er een functie uitgevoerd. <br>
In de function zet je jouw gemaakte css class, deze wordt toegepast wanneer het event wordt uitgevoerd. 

### Event 5
'Knop' Sprint 5 <br>
Ik heb hier gebruik gemaakt van het event 'keyup'. <br>
Wanneer je een toets indrukt en deze weer omhoog komt zal het woord omdraaien. <br>
keyup -> flip
``` javascript 
let sprint5 = document. querySelector('a:nth-of-type(5)')
sprint5.addEventListener('keyup', sprint)
function sprint() {
  sprint5.classList.toggle('flip')
}
```
Met de querySelector spreek je het gedeelte aan uit je html code wat je een functie wilt geven. <br> 
De addEventListener luistert naar een event in dit geval 'keyup', als de addEventListener luistert wordt er een functie uitgevoerd. <br>
In de function zet je jouw gemaakte css class, deze wordt toegepast wanneer het event wordt uitgevoerd. 

### Event 6
'Knop' Fix <br>
Ik heb hier gebruik gemaakt van het event 'wheel'. <br>
Wanneer je omhoog scroll op het element draait het element -20 graden (links) en veranderd deze van kleur. <br>
wheel -> rotate 
``` javascript 
let fix = document.querySelector('a:nth-of-type(6)')
fix.addEventListener('wheel', fixed)
function fixed() { 
  fix.classList.toggle('fix')
}
```
Met de querySelector spreek je het gedeelte aan uit je html code wat je een functie wilt geven. <br> 
De addEventListener luistert naar een event in dit geval 'wheel', als de addEventListener luistert wordt er een functie uitgevoerd. <br>
In de function zet je jouw gemaakte css class, deze wordt toegepast wanneer het event wordt uitgevoerd. 

### Event 7
'Knop' The <br>
Ik heb hier gebruik gemaakt van het event 'keydown -> key 'a''. <br>
Wanneer je op de toets 'a' drukt draait het woord rond. <br>
keydown, key 'a' -> spin
``` javascript 
let the = document.querySelector('a:nth-of-type(7)')
document.addEventListener('keydown', function(event) {
  if (event.key == 'a') { the.classList.toggle('spin')
} } )
```
``` css 
.spin{
  animation-name: spin;
  animation-timing-function: cubic-bezier(0.28, 0.84, 0.42, 1);
  animation-duration: .5s;
  animation-iteration-count: 4;
}

@keyframes spin {
  0% {
    transform: rotate(0deg);
  }
  11% {
    transform: rotate(40deg);
  }
  22% {
    transform: rotate(80deg);
  }
  33% {
    transform: rotate(120deg);
  }
  44% {
    transform: rotate(160deg);
  }
  55% {
    transform: rotate(200deg);
  }
  66% {
    transform: rotate(240deg);
  }
  77% {
    transform: rotate(280deg);
  }
  88% {
    transform: rotate(320deg);
  }
  100% {
    transform: rotate(360deg);
  }
}
```
Met de querySelector spreek je het gedeelte aan uit je html code wat je een functie wilt geven. <br> 
In dit stukje code worden de addEventListener en de function in een regel geschreven (oneliner). Wanneer keydown wordt toegepast volgt function 'event'. <br> 
Event is in dit geval key 'a'. Met if geef je aan als toets a wordt ingedrukt gebeurt classList 'spin' zoals aangegeven in het css bestand. <br>
Ik zorgt dat het element rond kan draaien door een keyframe animatie te maken in css.  

### Event 8
'Knop' Flow <br>
Ik heb hier gebruik gemaakt van het event 'mousedown'. <br>
Wanneer je het woord 1 seconde ingedrukt houdt veranderd deze van kleur. <br>
mousedown -> color change 
``` javascript 
let flow = document.querySelector('a:nth-of-type(8)')
let timeout
flow.addEventListener('mousedown', function() {
  //set timer voor 1 seconde wanneer knop ingedrukt wordt 
 timeout = setTimeout(() => { 
  flows()
 }, 1000)
})

// reset timer als knop losgelaten wordt binnen 1 seconde 
flow.addEventListener('mouseup', function(){
  clearTimeout(timeout)
})

function flows() { 
  flow.classList.toggle('color')
}
```
Met de querySelector spreek je het gedeelte aan uit je html code wat je een functie wilt geven. <br> 
Bij dit stukje code worden de addEventlistener en de function ook in een regel geschreven (oneliner). <br>
De function hier is een timeout, dat wil zeggen wanneer je de 'knop' ingedrukt houdt start er een timer, zodra deze af is volgt het toepassen van de css class. 
clearTimeout zorgt ervoor als de 'knop' losgelaten wordt dat deze gereset wordt en weer start vanaf 0. 


### Event 9
'Knop' User <br>
Ik heb hier gebruik gemaakt van het event 'paste'. <br>
Wanneer je iets probeert te plakken (met cmd v) op het woord veranderd deze van kleur. <br>
paste -> color change 
``` javascript 
let user = document.querySelector('a:nth-of-type(9)')
user.addEventListener('paste', users)
function users() { 
  user.classList.toggle('color')
}
```
Met de querySelector spreek je het gedeelte aan uit je html code wat je een functie wilt geven. <br> 
De addEventListener luistert naar een event in dit geval 'paste', als de addEventListener luistert wordt er een functie uitgevoerd. <br>
In de function zet je jouw gemaakte css class, deze wordt toegepast wanneer het event wordt uitgevoerd. 


### Event 10
'Knop' Interface <br>
Ik heb hier gebruik gemaakt van het event 'mousemove'. <br>
Wanneer je met je muis over het woord heen beweegt veranderd het woord van kleur. <br>
mousemove - color change 
``` javascript 
let interFace = document.querySelector('a:nth-of-type(10)')
interFace.addEventListener('mousemove', faces)
function faces() { 
  interFace.classList.toggle('color')
}
```
Met de querySelector spreek je het gedeelte aan uit je html code wat je een functie wilt geven. <br> 
De addEventListener luistert naar een event in dit geval 'mousemove', als de addEventListener luistert wordt er een functie uitgevoerd. <br>
In de function zet je jouw gemaakte css class, deze wordt toegepast wanneer het event wordt uitgevoerd. 



