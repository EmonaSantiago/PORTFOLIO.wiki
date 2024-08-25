### Bouw fase

Navigeer door de bouw fase heen
- [Start Svelte project]()
- [Github API]()
- [Prismic]()
- [Gebruikte bronnen]()

## De Github API

Hieronder vind je de snippet code waarmee het me gelukt is de data van mijn github repos op te halen. In de apiURL vind je mn github api link.  Ook is er een functie te vinden waarin er een filter gebruikt wordt alleen de repos te vertonen die een ster hebben in mijn github. Zo kan ik zelf snel filteren welke ik wil vertonen in de applicatie. 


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
`

## Svelte project
npm create svelte@latest my-app

cd my-app

npm install

npm run dev

**Waarom Sveltekit?**
Ik heb eerder gewerkt met Sveltekit. SvelteKit is een modern web framework dat populair wordt vanwege zijn efficiëntie en ontwikkelaarsvriendelijke aanpak.

## Github API
**Handige bron:**
https://www.11ty.dev/docs/quicktips/eliminate-js/

<img width="440" alt="Schermafbeelding 2024-08-22 om 13 07 02" src="https://github.com/user-attachments/assets/5eeb4fd3-d45a-468d-bcaf-c7173320d4e9">
<img width="440" alt="Schermafbeelding 2024-08-22 om 13 07 02" src="https://github.com/user-attachments/assets/1c19b8b2-f825-43c8-84c3-176551356e2a">
<img width="440" alt="Schermafbeelding 2024-08-22 om 15 31 06" src="https://github.com/user-attachments/assets/1b5110fe-e75d-4c02-987a-17228948ac74">
<img width="446" alt="Schermafbeelding 2024-08-25 om 14 59 13" src="https://github.com/user-attachments/assets/fb9d1187-f041-4823-a300-bb3b22e7cfbc">
<img width="391" alt="Schermafbeelding 2024-08-25 om 13 56 22" src="https://github.com/user-attachments/assets/52b3e120-1360-4d57-aee2-c3f0ff574e70">

## Prismic

<img width="379" alt="Schermafbeelding 2024-08-12 om 15 23 23" src="https://github.com/user-attachments/assets/c735a95b-dfb1-4eae-9bb4-a3eb444eef74">
<img width="379" alt="Schermafbeelding 2024-08-12 om 15 23 23" src="https://github.com/user-attachments/assets/d71cfd0f-6abf-43c7-a63c-7e54bed2e4d9">
<img width="305" alt="Schermafbeelding 2024-08-25 om 13 31 41" src="https://github.com/user-attachments/assets/c1f4fb98-48e1-471b-930f-e4cf0f972d09">
<img width="379" alt="Schermafbeelding 2024-08-12 om 15 23 23" src="https://github.com/user-attachments/assets/3f7a7a7f-484e-438d-9339-c9030da5f290">
