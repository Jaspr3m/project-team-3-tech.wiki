# Persona versie 1

<img width="827" alt="Screenshot 2025-05-12 at 12 58 04" src="https://github.com/user-attachments/assets/240890d3-9d9a-4ede-b70a-50e748959ae3" />

## Deskresearch
### Ivy 

Voor de app TravelLink heb ik online onderzoek gedaan om beter te begrijpen waarom spontane ontmoetingen tijdens reizen belangrijk zijn. Dit onderzoek heb ik gebruikt om de functies en het ontwerp van mijn app beter te maken.

Ik kwam op de website van Skyscanner een interessant onderzoek tegen. Zij zeggen dat mensen spontane reizen leuker vinden dan reizen die lang van tevoren gepland zijn:

“Uit ons onderzoek bleek dat 77% van de mensen zichzelf als spontane reizigers ziet, en bijna de helft (46%) vond spontaan een reis boeken spannender en leuker dan een reis die ze ver van tevoren gepland hadden. Bovendien heeft ongeveer één derde (32%) weleens een reis geboekt naar een plek waar ze nauwelijks iets vanaf wisten.” (Skyscanner, 2023)

Dit past goed bij TravelLink, omdat onze app juist bedoeld is voor mensen die snel iemand willen vinden om mee af te spreken en iets leuks te doen.

Ook vond ik een artikel van Dr. Charlotte Russell, een reispsycholoog. Zij vertelt dat spontane ontmoetingen onderweg zorgen dat je je minder gestrest voelt en meer zelfvertrouwen krijgt:

“Spontaniteit betekent dat je met de stroom meegaat en minder controle probeert te houden. Uit verschillende onderzoeken blijkt dat spontaniteit helpt tegen stress en angst, en dat mensen er zelfverzekerder en sterker door worden.” (The Travel Psychologist, 2023)

Hierdoor bedacht ik dat mijn app zo simpel mogelijk moet zijn, zonder ingewikkelde stappen. Mensen moeten snel kunnen zien wie in de buurt is en wie iets wil doen. Dit maakt het makkelijker en minder spannend om nieuwe mensen te ontmoeten.

Op de website van Lonely Planet las ik ook dat spontane ontmoetingen vaak het leukste deel zijn van een reis, maar dat er nog niet veel apps zijn die dat goed doen:

“Veel reizigers zeggen dat onverwachte ontmoetingen en nieuwe vriendschappen de hoogtepunten van hun reis zijn. Bestaande reisapps richten zich meestal teveel op plannen en te weinig op het spontaan ontmoeten van anderen.” (Lonely Planet, 2024)

Dit bevestigde voor mij dat er echt behoefte is aan een app zoals TravelLink, die snel en eenvoudig is en helpt bij spontane ontmoetingen.

Tot slot keek ik ook op de site van Nielsen Norman Group, een organisatie die onderzoek doet naar gebruiksvriendelijkheid van apps. Zij zeggen dat apps die bedoeld zijn voor sociale ontmoetingen eenvoudig moeten zijn en snel moeten werken:

“Mobiele apps die bedoeld zijn voor sociale interacties moeten zo simpel mogelijk ontworpen worden. Gebruikers moeten snel beslissingen kunnen nemen en makkelijk matches kunnen vinden zonder lang te zoeken.” (Nielsen Norman Group, 2023)

Deze informatie gebruikte ik om te zorgen dat TravelLink overzichtelijk is en dat gebruikers met een paar klikken kunnen vinden wie er in de buurt is en wie dezelfde activiteit wil doen.

Conclusie:
Dankzij dit onderzoek weet ik dat spontane ontmoetingen belangrijk zijn voor reizigers en dat er nog weinig apps zijn die dit goed doen. Daarom richt TravelLink zich volledig op eenvoudige, snelle en spontane ontmoetingen tijdens het reizen.


# Lo-fi schermen

Voor mijn lo-fi prototype heb ik de basics schermen van onze app geschets. Is een app waarin gebruikers elkaar kunnen ontmoeten op locatie. Ik maakte schermen voor login, het invullen van reisdata, een homepage met meetings en locaties, een kaart om mensen in de buurt te zien, en een profielpagina. De focus ligt op eenvoud. 

![lofi](https://github.com/user-attachments/assets/3a4c5a5f-e610-410e-974b-5d7c2390aa36)

# Stijlblad

<img width="928" alt="Screenshot 2025-05-14 at 18 24 19" src="https://github.com/user-attachments/assets/99380fef-2ace-4091-a9a7-dc344696b7b5" />
versie 2
![Stijlblad v2](https://github.com/user-attachments/assets/e68c636d-4df2-479f-af53-1f9f0ff8cbfe)

# Api

📘 API (in server.js)

Methode | URL | Wat 
-- | -- | --
GET | /create-test-profile | Maakt een testgebruiker aan
GET | /profile/:id | Laat profiel van 1 gebruiker zien
POST | /profile/:id | Slaat veranderingen op in het profiel
  |   |  
# Onderzoek router die database ophalen onderzoek 

<img width="876" alt="Screenshot 2025-05-22 at 15 18 54" src="https://github.com/user-attachments/assets/d59fabe9-0016-4069-8f7d-20d7a956034b" />

bron: https://www.mongodb.com/resources/languages/mern-stack-tutorial#setting-up-the-react-router 


# Insert0ne 

<img width="839" alt="Screenshot 2025-06-19 at 12 21 19" src="https://github.com/user-attachments/assets/bc7b4573-7539-41b3-a979-a8ed37b9f51e" />

bron: insert0ne: https://www.mongodb.com/docs/manual/reference/method/db.collection.insertOne/


# Post en get / Routing
<img width="839" alt="Screenshot 2025-06-19 at 12 23 07" src="https://github.com/user-attachments/assets/15d6f90b-e533-48b8-bbe0-31af9a7670cc" />
bron: https://expressjs.com/en/guide/routing.html
# Partials 
<img width="839" alt="Screenshot 2025-06-19 at 12 24 26" src="https://github.com/user-attachments/assets/3530a3a6-29c7-4dde-9fa2-17f43e1dfec5" />

bron: https://www.digitalocean.com/community/tutorials/how-to-use-ejs-to-template-your-node-application
# Tags
- `<%` 'Scriptlet' tag, for control-flow, no output
- `<%_` ‘Whitespace Slurping’ Scriptlet tag, strips all whitespace before it
- `<%=` Outputs the value into the template (HTML escaped)
- `<%-` Outputs the unescaped value into the template
- `<%#` Comment tag, no execution, no output
- `<%%` Outputs a literal '<%'
- `%>` Plain ending tag
- `%>` Trim-mode ('newline slurp') tag, trims following newline
- `_%>` ‘Whitespace Slurping’ ending tag, removes all whitespace after it

bron: https://ejs.co/#docs
# Update0ne etc
<img width="755" alt="Screenshot 2025-06-19 at 12 26 18" src="https://github.com/user-attachments/assets/9445adc6-98b5-421b-8b13-7871192581f9" />
bron: https://www.mongodb.com/docs/manual/tutorial/insert-documents/
# Multer / Bestand (Foto's) uploaden

<img width="727" alt="Screenshot 2025-06-19 at 12 27 15" src="https://github.com/user-attachments/assets/c489a9a3-21f1-426d-a5cb-8a005c4722a2" />

bron: https://www.npmjs.com/package/multer  

# Navbar hightlighten (.active) 
bron: https://www.youtube.com/watch?v=mP2LnkOqLHk 

![Screenshot 2025-05-22 at 16.57.29.png](attachment:a82ef5bd-2514-4137-aa22-32e8ef838ec8:Screenshot_2025-05-22_at_16.57.29.png)

![Screenshot 2025-05-22 at 16.57.32.png](attachment:22606d73-79ac-46d9-8d20-acba8772681b:Screenshot_2025-05-22_at_16.57.32.png)

Code van multer voor het uploaden vna foto: https://www.npmjs.com/package/multer 

![Screenshot 2025-06-05 at 01.55.57.png](attachment:9d18c4fa-e531-4f61-9356-bd986f954655:Screenshot_2025-06-05_at_01.55.57.png)

![Screenshot 2025-06-05 at 02.02.46.png](attachment:28308bf1-7337-4389-9e17-17fd2b7a7f4c:Screenshot_2025-06-05_at_02.02.46.png)

![Screenshot 2025-06-11 at 21.05.48.png](attachment:e679daa1-45a3-4263-80cc-8bf81fe18b4f:Screenshot_2025-06-11_at_21.05.48.png)

multer installeren: https://github.com/expressjs/multer 

app.get('/profile/:id', requireLogin, async (req, res) => {
// … profiel ophalen en renderen …
}); voor als je wilt profiel zien moet je inlogen

![Screenshot 2025-06-12 at 14.31.02.png](attachment:ebcaea86-b12e-42ce-803d-631ca147758e:Screenshot_2025-06-12_at_14.31.02.png)

als ik nu inlog zie ik dit
