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

Bronnen: 

Skyscanner. (2023). Onderzoek naar spontane reizen: 77% van de mensen ziet zichzelf als spontane reiziger. https://www.skyscanner.nl/onderzoek-spontane-reizen

Russell, C. (2023). The Travel Psychologist: Spontane ontmoetingen verminderen stress en vergroten zelfvertrouwen. https://thetravelpsychologist.com/spontaniteit-en-reizen

Lonely Planet. (2024). Waarom onverwachte ontmoetingen de hoogtepunten van reizen zijn. https://www.lonelyplanet.com/articles/spontane-reisontmoetingen

Nielsen Norman Group. (2023). Designing mobile apps for social interaction: Keep it simple and fast. https://www.nngroup.com/articles/social-app-usability



# Week 3 Conceptontwikkeling

In de derde week heb ik de eerste schetsen en concepten uitgewerkt op basis van mijn onderzoek. Ik maakte low-fi wireframes waarin de belangrijkste schermen zoals de login, homepage, location en profielpagina aan bod kwamen. Deze schetsen zijn heel basic en gericht op het vastleggen van de gebruikersflow zonder kleuren of styling nog.

Daarna werkte ik de wireframes uit naar me-fi versies (deels). 

<img width="817" alt="Screenshot 2025-06-21 at 14 03 54" src="https://github.com/user-attachments/assets/b98980f5-7021-4357-aa8c-e297e684b426" />

Deze stap hielp mij om het concept tastbaarder te maken, feedback te verzamelen en de basis te leggen voor verdere ontwikkeling.

## Lo-fi schermen

Voor mijn lo-fi prototype heb ik de basics schermen geschets. Is een app waarin gebruikers elkaar kunnen ontmoeten op locatie. Ik maakte schermen voor login, het invullen van reisdata, een homepage met meetings en locaties, een kaart om mensen in de buurt te zien, en een profielpagina. De focus ligt op eenvoud. 

![lofi](https://github.com/user-attachments/assets/3a4c5a5f-e610-410e-974b-5d7c2390aa36)

## Stijlblad
In totaal 2 versies van stijblad, we gebruiken pastelroze tinten en zachte, neutrale achtergronden die bijdragen aan een rustige en moderne uitstraling. Ook zorgde ik voor consistente lettertypen en een duidelijke hiërarchie in tekstgroottes.

<img width="928" alt="Screenshot 2025-05-14 at 18 24 19" src="https://github.com/user-attachments/assets/99380fef-2ace-4091-a9a7-dc344696b7b5" />
versie 2

![Stijlblad v2](https://github.com/user-attachments/assets/aba39fdc-25ec-4f28-adbd-741001d74588)

# Week 4
## Api
Daarnaast deed ik onderzoek naar het modulair inrichten van routes met Express Router, wat mijn code overzichtelijker en makkelijker onderhoudbaar maakt. Ook verdiepte ik me in de officiële MongoDB methodes voor het toevoegen en aanpassen van documenten, zoals insertOne().

Met deze basis kon ik profielbeheer in mijn app mogelijk maken, wat belangrijk is voor de match functie.

📘 API (in server.js)

Methode | URL | Wat 
-- | -- | --
GET | /create-test-profile | Maakt een testgebruiker aan
GET | /profile/:id | Laat profiel van 1 gebruiker zien
POST | /profile/:id | Slaat veranderingen op in het profiel
  |   |  

## Onderzoek router die database ophalen onderzoek 

<img width="876" alt="Screenshot 2025-05-22 at 15 18 54" src="https://github.com/user-attachments/assets/d59fabe9-0016-4069-8f7d-20d7a956034b" />

bron: https://www.mongodb.com/resources/languages/mern-stack-tutorial#setting-up-the-react-router 


## Insert0ne 

<img width="839" alt="Screenshot 2025-06-19 at 12 21 19" src="https://github.com/user-attachments/assets/bc7b4573-7539-41b3-a979-a8ed37b9f51e" />

bron: insert0ne: https://www.mongodb.com/docs/manual/reference/method/db.collection.insertOne/


## Post en get / Routing
<img width="839" alt="Screenshot 2025-06-19 at 12 23 07" src="https://github.com/user-attachments/assets/15d6f90b-e533-48b8-bbe0-31af9a7670cc" />
bron: https://expressjs.com/en/guide/routing.html
## Partials 
<img width="839" alt="Screenshot 2025-06-19 at 12 24 26" src="https://github.com/user-attachments/assets/3530a3a6-29c7-4dde-9fa2-17f43e1dfec5" />

bron: https://www.digitalocean.com/community/tutorials/how-to-use-ejs-to-template-your-node-application

## Tags
Ik heb research gedaan naar hoe ik tags moet schrijven in mijn EJS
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
## Update0ne etc
<img width="755" alt="Screenshot 2025-06-19 at 12 26 18" src="https://github.com/user-attachments/assets/9445adc6-98b5-421b-8b13-7871192581f9" />
bron: https://www.mongodb.com/docs/manual/tutorial/insert-documents/
# Week 5
## Multer / Bestand (Foto's) uploaden

In deze fase implementeerde ik de mogelijkheid om profielfoto’s te uploaden via Multer. Ik stelde de opslaglocatie en bestandsnaamconfiguratie in zodat uploads in een aparte map met unieke namen worden opgeslagen. Ik beperkte de bestandsgrootte tot 2 MB en filterde zodat alleen afbeeldingen geaccepteerd worden. Deze keuzes zorgen voor veiligheid en gebruiksgemak.

<img width="727" alt="Screenshot 2025-06-19 at 12 27 15" src="https://github.com/user-attachments/assets/c489a9a3-21f1-426d-a5cb-8a005c4722a2" />

bron: https://www.npmjs.com/package/multer  

# Week 5 en 6
## Feedback & iteraties
In week 5 en 6 heb ik gewerkt aan de visuele branding van de app. Ik maakte gebruik van AI-gegenereerde foto’s die aansluiten bij de sfeer die ik wil neerzetten: een rustige, natuurlijke uitstraling met warme donker tinten en zachte pastels. 

Voor de homepagina maakte ik een setting met reisaccessoires zoals een plattegrond, koffie en een zonnebril, gefotografeerd in zacht ochtendlicht. De gekozen typografie is strak, geometrisch en modern, wat goed past bij het minimalistische design.

Deze visuele elementen helpen de app te onderscheiden en versterken de merkidentiteit.

Daarnaast kreeg ik feedback van docenten. Zij wezen op inconsistenties in kleurgebruik en stijl in ons app, het ontbreken van een duidelijke highlight in de navigatie, en problemen met de placeholder tekst in de zoekbalk. Deze feedback heb ik verwerkt door de styling te overnemen (LoginHome, Login, Homepage: navbar desktop, navbar mobile, profile page. Ook om de stijlgids ontwerp te versterken. 
Versie 1:
<img width="562" alt="Screenshot 2025-06-20 at 02 42 27" src="https://github.com/user-attachments/assets/03fa98a1-6553-4267-b8e5-3758d24f11ad" />
<img width="604" alt="Screenshot 2025-06-20 at 02 43 03" src="https://github.com/user-attachments/assets/f24ae79f-9637-4dfc-bda0-043d3f6a4d9f" />

<img width="562" alt="Screenshot 2025-06-20 at 02 42 44" src="https://github.com/user-attachments/assets/0797bd09-4435-41c5-94bf-90f4571cd388" />
<img width="604" alt="Screenshot 2025-06-20 at 02 43 13" src="https://github.com/user-attachments/assets/b1a45a84-97ce-4ac5-b203-2cfdb2293d33" />

<img width="547" alt="Screenshot 2025-06-20 at 02 43 27" src="https://github.com/user-attachments/assets/e888e85e-e37e-4814-b2a7-b49542b7e41b" />

Versie 2: We verdelen goed de taken en grotendeels de styling door 1 iemand gedaan.  

<img width="407" alt="Screenshot 2025-06-22 at 23 11 47" src="https://github.com/user-attachments/assets/f9231ef5-4636-466b-aa62-89bf669d468a" />
<img width="407" alt="Screenshot 2025-06-22 at 23 14 40" src="https://github.com/user-attachments/assets/3bdc29a6-0282-4874-892a-dd62e70f9552" />
<img width="407" alt="Screenshot 2025-06-22 at 23 14 53" src="https://github.com/user-attachments/assets/7eb20bab-4529-4434-9a28-167e680f8022" />


## Navbar hightlighten (.active) 
bron: https://www.youtube.com/watch?v=mP2LnkOqLHk 
<img width="407" alt="Screenshot 2025-06-22 at 23 15 19" src="https://github.com/user-attachments/assets/f9056664-3b41-44fc-ab2c-a7a1b26ac633" />

## Foto's in onze app
chatgpt.com ](https://chat.openai.com/) prompt:
Foto genereerd door chatgpt met prompt: A crisp overhead flat lay photograph captured on a Leica Q2 with a 50mm prime lens, f/8 for full-frame sharpness and shadow detail. The scene is composed with high contrast and generous negative space, designed for graphic impact. Framed with two coffee cups gently placed on a small round street café table, one slightly tilted, a pair of sunglasses resting nearby, caught mid-moment against a soft, muted cobblestone backdrop.

The branded white ceramic cups have "MEET'S" written on them in a bold, sans-serif font, deep forest green, all caps, geometric and condensed, resembling ‘Compacta Bold’.

The subject is a quiet corner on a little street, where morning light filters through narrow alleyways, casting elongated shadows. Light is bright but gentle, natural golden hour glow. Slight color grading for nostalgic warmth. Earthy browns, soft greens, muted creams and vintage gold highlights.

Post-processed with punchy saturation, vivid but tasteful colours, ultra-crisp sharpness, and editorial style shadows. A touch of film grain. Styled like a still from an A24 travel documentary, intimate, cinematic, absolutely deliberate.
![meetspicture](https://github.com/user-attachments/assets/508c6d78-d51b-4e83-8c9a-d5d8bc433d64)
### home page 
https://chatgpt.com/s/m_6856228e5abc8191abcc92904d08739a 

prompt: MAKE ME: A crisp overhead flat lay photograph captured on a Leica Q2 with a 50mm prime lens, f/8 for full-frame sharpness and shadow detail. The scene is composed with high contrast and generous negative space, designed for graphic impact. Framed with a city map slightly unfolded,food , something for activities, a pair of sunglasses, and a takeaway coffee cup gently placed on a textured stone pavement. Soft shadow lines suggesting early morning light in a European street.

The branded passport cover has “TRAVELINK” written on it in a bold, sans-serif font, sky blue color, all caps, geometric and condensed, resembling 'Compacta Bold'.

The subject captures travel essentials arranged with dynamic tension as if frozen in time. Lighting is soft yet bright, mimicking morning golden hour. Slight color grading for nostalgic warmth. Earthy browns, muted blues, warm taupes, natural whites, soft gold accents.

Post-processed with punchy saturation, vivid but elegant colours, ultra-crisp sharpness, and editorial style shadows. A touch of film grain. Styled like a still from an A24 travel documentary, intimate, cinematic, absolutely deliberate. (in landscape)
![travelinkhome](https://github.com/user-attachments/assets/876982dd-31e1-461d-83b8-86df50ba684e)

# Week 7
## Mergen
In deze week richtte ik me op het verbeteren van de samenwerking binnen het team. We spraken af om dagelijks kort te mergen en code te reviewen om conflicts te voorkomen. 
<img width="1013" alt="Screenshot 2025-06-22 at 23 25 20" src="https://github.com/user-attachments/assets/ad1862cf-43e2-4496-9dba-8de2d909e5ce" />
En omdat we de veel merge conflicts aan het begin moesten resolven en niet goed hebben resolved daardoor is onze server.js in dev branch code heel lang, slordig en niet meer overzichtelijk wat de oude code zijn of de nieuwe code. Bestanden in /views ipv in /view (zoals wat we eerst hadden afgesproken) etc. Vandaar gaan we op mijn branch /profile verder werken met zijn alle omdat ik de laatste styling heb. En van mijn branch pushen het eindproduct het naar "main". 

# Week 8
## Matching, pop ups, styling
In week 8 wilden we eigenlijk meldingen maken voor vriendschapsverzoeken, joined meets en nieuwe meetings die gemaakt werden. Helaas hadden we er niet genoeg tijd voor en doordat Laurens location wilde doen en vaak niet aanwezig was hebben we ook niet zo veel tijd voor. 

Maakte Jasprem een nieuwe functie op de meet-overview pagina, die heet “Who could you match with?”. Hiermee kunnen gebruikers zien wie er goed bij een meeting past. Dit maakt het makkelijker om nieuwe mensen te ontmoeten en connecties te leggen.
<img width="425" alt="Screenshot 2025-06-22 at 23 52 56" src="https://github.com/user-attachments/assets/45496b97-2964-406e-a989-b9c8cccb22db" />
<img width="425" alt="Screenshot 2025-06-22 at 23 58 25" src="https://github.com/user-attachments/assets/b29ab814-51e4-42fd-be5d-f8b9171741cd" />

Samen met Ryan werkte ik aan een pop-up voor de gastfunctie en een log-out knop. Dit is handig voor mensen die de app willen gebruiken zonder een account of even snel willen uitloggen. Ik zorgde er ook voor dat alles er mooi uitziet en goed werkt op verschillende apparaten, dus ik maakte de styling en zorgde dat het responsive is.

Daarvoor kreeg ik feedback van Berry dat er een leeftijdsveld (“Age”) moest komen. Omdat Jasprem al een profiel-setup had gemaakt, heb ik mijn code met zijn code gecombineerd zodat de leeftijd ook toegevoegd en opgeslagen kon worden.

Door deze samenwerking en feedback hebben we de app een stuk beter en gebruiksvriendelijker gemaakt.

<img width="1199" alt="Screenshot 2025-06-22 at 23 33 42" src="https://github.com/user-attachments/assets/29ddfbf5-31d7-4b5a-a928-5826e120e1b4" />

in profile.ejs is mijn code vanaf line 1 tot 92 en Jasprem vanaf line 92 tot 149. 
<img width="1003" alt="Screenshot 2025-06-22 at 23 37 06" src="https://github.com/user-attachments/assets/68a2788a-9644-446e-8041-f4ac47a14b58" />
styling pop ups heb ik verder styled en laatste dingetjes verbeteren zoals /meet-overview responsive maken, back to home button. 

<img width="425" alt="Screenshot 2025-06-23 at 00 00 28" src="https://github.com/user-attachments/assets/33a0f096-f772-432f-9dc9-837ecbdec162" />
<img width="425" alt="Screenshot 2025-06-23 at 00 01 29" src="https://github.com/user-attachments/assets/e3af4aca-ac73-4756-b5a2-823de9de76a5" />
<img width="425" alt="Screenshot 2025-06-23 at 00 01 45" src="https://github.com/user-attachments/assets/200f55e7-225d-486c-b081-a100ef5f8817" />


# Week 9
## Laatste fase
In de laatste fase heb ik mijn deel afgerond: een volledig werkende profielpagina waarop gebruikers hun gegevens kunnen invullen, foto’s uploaden, tags en bio toevoegen, en voorkeuren zoals leeftijd en gender kunnen instellen. De pagina is responsive en sluit goed aan op het ontwerp van de rest van de app.

<img width="1354" alt="Screenshot 2025-06-23 at 00 07 15" src="https://github.com/user-attachments/assets/1eaa5e4b-8f6b-4813-a35a-f15305df84aa" />

Kleuren contrast header. 

<img width="748" alt="Screenshot 2025-06-23 at 01 54 19" src="https://github.com/user-attachments/assets/284a9253-04b1-4804-a19c-178f5c0069b4" />

bron: https://webaim.org/resources/contrastchecker/?fcolor=F5F5F5&bcolor=F7A7A8

backend code: 

`_// Multer storage configuration
const storage = multer.diskStorage({
  destination: (req, file, cb) => {
    cb(null, path.join(__dirname, "uploads"));
  },
  filename: (req, file, cb) => {
    cb(null, Date.now() + path.extname(file.originalname));
  },
});

const upload = multer({
  storage,
  limits: { fileSize: 2 * 1024 * 1024 }, // 2 MB
  fileFilter: (_, file, cb) =>
    file.mimetype.startsWith("image/")
      ? cb(null, true)
      : cb(new Error("Only image files are allowed")),
});

// View profile (add ?edit=true to edit)
app.get("/profile/:id", async (req, res) => {
  try {
    const profile = await db
      .collection(process.env.USER_COLLECTION)
      .findOne({ _id: new ObjectId(req.params.id) });
    if (!profile) {
      return res.status(404).send("Profile not found");
    }
    let user = null;
    if (req.session.userId) {
      user = await db
        .collection(process.env.USER_COLLECTION)
        .findOne({ _id: new ObjectId(req.session.userId) });
    }
    res.render("profile", {
      profile,
      editing: req.query.edit === "true",
      userId: req.session.userId,
      user,
      activePage: "profile",
    });
  } catch (error) {
    console.error("Error loading profile:", error);
    res.status(500).send("Error loading profile");
  }
});



// Handle profile update & photo upload
app.post("/profile/:id", upload.single("photo"), async (req, res) => {
  try {
    const id = req.params.id;
    const tags = (req.body.tags || "")
      .split(",")
      .map((t) => t.trim())
      .filter(Boolean);
    // Add support for vibe, preferredGender, and age range
    const updateData = {
      name: req.body.name,
      bio: req.body.bio,
      tags,
      vibe: req.body.vibe,
      preferredGender: req.body.preferredGender,
      location: req.body.location,
      ageMin: req.body.ageMin ? parseInt(req.body.ageMin, 10) : undefined,
      ageMax: req.body.ageMax ? parseInt(req.body.ageMax, 10) : undefined,
    };
    if (req.file) {
      updateData.photoUrl = "/uploads/" + req.file.filename;
    }
    // Remove undefined fields
    Object.keys(updateData).forEach(
      (key) => updateData[key] === undefined && delete updateData[key]
    );
    await db
      .collection(process.env.USER_COLLECTION)
      .updateOne({ _id: new ObjectId(id) }, { $set: updateData });
    res.redirect("/profile/" + id);
  } catch (error) {
    console.error("Error updating profile:", error);
    res.status(500).send("Error updating profile");
  }
});

// (Optional) Test endpoint to create a profile
app.get("/create-test-profile", async (req, res) => {
  const testUser = {
    name: "Test User",
    location: "Amsterdam",
    tags: ["Test", "Demo"],
    languages: ["Dutch", "English"],
    bio: "This is a test profile",
  };
  const result = await db
    .collection(process.env.USER_COLLECTION)
    .insertOne(testUser);
  res.send(`Test profile created with ID: ${result.insertedId}`);
});_`
