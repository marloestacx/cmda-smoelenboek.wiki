Deze week heb ik 2 versies van de detail pagina in Figma gemaakt, vervolgens heeft Roel het pop up idee uitgewerkt en ik het idee met vergelijkbare docenten ernaast. 

<img src="https://user-images.githubusercontent.com/24413936/174477890-3822374d-06b3-4e70-9039-026917d99ba5.png" width="300">

<img src="https://user-images.githubusercontent.com/24413936/174477886-f393daad-c2f2-4ed1-96e9-42d061ad879e.png" width="300">

9 vergelijkbare docenten ophalen 

``` js 
let relatedTeachers = [];

  teachers.forEach((docent) => {
    if (docent.data.naam[0].text !== document.data.naam[0].text) {
      if (document.data.specaliteit == docent.data.specaliteit) {
        relatedTeachers.push({
          docent: docent,
        });
      }
    }
  });

  // get 9 random teachers
  const random = relatedTeachers.sort(() => 0.5 - Math.random());
  relatedTeachers = random.slice(0, 9);
```

Docenten worden nu gesorteerd op achternaam op het home scherm. De header heb ik weggehaald en alle navigatie is verplaatst naar de footer. 

De server.js pagina heb ik ingedeeld in routes waardoor we makkelijker samen aan het project kunnen werken, zo blijft de server.js pagin ook overzichtelijker. 

Bovenaan de pagina heb ik een stuk witruimte geplaatst zodat je de content omlaag kan scrollen en dat mensen in een rolstoel ook bij de bovenste rij docenten kunnen. Wanneer je de pagina laadt scrollt deze automatisch omlaag naar de bovenste rij met docenten.

``` js 
if (
  window.location.pathname === "/" ||
  window.location.pathname === "/catalog" ||
  window.location.pathname === "/overview" ||
  window.location.pathname === "/search" ||
  window.location.pathname === "/filter"
) {
  window.onload = () => {
    window.scrollTo({
      top: 850,
      behavior: "smooth",
    });
  };
}
```

Met de knoppen kan je vervolgens om hoog of omlaag scrollen
``` js 
function up() {
  document.querySelector("html").scrollBy({
    top: -170,
    behavior: "smooth",
  });
}

function down() {
  document.querySelector("html").scrollBy({
    top: 170,
    behavior: "smooth",
  });
}
```

Feedback codereview
* console log opruimen bijvoorbeeld in client.js
* geen javascript in html zoals voor de button
* Code cleanup 

Feedback design review
* Feedback voor de gebruik bij het zoeken 
* Zien waar gebruiker op zoekt
* Feedback als er niks gevonden is

Feedback opdrachtgever
* catelogus als overview (docenten waar de voornaam begint bij a in vakje a, b bij b enz)anders vasilis lijst waar de naam niet onder de foto staat maar bijv op achterkant en omdraait?specialisaties (Lijst mitzy)pop-up (weinig info) en detail pagina (alle info) samen1 account op prismic is geen probleem
* rooster website gebruiken als dataset voor info over het rooster van de docentenmax 20 dingen mogen aangevinkt worden (misschien als cmda ophalen als alle roosters)
* Agenda feature, bijvoorbeeld gastsprekers die handig zijn voor andere jaren



![week3](https://user-images.githubusercontent.com/24413936/174431492-4cb81c49-6b8e-47fc-9d8e-8a0a7959d1aa.png)

![week3 1](https://user-images.githubusercontent.com/24413936/174431475-4e3e59e1-6af1-4410-ba78-7360dd90cde9.png)

![week3 2](https://user-images.githubusercontent.com/24413936/174431478-f16cc04c-2ed1-46e1-8c21-e579bcea201a.png)

![week3 3](https://user-images.githubusercontent.com/24413936/174431488-b1ae8ec3-d044-49e0-a34e-13c29a0f292e.png)

![week3 4](https://user-images.githubusercontent.com/24413936/174431491-527d11ae-0b50-497b-957e-0d653b727863.png)



