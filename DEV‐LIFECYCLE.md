Welcome to the back-to-static-site-generation wiki!

# Analyseren

Na het opzetten van het project hebben wij gelijk gekeken wat de DoD waren voor deze sprint:

<img width="1063" alt="image" src="https://github.com/MokhtarAkle/back-to-static-site-generation/assets/34092733/2ca69625-3dca-423e-9680-a88730f59393">


Wij zijn daarna begonnen met het maken van de team canvas:

<img width="740" alt="image" src="https://github.com/modous/back-to-static-site-generation/assets/34092733/91bdc3b8-f3fa-4366-a02f-1599868f31ba">


We hebben voor deze sprint dezelfde opdrachtgever en hebben daarom alleeb besloten het hoofddoel aan te passen. Voor de rest waren er geen grote veranderingen.

 Ook hebben hebben wij de code conventies in een apart bestand aangemaakt. Zodat wij allemaal de zelfde structuur hanteren. En hebben wij verder een collaboration conventies bestand aangemaakt voor algemene afspraken zoals de standups die wij elke maandag woensdag en vrijdag doen.

Hierbij een link naar onze team canvas: https://miro.com/app/board/uXjVNMqkvNg=/


## Code Conventies:

We hebben ook weer code conventies afgesproken om onze code zoveel mogelijk op elkaar te laten lijken. Zo spraken we af hoe we html, css en javascript gaan schrijven. Bijvoorbeeld het gebruik van camelCasing van id's in css en variabelen in javascript.

Hier is de link naar de code conventies: https://github.com/modous/back-to-static-site-generation/wiki/Code-Conventies

## Collaborating conventions

Wij zijn weer bij elkaar gaan komen zitten om de collaboration conventions bestand aan te maken. Hierin hebben we paar dingen besproken hoe we verder te werk zouden gaan werken de aankomende week.

Hierbij weer de link voor de collaborating conventions: https://github.com/modous/back-to-static-site-generation/wiki/Collaborating-conventions

## Github Projectboard

We hebben het projectboard van strandeiland gekoppeld aan de huidige repository zodat we de oude issues mee konden nemen naar de nieuwe project. Ook heb ik nieuwe issues aangemaakt en mijn naam eraan gekoppeld. Voor de issues waar ik gelijk mee te werk zou gaan heb ik verplaatst naar in progress. Ik heb de atomic design van mijn navigatie bar toegevoegd en gewerkt aan de 17 sustainable life goals die op elke wens zou moeten komen te staan.

<img width="1093" alt="image" src="https://github.com/modous/back-to-static-site-generation/assets/34092733/f335967f-c3ba-4acf-b040-25d7bd014dfb">

Hierbij de link naar het projectboard:https://github.com/users/MokhtarAkle/projects/4/views/1

# Ontwerpen
>Mohamed

Ik heb voor het maken van de SDG's op de wens pagina's een breakdown schets gemaakt. Deze ziet er zo uit:

<img width="458" alt="image" src="https://github.com/MokhtarAkle/back-to-static-site-generation/assets/34092733/943415ca-0125-4ad5-8a29-a7a3a0b8689a">

De data wordt straks opgehaald uit Hygraph en de rij wordt maximaal 4 svg's breed. Als het scherm kleiner wordt dan worden het rijen van 2.

Ik en David hebben een schets gemaakt voor de filter en sorteer functie:

<img width="342" alt="image" src="https://github.com/MokhtarAkle/back-to-static-site-generation/assets/34092733/da9ca56b-6613-4910-84b8-b59df43e7e4e">


# Bouwen
>Mohamed

Ik heb de menu knop aangepast zodat je een X ziet wanneer de menu open is en het woord "Menu" Ziet wanneer het menu niet te zien is. Dit heb ik gedaan met een one line if statement. Als mobileDropdownActive true is dan zie je een X en anders "Menu":

```HTML
<button class="Menu" on:click={openMobileMenu}> {mobileDropdownActive ? 'X' : 'Menu'}</button>
			{#if mobileDropdownActive}
				<!-- {#each Link as Item} -->
				<Link href="/berichten" title="berichten"></Link>
				<Link href="/activiteiten" title="Activiteiten"></Link>
				<Link href="/Over strandeiland" title="Over strandeiland"></Link>
				<Link href="/planning" title="Planning"></Link>
				<Link href="/participatieteam" title="participatieteam"></Link>
				<Link href="/personen" title="Personen"></Link>
				<Link href="/organisaties" title="Organisaties"></Link>
				<Link href="/Wensen" title="Wensen"></Link>
				<!-- {/each} -->
			{/if}
```

Ook heb ik de sdg's uit de hygraph cms opgehaald. Hier zie je hoe ik de query heb aangepast zodat ik de images meekrijg:

```js
let query = gql`
		query getWish($id: ID!) {
			wish(where: { id: $id }) {
				id
				heading
				description
				date
				label
				image {
					url
					image {
						url
					}
				}
			}
			statusUpdates {
				date
				comment {
					text
				}
				uid
				id
			}
		}
	`;
```

En met deze regel haal ik de image op:

```html
<img src={data.wish.image.image.url} />
```


Ook heb ik de navbar en sdg opgedeeld in atomic design components. Hier een voorbeeld hoe ik het met de Sdg's doe.

**Atom:**

Door export let data te doen kan ik de data die hij uit hygraph ophaalt meegeven aan andere bestanden.

```html
<script>
	export let data;

	// console.log(data);
</script>

<img class="susDevGoal" src={data.wish.image.image.url} alt="Sustainable development goals" />

<style>
	.susDevGoal {
		max-width: 100px;
		max-height: 100px;
		margin: 1em;
	}
</style>
```

**molecule:**

ik import de sdg image uit de atom.

```html
<script>
	import SdgImage from '../atoms/sdgImage.svelte';
	export let data;
	// console.log(data.wish.image.url);
</script>

<section class="container-susDevGoal">
	<img
		class="susDevGoal"
		src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Sustainable_Development_Goal_01NoPoverty.svg/599px-Sustainable_Development_Goal_01NoPoverty.svg.png"
		alt="sustainable development goal 1"
	/>
	<SdgImage {data} />
</section>

<style>
	.susDevGoal {
		max-width: 100px;
		max-height: 100px;
		margin: 1em;
	}
	.container-susDevGoal {
		display: flex;
		flex-direction: row;
		margin-left: 2em;
	}
</style>

```

**De pagina van wens(page.svelte:**

Ik importeer de sdg uit molecules.

```js
import Sdg from '$lib/molecules/sdg.svelte';
```

ik geef zo data mee van hygraph zodat hij de image in de atom ook kan ophalen.

```html
<Sdg {data} />
```


# Integreren

## Live zetten op Vercel

Wij hadden de website eerst live gezet op Vercel maar nadat er een error verscheen over een graph-ql request zijn we overgestapt naar Netlify

## Live zetten op Netlify

Wij hebben de website live kunnen zetten op Netlify:
[Bekijk de site 📶](https://hallostrandeiland-s16.netlify.app/)

# Testen

Ik heb eerst een test gedaan op performance en accessibility door middel van een Lighthouse test.

## Performance

In ligthouse heb ik een performance test gedaan, die kwam positief terug wat ik ook had verwacht.

## Accesibility

Ik heb een ligthouse test gedaan, op Accessibility heb ik een score van 100%. Om verder te kijken of alles werkt op basis van toegankelijkheid doe ik nog een user test.


Ik heb daarna zelf ook de Navigatie Component getest door middel van een User test en een Browser test. Ik heb de Browsers Safari en Chrome gebruikt om te testen beide werkten prima zonder problemen.

![image](https://github.com/modous/dont-repeat-yourself-component-library/assets/34092733/2523e4a0-e611-4701-bc2c-c1daa588a8e0)

Ook is mijn code volledig responsive dit heb ik zelf getest op verschillende beeldbreedtes ik gebruik hiervoor media query's.

## Google Lighthouse test

Resultaten mobiel

<img width="203" alt="Schermafbeelding 2023-11-23 om 10 21 26" src="https://github.com/Stefan-Espant/dont-repeat-yourself-component-library/assets/89298385/1456a254-699a-462a-afc4-d88778e2997d">

Resultaten op Desktop

<img width="198" alt="Schermafbeelding 2023-11-23 om 10 21 44" src="https://github.com/Stefan-Espant/dont-repeat-yourself-component-library/assets/89298385/e4aa1055-5ab1-4922-a90c-a12216766546">


### Toegankelijkheid

De toegankelijkheid gaf op mobiel en desktop een score van 100%. 

### Performance

De performance was veel slechter op zowel mobiel als desktop. Dat lag aan de grote afbeeldingen. 

![Schermafbeelding 2023-11-23 om 20 16 13](https://github.com/Stefan-Espant/dont-repeat-yourself-component-library/assets/89298385/fe9d5580-c391-47ef-8950-1b7c1326f1e4)

## HTML Validatie

Ook had ik naast de Lighthouse test een validatie uitgevoerd of de html acceptabel was. Ik kreeg geen errors.

![Schermafbeelding 2023-11-23 om 20 07 43](https://github.com/Stefan-Espant/dont-repeat-yourself-component-library/assets/89298385/2aa20f53-d8a9-4ba9-9460-48773b2c18f2)

## Progressive enhancement

Ook heb ik ervoor gezorgd dat de navigatiebar op elke device te gebruiken is ook als javascript niet werkt. Die ziet er zo uit:

<img width="1244" alt="image" src="https://github.com/modous/dont-repeat-yourself-component-library/assets/34092733/5dba380b-fb50-405c-86f3-788988f6df3f">

Het menu is uitgeklapt wanneer de javascript het niet doet. Je kan de button dan ook niet dichtklappen.
