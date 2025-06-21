# Week2
## Onderzoek: 
### Persona versie 1

<img width="827" alt="Screenshot 2025-05-12 at 12 58 04" src="https://github.com/user-attachments/assets/240890d3-9d9a-4ede-b70a-50e748959ae3" />

### Deskresearch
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
# Week 3
## Ideeën genereren
### Lo-fi schermen

Voor mijn lo-fi prototype heb ik de basics schermen van onze app geschets. Is een app waarin gebruikers elkaar kunnen ontmoeten op locatie. Ik maakte schermen voor login, het invullen van reisdata, een homepage met meetings en locaties, een kaart om mensen in de buurt te zien, en een profielpagina. De focus ligt op eenvoud. 

![lofi](https://github.com/user-attachments/assets/3a4c5a5f-e610-410e-974b-5d7c2390aa36)

### Me - fi
### Stijlblad

<img width="928" alt="Screenshot 2025-05-14 at 18 24 19" src="https://github.com/user-attachments/assets/99380fef-2ace-4091-a9a7-dc344696b7b5" />
versie 2



![Stijlblad v2](https://github.com/user-attachments/assets/bebb1b87-6fa9-4cd4-a017-4e30149243e4)
# Week 4
## Api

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
# Week 5
# Multer / Bestand (Foto's) uploaden

<img width="727" alt="Screenshot 2025-06-19 at 12 27 15" src="https://github.com/user-attachments/assets/c489a9a3-21f1-426d-a5cb-8a005c4722a2" />

bron: https://www.npmjs.com/package/multer  

# Week 5
### Feedback & iteraties

<img width="562" alt="Screenshot 2025-06-20 at 02 42 27" src="https://github.com/user-attachments/assets/03fa98a1-6553-4267-b8e5-3758d24f11ad" />
<img width="604" alt="Screenshot 2025-06-20 at 02 43 03" src="https://github.com/user-attachments/assets/f24ae79f-9637-4dfc-bda0-043d3f6a4d9f" />

<img width="562" alt="Screenshot 2025-06-20 at 02 42 44" src="https://github.com/user-attachments/assets/0797bd09-4435-41c5-94bf-90f4571cd388" />
<img width="604" alt="Screenshot 2025-06-20 at 02 43 13" src="https://github.com/user-attachments/assets/b1a45a84-97ce-4ac5-b203-2cfdb2293d33" />

### Navbar hightlighten (.active) 
bron: https://www.youtube.com/watch?v=mP2LnkOqLHk 

<img width="547" alt="Screenshot 2025-06-20 at 02 43 27" src="https://github.com/user-attachments/assets/e888e85e-e37e-4814-b2a7-b49542b7e41b" />

# Week 6
## Styling 
Foto genereerd door chatgpt met prompt: A crisp overhead flat lay photograph captured on a Leica Q2 with a 50mm prime lens, f/8 for full-frame sharpness and shadow detail. The scene is composed with high contrast and generous negative space, designed for graphic impact. Framed with two coffee cups gently placed on a small round street café table, one slightly tilted, a pair of sunglasses resting nearby, caught mid-moment against a soft, muted cobblestone backdrop.

The branded white ceramic cups have "MEET'S" written on them in a bold, sans-serif font, deep forest green, all caps, geometric and condensed, resembling ‘Compacta Bold’.

The subject is a quiet corner on a little street, where morning light filters through narrow alleyways, casting elongated shadows. Light is bright but gentle, natural golden hour glow. Slight color grading for nostalgic warmth. Earthy browns, soft greens, muted creams and vintage gold highlights.

Post-processed with punchy saturation, vivid but tasteful colours, ultra-crisp sharpness, and editorial style shadows. A touch of film grain. Styled like a still from an A24 travel documentary, intimate, cinematic, absolutely deliberate.
![meetspicture](https://github.com/user-attachments/assets/508c6d78-d51b-4e83-8c9a-d5d8bc433d64)
#### home page 
https://chatgpt.com/s/m_6856228e5abc8191abcc92904d08739a 
prompt: MAKE ME: A crisp overhead flat lay photograph captured on a Leica Q2 with a 50mm prime lens, f/8 for full-frame sharpness and shadow detail. The scene is composed with high contrast and generous negative space, designed for graphic impact. Framed with a city map slightly unfolded,food , something for activities, a pair of sunglasses, and a takeaway coffee cup gently placed on a textured stone pavement. Soft shadow lines suggesting early morning light in a European street.

The branded passport cover has “TRAVELINK” written on it in a bold, sans-serif font, sky blue color, all caps, geometric and condensed, resembling 'Compacta Bold'.

The subject captures travel essentials arranged with dynamic tension as if frozen in time. Lighting is soft yet bright, mimicking morning golden hour. Slight color grading for nostalgic warmth. Earthy browns, muted blues, warm taupes, natural whites, soft gold accents.

Post-processed with punchy saturation, vivid but elegant colours, ultra-crisp sharpness, and editorial style shadows. A touch of film grain. Styled like a still from an A24 travel documentary, intimate, cinematic, absolutely deliberate. (in landscape)
![travelinkhome](https://github.com/user-attachments/assets/876982dd-31e1-461d-83b8-86df50ba684e)

aanpassingen feedback
# Week 7
merge conflics en shit
# Week 8
notfications en styling 
# Week 9
Eindproduct mn deel 


