Uitleg – Hero-component Buurtcampuskrant

1. Hoe heb ik de hero-component gemaakt?
Ik ben begonnen met het bepalen van de belangrijkste onderdelen die nodig zijn om bezoekers kennis te laten maken met de Buurtcampuskrant. Ik heb gekozen voor een hoofdtitel, een introductietekst, een knop en een afbeelding.

Vervolgens heb ik de structuur gemaakt met semantische HTML-elementen. De hero staat in een <section> binnen <main>. Voor de titel heb ik een <h1> gebruikt, voor de introductie een <p> en voor de knop een <a>-element. De afbeelding staat in een <img>-element.

Daarna heb ik CSS toegevoegd om de component vorm te geven. Ik heb de kleuren, lettergroottes, afstanden en de positie van de tekst en afbeelding ingesteld. Vervolgens heb ik media queries gebruikt om de layout aan te passen aan verschillende schermformaten.



2. Waarom heb ik voor deze HTML-structuur gekozen?
Ik heb semantische HTML gebruikt, omdat de verschillende elementen hierdoor een duidelijke betekenis hebben. De <h1> maakt duidelijk wat het hoofdonderwerp van de pagina is. Het <p>-element bevat de introductietekst en het <a>-element zorgt ervoor dat bezoekers naar een andere plek op de pagina kunnen navigeren.

Ik heb een <section> gebruikt om de onderdelen van de hero bij elkaar te houden. Hierdoor blijft de HTML-structuur overzichtelijk en kan ik de component gemakkelijker aanpassen.


3. Waarom heb ik deze vormgeving gekozen?
Ik heb de kleuren van de Buurtcampuskrant gebruikt om de hero te laten aansluiten bij de huisstijl. De achtergrondkleur #F5EBDF zorgt voor een rustige basis, de donkerblauwe kleur #303A6D gebruik ik voor de tekst en de oranje kleur #EA5B0D laat de knop extra opvallen.

Voor de titel heb ik een groot lettertype gekozen, zodat deze direct de aandacht trekt. De introductietekst is kleiner gehouden, zodat er een duidelijk verschil is tussen de belangrijkste boodschap en de aanvullende informatie.

De afbeelding ondersteunt de tekst visueel en maakt de hero aantrekkelijker voor bezoekers.



4. Waarom heb ik CSS Grid en media queries gebruikt?
Ik heb CSS Grid gebruikt om de tekst en afbeelding naast elkaar te plaatsen op grotere schermen. Op kleinere schermen gebruik ik één kolom, zodat de onderdelen onder elkaar staan en voldoende ruimte krijgen.

Mijn CSS is mobile-first opgebouwd. Dat betekent dat ik eerst de basisstijl voor kleinere schermen heb gemaakt. Met @media (min-width: 701px) verander ik de layout naar twee kolommen. Met @media (min-width: 1000px) pas ik de padding van de header aan.

Ik heb voor deze aanpak gekozen omdat de hero op verschillende schermformaten overzichtelijk moet blijven en niet alleen voor desktop ontworpen mag zijn.



5. Waarom heb ik clamp() en aspect-ratio gebruikt?
Voor de titel heb ik clamp() gebruikt om de lettergrootte flexibel te maken. De tekst kan daardoor meegroeien met de schermbreedte, maar blijft binnen de ingestelde minimum- en maximumgrootte.

Voor de afbeelding heb ik aspect-ratio gebruikt om de verhouding van het afbeeldingskader te bepalen. Met object-fit: cover vult de afbeelding het kader zonder vervormd te worden. Hierdoor kan de afbeelding zich aanpassen aan de beschikbare ruimte.



6. Hoe heb ik rekening gehouden met toegankelijkheid?
Ik heb de afbeelding een alt-tekst gegeven, zodat de inhoud ervan ook beschreven wordt voor mensen die een schermlezer gebruiken. De knop heeft een :focus-visible-stijl, zodat toetsenbordgebruikers kunnen zien welk element de focus heeft.

Ook heb ik prefers-reduced-motion gebruikt om rekening te houden met bezoekers die minder beweging willen. De pijl in de knop is decoratief en heeft daarom aria-hidden="true".

Deze keuzes helpen om de component voor meer bezoekers bruikbaar te maken.



7. Waarom heb ik de artikelen-sectie toegevoegd?
De knop ‘Ontdek de buurten’ gebruikt href="#artikelen". In eerste instantie ontbrak er een element met id="artikelen". Daardoor was de bestemming van de knop nog niet aanwezig.

Ik heb dit opgelost door een artikelen-sectie toe te voegen met id="artikelen", een titel en een introductietekst. Hierdoor verwijst de knop nu naar een bestaande sectie. Later kan ik hier de artikelkaarten van de Buurtcampuskrant plaatsen.



8. Wat heb ik hiervan geleerd?
Ik heb geleerd hoe ik een hero-component kan opbouwen met semantische HTML en CSS. Ook heb ik geleerd waarom responsive design, toegankelijkheid en een duidelijke visuele hiërarchie belangrijk zijn bij het ontwerpen van een website.

Daarnaast heb ik geleerd dat ik niet alleen moet controleren of een component er goed uitziet, maar ook of de onderdelen daadwerkelijk werken. Een knop moet bijvoorbeeld naar een bestaande bestemming verwijzen.

Door deze keuzes bewust te maken, kan ik mijn code beter uitleggen en gerichter verbeteringen uitvoeren.