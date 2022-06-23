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

![week5](https://user-images.githubusercontent.com/24413936/175244008-0aae167c-b218-4bbc-a523-90213b7d8a55.png)

![week51](https://user-images.githubusercontent.com/24413936/175244006-61a3dfb0-ad5b-4aae-903d-cf65f03cb4b6.png)

![week52](https://user-images.githubusercontent.com/24413936/175244005-5224798b-1708-4a01-b055-74241f4b7854.png)

![week53](https://user-images.githubusercontent.com/24413936/175244002-1b5bce0a-48d3-43d1-85a9-6d62576ea067.png)

![54](https://user-images.githubusercontent.com/24413936/175243999-4190a2ef-18ab-4cfd-8d9d-115a8bd3e946.png)

![55](https://user-images.githubusercontent.com/24413936/175243995-94f986c6-5378-4f72-a967-2e643db98cb9.png)

![week56](https://user-images.githubusercontent.com/24413936/175243968-603c23f2-d6d6-4a01-ae2e-2a321d8f8c91.png)
