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
Toen de tags op waren gehaald bleven ze in de eerste instantie op undefined staan. De tags stonden binnen werkvormen in de query en daarom werkte het niet. Wanneer een werkvorm maar 1 tag had, werd tags niet meer als array gezien en kan er geen Each doorheen lopen. Dit heb ik opgelost door simpelweg de structuur van de query te veranderen.

Daarna ben ik begonnen met de array veranderen in een set. Ik heb hier een set van gemaakt omdat ik steeds een error kreeg dat werkvorm.has geen functie kon zijn. Door gebruik te maken van set werd de array veranderd in een set en de set was dan wel een functie. 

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

De filter om de dubbele werkvormen eruit te halen zag er in de eerste instantie zo uit:

```
function filterWerkvormen() {
  // nieuwe set om de werkvormen in te zetten
  let uniqueWerkvormTitles = new Set();

  // Filter  de werkvormen op basis van de bijbehoorende tags
  const filteredWerkvormen = data.werkvormen.filter(werkvorm => {
    const hasSelectedTags = werkvorm.tags.some(tag => selectedTags.has(tag.titel));

    // check of de titel 1 of meerdere keren voorkomt
    if (hasSelectedTags && !uniqueWerkvormTitles.has(werkvorm.title)) {
      uniqueWerkvormTitles.add(werkvorm.title);
      return true;
    }

    return false;
  });

  return filteredWerkvormen;
}
```
Op het begin leek het te werken maar er was iets vreemds aan de hand met het filteren. Wanneer er op de eerste tag en daarna op de tweede tag werd geklikt was er niks aan de hand. Maar wanneer de gebruiker een van de achterste tags probeert te selecteren en daarna een tag die voor de geselecteerde tag staat. Dan werd de eerst geselecteerde tag alsnog gedupliceerd. 

Ik begreep eerst niet waarom omdat ik ook geen foutcode kreeg. Mijn manier van dit probleem aanpakken was het proberen uit te leggen aan iemand. Tijdens deze uitleg kwam ik erachter dat de Set() misschien het probleem was.

Nadat ik dit had onderzocht klopte mijn vermoeden inderdaad. Bij een array kan er heen en terug door de array worden geittereerd. Bij een Set is het alleen mogelijk om vooruit te gaan. Svelte kan niet detecteren wanneer er teruggegaan wordt binnen de set. Dit heb ik opgelost door mijn sets weer terug te veranderen in een array. 

Nu liep ik in de eerste instantie wel weer tegen hetzelfde probleem aan namelijk werkvorm.has is geen functie.
```
{#if filteredWerkvorm.tags.some((tag) => selectedTags.has(tag.titel))}
```
 Ik heb dit op kunnen lossen door in plaats van has includes te gebruiken. includes werkte wel in combinatie met de array. Het probleem lag dus uiteindelijk in mijn each binnen de html en niet in het script zoals ik eerst dacht.
```
 {#if filteredWerkvorm.tags.some(tag => isTagSelected(tag.titel))}
```
Op dit punt waren alle checkboxes gecheckt wanneer de gebruiker de filter opende, alleen wanneer alle checkboxes aan stonden waren alle werkvormen te zien en anders niet. Dat kan erg vervelend zijn wat het betekende dat ze eerst alle checkboxes uit moesten zetten om vervolgens degene aan te laten die ze wel wilde. Niet erg gebruiksvriendelijk dus. Mijn volgende stap was om een functie te maken die keek of er een van de checkboxes gecheckt was. Als dat zo is dan wordt alleen die tag met de bijbehorende werkvorm getoond. Wanneer dat niet zo is ziet de gebruiker alle werkvormen. Daarvoor heb ik de volgende functie gebouwd;
```
  function updateDisplayedWerkvormen() {
    if (selectedTags.length === 0) {
      displayedWerkvormen = alleWerkvormen;
    } else {
      displayedWerkvormen = filterWerkvormen();
    }
  }
```
De bovenstaande functie kijkt of er een selectedtag is, wanneer deze er niet is worden alle werkvormen getoond. Anders wordt de functie filterWerkvormen uitgevoerd.