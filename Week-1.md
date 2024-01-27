# Week 1

## Tijdens de vakantie

Aangezien ik voor mijn project gebruik wilde maken van Touch Designer, een toen voor mij nog compleet onbekend iets. wIlde ik er in de vakantie voor zorgen dat ik toch niet compleet in the dark starte aan mijn project. Ik koos ervoor om heel simpel met de basis te starten en al kennis te maken met Touch Designer.

Om me deze basics aan te leren bekeek ik videos van [Bileam Tschepe](https://www.youtube.com/playlist?list=PLFrhecWXVn5862cxJgysq9PYSjLdfNiHz) en van [The Interactive & Immersive HQ](https://www.youtube.com/playlist?list=PLpuCjVEMQha9rjhDET3uuE0T3UeIcROJu) origineel begon ik met de eerste set, maar miste hier soms nog de extra uitleg en simpliciteit om echt een basis te leggen. Dus schakelde ik na enkele videos naar de tweede tutorials, deze gingen vaak minder in detail rond specifieke operators maar toonde aan de hand van een simpele oefening wel duidelijk wat de belangrijkste operators deden en hoe de logica erachter werkte.

Deze basis die me werd aangeleerd was echt de basis, zoals leren hoe ik me kon verplaatsen in de workspace, kon inzoomen/uitzoomen, de mappenstructuur binnen een project, hoe je in splitscreen kon werken, enkele keyboard shortcuts die je in een project heel wat clicks kunnen besparen, ...

Het belangrijkste gedeelte was kennis maken met de verschillende operators/operatorfamilies. Binnen Touch Designer werk ja namelijk met verschillende operators (nodes) die je met elkaar gaat verbinden of waartussen je data gaat doorsturen om zo een visuele output te gaan creëren. Binnen deze operators zijn er nog eens zes grote categorieën of families waarin deze zijn opgedeeld:

* TOPs = Texture Operators: zijn de 2D-texuuroperatoren, die veel worden gebruikt en vaak an de basis liggen van een project. vb van TOPS: noise, circle, add
* CHOPs: Channel Operators: worden vooral gebruikt om om dingen te gaan aansturen, gaan bijvoorbeeld TOPs dynamisch maken. Gaan hiernaast ook worden gebruikt voor invoer, verwerking, uitvoer en afhandelen van gegevens van externe apparatuur zoals speaker, Kinect. vb van CHOPs: Keyboard In, Mouse In, Math
* SOPs = Surface Operators: deze familie omvat alles rond het 3D aspect vb SOPs: sphere, box
* MATs = Material Operators: material & shaders
* DATs = Data Operators: gaan bewerkingen uitvoeren met data, geen deze kunnen bewerken, aanmaken, doorsturen en ontvangen.
* COMPS = Components: Verschillende componenten, zoals objectcomponenten (3D) en paneelcomponenten (2D en UI), componenten bevatten andere operators. vb van COMPS: Camera, button, slider, base

### Oefening TOPs

<img width="350" alt="Screenshot 2024-01-15 at 10 49 59" src="https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/ea158a36-6d64-4d7e-b15c-e16e1c9867ed">
<img width="400" alt="Screenshot 2024-01-15 at 10 50 31" src="https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/a05a504f-8759-40d0-8ee9-977f70ff6115">



Binnen deze oefening lag de focus op kennis maken met tops en hun parameters, het einddoel can de oefening was om een compositie te maken bestaande uit verschillende afbeeldingen samen met tekst. Binnen deze oefening leerde ik hoe ik lokale files zoals foto's en videos in Touch Designer kon krijgen. Hiernaast lag de focus vooral op overs en comps, overs werden gebruikt om in eerste instantie onze foto te krijgen in een canvas van het juiste formaat en nadien om de text bij in dit gemaakte canvas te plaatsen. De composite werd gebruikt om tot slot de drie beelden same op 1 canvas te plaatsen. Binnen deze oefening was dit ook nog mogelijk geweest om dit met een over te doen, maar het was de bedoeling om eens kennis te maken hiermee. De composite kan tegenover de over verschillende inputs binnenkrijgen in plaats van de maar twee van de over, en heb je verschillende manieren als operation, je hebt over maar ook multiply, difference,.... Naast deze kennismaking met operators werd het mij ook snel duidelijk hoe belangrijk het is dat je alles mooi en proper houdt binnen de workspace aangezien connecties al snel gaan kruisen.

### Oefening CHOPs
<img width="350" alt="Screenshot 2024-01-15 at 10 55 46" src="https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/e41890c0-afb9-47e5-abde-2d431adfc933">





Bij deze oefening stonden CHOPs centraal en hoe je ze nu effectief gebruikt binnen een project. Bij deze oefening gingen we een cirkel gaan aansturen aan de hand van onze muis-positie en als we klikte gingen we de opacity veranderen. Via een mouseIn operator haalde we de nodige data van onze muis op: positie X, positie Y en left button. Aan de hand van een select zonderden we deze elk af zodat we hierna de nodige bewerkingen konden doen. Zo gingen we aan de hand van de math operator de range aanpassen van de positie X & Y zodat deze binnen ons canvas bleven. Bij de click gingen we aan de hand van een lag te werk zodat de overgang van 0 naar 1 smooth gebeurde, via de math paste we nadien de range nog zodat deze van opacity 1 naar 0 ging als we klikte. Een ander nieuw gedeelte was het maken van references, om de opacity en positie van de cirkel aan te passen maakten we references van onze CHOP data naar de nodige parameters.


## Maandag

Maandag lag de focus op het verder leren gebruiken van Touch Designer ik maakte de nog twee oefeningen af die me resteerde van de tutorials en zocht hierna verder nar enkele simpele en basis oefeningen die me verder leerde kennis maken met de Touch Designer en de logica erachter . Want ik had voornamelijk theoretische kennis opgedaan tijdens de tutorial videos en wou nu deze gaan testen maar vooral ook gaan inoefenen, want desondanks de videos die ik had gekeken was Touch Designer nog steeds iets zeer onbekend en waren er nog vele operators die ik nog niet had gezien en niet over wist wat hun functie was.

### Oefening COMPs

<img width="350" alt="Screenshot 2024-01-15 at 11 35 15" src="https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/dd9c7abe-0435-4e91-b08a-9db5667737de">
<img width="300" alt="Screenshot 2024-01-15 at 11 36 25" src="https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/73860479-1cbe-4e21-97a7-11f2d1270eeb">
<img width="300" alt="Screenshot 2024-01-15 at 11 37 33" src="https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/dc809bca-3392-441b-b9d2-0a740240f8ba">

In deze oefeningen gingen we een visual creëren die we zelf makkelijk gingen kunnen veranderen aan de hand van twee buttons en twee sliders, dit was al eens een handige intro aangezien ik voor mijn project ook de user een visual wil laten aansturen. Om deze input te verkrijgen gingen we aan de slag met COMPs meer bepaald de button en slider. Deze comps bestaan al uit een eigen netwerk die ervoor zorgen dat we deze makkelijk in ons project kunnen slepen en de data uitlezen. Om de data die we eruit haalde nuttig te maken binnen ons project makte we gebruik van math, filter (zelfde als lag maar zal fade in en out met zelfde tijd doen) en nulls. Naast deze COMPs waarmee we user input krijgen maakte we ook gebruik van een container. Deze zorgen ervoor dat je een deel van je operators hierin kan verwerken waardoor je project opgekuist blijft en code die niet veranderlijk is hier dan kan weggestoken zit.


### Oefening SOPs
 
<img width="350" alt="Screenshot 2024-01-15 at 12 20 26" src="https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/c063cf30-c93b-44f3-a117-f371248ba3f2">

https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/4174e93c-c64b-40ef-b480-a92fcc6332d0


Bij de oefening rond SOPs werkte we rond het maken van een sphere die zou gaan reageren op geluidsinput. Op basis van het geluid gaat deze harder of minder hard gaan vervormen. In de setup voor dit project ging het vooral rond het ophalen van deze geluidsinput en deze omvormen naar data die we konden gaan gebruiken als nuttige input. Zo gingen we  eerst kijken naar de luidste inputs, deze gaan omvormen met een math naar de nodige range en hierna een lag erop plaatsen zodat de afbouw van de vorm zacht verloopt, maar als er plots luide input is deze toch direct kan reageren. 

Hierna kwam net gebruik van de SOPs in de picture, voor de transformatie namen we als basis een sphere, die we connecte aan een SOP noise die constant de punten van de sphere random ging laten bewegen. In de noise gingen we amplitude variabel maken aan de sound input, hoe hoger de amplitude hoe meer de sphere ging dismorphed worden. Hierna zorgden we ervoor dat we onze figuur ook effetief konden renderen. Aan de hand van een geo-comp gaan we de figuur gaan renderen, via een phong-mat gaven we material aan onze shape, en om de figuur effectief te laten verschijnen in de render operator moesten we nog een camera en light toevoegen. Eens de figuur zich in de render begeeft wordt deze omgezet van een 3D-shape naar 2D.


### Oefening DATA
<img width="350" alt="Screenshot 2024-01-15 at 21 07 35" src="https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/2c01e41b-3b31-47aa-8307-1d64492ed929">

https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/60181234-f2be-415d-b765-e355e9101113


Om data en zijn gebruik beter te gebruiken maakte ik een oefening waarbij we een video hadden waar tekst op werd getoond. Op basis van een slider ging de tekst worden aangepast maar ook de kleur van de tekst. In eerste instantie maakte we vier test-data operators aan met allemaal verschillende tekst hierin. Deze verbonden we alle vier met een switch, die op basis van zijn index één van de vier teksten ging tonen. Voor de kleuren maakten we gebruik van een tabel, omdat we hier vier waarde gingen instellen, namelijk R,G,B en alpha. Ook deze verbonden we met een switch om elke keer maar één output te hebben.

Om de tekst en kleur te laten aanpassen maakten we gebruik van een slider-comp, waar we eerst de range van 0 tot 1 naar 0 tot 3 aanpaste en nadien ervoor zorgde dat de waarde werd afgerond zodat er elke keer een juiste index was om aan te spreken. 

We linkte de waarde uiteindelijk aan een tekst-top en displayde deze met een over-top over onze video. Om de overgang tussen de verschillende stijlen smooth te laten voorlopen voegde we nog een filter toe, maar vooraleer we deze konden gebruiken moesten we een datta-chop toevoegen die de data van een data operator omzette naar data voor een chop-operator. 

### Extra oefeningen

Hierna ging ik verder met nog enkel tutorials van [https://www.youtube.com/@TheInteractiveImmersiveHQ](The Interactive Immersive HQ). Om nog meer operators te leren kennen en meer in de flow te komen van Touch Designer.

<img width="350" alt="Screenshot 2024-01-15 at 21 15 52" src="https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/a9ef256e-8b86-4e9c-8aa6-938ec5574321">

Zo volgde ik nog een tutorial de me kennis liet maken met de geïntegreerde image filters van Touch Designer. Hiermee kan je een zeer simpele input een heel andere look mee geven door te spelen met enkele filters.


<img width="350" alt="Screenshot 2024-01-15 at 21 16 18" src="https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/af34a0a9-82d0-45dd-8a66-54b5024831a1">

https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/b2ee6b53-0443-429d-a2aa-c0ef41fbd84d

https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/3ca0763a-e813-4903-aa0e-c05cde553b13



Een andere oefening liet me dan weer kennis maken met de cache-operator, hiermee kan je vorige frames opslaan om deze nadien met een cache select weer op te halen. Binnen de oefening werkte we bijvoorbeeld met een banaan die heen en weer bewoog en roteerde, en creëerde we een effect door vijf koppies van -5frames te nemen. Door deze in een composite met een over te plaatsen creëer je een soort van slow-motion effect. Met dezelfde cache werkte we ook om een effect met kleuren te creëren, door drie versies in een reorder te plaatsen en elke versie 1 waarde van RGB toe te wijzen creëer je een zeer kleurrijk en speels effect.

Ik maakte ook nog een oefening rond SOPs en MATs, hierbij werd een terug een sphere gemporphed, maar gingen we aan de hand van noise zelf een material gaan creëren dat op de shape werd getoond. Hierbij was het heel veel spelen met parameters, testen van operators om zo tot een zo visueel interessant mogelijk resultaat te komen. En dit aspect had ik meer en meer door doorheen de verschillende tutorials, Touch Designer is zeer veel experimenteren, proberen en doordat je direct visuele output hebt zie je ook heel snel wat een parameter doet.



## Dinsdag

Vandaag ging ik nog even verder met een oefening om me hierna volledig te focussen op mijn project. 

https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/f27a04d4-8761-4b2e-9a14-2eaccfe28fe1

https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/ab05522f-24c5-4b99-87e8-d25e2d289306


https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/73026d7c-2ae2-4e32-8391-da4939b445fd


https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/dab1bfa6-dc94-409f-908a-e3cb2bb9e901

<img width="350" alt="Screenshot 2024-01-15 at 22 18 43" src="https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/4e38de78-d88f-4024-a7f2-aa2745cb1dcd">



Ik maakte een oefening rond geometrical patterns, een oefening waarbij een shape werd geinstanced rond een andere shape waardoor je een soort van mandala effect verkrijgt. Dit doen we door bij onze geo-comp een translate OP in te stellen met een andere shape en hier de positie van over te nemen bij translate X,Y en Z. Een ander belangrijk aspect binnen deze oefening was het gebruik van expressies om dingen te laten animeren, aan de hand van de expressie "absTime.seconds" heelde we het aantal seconde op dat het project al running is, door hiervan gebruik te maken creëerde we een constant veranderende waarde. Deze zorgde ervoor dat bijvoorbeeld ons resultaat constant aan het draaien was. Naast effectief praktische leerstof toonde deze oefening nog eens aan dat je door te experimenteren op vaak onverwachte maar interessante resultaten kan komen. Zo werd in het project de cirkel eens vervangen door een sphere, een vierkant en een box om te laten zien hoe je met (bijna) dezelfde setup zeer verschillende resultaten kan bekomen.

Ik werkte aan de hand van enkele tutorials verder aan het verbeteren/ aan leren van mijn skills in Touch Designer. Door het meer gebruiken ontdek ik meer wat er wel iet allemaal mogelijk is en hoe het soms ook vooral experimenteren en testen is om tot een interessant visueel resultaat te komen. 

Voor mijn project waren er nog verschillende dingen die ik verder moest uitdenken en controleren of deze wel effectief mogelijk waren. Ik begon met het herlezen van mijn pictch presentie en mijn self evaluation form als startbasis om van hieruit verder te werken. Het eerste ding was de installatie zelf, na wat te vragen bij mijn broer realiseerde ik als snel dat een dome nogal een challenge zou worden en dat ik best dus keek naar iets anders qua ruimte voor de installatie. Het idee van drie muren was nu het volgende op de lijst en iets waar ik verder moest naar kijken, aangezien mijn huidige computer een M1 mac gelimiteerd is aan 1 scherm als extern display. Hier moest ik dus zoeken naar een oplossing of ander apparaat. 

Hierna kwam een onderdeel dat ik pas realiseerde eens ik nog eens de arduino in mijn handen had, aangezien de arduino een arduino micro is ben ik beperkt in het aantal input pinnen waardoor het nogal moeilijk kon worden om zowel de ultra sonic senors als de andere inputs allemaal te verbinden op het breadbord, zou ook sowieso een wirwar van kabels worden. Dus keek ik naar andere manieren waarmee users toch de visuals konden gaan aanpassen. Zo kwam ik terecht bij het maken van een webpagina een aan de hand van websockets deze data door te sturen naar Touch Designer.

Hiernaast moest ik ook nog verder nadenken over het visuele aspect van mijn project, ik wist nog niet welke richting ik hiermee wou gaan uitgaan. Maar wist wel dat ik rekening moest houden met het feit dat een user voldoende dingen moet kunnen gaan aanpassen zoal op visueel vlak als op vlak van animatie. Ik zocht online naar verschillende projecten die me visueel interessant leken, dit ging van mensen met een effectieve installatie tot mensen die op de reddit page van Touch Designer een leuk experiment deelde. Na enige tijd merkte ik dat er drie grote categorieën ware waarin de meeste van de projecten konden vallen. 

![liquid](https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/6d22cadb-ee77-4046-9bce-518ecc85b0ef)

De eerste was een meer liquid vibe, waar mensen dan “bubbels” konden gaan vormen en bewegen en aan de hand van parameters de kleuren, glow, … zouden kunnen gaan aanpassen. 


![particles](https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/3bf93217-c843-4835-a29d-69be5d14b53b)

De tweede viel onder het particles segment, hier wou ik de user de kans geven om de wolk van particles te laten bewegen, groter/kleiner maken en zouden ze weer de kleuren kunnen gaan aanpassen maar ook de vorm van de particles, het aantal,…


![wall](https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/4930810d-625b-4f3a-8113-af6ec80c5689)

Tot slot had ik nog een stijl die meer onder een wall achtig type viel, een visual waarbij allemaal elementen stilstaand zouden beginnen op de projectie en een muur vormen. Aan de hand van interactie zouden mensen dan de lijnen kunnen laten bewegen.

Hierna stelde ik nog enkele extra vragen op voor mijn consult voor de dag nadien en verzamelde ik nog enkele tutorial video’s die eventueel interessant konden zijn.

vragen consult: 
* Hoe progressie code tonen, Touch designer maak safe files aan op mac zelf, weet niet hoe dit best op github te plaatsen, (gwn map waar ik constant nieuwe file push?)
* Vraag rond deadline, deze nu zondag terwijl presentatie pas donderdag plaats vindt? Wordt deze nog verplaatst of?
* Vraag rond visuele stijl, wil dit absoluut zeer abstract en clean houden, maar wel makkelijk aanpasbaar, kleur, vorm, background,

## Woensdag

Woensdag had ik de kans om mijn huidige progressie te tonen, en mijn vragen te stellen op mijn consult met Wouter.  Zie hieronder kort een samenvatting van de vragen en feedback die ik kreeg op deze consult:
* Planning momenteel goedgekeurd
* Andere mac of apparaat nodig voor meerder schermen te kunnen aansturen, M1 macs kunnen dit niet
* Iets visueler gaan in de blog
* Blog mag ook uitgebreider beschreven worden
* Gooi Arduino inputs nog niet volledig weg, je kan meerdere inputs aan dezelfde pin gaan koppelen door met weerstanden te gaan werken
* Voor de github map met project online gaan smijten => kijk wel naar welke files, maak nodige gitignore indien nodig.
* Denk al eens na over sound hoe gaat dit in de installatie verwerkt geraken
* Wordt er gewoon een track afgespeeld qua sound of zelf maken, kijk wat mogelijk is


Ik maakte een kort bezoek lang campus om extra ultrasonic sensor te halen die ik nodig had voor mijn project. Nadien ging ik verder met het zoeken naar extra info en tutorials rond particles in Touch Designer zodat ik me hierin verder kon gaan verdiepen en wist wat de mogelijkheden waren.

Ik ging hierna verder met de verkregen feedback, ik las het verkregen artikel rond de arduino. En begon met al wat eerste research rond TouchDesigner en de mogelijkheden die het biedt rondom geluid.

## Donderdag 

Donderdag volgde ik nog enkele oefeningen die op mijn pad waren gekomen, dit keer van een andere creator namelijk [pao olea](https://www.youtube.com/@pao_olea). Deze tutorials spraken me aan omdat ik zag aan de tumbnail dat ze elke keer werkte met een cirkel, maar dat deze verschillende texturen, lagen of onderdelen had waardoor deze er toch elke keer volledig anders uitzag. Uit interesse hoe ze haar resultaten bekwam koos ik er dan ook voor om enkel videos te volgen.

https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/3b23f20d-deeb-4051-8569-f44a926dfd07

<img width="450" alt="Screenshot 2024-01-16 at 11 18 16" src="https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/0c5e13ea-a946-4587-800e-798202b9cd57">


De eerste bestond uit een liquid die constant in een cirkelvormige beweging aan het draaien si met allemaal verschillende lagen die elk een andere kleur hebben.In eerste instantie bestaat de visual uit een cirkel waarin een geblurde noise wordt gemasked (outside luminace). Aan de hand van de feedbackEdge filter gaan er hier al verschillende lagen en edges voor ons gemaakt worden. Hierna ligt de magie van het effect vooral in de feedbackloop die we creëren, in deze loop gaan we de data die we gaan outputten ook constant terug gaan sturen waardoor je in een constant loop blijft zitten, door binnen deze loop de nodige aanpassingen te gaan doen creëren we een extra laag die een extra dimensie toevoegt aan de visual. Zo gaan we inde deze feedback loop onze visual gaan displacen waardoor deze soms buiten onze typische cirkelvorm komt en geven we deze een opacity van 0.9 waardoor deze na enige tijd door de loop te gaan uitfade. Door hierna nog de nodige kleuren te geven en met edge detection nog extra lagen toevoegt krijg je deze heel complex lijkende visual.

https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/4146ed68-55dd-4431-bc32-73a6fa48b1fe

<img width="350" alt="Screenshot 2024-01-16 at 09 09 04" src="https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/4b6beae1-abc3-4fc9-b46e-9ac9c605e741">

De tweede oefening was een bol waarbij een cloudy texture werd gecreëerd. Een nieuw inzicht binnen deze oefening is dat we een shape kunnen gaan dismorphen aan de hand van een texture. Door een noise te plaatsen op de color creëerde we een bewegend zwart wit effect met de kleur van onze lijnen, in combinatie met de height paramater die de punten constant laat bewegen krijg je een soort van heatmap waarbij als een punt lager ligt het donkerder wordt en lichter naarmate het hoger ligt. Door nog eens gebruik te maken van de normal creëer je extra diepte doordat deze gaat spelen met de belichting van onze texture. Een ander opvallende nieuwigheid binnen deze oefening was dat de kleuren niet werden vastgezet met onze texture, hier kozen we puur voor zwart wit waarden om nadien dan aan de hand van belichting echt kleur toe te voegen aan onze creatie. Hierdoor maakte we volledig gebruik van de normal en worden kleuren ook goed geblend.

https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/c110e25f-3355-4fcc-9140-67d6fb554516

<img width="400" alt="Screenshot 2024-01-16 at 10 35 48" src="https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/3ebf3ba2-878a-431b-88e7-48a2af7f7f4b">

De laatste oefening liet vooral de strekte van textures zien, door met de color, normal en height van een textuur te spelen maak je van een zeer basic shape een zeer bewegend en complex eindresultaat. Voor deze textuur te creëeren ging er wel een heel proces te voren waar feedbackloops weeral hun sterktes tonen, en ook noise en displace een vaak gebruikte operator zijn om zo de verschillende lagen te gaan creëren. Een opvallend iets binnen deze opdracht voor mij was dat toen ik de tumbnail bekeek ik dacht er te werk was gegaan met particles, maar dat dit eigenlijk gefaket is met een noise textuur over de kleuren te smijten waardoor je wel een gelijkaardig effect krijgt. Een nieuwe operator waarmee ik heb kennisgemaakt binnen deze oefening was de twist, deze heeft onze basis shape grid getransformeerd naar een kleine spiraal vorm.

## Vrijdag

Vrijdag starte ik me meer te richten op de visuele stijl die ik wou uitgaan met mijn project, ik verzamelde in mijn map verschillende tutorials die aan de slag gingen met partciles of videos die leken gebruik te maken van partciles zodat ik verschillende manieren kon gaan ontdekken om mijn werk al dan niet te gaan uitwerken. Vooraleer dat ik effectief begon aan het werken aan oefeningen bekeek ik eerst twee videos die eerder uitleg gaven dan direct een resultaat proberen te maken. 

Zo bekeek ik volgende video [TOUCHDESIGNER: Particles](https://www.youtube.com/watch?v=bqki-lGKIIo) hierbij werd er gebruik gemaakt van de particles GPU, een network dat TouchDesigner zelf heeft gemaakt binnen de tools. Dit is een makkelijke start om te beginnen met particles aangezien je deze zelf net van nul hoeft te creëeren en er zeer veel parameters zijn waarmee je kan gaan spelen. In de video wordt er dieper ingegaan over deze parameters, er wordt getoond welke presets er zijn qua particles, hoe de forces een invloed hebben op de flow van de particles, de kleur. Veel dingen worden uitgelegd door effectief in het premade network te gaan en te kijken naar welke chops er hier gebruikt worden om dingen et gaan aansturen en deze te gaan overnemen.

Een andere video die ik tegenkwam rond [a different approach to particle systems](https://www.youtube.com/watch?v=QfMskYAlWK4&t=202s) toonde hoe je een particle effect kan verkrijgen op een andere manier, hier ging ze te werk met een geometry comp die een cirkel als input krijgt die zo klein is dat het op een particle lijkt. Met een noise met RGB values die dan deze geometry comp gingen aansturen, bepaalde ze de X, Y en Z positie van de verschillende cirkels waardoor je een particle effect verkrijgt. Door dit project en andere merk ik dat ook al wil ik als eindresultaat particles verkrijgen dat ik hiervoor niet rechtstreeks de particle GPU moet gebruiken, er zijn verschillende en misschien wel betere manieren om mijn eindresultaat te gaan bereiken.


https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/921655bb-f837-49d1-8b5d-03fcb4b32219

<img width="1023" alt="Screenshot 2024-01-16 at 14 55 44" src="https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/35baa752-564d-4dd4-a553-57f7e9de7bde">

Ik ging verder met een low-level oefening rond noise, bij deze oefening werd er een een grid gemorphed door noise waardoor we een als basis een lap stof kregen die bewoog door de wind. Het main effect van noise te krijgen op onze shape is door gebruik te maken van een line-MAT en hier de draw line af te zetten en de vector aan, hierdoor krijgen we op elk punt van de shape een lijn getekend die mee gaat bewegen. Om hierna een meer fluffy effect te gaan creëren wordt er een fractal SOP gebruikt die extra punten gaat toevoegen en hierdoor het eerder gemaakt effect gaat gaan versterken.


https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/96e1cdb9-f703-40df-af2a-24c1f9b34c7d

<img width="450" alt="Screenshot 2024-01-16 at 18 46 44" src="https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/a4c58e57-76e2-488a-a257-7aa432e54e9b">

Ik volgde een oefening die aan de slag ging met particles om deze te laten reageren op een kinect, ik dacht eerst dat dit ook wel met mijn gewone mac-camera zou werken maar tijdens de oefening zelf realiseerde ik dat dit dus niet werkt. Hierdoor is de oefening meer een experiment geworden met wat eigen interpretatie. DE oefening bestaat eigenlijk uit een twee lagen background en particle cloud, maar worden beide met dezelfde basis gebouwd. In eerste instantie wordt er op basis van twee noise inputs een displace gedaan, om zo een interessante background/basis te hebben, hierna voegen we hier een extra noise aan toe die het een pixelated feel geeft en transformeren we het van zwart wit naar kleuren. Om ons grid te gaan displacen maken we gebruik van een texture, waar we onze background gaan gebruiken als heightmap en colormap. Doordat onze heightmap een noise heeft, zorgen we ervoor dat er partciles worden gemaakt inplaats van lijnen. 



## Weekend


In het weekend ging ik aan de slag met wat complexere oefeningen rond particles, ik keek meer naar oefeningen die de richting uitgaan die ik ook wil bereiken voor mijn eigen eindresultaat. Via deze weg wou ik al meer kennis ophalen rond hoe ik zelf hiermee aan de slag kon en zelf mee te gaan experimenteren. 

https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/feeb4a0c-8382-4392-998a-b50594c51b07

<img width="1162" alt="Screenshot 2024-01-16 at 21 07 28" src="https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/09104d75-ff4a-4764-98d2-f82cc052f7c4">


In de particle flowfield maakten we aan de hand van twee ramps een vierkant door de RGB te koppelen aan de XYZ positie van onze geo, hierna gingen we aan de hand van een feedbackloop met hierin noise het effect creëren dat deze uit elkaar stroomt waardoor je een flow krijgt. Hierna maakten we gebruik van een zelfgemaakt life network dat ervoor zorgde dat er meer particles aanwezig waren door de originele shape mee over te nemen. Door hierna de andere output te linken aan de kleuren RGB van onze geo werd er diepte gecreëerd in onze compositie en viel de harde shape van het vierkant minder op. Door hierna na onze render een feedback loop toe te voegen zorgde we ervoor dat het niet single particles waren die rond floate maar dat deze een trail achter lieten waardoor een effectief flowfield was. Hierna werd er verder in de oefening vooral gespeeld en getweaked aan de visual zo werd er een math toegevoegd om de expansie van de figuur groter te maken voegde we enkele operators toe in de feedbackloop om de particles een twirl te laten maken, speelde we met andere input shapes zoals een circle or sphere SOP, spelen met de camera om zo een heel andere render te krijgen,...

Binnen deze oefening zat ik enige tijd vast door het simpelweg fout plaatsen van mijn feedbackloop, ik had deze tussen twee verschillende operators geplaatst dan in de video werd getoond waardoor ik het gewenste effect niet verkreeg. Door zoeken van en het uitschakelen van enkele operators merkte ik uiteindelijk de fout op. Een ander leerpunt was de grote van het project dit was het eerste grotere project en ik merkte al snel dat hierdoor connecties nog meer beginnen te kruisen en dat de positie van je operators essentieel is, het groeperen van en plaatsen van voldoende nulls als checkpoints doet veel.



https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/3508f5f7-eca1-4f05-b385-8d7425dff07d

<img width="960" alt="Screenshot 2024-01-16 at 21 34 06" src="https://github.com/SeppeHuysegoms/PassionProject/assets/113670522/1a8c643f-8587-4745-85d8-7e7c962c1201">


Bij de andere oefening maakten we gebruik van de particlesGPU om een particle effect te bekomen. ALs basis input namen we weer een vierkant dat we maakten door de RGB waarde. Om hierna dit vierkant van particles te laten bewegen gaven we bij de particlesGPU input 3 optical flow noise binnen. Om van deze movement een blijvend effect te maken hadden we een feedbackloop nodig na de render waardoor de basis voor het effect werd gelegd. Als extra input bij onze particles GPU gaven we ook nog kleuren mee om de zwart wit versie om te zetten naar de geselecteerde kleuren van onze ramp, deze werden gedisplaced door deze in een operator te plaatsen met een lookup. De huidige situatie qua animatie was dat onze particles zich naar een bepaalde vorm gingen zetten en hierna constant in deze vorm gingen blijven bewegen, om hier verandering in te brengen voegde we eerst inputs toe. Door de 2 of 3 key in te drukken veranderde we de vorm waarin de particles gingen animeren en veranderde deze hiernaar om hierna terug dezelfde animatie te blijven doorvoeren. Om dit aan te passen maakten we met CHOPs een value aan die constant lichtjes onze noise ging transformen waardoor er een constante animatie werd gecreëerd.

