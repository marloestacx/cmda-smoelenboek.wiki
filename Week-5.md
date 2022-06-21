In de laatste week hebben we nog wat puntjes op de i gezet om de website af te maken. 

Ik heb een terug knop toegevoegd op de detail pagina. Dit heb ik gedaan met een history.back() zodat je terug gaat naar de pagina waarop je hiervoor was. 

``` html
<button class="backButton" onclick="history.back()">Terug</button>
```

Als je hebt gezocht op een docent kan je daarna filteren op specialiteit en als je hebt gefilterd op een specialiteit kan je daarna zoeken op een docent binnen die specialiteit. 

In de search route maak ik een globaal variabel aan die wordt gevuld met de data die eruit komt als je gezoekt hebt. 

``` js  
global.searchTeachers = docenten;
```

Daarna gebruik ik die data om te filteren op docenten. 

``` js
  searchTeachers.forEach((docent) => {
    if (docent.docent.data.specaliteit.includes(req.query.category)) {
      docenten.push({
        docent: docent.docent,
      });
    }
  });
```