Deze week heb ik lijstjes toegevoegd aan prismic, de docenten kunnen zelf uit een paar lijstjes kiezen. Ook heb ik een filter en zoek functie toegevoegd.

Filteren op specialiteit 

``` js
  let docenten = [];
  //get all teachers with chosen category
  document.forEach((docent) => {
    if (docent.data. specialiteit.includes(req.query.category)) {
      docenten.push({
        docent: docent,
      });
    }
  });
```

Feedback code review
* Code convenites
* Post naar api kan wel
* login niet maken maar faken
* components (atomic design??)
* PE - visie op websites maken

Feedback design review
* 100 docenten toevoegen
* wat kunnen docenten / studenten ermee
* testen op groot scherm
* filteren / sorteren 
* Expertise 

Feedback opdrachtgever
* Foto met actie
* Meerdere foto’s
* Dagen werken in rooster invullen
* Werkdagen en HvA Mobiel nummer is openbaar
* Rollen (afstudeer, SRP)
* Tips
* Leuke projecten
* Mogelijkheden [rooster.hva.nl](http://rooster.hva.nl/) bekijken
* Hints ipv 600 input velden
* Creatief hoekje voor docenten
* Canvas waar ze kunnen tekenen
* Niet openbaar
* Inloggen met HvA ID of localhost
* Na 2min op detail page terug naar homepage
* Grijs als persoon afwezig is ipv aanwezig en afwezig indeling - Dag van vandaag erbij
* Grote scherm bedenken
* Detail als popup of gerelateerde docenten ernaast. 
* Per les uur invullen
* CSV geen must wel handig

![week2](https://user-images.githubusercontent.com/24413936/174433012-4b8afaf0-378f-4a07-a1ea-037f849b8b31.png)

![week2 1](https://user-images.githubusercontent.com/24413936/174432996-04a43202-0d5f-4cd6-9017-7251a61152c9.png)

![week2 2](https://user-images.githubusercontent.com/24413936/174433004-57676247-d728-429f-b184-64d4bc4a7336.png)

![week2 3](https://user-images.githubusercontent.com/24413936/174433009-1a1ae129-f7a7-41e9-bbdd-fa8f7a53b902.png)

![week2 4](https://user-images.githubusercontent.com/24413936/174433011-37a0702f-0212-4f58-9503-34d67186cfca.png)





