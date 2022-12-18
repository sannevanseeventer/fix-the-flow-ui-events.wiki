<h3>Analyseren</h3>
Ik ben begonnen met het analyseren van de opdracht door deze goed door te lezen, te kijken naar de criteria en de meegeleverde bronnen te bekijken en te lezen.   
<br>
<br>
<h3>Ontwerpen</h3>
Ik ben begonnen met het schetsen van de buttons en de animaties. Ik had veel ideeën maar bij sommige buttons wist ik eerst nog niet hoe ik dit voor elkaar kon krijgen met code. Ik heb daarom bij sommige wel en bij sommige buttons geen breakdown met code hoe ik dat zou kunnen doen. Door onderzoek te doen ben ik er bij de die buttons achter gekomen hoe ik het voor elkaar kon krijgen en heb ik dit bij het onderdeel bouwen geïmplementeerd.  
<br>
<br>

<h4> Button 1 </h4>
Button 1 verdwijnt bij het klikken op de button. Dit heb ik toegepast door de scale te veranderen van (1,1) naar (0,0) en weer terug naar (1,1) op 100%. Daarnaast verandert de kleur ook bij terugkomst van de button. 
<br>
<br>
<img src= "https://user-images.githubusercontent.com/112857444/208294390-5ad05dd7-0846-473d-a3c9-05324173a678.JPG" width="300" height="400"/>

<br>

<h4> Button 2 </h4>
Button 2 wordt breder bij het klikken. Dit heb ik toegepast door de padding te veranderen. 
<br>
<br>
<img src= "https://user-images.githubusercontent.com/112857444/208294414-6219b004-d26e-481a-b0ce-ae905b984611.JPG" width="300" height="400"/>

<br>

<h4> Button 3 </h4>
Button 3 wordt gevuld met kleur van links naar rechts. Dit heb ik toegepast door een inset box-shadow te gebruiken. 
<br>
<br>
<img src= "https://user-images.githubusercontent.com/112857444/208294984-870c1b7d-552f-4686-a8ec-e1761b3b1cd9.JPG" width="300" height="400"/>

```css
animation-timing-function: linear(0.28, 0.84, 0.42, 1);
box-shadow: inset 100px 0 0 0 var(--highlight-primary);
```

<h4> Button 4 </h4>
Button 4 vult zich met kleur bij een longpress. Koop daagde mij uit om dit uit te zoeken en te proberen. Dit heb ik toegepast met een mouseup en mousedown. Een codevoorbeeld kan je zien bij het onderdeel 'bouwen'. 
<br>
<br>
<img src= "https://user-images.githubusercontent.com/112857444/208295636-5c51e860-7165-4eca-82db-7a56f30b8449.JPG" width="300" height="400"/>

<br>

<h4> Button 5 </h4>
Button 5 verdwijnt boven uit beeld en komt vervolgens vanaf de rechterkant weer terug op de plek. Dit heb ik toegepast met translateY en translateX.  
<br>
<br>
<img src= "https://user-images.githubusercontent.com/112857444/208295714-d9464f9e-8a3e-4cea-994b-f17a6be5be40.JPG" width="300" height="400"/>

```css
@keyframes {
  0% {
    transform: scale(1, 1) translateY(0rem);
  }
  50% {
    transform: scale(1, 1) translateY(-50rem);
  }

  60% {
    transform: scale(1, 1) translateX(50rem);
  }

  100% {
    transform: scale(1, 1) translateY(0);
  }
```
<br>

<h4> Button 6 </h4>
Button 6 draait 2 keer rond bij klikken op de button. Dit heb ik toegepast met rotate(360deg).
<br>
<br>
<img src= "https://user-images.githubusercontent.com/112857444/208295733-44676143-f07e-49b4-b737-ffe394264196.JPG" width="300" height="400"/>

<br>


<h4> Button 7 </h4>
Button 7 heeft een springend blob effect. Dit heb ik toegepast door te spelen met translate3D en scale3D.  
<br>
<br>
<img src= "https://user-images.githubusercontent.com/112857444/208295798-f385f425-0df7-42be-a166-ea238831e9e1.JPG" width="300" height="400"/>

<br>

<h4> Button 8 </h4>
Button 8 beweegt heen en weer bij dubbelklikken. Dit heb ik toegepast door de dblclick event. Een codevoorbeeld kan je vinden bij het onderdeel 'bouwen'. 
<br>
<br>
<img src= "https://user-images.githubusercontent.com/112857444/208295809-39fb579d-aec4-4c40-8dfd-51f679c9c0d0.JPG" width="300" height="400"/>

<br>

<h4> Button 9 </h4>
Button 9 roteert 360graden bij klikken.
<br>
<br>
<img src= "https://user-images.githubusercontent.com/112857444/208295946-010ce0de-be95-4860-b748-70b291119f47.JPG" width="300" height="400"/>

```css
@keyframes rotate {
  0% {
    transform: scale(1, 1) translateY(0);
  }
  100% {
    transform: scale(1, 1) translateY(0) rotate(360deg) ;
  }
}
```
<br>

<h4> Button 10 </h4>
Button 10 blijft aan het beginpunt hangen bij klikken. Dit heb ik toegepast door translateX en translateY te gebruiken en een rotate toe te passen van 90deg. 
<br>
<br>
<img src= "https://user-images.githubusercontent.com/112857444/208295973-3c8045b9-474a-47df-8f18-49eb99ccba43.JPG" width="300" height="400"/>

<br>


<h3>Bouwen</h3>
Bij het bouwen heb ik mij voornamelijk gefocust op makkelijke click events om het onder de knie te kunnen krijgen. Enkele buttons hebben ook een longpress en dubbelklik. 
<br>

<h4> Longpress </h4>

```js
 
function longPress(el, callback, ms = 1000) {
  let timeoutId;

  el.addEventListener("mousedown", () => {
    timeoutId = setTimeout(() => {
      callback();
    }, ms);
  });

  el.addEventListener("mouseup", () => {
    clearTimeout(timeoutId);
  });
}
``` 
<h4> Dubbelklik </h4>

```js
feedforward.addEventListener('dblclick', weirdHandler)
```

<h3>Integreren</h3>
De site staat online op Github en kan worden bekeken, ik heb dit pas gedaan nadat ik alle buttons een animatie had gegeven. Ik moet volgende keer vaker een commit doen, zodat ik code niet kan kwijtraken en terug kan kijken naar oude code. 

<h3>Testen</h3>
Ik heb de site laten bekijken door een studiegenoot en we hebben samen naar de animaties van de buttons gekeken. 
