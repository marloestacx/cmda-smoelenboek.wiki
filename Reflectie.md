# Reflectie

## Web App From Scratch

Bij WAFS hebben we gewerkt met NodeJs en  Express, dit hebben wij in het Smoelenboek ook gebruikt. Het Smoelenboek had geen API maar werkt via een Headless CMS, dit werkt iets anders met inladen maar daarna gaat het verwerken en tonen van de data hetzelfde. Elke week hebben we met de opdrachtgever het product getest waarop we dan weer een iteratie gemaakt hebben. Er is een zero state toegevoegd wanneer er nog geen docenten in het CMS zitten en een error state als je zoekt naar een docent er geen resultaten zijn. 

## CSS To The Rescue

Onder resultaat is 1 geheel geworden en past precies bij de CMD huisstijl. Voor de achtergrond hebben we dezelfde kleur grijs gebruikt als de media lounge heeft. Tijdens CSS To The Rescue heb ik geëxperimenteerd met grid wat ik nog niet gebruikt had en heb dit bij het Smoelenboek weer toegepast omdat me dat wel erg goed bevallen was. 

## Browser Technologies

Omdat het Smoelenboek voor 1 groot scherm wordt gemaakt hoefde we geen rekening te houden met dat bepaalde functies misschien niet op oudere apparaten zouden werken. Wel hebben we ons ontwerp aangepast aan het grote scherm, zo hebben we een toetsenbord ingebouwd zodat je op het touch screen kan typen. De core functionaliteit (het zien van docenten) werkt altijd omdat dit via server side JavaScript wordt gegenereerd, helaas moet je via een pop-up naar de detailpagina gaan die alleen werkt als je JavaScript aan hebt staan. Het zoeken en filteren gebeurt ook server side. We hebben het Smoelenboek toegankelijk gemaakt voor kleinere mensen en mensen in een rolstoel door knoppen toe te voegen waarmee je de pagina omhoog en omlaag kunt scrollen waardoor je altijd bij de bovenste rij kunt. 

## Progressive Web Apps

De data van het Smoelenboek wordt via de server gegenereerd, net zoals het zoeken en filteren. We hebben de lijstjes om de docenten heen geminified omdat we zagen dat dit wel grote bestanden waren die elke keer moesten laden. Door de krappe tijd zijn we er bij dit project helaas niet aan toegekomen, maar het was handig geweest als we de docenten lokaal hadden opgeslagen want nu moet de app soms wel lang laden. Op de omhoog en omlaag scrol knoppen zit een smooth variabel waardoor het scrollen er natuurlijk uit ziet. 

## Real Time Web
Naast het project plaatsen op Heroku heb ik verder niks van Real Time Web toegepast omdat het vanaf 1 computer op 1 scherm gaat draaien en er dus geen behoefte is aan sockets of ondersteuning voor meerdere gebruikers. 

## Human Centered Design

Het Smoelenboek werd niet voor 1 iemand gemaakt zoals bij Human Centered Design maar voor alle studenten en docenten van CMD. Het testen bij HCD werkte hetzelfde als hoe we het bij het Smoelenboek deden, elke week liet je een nieuwe versie aan de opdrachtgevers zien waarop je feedback kreeg en daar dan weer een nieuwe versie op maakte. Door de bediening en zoek velden onderaan de pagina te plaatsen kan iedereen er bij en door scrol knoppen toe te voegen kunnen ook kleine mensen of mensen in een rolstoel bij de bovenste rij met docenten.