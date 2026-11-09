# Wiki – ArticleHeader-component Buurtcampuskrant

## 1. Wat is de ArticleHeader-component?

De ArticleHeader-component is het bovenste onderdeel van een individuele artikelpagina. Het doel is om bezoekers direct informatie te geven over het artikel dat ze gaan lezen.

De component bestaat uit:
- Een teruglink waarmee bezoekers terug kunnen gaan naar het artikelenarchief.
- De naam van de buurt waarin het artikel is gepubliceerd.
- Een hoofdtitel van het artikel.
- De naam van de auteur.
- De publicatiedatum.

Met deze informatie weten bezoekers direct waar het artikel over gaat en wie het heeft geschreven.

## 2. Hoe heb ik de ArticleHeader-component gebouwd?

Ik heb de ArticleHeader-component gemaakt met Svelte en HTML. Hiervoor heb ik een apart componentbestand aangemaakt: `src/lib/Component/ArticleHeader.svelte`.

In het `<script>`-element gebruik ik `$props()` om gegevens aan de component door te geven. Hierdoor kan ik de titel, auteur, datum en buurt aanpassen zonder de volledige component opnieuw te schrijven.

```svelte
<script>
  let {
    title = 'Wij zitten in de haarvaten van de wijk',
    author = 'Buurtcampus',
    date = '6 november 2026',
    neighborhood = 'Nieuw-West'
  } = $props();
</script>
```

Voor de HTML gebruik ik een `<header>` om de artikelinformatie bij elkaar te houden. De hoofdtitel staat in een `<h1>`-element en de overige informatie wordt met tekstuele HTML-elementen weergegeven.

De teruglink is een `<a>`-element. Hiermee kunnen bezoekers teruggaan naar het artikelenarchief.

## 3. Hoe heb ik de styling gemaakt?

Voor de styling gebruik ik CSS. Ik heb de kleuren afgestemd op de huisstijl van de Buurtcampuskrant:

- **Donkerblauw (`#303A6D`)** voor de tekst.
- **Oranje (`#EA5B0D`)** voor accenten en interactieve onderdelen.
- **Lichtbeige (`#F5EBDF`)** als achtergrondkleur.

Ik heb de titel duidelijk laten opvallen en de informatie over de auteur, publicatiedatum en buurt overzichtelijk geplaatst.

Ook heb ik rekening gehouden met de tussenruimte, lettergroottes en uitlijning. Hierdoor sluit de ArticleHeader aan bij de krantachtige vormgeving van de Buurtcampuskrant.

## 4. Herbruikbare component met Svelte Props

Ik heb `$props()` gebruikt om de ArticleHeader herbruikbaar te maken.

### Wat zijn Props?

Props zijn gegevens die je vanuit een bovenliggende component of pagina doorgeeft aan een andere component.

Hierdoor hoef ik niet voor ieder artikel een nieuwe ArticleHeader te maken. Ik kan dezelfde component gebruiken en alleen de gegevens aanpassen.

### Hoe heb ik Props toegepast?

Ik importeer de ArticleHeader in `src/routes/article/+page.svelte`:

```svelte
<script>
  import ArticleHeader from '../../lib/Component/ArticleHeader.svelte';
</script>

<ArticleHeader
  title="Wij zitten in de haarvaten van de wijk"
  author="Buurtcampus"
  date="6 november 2026"
  neighborhood="Nieuw-West"
/>
```

Hierbij geef ik de titel, auteur, datum en buurt door aan de ArticleHeader-component.

### Wat is het resultaat?

De ArticleHeader toont de gegevens die vanuit de artikelpagina worden doorgegeven. Wanneer ik een ander artikel wil tonen, kan ik de waarden aanpassen zonder de HTML-structuur van de component opnieuw te maken.

## 5. Waarom heb ik een aparte component gemaakt?

Ik heb gekozen voor een aparte ArticleHeader-component omdat ik mijn code overzichtelijk en herbruikbaar wil houden.

De artikelkop is een zelfstandig onderdeel dat bij verschillende artikelen terug kan komen. Door deze los te maken van de artikelpagina kan ik de component gemakkelijker aanpassen en onderhouden.

Dit voorkomt dat ik dezelfde HTML-structuur meerdere keren moet schrijven. Ook zorgt het ervoor dat verschillende artikelpagina's dezelfde vormgeving kunnen gebruiken.

## 6. Toegankelijkheid en gebruiksvriendelijkheid

Bij het bouwen van de ArticleHeader-component heb ik rekening gehouden met toegankelijkheid:

- Ik gebruik een `<header>` om de artikelinformatie te groeperen.
- Ik gebruik een duidelijke `<h1>` voor de hoofdtitel van het artikel.
- Ik gebruik een `<a>`-element voor de teruglink, zodat deze met het toetsenbord te bedienen is.
- Ik gebruik herkenbare teksten voor de auteur, datum en buurt.
- Ik houd rekening met voldoende contrast tussen de tekst en de achtergrond.

Hierdoor wordt de artikelkop overzichtelijker en kunnen bezoekers de belangrijkste informatie gemakkelijker herkennen.

## 7. Hoe kan ik controleren of het werkt?

Ik kan de ArticleHeader-component testen door de artikelpagina in de browser te openen.

1. Open de website in de browser.
2. Ga naar de artikelpagina via `/article`.
3. Controleer of de titel, auteur, datum en buurt correct worden weergegeven.
4. Controleer of de teruglink naar het archief werkt.
5. Verklein en vergroot het browservenster om de responsive vormgeving te controleren.
6. Gebruik het toetsenbord om te controleren of de teruglink bereikbaar en bedienbaar is.
7. Gebruik een screenreader om te controleren of de titel en artikelinformatie logisch worden voorgelezen.

Een screenshot van de ArticleHeader op de artikelpagina kan als bewijs dienen in mijn wiki.

## 8. Wat heb ik geleerd?

Door deze component te bouwen heb ik geleerd hoe ik met Svelte een herbruikbaar onderdeel kan maken.

Ik heb geleerd hoe `$props()` werkt en hoe ik gegevens vanuit een pagina kan doorgeven aan een component. Hierdoor kan ik dezelfde ArticleHeader gebruiken voor verschillende artikelen zonder steeds dezelfde HTML opnieuw te schrijven.

Daarnaast heb ik geleerd hoe ik semantische HTML kan gebruiken om een artikelkop duidelijk op te bouwen.

Hierdoor begrijp ik beter hoe ik mijn website kan opdelen in losse componenten die overzichtelijk, herbruikbaar en makkelijker te onderhouden zijn.