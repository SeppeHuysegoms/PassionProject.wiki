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
53c39c045ccb">

### Oefening SOPs
 
Bij de oefening rond SOPs werkte we rond het maken van een sphere die zou gaan reageren op geluidsinput. Op basis van het geluid gaat deze harder of minder hard gaan vervormen. In de setup voor dit project ging het vooral rond het ophalen van deze geluidsinput en deze omvormen naar data die we konden gaan gebruiken als nuttige input. Zo gingen we  eerst kijken naar de luidste inputs, deze gaan omvormen met een math naar de nodige range en hierna een lag erop plaatsen zodat de afbouw van de vorm zacht verloopt, maar als er plots luide input is deze toch direct kan reageren. 

Hierna kwam net gebruik van de SOPs in de picture, voor de transformatie namen we als basis een sphere, die we connecte aan een SOP noise die constant de punten van de sphere random ging laten bewegen. In de noise gingen we amplitude variabel maken aan de sound input, hoe hoger de amplitude hoe meer de sphere ging dismorphed worden. Hierna zorgden we ervoor dat we onze figuur ook effetief konden renderen. Aan de hand van een geo-comp gaan we de figuur gaan renderen, via een phong-mat gaven we material aan onze shape, en om de figuur effectief te laten verschijnen in de render operator moesten we nog een camera en light toevoegen. Eens de figuur zich in de render begeeft wordt deze omgezet van een 3D-shape naar 2D.


### Oefening DATA

Om data en zijn gebruik beter te gebruiken maakte ik een oefening waarbij we een video hadden waar tekst op werd getoond. Op basis van een slider ging de tekst worden aangepast maar ook de kleur van de tekst. In eerste instantie maakte we vier test-data operators aan met allemaal verschillende tekst hierin. Deze verbonden we alle vier met een switch, die op basis van zijn index één van de vier teksten ging tonen. Voor de kleuren maakten we gebruik van een tabel, omdat we hier vier waarde gingen instellen, namelijk R,G,B en alpha. Ook deze verbonden we met een switch om elke keer maar één output te hebben.

Om de tekst en kleur te laten aanpassen maakten we gebruik van een slider-comp, waar we eerst de range van 0 tot 1 naar 0 tot 3 aanpaste en nadien ervoor zorgde dat de waarde werd afgerond zodat er elke keer een juiste index was om aan te spreken. 

We linkte de waarde uiteindelijk aan een tekst-top en displayde deze met een over-top over onze video. Om de overgang tussen de verschillende stijlen smooth te laten voorlopen voegde we nog een filter toe, maar vooraleer we deze konden gebruiken moesten we een datta-chop toevoegen die de data van een data operator omzette naar data voor een chop-operator. 

### Extra oefeningen

Hierna ging ik verder met nog enkel tutorials van …. . Om nog meer operators te leren kennen en meer in de flow te komen van Touch Designer.

Zo volgde ik nog een tutorial de me kennis liet maken met de geïntegreerde image filters van Touch Designer. Hiermee kan je een zeer simpele input een heel andere look mee geven door te spelen met enkele filters.

Een andere oefening liet me dan weer kennis maken met de cache-operator, hiermee kan je vorige frames opslaan om deze nadien met een cache select weer op te halen. Binnen de oefening werkte we bijvoorbeeld met een banaan die heen en weer bewoog en roteerde, en creëerde we een effect door vijf koppies van -5frames te nemen. Door deze in een composite met een over te plaatsen creëer je een soort van slow-motion effect. Met dezelfde cache werkte we ook om een effect met kleuren te creëren, door drie versies in een reorder te plaatsen en elke versie 1 waarde van RGB toe te wijzen creëer je een zeer kleurrijk en speels effect.

Ik maakte ook nog een oefening rond SOPs en MATs, hierbij werd een terug een sphere gemporphed, maar gingen we aan de hand van noise zelf een material gaan creëren dat op de shape werd getoond. Hierbij was het heel veel spelen met parameters, testen van operators om zo tot een zo visueel interessant mogelijk resultaat te komen. En dit aspect had ik meer en meer door doorheen de verschillende tutorials, Touch Designer is zeer veel experimenteren, proberen en doordat je direct visuele output hebt zie je ook heel snel wat een parameter doet.





In deze oefeningen gingen we een visual creëren die we zelf makkelijk gingen kunnen veranderen aan de hand van twee buttons en twee sliders, dit was al eens een handige intro aangezien ik voor mijn project ook de user een visual wil laten aansturen. Om deze input te verkrijgen gingen we aan de slag met COMPs meer bepaald de button en slider. Deze comps bestaan al uit een eigen netwerk die ervoor zorgen dat we deze makkelijk in ons project kunnen slepen en de data uitlezen. Om de data die we eruit haalde nuttig te maken binnen ons project makte we gebruik van math, filter (zelfde als lag maar zal fade in en out met zelfde tijd doen) en nulls. Naast deze COMPs waarmee we user input krijgen maakte we ook gebruik van een container. Deze zorgen ervoor dat je een deel van je operators hierin kan verwerken waardoor je project opgekuist blijft en code die niet veranderlijk is hier dan kan weggestoken zit.

## Dinsdag

Ik werkte aan de hand van enkele tutorials verder aan het verbeteren/ aan leren van mijn skills in Touch Designer. Door het meer gebruiken ontdek ik meer wat er wel iet allemaal mogelijk is en hoe het soms ook vooral experimenteren en testen is om tot een interessant visueel resultaat te komen. 

Ik deed verder ook research naar enkele ideën/oplossingen voor mijn project. Zo ging ik kijken of het misschien niet mogelijk was om in plaats van het controle paneel voor de visual te maken met Arduino dit te doen via een digitale interface. Ik vond hiervoor enkele artikels en videos waar ze het doen aan de hand van websockets om zo de communicatie te regelen tussen een webpagina en Touch designer. Iets wat ik verder deze week wil testen (indien goedgekeurd door coach). Verder dacht ik ook al na over de installatie zelf, aangezien ik hier graag een ruimte wil met drie muren waar de visuals op geprojecteerd worden moest ik ook  nadenken over hoe ik ervoor kon zorgen dat elke beamer het juiste deel van de gehele visual ophaalt. Hiervoor vond ik een makkelijke oplossing binnen touch designer zelf die ik in de eerste week wil testen, zodat ik zekerheid heb over de key elements van mijn project.

Tot slot bereide ik mijn consult voor, stelde ik een list van vragen op en noteerde ik de huidege situatie van mijn project, plus de komende plannig/ideën.