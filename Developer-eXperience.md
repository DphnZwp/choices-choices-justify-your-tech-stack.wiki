## React
React is de meest geliefde en meest gebruikte framework volgens de [state of frontend](https://tsh.io/state-of-frontend/) en veel andere surveys. Ik was erg nieuwschierig waarom het zo populair is, daarom ben ik erg blij dat ik dit framework gekozen heb. Ik was ook erg geïnteresseerd in de framework Next, omdat dat `ssr` heeft.

Zowel Sveltekit als React.js zijn op componenten gebaseerde JavaScript-frameworks voor de ontwikkeling van webapplicaties. Hun belangrijkste verschil is dat Svelte geen virtuele DOM gebruikt. Het compileert je code tijdens het bouwen tot vanilla JavaScript, terwijl React je code tijdens runtime interpreteert.

### Voordelen van React
- **Virtual DOM** is de winnende kaart van React en een van de belangrijkste functies, verantwoordelijk voor verbeterde prestaties. Het was zo goed dat het Vue sterk inspireerde.
- React heeft een **enorme community** van ontwikkelaars over de hele wereld. Zakelijk gezien is de beschikbaarheid van een aanzienlijk aantal competente React.js-ontwikkelaars over de hele wereld een van de belangrijkste voordelen die je in jeproject kan gebruiken.
- Testen Functionaliteit. De React Developer Tools zijn ontworpen als Chrome- en Firefox-dev-extensie en stellen je in staat om de React-componenthiërarchieën in de virtuele DOM te inspecteren. Het stelt je ook in staat om bepaalde componenten te selecteren en hun huidige rekwisieten en staat te onderzoeken en te bewerken.

### Wat is Virtual DOM?
Het is een virtuele weergave van het documentobjectmodel dat dient als tijdelijke geheugenopslag voor alle wijzigingen die in de gebruikersinterface zijn aangebracht.

Met de echte DOM zou elke wijziging een update activeren, waardoor de web-apps worden vertraagd. Virtuele DOM daarentegen vertraagt dat proces totdat het de meest efficiënte manier vindt om de echte DOM bij te werken en weer te geven, ook wel het afstemmingsproces of diffing genoemd.

Svelte was het er niet mee eens dat je alleen met virtuele DOM geweldige prestaties kunt bereiken, en het is erin geslaagd om het te bewijzen. Diffing, hoewel het effectief kan zijn, vereist nog steeds veel werk. Dus Svelte besloot dat helemaal over te slaan.

## Svelte
- Svelte heeft **niet zoveel tools van derden** nodig vergeleken React. React, een zeer lichtgewicht bibliotheek die alleen op de weergavelaag is gericht, vereist tools van derden voor zaken als statusbeheer of om geweldige animaties te maken. Dit is niet per se een slechte zaak - voor kleine projecten met weinig functies is het misschien wel perfect. Toch is het vermeldenswaard dat Svelte ingebouwde effecten, overgangen en animaties heeft die de grootte van uw app niet vergroten - wat een direct resultaat is van codecompilatie. Svelte laadt alleen de benodigde onderdelen.
- Svelte heeft ook verschillende manieren om met [staatsbeheer](https://blog.devgenius.io/state-management-in-svelte-b045213c9138) om te gaan die je kunt gebruiken.
- Svelte is lighter. Door zijn omvang laadt de webapplicatie sneller, is de responsiviteit feilloos en worden de bandbreedtekosten verlaagd.
- Svelte biedt snellere webontwikkeling. De gegenereerde code is leesbaarder, eenvoudiger en veel korter dan die van React. U kunt vergelijkbare resultaten behalen met minder code, zonder de angst om de kwaliteit in gevaar te brengen. Dit betekent op zijn beurt dat het project gemakkelijk te onderhouden en nog gemakkelijker te debuggen is. En als er nieuwe teamleden aan het Svelte-project worden toegevoegd, kunnen ze snel begrijpen wat er gebeurt en meteen aan de slag gaan.

## Conclusie
Ik vind zelf Svelte beter dan React, omdat je voor je projecten om een kleinere bundelgrootte, onderhoudbare code en uitzonderlijke prestaties kan bereiken zonder de VDOM. Door de eenvoud van het framework stelt Svelte ontwikkelaars in staat om sneller een website voor te bereiden. Het grootste nadeel is dat de Svelte community nog erg klein is vergeleken React, dus je kan er minder banen in vinden dan React of andere frameworks.