# Bouwen

Ik begin met een array waarin de id's staan van de tag titels die een header tag moeten worden.
```js
const headerTagIds = [
		'clpl0vr7g16x10bvz5txuso4g',
		'clpl0rq3814cl0bvzawxbkmtm',
		'clpldj1qq2d5r0bw483xnvoyh',
		'clpldjitj6nx10bw03rhqup1v'
	];
```
In deze variabele zitten de tags overeenkomen met een specifiek id.

```js
	const headerFilterTags = data.tags.filter((tag) => headerTagIds.includes(tag.id));
```

Eerst was ik begonnen met het array veranderen in een set. Ik heb hier een set van gemaakt omdat ik steeds een error kreeg dat werkvorm.has geen functie kon zijn. Door gebruik te maken van set werd de array veranderd in een set en de set was dan wel een functie. 

```
// Hier maak ik een nieuwe set aan voor de tags. Hier probeer ik aan de hand van de map() functie te zorgen dat de tags niet in een object veranderden

let selectedTags = new Set(data.tags.map(tag => tag.titel));


// Functie om met de verandering van een checkbox om te gaan.
function handleCheckboxChange(event) {
    const { checked, value } = event.target;
// Als de checbox is gecheckt wordt de value tag.titel toegevoegd.
    if (checked) {
      selectedTags.add(value);
    } else {
      selectedTags.delete(value);
    }
```

Dit leek eerst te werken omdat ik dan wel alle werkvormen met geselcteerde tags terug kreeg.

Het volgende probleem was dat ik wel alle werkvormen terug kreeg maar als een werkvorm meerdere tags had kreeg ik de werkvorm vaker te zien. Om dit op te lossen besloot in een functie te maken om de dubbele werkvormen eruit te filteren.

![image](https://github.com/Demivdm/back-to-static-site-generation/assets/112861166/3c20a9a6-afaf-45fa-a834-967d8f3a4c23)

