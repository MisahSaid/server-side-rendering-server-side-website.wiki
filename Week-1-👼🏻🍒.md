> Disclaimer!!! Deze keer pak in mijn wiki schrijf style weer een beetje andersop op de hoop dat ik uiteindelijk de perfecte manier van documenteren vind! Ik heb mijn wiki ingedeeld in 2 weken, omdat het project ongeveer 2 weken duurt. Je kunt per week, per dag vinden wat ik heb gedaan en elke fase ik heb doorlopen die dag van de DLC! Have fun reading xoxo 

# Maandag, 4 maart - (Briefing & Opdrachtgever Kiezen!)
> 2.3.1 : Luistert en vraagt door, neemt wat een ander zegt serieus.

We begonnen de dag met uitleg over de nieuwe opdracht, en na de uitleg gingen we met het team zitten om de briefing te maken. Linkje naar de volledige debriefing: [ReadMe](https://github.com/MisahSaid/server-side-rendering-server-side-website?tab=readme-ov-file#debriefing)

We begonnen met een paar vragen op te stellen:
- Wat, waarom, hoe?
- Wat is de belangrijkste data die moet worden weergeven/ aangepast?

en nog veel meer, maar uit eindelijk hebben we hieruit een debriefing uit gemaakt en hebben we gezamelijk met de opdrachtgevers ook gekeken naar de vraag wat hebben wij van hen nodig om verder kunnen? Welke data hebben we nu nodig etc. 
# Woensdag, 6 maart
## Ontwerpen & Schetsen

<img width="722" alt="Screenshot 2024-03-06 at 11 16 22" src="https://github.com/MisahSaid/server-side-rendering-server-side-website/assets/144008464/951f906c-6f7a-4797-8c80-895dd7fbf7f3">

* Schrijf bij je schets welke elementen statisch(blauw) zijn en welke elementen dynamisch (geel).
* Schrijf bij je schets welke onderdelen van een pagina je in partials(roze) kan opdelen.

Bekijk het live linkje: [Figma document](https://www.figma.com/file/G8PyuPhvj2aB3JXFSCKlRA/Ontwerpen-%2F-schetsen?type=whiteboard&node-id=0%3A1&t=mdcbFz3QKXAvWYre-1)

# Donderdag, Vrijdag
Ik heb deze sprint ervoor gekozen om naar het praticum te gaan omdat ik de stof nog best lastig vond en graag meer tijd in wilde besteden.

Hoe zorg jij er bijvoorbeeld voor dat je je bestand local kan opstarten en nmp install doet etc. Ik heb dit namelijk gedaan met behulp van een 2e jaars, en vervolgens nogmaals door heen ben gegaan met het practicum. 

## Opstarten
![WhatsApp Image 2024-03-15 at 10 35 08](https://github.com/MisahSaid/server-side-rendering-server-side-website/assets/144008464/89e5f4aa-77e1-4453-9073-49bf34452ee9)

okay top!! Het werkt!

<img width="643" alt="Screenshot 2024-03-15 at 10 37 16" src="https://github.com/MisahSaid/server-side-rendering-server-side-website/assets/144008464/7432db8a-938f-42c1-b0a6-53838a7b045b">

## Url design??
Maar nu, hoe begin je? Want we hebben een super document gekregen met super veel pagina's. Hoe begin ik dit en je url's moeilijk! Of toch niet?! Ik heb tijdens het practicum ook nog even gekeken hoe ik dit het beste aan kan pakken en hoe ik de url's zou benoemen:

![WhatsApp Image 2024-03-15 at 10 36 17](https://github.com/MisahSaid/server-side-rendering-server-side-website/assets/144008464/c20f296d-fac7-4263-8059-21df023c1449)

## Dynamische data inladen..
Ja top, alles staat maar hou laadt je nou dynamische data?? Ik heb hierbij terug gekeken naar de pizza uitleg, aantekening van 6 maart:

![WhatsApp Image 2024-03-15 at 10 42 43](https://github.com/MisahSaid/server-side-rendering-server-side-website/assets/144008464/df65ac97-7456-42a2-88a0-3287b2d869f6)

Okay mijn verwarre hoofd wist nu dus een paar dingen, we moeten een site map maken (urls design), we gaan een forEach loop moeten gebruiken (ps ik wist nog niet precies wat dat inhield) en we hebben url's nodig waar de data staat.

Ik heb toen een lijstje gemaakt met alle url's die ik nodig zal hebben:

* https://fdnd-agency.directus.app/items/tm_language

* https://fdnd-agency.directus.app/items/tm_speaker_profile

* https://fdnd-agency.directus.app/items/tm_audio

* https://fdnd-agency.directus.app/items/tm_playlist

>mist nog uitleg my bad

```js

// TODO: routes voor deze pizza applicatie.. GET <-- haha pizza voorbeeld reference 
app.get('/', function(request, response) {


  fetchJson('https://fdnd-agency.directus.app/items/tm_story').then((storiesDataUitDeAPI) => {
    response.render('lessons', {stories: storiesDataUitDeAPI.data})
  });
})
```