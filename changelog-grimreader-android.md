# Changelog — Grim Reader (Android)

Alle noemenswaardige wijzigingen per release. Nieuwste eerst.
Versies komen overeen met de `vX.Y`-tags en `versionName`.

## 1.33 — 2026-12-25

- **Klaar voor nieuwere Grimmory-servers.** De app gebruikt nu de ondersteunde
  API van Grimmory. Bibliotheken werken daardoor ook voor accounts zonder
  beheerrechten, en leesvoortgang wordt per bestand bewaard. Oudere servers
  blijven werken (#74).
- **Veiliger sjablonen importeren.** Een sjabloon met een ongeldige id kon bij het
  importeren andere bestanden van de app wissen. Zo'n pakket wordt nu geweigerd
  met een duidelijke melding, voordat er iets verandert. Een id mag letters (a–z),
  cijfers, koppeltekens en lage streepjes bevatten. Al geïnstalleerde sjablonen
  blijven werken (#77).

## 1.29 — 2026-10-19

- **Nieuw leesmenu.** EPUB, PDF en strips hebben een zwevend leesmenu met positie
  en paginaschuif. De statusbalk verdwijnt als het menu dicht is; met TalkBack blijft
  de bediening zichtbaar. Strips hebben nu ook een paginaoverzicht (#48, #53).
- **Meer mogelijkheden voor EPUB.** Inhoudsopgave met de huidige plek, interne links
  met terugkeerknop en afbeeldingen schermvullend bekijken (#49, #50). Kies in het
  weergavepaneel lettertype (ook OpenDyslexic), tekstgrootte, regelafstand, thema,
  twee kolommen of doorlopend scrollen. Voorlezen markeert de huidige zin en wacht
  bij een hoofdstukwissel tot de tekst geladen is (#51).
- **Voorleesstem kiezen.** Bewaar een stem per taal; Automatisch kiest de beste
  beschikbare kwaliteit. Snelheid en stem staan in het voorleespaneel (#52).
- **CBR-strips openen.** Import, WebDAV en OPDS zetten CBR eenmalig om naar CBZ (#55).
  Met Verscherpen maak je kleine scans beter leesbaar (#54).
- **Sorteren per lijst.** Sorteerkeuzes blijven bewaard; de catalogus ondersteunt
  ook toegevoegd, publicatiejaar en reeks (#63).
- **Leesoverzicht.** Onderwerpen komen uit de catalogus of servercategorieën.
  Luistertijd telt ook door als het spelerscherm gesloten is (#71, #72).
- **Bibliotheekbeheer.** Meerdere boeken aanpassen gebruikt dezelfde schrijverslijst
  als los bewerken. Catalogusmigraties worden per stap volledig uitgevoerd of
  teruggedraaid. Ontdekken toont alleen zelf toegevoegde OPDS-catalogi (#59, #57, #70).

## 1.28 — 2026-10-19

- **EPUB's openen weer.** Openen van een EPUB liet de app crashen voordat de tekst
  verscheen. De app voegt zijn eigen bladerscript nu letterlijk in het hoofdstuk in;
  de vorige manier las tekens in dat script verkeerd en liep daarop vast (#44).

## 1.27 — 2026-10-18

- **Omslagen en schrijvers vullen zich vanzelf aan.** Boeken van een WebDAV-server werden
  alleen uitgelezen als je ze in het serverscherm zag, en dan hooguit dertig tegelijk. Nu
  gaat elk boek dat in beeld komt voor, in elk scherm, ook in de Boeken-tab, en vult de
  app de rest op de achtergrond aan: na het starten, na een scan en als het netwerk of de
  NAS terug is. Lukt het een keer niet, dan probeert de app het nog twee keer (#46).
- **Veel minder downloaden bij het uitlezen.** Voor titel, schrijver en omslag van een
  EPUB haalt de app nu alleen die paar stukjes van de server op in plaats van het hele
  boek, zoals iOS. Een server die dat niet ondersteunt, krijgt de oude manier (#47).
- **Omslag meteen in beeld.** Een omslag die net gevonden is, verschijnt in de Boeken-tab
  zonder dat je het scherm opnieuw hoeft te openen.

## 1.26 — 2026-10-18

- **WebDAV-adres met een spatie.** Een adres als `…/Ebooks/Boeken Maarten` liet de app
  crashen zodra de boekenlijst ging scannen. De spatie wordt nu vanzelf gecodeerd,
  zoals op iOS (#43).
- **Omslagen van EPUB's.** Veel EPUB's van een WebDAV-server kregen geen omslag, en
  hoofdstukken met een spatie of é in hun bestandsnaam vielen weg. De app leest de
  verwijzingen in het boek nu net als iOS. Boeken die al zonder omslag in de lijst
  staan: één keer de omslagen opruimen onder Bibliotheekbeheer (#44).
- **Geen crash meer bij een vastgelopen weergave.** Loopt de weergave van een EPUB vast,
  dan zie je een melding in plaats van dat de app sluit (#44).
- **Nooit meer vast in een crashende lezer.** Crashte een boek bij het openen, dan opende
  de app het bij elke start opnieuw en kwam je er niet meer in. Een boek komt bij een
  nieuwe start nu pas terug als het tien seconden open heeft gestaan (#31).

## 1.25 — 2026-10-18

- **Instellingen zoals op iOS.** Instellingen is nu een lijst met onderwerpen, elk met
  een korte uitleg: Lezen en luisteren, Weergave en sjablonen, Bronnen en accounts,
  Bibliotheekbeheer, Leesoverzicht, Taal en Over Grim Reader.
- **Server toevoegen werkt weer.** De knop viel onder de rand van het scherm, waardoor
  je geen WebDAV-server kon toevoegen. "Servers beheren" heet nu **Bronnen en accounts**,
  met je Grimmory-account bovenaan.
- **Collecties, schrijvers en reeksen** staan niet meer bij de servers maar in het
  ⋮-menu van de Boeken-tab.
- **Manga van rechts naar links.** Een strip die in ComicInfo als manga gemarkeerd is,
  begint rechts en bladert naar links. Per boek kies je zelf de leesrichting in het
  leesweergavemenu; die keuze blijft bewaard. De omslag uit ComicInfo wordt de omslag,
  en een dubbele pagina blijft één plaat.

## 1.24 — 2026-10-11

- **Boeken uit Open Library.** Een boek uit de catalogus van Open Library opende niets:
  er stond geen download. De app kijkt nu ook bij archive.org, waar Open Library het
  aanbod heeft staan. Een vrij boek is daar vaak als PDF te downloaden. Kan dat niet,
  dan zegt het boekscherm hoe het wel kan: "alleen online te lezen", met een knop die
  het boek in de browser opent, of "alleen te leen bij Internet Archive". Lenen kan de
  app niet.

## 1.23 — 2026-10-11

- **Schrijvers zelf bewerken.** Op de schrijverspagina pas je naam, beschrijving,
  biografie, geboorte- en sterfdatum met plaats, nationaliteit en website aan, ook als
  er online niets over de schrijver te vinden is. Je kunt een eigen portret kiezen,
  vervangen of verwijderen. Een nieuwe naam komt bij alle boeken van die schrijver te
  staan, en opnieuw zoeken overschrijft je eigen gegevens niet meer.
- **Meerdere boeken tegelijk aanpassen**: schrijver, uitgever, reeks (met doornummeren)
  en taal, per veld aan of uit.
- **Collecties met eigen boeken.** Imports, Ontdek-boeken en downloads kun je nu ook in
  een collectie zetten (lang indrukken in Boeken of Downloads).
- **De app weet welke bron bereikbaar is.** Antwoordt een WebDAV-server niet, dan zie je
  daarvan alleen nog de gedownloade boeken; andere bronnen blijven gewoon staan.
- **Onderwerpen uit het bestand**: uit EPUB (dc:subject), PDF (Keywords) en strips
  (Genre). Een eigen lijst onderwerpen gaat altijd voor.
- **Recent toegevoegd klopt weer.** Nieuwe boeken van je WebDAV-bibliotheek staan tussen
  je imports en downloads, in de volgorde waarin ze erbij kwamen.
- **Luister verder op Start** werkt ook voor luisterboeken van het toestel en van WebDAV,
  en gaat verder op de plek waar je bleef.

## 1.22 — 2026-10-10

- **Werken zonder Grimmory-server.** Start en Boeken tonen nu ook je imports, downloads
  en WebDAV-bibliotheek als je niet bij een Grimmory-server bent ingelogd.
- **Importeren van een map of USB-stick**, met voortgang, een stopknop en per bestand
  wat er gebeurde. Strips en luisterboeken kun je nu ook los importeren of via
  "Openen met" binnenhalen.
- **Uitgeverijen, onderwerpen en reeksen beheren.** Onder Beheer staan lijsten om ze
  samen te voegen of te hernoemen; uitgeverijen krijgen een profiel met suggesties uit
  Wikidata, en favoriete onderwerpen verschijnen als tegel op Start.
- **Boekgegevens volledig bewerken**: uitgever, reeks en deel, jaar, ISBN, onderwerpen
  en schrijvers, met kiezen uit wat al in je bibliotheek staat.
- **Ontbrekende gegevens aanvullen.** De app zoekt gericht naar een schrijver of omslag
  voor boeken waar die ontbreekt.
- **Zoeken in een boek**, in EPUB en PDF: een lijst met treffers en fragmenten, en
  springen naar de vorige of volgende.
- **Nieuwe PDF-lezer**: losse pagina's of doorlopend, knijpzoom, een schuifbalk en
  miniaturen.
- **Striplezer**: knijpen en dubbeltikken om te zoomen in alle standen, een paginaschuif,
  en een plaat die niet laadt kun je opnieuw proberen.
- **Verder lezen na een herstart.** Een boek dat open stond, gaat weer open op dezelfde
  plek.
- **Ingesproken audio loopt gelijk met de tekst**: starten midden in een hoofdstuk en
  meebladeren met wat je hoort.

## 1.21 — 2026-10-10

- **Meer filters in Boeken.** Naast het zoekveld staat nu een filterknop: kies op
  lees-status, bestandstype, genre, tags, uitgever, stemming, verteller, jaar, je eigen
  waardering, aantal pagina's of leeftijd, en stel een minimale waardering in. Filters
  combineren met bibliotheek, taal en zoeken; de knop laat zien hoeveel er aan staan.
- **Bibliotheekcontrole.** Onder Beheer loopt de app je EPUB's na en meldt welke
  ontbreken, beschadigd zijn of niet te controleren zijn. Er wordt niets verwijderd.
- **Correcties delen met iOS.** Schrijversprofielen en eigen portretten gaan via
  authors.yaml mee met de iPhone- en iPad-app. Sidecarbestanden schrijft de app alleen
  nog als je daarom vraagt, met drie onderhoudsknoppen in het terugschrijfscherm.

## 1.20 — 2026-10-10

- **Leesvoortgang naar Grimmory.** Waar je bent in een EPUB, PDF of strip gaat mee
  naar de server, ook als je even offline was; dat wordt later ingehaald.
- **Striplezer doorlopend.** Naast bladeren kun je een strip nu verticaal doorlopend
  lezen, of als webtoon zonder ruimte tussen de pagina's.
- **Leestijd en Leesoverzicht.** De app houdt bij hoe lang je leest en luistert; onder
  Instellingen zie je wat je per dag, boek en thema gelezen hebt.
- **OPDS vernieuwd.** OPDS 2.0, inloggen met Basic of Digest, en de app vindt zelf het
  juiste adres van een catalogus. Lijsten als raster of lijst, met planken, facetten en
  zoeken uit de feed, en een boekscherm met de details. Luisterboeken uit een OPDS-feed
  komen in delen binnen en een onderbroken download gaat verder waar hij was.
- **Slaaptimer** voor luisterboeken: stoppen na een gekozen tijd of aan het einde van
  het hoofdstuk.
- **Back-up.** Je collecties, eigen metadata, voortgang en serverlijst gaan mee in de
  Android-back-up; downloads en wachtwoorden niet.
- **Veiliger lezen.** Een EPUB kan niets meer van buiten het boek laden.

## 1.19 — 2026-10-06

De Android-app kan nu wat de iOS-app kan.

- **Strips en luisterboeken van je NAS.** Strips (cbz) open je in de stripweergave,
  luisterboeken spelen meteen af zonder eerst te downloaden. cbr en cb7 staan in de
  lijst maar openen nog niet; de app zegt dat ook.
- **Scannen dat tegen een stootje kan.** Een map die niet te lezen is kost alleen
  die map. Je kunt een scan stoppen; vernieuwen gaat verder waar hij was.
- **Meerdere boeken tegelijk.** Houd een boek ingedrukt om te selecteren, en
  download, verwijder of verberg ze in één keer, of zet ze in een collectie.
  "Alles selecteren" pakt echt alles.
- **Collecties, reeksen en schrijvers** over al je servers heen. Reeksen staan op
  volgorde van deel, en "deel 10" komt nu overal na "deel 9". Schrijvers krijgen
  een profiel en portret, met waar de foto vandaan komt; "Mulisch, Harry" en
  "Harry Mulisch" zijn één schrijver.
- **Metadata zoeken** bij de KB, DNB, BnF, Open Library, Apple Books, Wikidata en
  de Grand Comics Database, per boek of voor je hele bibliotheek. Er verandert
  niets tot jij een voorstel overneemt.
- **Dubbelen opruimen**: per boek kies je welk exemplaar blijft. Een EPUB en een
  PDF van hetzelfde boek gelden niet als dubbel.
- **Opslagoverzicht**: waar de ruimte op je toestel heen gaat, en wat er weg kan.
- **Offline**: zonder netwerk zegt de app dat meteen; gedownloade boeken lees je
  gewoon.
- **Talen standaardiseren**: nl, nld, Nederlands en Dutch worden één taal.
- **Terugschrijven naar je NAS** (staat uit tot je het aanzet): metadata in het
  bestand zelf, en correcties delen met je andere toestellen, ook iOS. Het
  origineel blijft staan als er onderweg iets misgaat.

## 1.18 — 2026-09-02

- **Je bibliotheek zit nu in een database in plaats van in één groot bestand.**
  De boekenlijst wordt per pagina geladen, dus een server met tienduizenden
  boeken opent net zo snel als een met tien. Voorheen moest de hele lijst eerst
  ingelezen zijn voordat je de eerste titel zag.
- **Een scan die verdacht weinig ziet ruimt niets meer op** en vertelt waarom.
  Een share die even niet bereikbaar is kan je bibliotheek niet meer leegmaken.
- **Titel en schrijver die je zelf corrigeert blijven staan** na opnieuw
  scannen, net als boeken die je hebt weggezet.
- **Zoeken op een server**: een zoekbalk boven het boekenraster, die op titel,
  bestandsnaam en schrijver zoekt.
- **Titel en schrijver zelf aanpassen**: houd een boek ingedrukt en kies "Titel
  aanpassen". Wat je invult blijft staan als je opnieuw scant.
- **Boeken verbergen**: houd een boek ingedrukt en kies "Verbergen" — handig
  voor dubbelen en bestanden die geen boek zijn. Via de knop in de kop zet je ze
  weer terug.
- Je bestaande boekenlijst wordt bij de eerste start automatisch overgezet;
  opnieuw scannen is niet nodig.

## 1.17 — 2026-07-22

- De app target nu Android 16 (API 36), zoals Google Play vereist.

## 1.16 — 2026-07-04

- **Meer scherm voor je boeken**: op de Boeken-tab en het startscherm scrollen
  de kop, zoekbalk en filters mee weg, zodat de boeken vrijwel het hele scherm
  vullen. Ook de loze strook onderaan de schermen is weg.
- **Sjabloon-afbeeldingen op het boekdetailscherm**: de achtergrond- en
  boekkaart-afbeelding van je sjabloon tonen nu ook daar, net als op iOS.

## 1.15 — 2026-07-04

- **Boek bewerken**: pas titel, auteur(s), taal en samenvatting aan via het
  potlood-icoon op het boekdetailscherm (vereist bewerkrechten op de server).
- **Grote audioboek-omslag op het toegangsscherm**: de omslag vult nu de
  mediakaart i.p.v. een klein plaatje.
- **Crash gefixt** bij het openen van de app-informatie op het startscherm.
- **Audioboek-omslagen** tonen nu ook in het Boeken-raster en op het
  detailscherm.
- **Sjabloon importeren gefixt**: de knop werd door de lijst van het scherm
  gedrukt.
- **Standaard Android-onderbalk** is terug (de zwevende variant beviel niet),
  nu met sjabloon-kleuren.
- **Rustigere Boeken-kop**: Favorieten, Series en Planken zitten in een menu.

## 1.14 — 2026-07-04

- **Audioboek-kaart met omslag**: de medianotificatie en het toegangsscherm
  tonen nu een volwaardige kaart met de boekomslag; tikken opent de app.
- **Material 3 door de hele app**: echte filterchips (met vinkje en
  tik-effect), nette lijstrijen bij Schrijvers/Planken/Favorieten,
  pil-vormige zoekbalken met wisknop, en alle kleuren en vormen volgen nu
  overal het gekozen sjabloon.

## 1.13 — 2026-07-04

- **Boek-infoscherm in Mijn boeken**: tikken op een boek opent nu eerst een
  infopagina (omslag, titel, auteur, samenvatting) i.p.v. direct de lezer.
- **Modernere Android-basis**: systeemanimatie bij terug-swipen (predictive
  back), een actueel Material3-basisthema en een consistente typografieschaal
  door de hele app.

## 1.12 — 2026-07-04

- **Zwevende onderbalk**: pil-vormig met ronde hoeken en marge tot de randen,
  i.p.v. de rand-tot-rand balk — net als op iOS.
- **Startscherm met diepte**: elke plank (Lees verder/Luister verder/Recent
  toegevoegd/Ontdekken) staat nu in een eigen kaart met schaduw.

## 1.11 — 2026-07-03

- **Kleinere app** (~80MB → ~33MB): de installatie splitst nu per
  CPU-architectuur i.p.v. één universeel bestand met alle vier erin.

## 1.10 — 2026-07-03

- **Schrijvers**: doorzoekbare lijst met foto en boekentelling; tik voor de
  boeken van die auteur.
- **Series**: doorzoekbaar raster van boekenreeksen, met de boeken per serie.
- **Planken**: handmatige en slimme planken van de server, bereikbaar via de
  "Boeken"-tab.
- **Favorieten**: markeer boeken en schrijvers met een hartje; eigen overzicht.
- **Taalfilterbalk**: snel filteren op boektaal boven het boekenraster.
- **Eigen OPDS-catalogi**: voeg naast Project Gutenberg zelf een OPDS-adres toe
  onder Ontdek.
- **Vertalen op het scherm**: vertaal het huidige hoofdstuk on-device naar
  Nederlands, Engels, Duits, Frans, Spaans of Italiaans.
- **Media Overlays**: boeken met eigen ingesproken audio (zoals Grim-books
  genereert) krijgen een afspeelbediening in de lezer die de pagina's automatisch
  meebeweegt.
- **App-informatie**: nieuw scherm met versie en licenties, bereikbaar via de
  appnaam op het startscherm.

## 1.9 — 2026-07-03

- **Sjablonen**: pas het uiterlijk van de app aan met kleuren en een
  achtergrondafbeelding, onder Instellingen → Sjablonen. Sjabloonpakketten
  (`.grimtemplate`) zijn uitwisselbaar met de iOS-app.

## 1.8 — 2026-07-03

- **Startscherm herbouwd** met horizontale planken — Lees verder, Luister verder,
  Recent toegevoegd en Ontdek — plus een zoekbalk die de hele bibliotheek doorzoekt,
  en een tabbalk onderin (Start/Boeken/Mijn boeken/Instellingen) voor snelle
  navigatie.
- **Audioboeken**: een volwaardige speler met hoofdstukken, schuifbalk, ±10/30
  seconden, afspeelsnelheid (0.75x–2x) en bediening op het toegangsscherm en in
  Bedieningspaneel. Afspelen loopt door als je het scherm sluit; de voortgang
  wordt bewaard op de server.
- **WebDAV-servers**: voeg een NAS of Nextcloud toe onder Instellingen → Servers,
  scan de boekenboom en download rechtstreeks naar Mijn boeken. Titel, auteur en
  omslag worden automatisch uit elk bestand gehaald.

## 1.7 — 2026-07-03

- **De app werkt nu ook zonder Grimmory-server.** "Gebruik zonder server" op het
  inlogscherm maakt Mijn boeken het startscherm; importeer eigen EPUB- en
  PDF-bestanden via de "+"-knop (bestandskiezer, meerdere tegelijk), of stuur ze
  vanuit een andere app naar Grim Reader via "Openen met…". Titel, auteur en
  omslag worden uit het boek zelf gelezen.
- **Offline demo:** drie voorbeeldboeken om de app te proberen zonder server.
- Mijn boeken toont voortaan alles wat offline leesbaar is op één plek:
  server-downloads en lokaal toegevoegde boeken samen.

## 1.6 — 2026-06-26

- **Echte paginatie:** EPUB-boeken bladeren nu pagina voor pagina in plaats van te
  scrollen — de tekst wordt in schermvullende kolommen verdeeld. Tik links/rechts of
  veeg om te bladeren; aan het eind van een hoofdstuk loop je door naar het volgende.
- **PDF per pagina:** PDF's blader je nu ook pagina voor pagina (horizontaal vegen),
  waarbij elke pagina volledig in beeld past.
- **Nette schermranden:** tekst en pagina's blijven netjes binnen het scherm en vallen
  niet meer onder de camera of de systeembalken.

## 1.5 — 2026-06-26

- **Strips lezen (CBZ/CBR):** boeken in stripformaat (cbz, cbr, cb7) open je nu
  rechtstreeks in een nieuwe strip-lezer. De pagina's worden van je server
  gestreamd en je leespositie wordt onthouden.
- **Instellingen:** een nieuw tandwiel bovenin opent een instellingenscherm met je
  account (server, gebruiker, uitloggen), leesopties en taalkeuze.
- **Leesopties:** stel voor EPUB-boeken de lettergrootte, regelafstand en een
  lees-thema in (Licht, Sepia, Donker of Hoog contrast).
- **Taalkeuze:** kies de taal van de app (Nederlands of Engels) los van je toestel.

## 1.4 — 2026-06-26

- **Engelstalige interface:** de app spreekt nu ook Engels. De teksten volgen de
  taal van je toestel — Nederlands of Engels — in plaats van alleen Nederlands.
- **Toegankelijker met TalkBack:** boeken in de lijsten worden nu als één
  duidelijke knop voorgelezen (titel, auteur), schermtitels zijn als koptekst
  gemarkeerd voor snellere navigatie, en covers worden niet meer dubbel
  voorgelezen.

## 1.3 — 2026-06-25

- **Ontdek (gratis boeken):** een nieuw "Ontdek"-icoon bovenin opent een
  catalogus met gratis, legale boeken uit Project Gutenberg. Blader of zoek,
  download in EPUB of PDF, en je boeken belanden in "Mijn boeken" om offline te
  lezen.
- **Leespositie wordt onthouden:** de lezer onthoudt nu waar je gebleven was —
  bij EPUB het hoofdstuk, bij PDF de pagina — zodat je een boek weer opent op de
  plek waar je stopte.

## 1.2 — 2026-06-25

- **Mijn boeken (offline):** een nieuw "Mijn boeken"-icoon bovenin opent je
  gedownloade boeken. Die lijst werkt volledig offline — met cover, titel en
  auteur — en je opent ze direct in de lezer, ook zonder verbinding met je server.
- **Zoeken en verwijderen:** zoek in je gedownloade boeken op titel of auteur, en
  verwijder een boek van je toestel met een lange druk.

## 1.1 — 2026-06-25

- **EPUB's openen werkt weer:** een boek openen gaf een laadfout
  (`ERR_ACCESS_DENIED`); de lezer kan de pagina's nu correct tonen.
- **Eigen app-icoon:** het Grim Reader-icoon (open boek met "GR") in plaats van
  het tijdelijke icoon.

## 1.0 — 2026-06-25

- **Eerste Android-versie:** log in op je Grimmory-server, blader door je
  bibliotheken, zoek in je boeken en bekijk de covers in een raster.
- **Lezen op je telefoon:** download een boek en lees het offline — EPUB in een
  paginalezer en PDF pagina voor pagina.
