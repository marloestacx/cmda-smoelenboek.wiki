Na feedback van de opdrachtgever hebben we besloten om voor de pop up en de aparte detail pagina te gaan. 
Ik heb een catalogus view gemaakt omdat de opdracht gever dit graag wilde zien, onderin de pagina kan je op de letters klikken en deze gaat dan naar de letter toe die erbij hoort. Daarnaast heb ik de footer wat netter gemaakt door de knoppen allemaal even groot te maken. 

Aan de catalogus heb ik een focus toegevoegd. Dit gebeurt door middel van een class die aan de letter wordt toegevoegd waarop je geklikt hebt.

```js 
let oldId;

function letterClicked(clicked_id) {
  const link = document.getElementById(clicked_id);
  const linkOld = document.getElementById(oldId);

  // remove class from previous clicked id
  if (oldId !== undefined) {
    linkOld.classList.remove("letterClicked");
  }

  oldId = clicked_id;
  link.classList.add("letterClicked");
}
```

Door het testen op het grote scherm kwamen we erachter dat als je te lang drukte de content op het scherm geselecteerd werd, dit heb ik uit gezet waardoor je ook geen rechtermuisknop meer kunt gebruiken.

```js 
// disable long press
window.oncontextmenu = function () {
  return false;
};
```

Feedback van de code review
* Voornaam groter
* Filteren op uiterlijk
* Frame per categorie
* Geen zoek resultaten suggestie andere docent
* Timer terug naar overview

Feedback van de design review
* Popup rechts
* Detail pagina styling
* Styling footer

Feedback opdrachtgever
* letters grid view namen kleiner
* Kleuren testen met studenten
* catalog kan naast elkaar, hoeft niet
* Blinde mensen kunnen we niet naar kijken
* Bug fixen (omhoog/omlaag op catalog, vinger op t scherm houden enz)
* Focus state op letter bij catalog in footer
* "aanwezig" in popup veranderen naar "beschikbaar op"
* Vergelijkbare docenten veranderen in andere docenten
* terugknop zodat je van detail af kan gaan
* settimeout toevoegen

![week4](https://user-images.githubusercontent.com/24413936/174478155-77f23ab0-125f-4421-a503-84f60a0ba04e.png)

![week4 1](https://user-images.githubusercontent.com/24413936/174478140-72261c00-6e5f-4bdb-997a-89e732b13523.png)

![week4 2](https://user-images.githubusercontent.com/24413936/174478142-732adef6-45c3-4ed4-bb43-ddc1a399bc06.png)

![week4 3](https://user-images.githubusercontent.com/24413936/174478143-4b5559f1-dac3-480b-aa9f-d0bafc8bcd8c.png)

![week4 4](https://user-images.githubusercontent.com/24413936/174478145-e6b6e99c-1bac-409d-9d30-676a3ac7dbd8.png)

![week4 5](https://user-images.githubusercontent.com/24413936/174478148-1d6302b5-0ee3-4379-b241-a42806b0fe1d.png)

![week4 6](https://user-images.githubusercontent.com/24413936/174478153-61988168-caaf-4bc4-8c1e-0b393683b130.png)

