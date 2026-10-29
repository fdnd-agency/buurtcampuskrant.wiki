# Wiki – Hero-component Buurtcampuskrant

## 1. Wat is de hero-component?

De hero-component is het eerste grote onderdeel van de website. Het doel is om bezoekers direct duidelijk te maken waar de Buurtcampuskrant over gaat.

De component bestaat uit:
- Een hoofdtitel: *Verhalen van de buurt voor de buurt*.
- Een korte introductietekst.
- Een knop waarmee bezoekers naar de artikelen kunnen gaan.
- Een afbeelding die de introductie visueel ondersteunt.

## 2. Hoe heb ik de hero-component gebouwd?

Ik heb de hero-component gemaakt met Svelte en HTML. Ik heb een `<section>` gebruikt om de inhoud bij elkaar te houden. Voor de titel heb ik een `<h1>` gebruikt en voor de introductie een `<p>`.

De knop is een link naar het onderdeel met de artikelen. Hiervoor gebruik ik `href="#artikelen"`. Daardoor kan de bezoeker rechtstreeks naar het juiste gedeelte van de pagina gaan.

Voor de afbeelding gebruik ik een `<img>`-element. Ik heb ook alternatieve tekst toegevoegd met het `alt`-attribuut, zodat de afbeelding toegankelijker is voor bezoekers die een schermlezer gebruiken.

## 3. Hoe heb ik de styling gemaakt?

Voor de styling gebruik ik CSS. Ik heb de kleuren afgestemd op de huisstijl van de Buurtcampuskrant:

- **Oranje (`#EA5B0D`)** voor de knop.
- **Lichtbeige (`#F5EBDF`)** voor de achtergrond van de hero.
- **Donkerblauw (`#303A6D`)** voor de tekst.

Ik gebruik CSS Grid om de tekst en afbeelding naast of onder elkaar te plaatsen. Ook gebruik ik `clamp()` voor de titel, zodat de lettergrootte zich geleidelijk kan aanpassen aan de beschikbare ruimte.

De afbeelding heeft een maximale breedte van 380 pixels. Hierdoor neemt de afbeelding niet onnodig veel ruimte in en blijft er voldoende ruimte over voor de tekst.

## 4. Responsive design en Container Queries

Ik heb CSS Container Queries toegevoegd om de indeling van de hero-component aan te passen aan de beschikbare breedte van de component zelf.

### Wat zijn Container Queries?

Een Container Query is een CSS-functie waarmee je de styling van elementen kunt aanpassen op basis van de breedte van een bovenliggende container.

Dit verschilt van een Media Query. Een Media Query kijkt meestal naar de afmetingen of eigenschappen van het scherm. Een Container Query kijkt naar de beschikbare ruimte van een specifieke container.

### Hoe heb ik Container Queries toegepast?

Eerst maak ik een container met `container-type: inline-size` en `container-name: hero`. Hiermee geef ik aan dat CSS de breedte van deze container mag gebruiken om te bepalen welke styling wordt toegepast.

Vervolgens gebruik ik een Container Query:

```css
.hero-container {
  container-type: inline-size;
  container-name: hero;
}
```

Daarna kan ik met `@container` bepalen hoe de hero eruitziet wanneer er voldoende ruimte beschikbaar is:

```css
@container hero (min-width: 650px) {
  .hero {
    grid-template-columns: minmax(0, 1fr) minmax(0, 0.85fr);
    gap: 3rem;
    padding: 5rem 8%;
  }

  .hero h1 {
    font-size: clamp(2.5rem, 5vw, 5rem);
  }

  .hero-description {
    font-size: 1.15rem;
  }
}
```

**Let op:** hiervoor moet de `.hero`-section binnen de `.hero-container` staan. Een container kan zichzelf niet met zijn eigen Container Query aanpassen. De query past de styling toe op elementen binnen de container.

### Wat verandert er door de Container Query?

Op smallere breedtes staan de tekst en afbeelding onder elkaar. Wanneer de container minimaal 650 pixels breed is, worden de tekst en afbeelding naast elkaar geplaatst. Ook krijgen de tekst, tussenruimte en padding meer ruimte.

Ik heb daarnaast de tekst lager geplaatst met `top: 30px` en de afbeelding kleiner gemaakt met `max-width: 380px`. Hierdoor sluit de vormgeving beter aan bij het ontwerp dat ik wilde bereiken.

## 5. Waarom heb ik Container Queries gebruikt?

Ik heb voor Container Queries gekozen omdat ik wil dat de hero-component zich aanpast aan de ruimte die beschikbaar is, in plaats van alleen aan de breedte van het scherm.

Dit is handig wanneer een component op verschillende plekken of in verschillende lay-outs wordt gebruikt. De beschikbare ruimte van de component kan namelijk verschillen, zelfs wanneer het scherm even breed blijft.

Container Queries helpen mij om componentgerichter te werken. Ik kan de hero-component daardoor flexibeler maken en beter laten aansluiten op verschillende schermindelingen.

## 6. Toegankelijkheid en gebruiksvriendelijkheid

Bij het bouwen van de hero-component heb ik rekening gehouden met toegankelijkheid:

- Ik gebruik een duidelijke `<h1>` als hoofdtitel.
- Ik gebruik een beschrijvende `alt`-tekst voor de afbeelding.
- Ik gebruik `:focus-visible` zodat toetsenbordgebruikers kunnen zien welk element focus heeft.
- Ik gebruik `prefers-reduced-motion` om rekening te houden met bezoekers die minder animatie willen.
- Ik gebruik een duidelijke link waarmee bezoekers naar de artikelen kunnen gaan.

## 7. Hoe kan ik controleren of het werkt?

Ik kan de hero-component op verschillende breedtes testen en controleren of de indeling goed verandert.

1. Open de website in de browser.
2. Open de ontwikkelaarstools.
3. Verklein en vergroot het beschikbare venster of de breedte van de container.
4. Controleer of de tekst en afbeelding op smalle breedtes onder elkaar staan.
5. Controleer of ze bij voldoende containerbreedte naast elkaar komen te staan.
6. Controleer of de titel leesbaar blijft en de afbeelding niet buiten de container valt.
7. Test de knop en de toetsenbordfocus.

Een screenshot van de hero op een smalle en brede breedte kan als bewijs dienen in mijn wiki.

## 8. Wat heb ik geleerd?

Door deze component te bouwen heb ik geleerd hoe ik Svelte, semantische HTML en CSS kan combineren om een duidelijke introductie voor een website te maken.

Daarnaast heb ik geleerd dat Media Queries en Container Queries verschillende doelen hebben. Media Queries zijn handig voor aanpassingen op basis van het scherm, terwijl Container Queries de styling kunnen aanpassen op basis van de beschikbare ruimte van een component.

Hierdoor begrijp ik beter hoe ik componenten flexibel en responsive kan maken.