### 4.3.2 & 4.3.3: Presenteer en onderbouw technische ontwerpkeuzes en implementaties in de wiki van het project. (je presenteert in tekst, schrijf voor een technisch publiek)


Het project ben ik gaan starten met **Sveltekit**

**Wat is Sveltekit? En waarom heb ik gekozen voor sveltekit?**

SvelteKit is een framework.  En biedt om je te helpen bij het bouwen van websites. Het maakt het gemakkelijker om je ideeën om te zetten in werkende applicaties. SvelteKit biedt veel functies aan in een pakket. Alles wat je nodig hebt om een moderne website te bouwen, zit al in SvelteKit.  zoals pagina-routering, server-side rendering, en het genereren van statische sites etc. 

ik heb gekozen voor sveltekit omdat ik al veel ervaring heb met deze framework opgebouwd en ben comfortabel geworden met hoe het te werk gaat. Zo heb ik gemerkt dat het erg gebruiksvriendelijk is.

**Code implementatie**

Voor dit project heb ik de **Github API** moeten gebruiken. Dit was een enorme uitdaging voor mij omdat ik niet wist waar precies te beginnen. Uiteindelijk is het me gelukt data uit mijn github api te halen.

Eerst begin ik met de route waar het deel van dit project zich bevindt. 

Dan moet je naar src/lib/components/card.svelte verwijzen. Hierin vind je de component waar het om draait. 

### Hoe de code inelkaar zit
In het stukje script vindt je de snippet code. We roepen de nieuwe component aan. Het begint bij geven van mijn Github API URL. 

Net als altijd willen we de data ophalen. Ik vraag hierbij mijn repos op. Maar wanneer ik die data heb opgehaald  vertoond het streepjes tussen mijn repo namen. Dus pas ik dit aan bij de map. Met de replace in te vullen van een spatie. 

Te merken is is dat niet alle repos vertoond worden dus vandaar de “page=50” achter de APIurl link. Om er toch wat meer te kunnen laten zien. 

Bij het filter gedeelte is er een functie waarin ik vraag alleen de repos te vertonen met minimaal 1 een gegeven ster. Die is ook filterbaar op werk.

`<script>

  import { onMount } from 'svelte';



onMount(() => {

			const apiUrl = `https://api.github.com/users/EmonaSantiago/repos?sort=updated&per_page=50`;

	
	fetch(apiUrl)
		.then((response) => response.json())
		.then((repos) => {
			repos = repos.map((repo) => {
				return {
					...repo,
					name: repo.name.replace(/-/g, ' ') 
				};
			});

			repos = repos.filter((repo) => repo.stargazers_count > 0);

			repos.sort((a, b) => b.stargazers_count - a.stargazers_count);

			const container = document.getElementById('repos-container');
			repos.forEach((repo) => {
				const repository = document.createElement('section');
				repository.className = 'repository';
				repository.innerHTML = `
				
				
					<h3 href="${repo.html_url}" target="_blank" class="repo-name">${repo.name}</h3>
					
					<section class="repo-bio">
						<p>${repo.description || 'No description available.'} </p>
					</section>

					<section class="repo-button">
						<a href="${repo.homepage}" target="_blank" class="live-button"> ${"PROJECT BEKIJKEN" || 'no link available'} </a>
					</section>
				

				
				`;
				container.appendChild(repository);
			});
		})
		.catch((error) => console.error('Error fetching repos:', error));
});


</script>
<ul id="repos-container"></ul>
`
Verder 

Const container zoekt het element met de id repos container en dit wordt opgeslagen in de variable container. 

Bij for each wordt er gevraagd van de repos lijst elk item los te halen.

En voor elke van die losse repo wordt er een section gemaakt. die wordt opgeslagen als repository en krijgt die benaming. 

Nu het stukje wat mij heel interessantwas. De inhoud van de repositroy stuk wordt als html code ingevoerd hier. 

Als er een repo is in mijn github zonder “description” wordt dat ook aangegeven.

`container.appendChild(repository);`

De repository wordt als child toegevoegd aan het gehele “container” element. 

`.catch((error) => console.error('Error fetching repos:', error));`

En voor wanneer er iets fout gaat bij het ophalen van de data er een foutmelding geven wordt. 

De styling bevindt zich in de app.html doordat ik het maar niet kon verbinden in het css mapje (dit was een ingeschoten issues, wat opgelost is door het door te vragen)

`<style>

	/* styling github api */
		:root {
		   --dark-blue: #2F4156;
		   --mid-blue: #567C8D;
		   --light-blue: #C8D9E6;
		   --beige-color: #F5EFEB;
		   --white-color: #FFFF;
		}

		h2 {
			font-size: 6vw;
			font-weight: 700;
			text-align: center;
		}

		h3 {
			font-size: 24px;
			font-weight: 500;
		}

		a {
			text-decoration: none;
			text-transform: uppercase;
			color: var(--beige-color);
		}

		p {
			color: var(--dark-blue);
		}

		#repos-container {
			display: flex;
			flex-wrap: wrap;
			gap: 3em;
			justify-content: center;
			margin: 2em;
		}

		.repository{
			background: var(--beige-color);
			padding: 10px 20px;
			width: 400px;
			height: 200px;
			border: 5px solid var(--dark-blue);
		}

		.repository:hover {
			transform: scale(1.1);
		}

		.repository h3 {
			color: var(--dark-blue); !important
			grid-area: title;
			font-weight: bolder;
			text-transform: uppercase;
		}

		.repo-bio {
			grid-area: bio;
		}

		.repo-button {
			padding-top: 1em;
			grid-area: button;
			color: var(--lightGrey);
			font-weight: 500;
		}

		.live-button {
			padding: 10px 20px;
			background: var(--mid-blue);
		}

		.live-button:hover {
			background: var(--dark-blue);
		}
</style>
`