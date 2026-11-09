# Wiki – Hero-component Buurtcampuskrant

## **1. Wat is de ArticleHeader-component?**

De ArticleHeader-component is het bovenste gedeelte van een individuele artikelpagina. Het doel is om bezoekers direct informatie te geven over het artikel dat ze gaan lezen.

De component bestaat uit:
- Een teruglink naar het artikelenarchief.
- De naam van de buurt waarin het artikel is gepubliceerd.
- De titel van het artikel.
- De naam van de auteur.
- De publicatiedatum.
De component zorgt ervoor dat bezoekers direct kunnen zien waar het artikel over gaat en wie het heeft geschreven.


## **2. Hoe heb ik de ArticleHeader-component gebouwd?**


Ik heb de ArticleHeader-component gemaakt met Svelte en HTML. Hiervoor heb ik een apart componentbestand aangemaakt:

src/lib/Component/ArticleHeader.svelte

In het component gebruik ik een <script>-element om de gegevens van het artikel te beheren.

Met $props() maak ik de gegevens aanpasbaar. Hierdoor kan ik verschillende titels, auteurs, datums en buurtnamen aan de component doorgeven.

Bijvoorbeeld:

```<script>
  let {
    title = 'Wij zitten in de haarvaten van de wijk',
    author = 'Buurtcampus',
    date = '6 november 2026',
    neighborhood = 'Nieuw-West'
  } = $props();
```</script>


Hierdoor hoef ik niet voor ieder artikel een compleet nieuwe header te maken. Ik kan dezelfde component opnieuw gebruiken en alleen de gegevens aanpassen.

Voor de HTML gebruik ik onder andere:
- <header> om de artikelkop bij elkaar te houden.
- <a> voor de teruglink naar het archief.
- <h1> voor de hoofdtitel van het artikel.
- <p> voor de auteur en publicatiedatum.


## **3. Hoe heb ik de styling gemaakt?**

Voor de styling gebruik ik CSS. Ik heb de kleuren afgestemd op de bestaande huisstijl van de Buurtcampuskrant.
- Donkerblauw (#303A6D) voor de tekst.
- Oranje (#EA5B0D) voor accenten en interactieve onderdelen.
- Lichtbeige (#F5EBDF) als achtergrondkleur.
Ik heb de onderdelen zo gestyled dat de titel duidelijk opvalt en de informatie over de auteur, datum en buurt goed leesbaar blijft.

Ook heb ik aandacht besteed aan de tussenruimte, lettergroottes en uitlijning. Hierdoor sluit de ArticleHeader aan bij de krantachtige vormgeving van de website.

## **4. Hoe heb ik de component herbruikbaar gemaakt?**


Een belangrijk onderdeel van Svelte is dat je onderdelen van een website kunt opdelen in losse componenten.
Ik heb de ArticleHeader daarom losgemaakt van de volledige artikelpagina.
De component wordt vervolgens geïmporteerd in:

src/routes/article/+page.svelte

Bijvoorbeeld:
``` <script>
  import ArticleHeader from '../../lib/Component/ArticleHeader.svelte';
``` </script>

``` <ArticleHeader
  title="Wij zitten in de haarvaten van de wijk"
  author="Buurtcampus"
  date="6 november 2026"
  neighborhood="Nieuw-West"
``` />


Hierdoor blijft de code overzichtelijk en kan ik de ArticleHeader op meerdere artikelpagina's gebruiken.

## **5. Waarom heb ik een aparte component gemaakt?**


Ik heb gekozen voor een aparte ArticleHeader-component omdat de artikelkop een zelfstandig onderdeel van de website is.

Wanneer ik de titel, auteur of datum wil aanpassen, kan ik dit doen via de props. Ik hoef daardoor niet steeds dezelfde HTML-structuur opnieuw te schrijven.

Dit maakt mijn code:
- Overzichtelijker.
- Herbruikbaarder.
- Makkelijker te onderhouden.
- Consistenter tussen verschillende artikelen.


## **6. Toegankelijkheid en gebruiksvriendelijkheid**

Bij het bouwen van de ArticleHeader heb ik rekening gehouden met toegankelijkheid:
- Ik gebruik een <header> om de artikelinformatie te groeperen.
- Ik gebruik een <h1> voor de belangrijkste titel van de pagina.
- Ik gebruik een <a>-element voor de teruglink, zodat deze met het toetsenbord te bedienen is.
- Ik gebruik een beschrijvende tekst voor de teruglink.
- Ik zorg voor voldoende contrast tussen de tekst en achtergrond.
- Ik gebruik een duidelijke structuur zodat bezoekers met een schermlezer de informatie gemakkelijker kunnen begrijpen.

## **7. Hoe kan ik controleren of het werkt?**


Ik kan de ArticleHeader testen door de artikelpagina in de browser te openen.
1. Open de website in de browser.
2. Ga naar de artikelpagina via /article.
3. Controleer of de titel, auteur, datum en buurt correct worden weergegeven.
4. Controleer of de teruglink naar het archief werkt.
5. Verklein en vergroot het browservenster om de responsive vormgeving te controleren.
6. Gebruik het toetsenbord om te controleren of de teruglink bereikbaar en bedienbaar is.
7. Gebruik een screenreader om te controleren of de koppen en artikelinformatie logisch worden voorgelezen.

## **8. Wat heb ik geleerd?**

Door deze component te bouwen heb ik geleerd hoe ik met Svelte een herbruikbaar onderdeel kan maken.

Ik heb geleerd hoe $props() werkt en hoe ik gegevens vanuit een pagina kan doorgeven aan een component. Hierdoor kan ik dezelfde ArticleHeader gebruiken voor verschillende artikelen zonder steeds dezelfde HTML opnieuw te schrijven.

Daarnaast heb ik geleerd hoe ik een artikelkop semantisch kan opbouwen met HTML-elementen zoals <header>, <h1>, <p> en <a>.

Dit helpt mij om mijn website overzichtelijker, toegankelijker en makkelijker te onderhouden te maken.