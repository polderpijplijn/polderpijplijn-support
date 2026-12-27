# Changelog — Grim Reader

All notable changes per release. Newest first.
Versions match the `vX.Y` tags and `CFBundleShortVersionString`.

> **Siri-schermvragen zijn experimenteel.** Op de geteste iPad bood Siri alleen een schermafbeelding aan. Het doorgeven van boekgegevens of EPUB-tekst aan ChatGPT is niet bevestigd.

## 6.02 — 2026-12-27

- **Rustiger boekpagina in Modern.** Alleen de knop voor lezen, luisteren of downloaden is nog gevuld. Favoriet, Bewerk en Meer staan er als gelijke knoppen onder, bij grote tekst onder elkaar. Het hartje in de bovenbalk is daarmee vervallen, en verwijderen staat alleen nog onder Meer (#576).
- **Eerst waar het boek over gaat.** Op de iPhone staat Over dit boek nu direct onder het boek, gevolgd door de serie en de onderwerpen. De omslag is iets kleiner, zodat de knoppen eerder in beeld zijn (#576).
- **Minder losse kaarten.** Uitgever, boekinformatie en planken staan samen op één kaart, en alle kaarten hebben dezelfde kop. Bekijk schrijver is een regel met een pijltje (#576).
- **Ook voor boeken uit een catalogus.** Die hebben in Modern dezelfde volgorde, koppen en knoppen als je eigen boeken. De weergave Klassiek is niet veranderd (#576).

## 6.01 — 2026-12-27

- **Rustiger kaarten in Modern.** De randen om kaarten en panelen zijn zachter, zodat de boeken meer opvallen dan de lijnen. Zoekvelden, spelerknoppen en de hoofdstukbalk houden hun duidelijke rand (#573).
- **Eén vorm op alle schermen in Modern.** Lijsten en rasters hebben dezelfde achtergrond als Start, de zoekvelden zien er overal hetzelfde uit, en de knop voor lezen, luisteren of downloaden heeft overal dezelfde vorm (#574).
- **Rustiger zijpaneel op de iPad.** In Modern is alleen de knop voor lezen of luisteren nog gevuld. Favoriet, Bewerk en Details staan als gelijke knoppen op één rij, bij grote tekst onder elkaar. Bekijk schrijver is een regel met een pijltje (#575).

## 6.00 — 2026-12-25

- **Veiliger sjablonen importeren.** Een sjabloon met een ongeldige id kon bij het importeren andere mappen van de app wissen. Zo'n pakket wordt nu geweigerd met een duidelijke melding, voordat er iets verandert. Een id mag letters (a–z), cijfers, koppeltekens en lage streepjes bevatten. Al geïnstalleerde sjablonen blijven werken (#571).

## 5.99 — 2026-12-25

- **Wisselen van server of account.** Na uitloggen of overstappen blijven er geen gegevens, omslagen of foto's van de vorige verbinding meer hangen. Een mislukte of geannuleerde inlogpoging verandert niets aan je huidige verbinding (#563).
- **Strips met bijzondere tekens in bestandsnamen.** Pagina's waarvan de bestandsnaam geen UTF-8 is, werden zonder melding overgeslagen. Ze staan nu gewoon in de strip (#564).
- **Verwijderen in een gemengde serie.** Verwijderen op de Grimmory-server geldt alleen nog voor boeken van die server. De knop en de bevestiging noemen de bron en het juiste aantal, ook bij Favorieten (#565).
- **Taalbalk klopt per scherm.** Luisterboeken, strips en onderwerpen tonen elk hun eigen talen, en de balk verdwijnt niet meer na een serverfout (#566).
- **Beter leesbaar in Modern.** Goudkleurige tekst en knoppen hebben meer contrast. Bij grote tekst en op de iPad zijn uitlijning, titels en portretten verbeterd (#567, #568).
- **Vertalingen.** Teksten die in elke taal Nederlands bleven, zoals tijdsduren en meldingen over dubbele boeken, volgen nu de taal van de app (#569).
- **WebDAV-scan met een afgeschermde map.** Eén map waar je account niet in mag, stopt de scan niet meer. De map wordt overgeslagen en gemeld, en zolang dat zo is ruimt de scan geen boeken op (#570).

## 5.98 — 2026-12-21

- **Strips van Grimmory offline lezen.** Bij een CBZ- of CBR-strip van een Grimmory-server staat nu naast **Lezen** een knop **Downloaden**. Een gedownloade strip opent ook zonder verbinding, en de leespositie blijft gelijk met streamen en de webclient: de app volgt de paginavolgorde van de server. Een CBR wordt bij het downloaden omgezet; een eerder gedownloade CBR bij de eerste keer openen. Openen en meteen sluiten zonder te bladeren verandert je positie op Grimmory niet. CB7-strips blijven alleen streamend te lezen (#560).

## 5.97 — 2026-12-16

- **Sneller boekdetail, zoeken en omslagen.** Bij een gedownload boek met volledige gegevens toont het boekdetail die meteen, zonder het bestand opnieuw uit te lezen; oudere downloads lezen het bestand buiten de hoofdthread. Zoekresultaten en de link naar alle treffers verschijnen zonder te wachten op de aanvullende series. Verkleinde omslagen worden hergebruikt bij terugscrollen (#559).
- **Vangnet bij hervatten.** Meldt de lezer zich na het hervatten van een boek niet gereed, dan start de bibliotheek na 30 seconden alsnog (#558, #559).

## 5.96 — 2026-12-16

- **Sneller terug naar je open boek.** Bij opnieuw starten krijgt het laatst geopende boek voorrang. De app zoekt het gericht terug, gebruikt beschikbare lokale gegevens en stelt bibliotheekwerk, Spotlight, AI en onderhoud uit tot de lezer in beeld staat. Een EPUB hervat zonder op de omslag te wachten; de opgeslagen leespositie blijft behouden (#558).
- **Tijdelijke Siri-diagnose opgeruimd.** Het testlogboek is verwijderd en de tijdelijke Handoff-instelling is teruggedraaid. Siri-schermvragen blijven experimenteel (#556).

## 5.95 — 2026-12-09

- **Siri-schermvragen getest.** In testbuild 5.95 is onderzocht of Siri de inhoud van het scherm kon doorgeven. Op de geteste iPad bood Siri alleen een schermafbeelding aan, ook in Safari en Notities. Handoff inschakelen hielp daar niet. De tijdelijke diagnoseactie is na de test uit de broncode verwijderd (#556). Testbuild 5.94 is niet verspreid.

## 5.93 — 2026-12-09

- **Paginagegevens voor Siri (experimenteel).** De EPUB-lezer biedt de tekst van de getoonde pagina aan voor schermvragen. Of Siri die tekst met titel, schrijver en paginanummer aan ChatGPT doorgeeft, is niet bevestigd (#556).
- **Zoeklinks met Engelse namen.** Links naar de boekenlijst kennen nu `language`, `subject` en `status` (`unread`, `reading`, `read`, `finished`, `abandoned`). De Nederlandse namen blijven werken; staan beide in een link, dan telt de Engelse (#555).

## 5.92 — 2026-12-09

- **Boekgegevens voor Siri (experimenteel).** De lezer en de boekpagina bieden boekgegevens aan voor schermvragen, zoals serie, leesstatus en voortgang. Of Siri die gegevens aan ChatGPT doorgeeft, is niet bevestigd (#556).
- **Boeken delen vanuit Opdrachten.** In Opdrachten kun je een boek of lijst met boeken als tekst doorgeven aan een deelactie of een ChatGPT-stap, niet alleen als titel (#554).

## 5.91 — 2026-12-06

- **Lichtere opstart bij grote bibliotheken.** Bij het bijwerken van Spotlight werden alle boeksamenvattingen opnieuw opgeschoond in dezelfde draad die de bediening en het scherm verzorgt. Spotlight slaat dat overbodige werk nu over, voor zowel WebDAV als Grimmory-serverboeken. Opdrachten blijft alle boekgegevens ontvangen (#553).

## 5.90 — 2026-12-05

- **Met Siri zoeken op onderwerp of schrijver.** Zeg "Zoek op onderwerp in Grim Reader" of "Zoek een schrijver in Grim Reader", en Siri vraagt welk onderwerp of welke schrijver. Hoofdletters en accenten maken niet uit, en een achternaam is genoeg als maar één schrijver zo heet. Kent je bibliotheek het onderwerp of de schrijver niet, dan zoekt de lijst op wat je zei (#552).

## 5.89 — 2026-12-05

- **Meer leesacties voor Opdrachten en AI.** Drie nieuwe acties geven gegevens terug zonder de app te openen. **Wat lees ik nu?** geeft je lopende boeken, met voortgang, wanneer je ze het laatst las en hoe lang je nog ongeveer bezig bent. **Volgend ongelezen deel** zoekt het eerstvolgende deel uit een serie dat je nog niet begonnen bent, en noemt ontbrekende delen. **Leesoverzicht** geeft je leestijd, schrijvers en onderwerpen van dit toestel, met de boeken die je uitlas (#547).
- **Meer links vanuit ChatGPT.** Naast verder lezen openen links nu ook je laatste luisterboek op je positie (`/grim-reader/listen`), de boekenlijst met filters op taal, onderwerp, leesstatus en een zoekterm (`/grim-reader/search?…`) en het Leesoverzicht (`/grim-reader/overview`). Een boek open je via de zoekterm. Een onbekende of lege waarde in de link wordt overgeslagen (#551).

## 5.88 — 2026-12-05

- **Boekgegevens voor Opdrachten en AI.** Drie nieuwe acties in Opdrachten geven gegevens terug zonder de app te openen: **Vind boeken**, **Gelezen boeken** en **Lijkt op dit boek**. Per boek krijg je onder meer schrijver, serie, leesstatus, voortgang, waardering, onderwerpen, samenvatting en de datum waarop je het uitlas, ook als tekst voor een AI-stap zoals ChatGPT. Ze werken met en zonder Grimmory-server; met server staan je Grimmory-boeken en je eigen boeken in één lijst, zonder downloads dubbel. Wat de app niet weet, blijft onbekend. Herlezen verschuift de uitgelezen datum niet (#546).
- **Verder lezen vanuit ChatGPT.** Een link naar `www.polderpijplijn.nl/grim-reader/continue` opent Grim Reader en gaat verder met je huidige boek, net als Lees verder en Siri. Heb je geen lopend boek, dan opent de bibliotheek met een melding (#548).
- **Geen crash meer bij het afspelen van een audioboek.** De omslag voor het vergrendelscherm en het Bedieningspaneel werd op de verkeerde draad opgevraagd, waardoor de app kon vastlopen zodra een audioboek begon te spelen (#545).

## 5.87 — 2026-11-17

- **Bladeren met toetsenbord, klik en trackpad op de Mac en de iPad.** In de EPUB-lezer blader je met de pijltjestoetsen, met spatie en shift-spatie en met PageUp/PageDown. Op de Mac bladert een klik in de linker- of rechterrand, en een veeg met twee vingers over het trackpad slaat precies één pagina om (#542).
- **Ook in de strip- en PDF-lezer.** Dezelfde toetsen werken daar ook, bij manga in spiegelbeeld. Op de Mac bladert een klik in de rand, ook op een strippagina die nog laadt of niet geladen kon worden. In een PDF volgt een klik op een link alleen de link. In de kolomweergave van de striplezer en met het paginaraster of de bladwijzers open bladeren de toetsen niet (#543).

## 5.86 — 2026-11-17

- **AI-functies werken nu ook voor boeken op je Grimmory-server.** Lijkt op je vraag, Lijkt op dit boek en Omdat je … leest gebruikten alleen geïmporteerde en WebDAV-boeken. Nu haalt de app de samenvattingen van je Grimmory-boeken op bij je eigen server en bereidt ze op dit apparaat voor, zodat ook die boeken meedoen. Elke keer komen alleen nieuwe boeken mee; met **Samenvattingen opnieuw ophalen** in Instellingen → AI haal je alles opnieuw op, bijvoorbeeld na het bijwerken van samenvattingen op de server. Een boek dat je gedownload hebt, staat er maar één keer in (#541).

## 5.85 — 2026-11-16

- **Lezers draaien op de iPhone mee naar liggend.** De strip-, EPUB- en PDF-lezer mogen liggend zolang ze open zijn; vooral strips lezen zo prettiger. Sluit je de lezer, dan gaat de app terug naar staand. De rest van de app blijft op de iPhone staand, en op de iPad verandert niets. Een afbeelding uit een EPUB op volledig scherm houdt de liggende stand vast (#540).

## 5.84 — 2026-11-16

- **Scrollmeting weer uit Instellingen.** De tijdelijke meting heeft laten zien waar het haperen op Start vandaan kwam, en dat is in 5.82 en 5.83 opgelost. Het onderdeel Scrollmeting en de bewaking op de achtergrond zijn weer uit de app (#537, #538).

## 5.83 — 2026-11-15

- **Omslagen verschijnen zonder haperen, ook direct na het terugkeren naar de app.** Voor elke omslag van een geïmporteerd boek, en voor de Lees verder-kaart op Start, las de app alle geïmporteerde boeken van schijf om er één uit te pikken. Dat gebeurde in de draad die het scherm tekent, en bij veel omslagen tegelijk stond het beeld tot twee seconden stil. Nu leest de app alleen dat ene boek (#538).

## 5.82 — 2026-11-15

- **Start scrolt soepel, ook met de NAS via Tailscale.** Op de achtergrond zet de app je boeken in Spotlight. Daarbij keek hij per boek op schijf of er een omslag was, en dat gebeurde in dezelfde draad die het scherm tekent. Bij een grote bibliotheek stond het beeld zo twintig seconden lang twee keer per seconde even stil. Spotlight heeft die omslag niet nodig en slaat hem nu over. Kijken of je zelf een omslag koos, maakt bovendien niet meer bij elk boek een map aan (#537).

## 5.81 — 2026-11-15

- **Scrollmeting legt vast wat de app doet tijdens een hapering.** De eerste meting liet zien dat het scherm twee keer per seconde even stilstaat, maar niet waardoor. Staat de meting aan, dan noteert de app bij elke stilstand van meer dan een tiende seconde welke functies op dat moment liepen. Het rapport vermeldt ook wanneer het netwerk wisselt, zoals bij het aan- of uitzetten van Tailscale. De meting staat standaard uit (#537).

## 5.80 — 2026-11-15

- **Meetversie voor het haperende scrollen op Start.** Onder Instellingen staat tijdelijk een onderdeel Scrollmeting. Zet je de meting aan, dan houdt de app per seconde bij hoeveel beeldjes hij miste en wat hij op dat moment deed. Met Rapport delen stuur je de uitkomst als tekstbestand door. De meting staat standaard uit en verdwijnt weer zodra de oorzaak gevonden is (#537).

## 5.79 — 2026-11-15

- **Start scrolt soepel op een trage verbinding met de NAS.** Op hotelwifi via Tailscale haperde het scrollen op Start terwijl de app op de achtergrond titels en omslagen van NAS-boeken aanvulde. Elk aangevuld boek liet het hele startscherm opnieuw laden en tekenen. Nu wordt alleen dat ene boek in de rij bijgewerkt, en het omzetten van omslagen gebeurt buiten het scherm. Ontdek houdt zijn boeken; Strips en Audioboeken komen na een korte pauze weer op volgorde (#537).
- **Geen volledige downloads meer bij een haperende verbinding.** Liep het ophalen van een stukje EPUB of strip af, dan haalde de app het hele boek op om er een omslag uit te halen. Nu probeert hij het later opnieuw (#537).

## 5.78 — 2026-11-15

- **Start scrolt weer soepel op iPad.** Sinds de boekrijen een kaart kregen haperde het scrollen op Start op een iPad. De schaduw van de kaart wordt nu alleen om de kaart getekend, niet om elke omslag erin. Zo ziet het er hetzelfde uit maar kost het veel minder rekenwerk (#536).
- **Boekrijen op iPhone weer zonder kaart.** Op iPhone maakte de kaart de rijen te smal. Daar staan ze weer open op de achtergrond tot de schermrand; op iPad blijft de kaart (#535).
- **AI-knop blijft opvallen.** De gouden AI-knop in de zoekbalk blijft zacht ademen, en zo nu en dan glijdt er een glans overheen. Met Beweging beperken staat de gloed stil.

## 5.77 — 2026-11-15

- **Omdat je … leest staat bovenaan.** De rij met voorstellen staat nu boven Recent toegevoegd, en de keuze van de vorige keer verschijnt meteen bij het openen van Start. Daardoor duwt de rij de lijst niet meer weg als de voorstellen binnenkomen. Alleen bij de eerste start na deze update, of als je AI-zoeken voor het eerst aanzet, schuift de rij er nog één keer tussen (#532).
- **Boekrijen als kaart.** De rijen op Start (Omdat je … leest, Recent toegevoegd, Strips, Audioboeken, Ontdek) staan op een eigen kaart die loskomt van de achtergrond, ook in donkere modus. "Grim Reader" staat vet in de kop (#533).
- **AI-knop in de zoekbalk.** Typ je een zin met AI-zoeken aan, dan licht de AI-knop in goud op. Tikken op de knop doet hetzelfde als Enter. Met Beweging beperken vervaagt de knop alleen in beeld, zonder gloed (#534).

## 5.76 — 2026-11-13

- **Uitgelezen boeken uit Lees verder.** Een boek dat je uitlas bleef onder Lees verder staan, omdat Grimmory het op 100% nog op Bezig houdt. Sluit je een uitgelezen boek, dan zet de app het nu op Gelezen, en boeken die de server nog op Bezig had worden bij het laden opgeruimd. Luister verder doet hetzelfde en kijkt bij een luisterboek naar je luistervoortgang (#530).
- **Crash bij openen van een boek opgelost.** Sommige EPUB's, zoals Het huis vol van Anita Terpstra, lieten de app bij openen vastlopen door een onmogelijk paginatotaal. Zo'n meting telt nu niet meer mee en een al opgeslagen foute meting wordt opgeruimd (#529).
- **Samenvattingen opschonen.** Onder Bibliotheekbeheer › Opschonen en samenvoegen staat een nieuwe taak die Word-opmaak en HTML-rommel uit samenvattingen haalt en er platte tekst met alinea's van maakt. Je ziet eerst voorbeelden van voor en na; pas na bevestigen wordt er geschreven. Alleen voor de WebDAV-catalogus (#501).
- **Toetsenbord sluit bij scrollen op Start.** Na typen in de zoekbalk bleef het toetsenbord staan als je de lijst opschoof; nu verdwijnt het (#528).

## 5.75 — 2026-11-13

- **Schrijver herkend in je zoekzin.** "Engelse boeken van Terry Pratchett" toonde "Terry Pratchett" als losse zoekterm, en "engelse boeken van asimov" kreeg er ongevraagd Science Fiction bij. Een schrijver uit je bibliotheek wordt nu een filter met een eigen chip ("door Isaac Asimov"). Ook alleen de achternaam na van of by werkt, als die maar bij één schrijver past. Een onderwerp of leesstatus die je zelf noemt blijft staan: "short stories by asimov" houdt Korte verhalen. Lijkt op je vraag zoekt niet meer op de naam van een schrijver, want daar kwamen willekeurige boeken uit (#527).
- **Onderweg blijven de NAS-boeken weg.** Was de NAS niet bereikbaar, bijvoorbeeld op hotelwifi, dan stond de hele NAS-bibliotheek toch weer in beeld zodra de app de verbinding opnieuw controleerde, ook direct na het openen van de app. Tijdens zo'n controle blijven ze nu verborgen (#526).
- **Instellingen › AI laat zien wat op dit toestel werkt.** Per AI-functie zie je of hij werkt, en zo niet, waarom: het toestel ondersteunt geen Apple Intelligence, die staat uit, is nog aan het laden, vraagt een nieuwere iOS, of het eigen model wordt nog gedownload. Op een iPhone zonder Apple Intelligence was voorheen niet te zien waarom de AI-knop in de zoekbalk ontbrak (#525).

## 5.74 — 2026-11-12

- **Zoeken met een zin verzint geen onderwerpen meer.** "Any books from Jan Terlouw" werd Roman · Misdaadroman · "jan terlouw", waardoor zijn jeugdboeken wegvielen. Vraag je alleen om een schrijver, titel of reeks, dan blijven alleen onderwerpen staan die je zelf noemt. "The Discworld series please" zoekt de reeks zonder Fantasy erbij; "fantasy uit de Discworld reeks" houdt Fantasy wel (#521).
- **Taal alleen als je hem noemt.** "Boeken van Thea Beckman" kreeg ongevraagd het filter Nederlands, en "Duitse detectives voor op vakantie" werd Nederlands in plaats van Duits. Een taalfilter komt er nu alleen als de zin een taal noemt, en dan die taal. Een taalwoord in een naam telt niet: "books by Nicci French" zoekt op Nicci French, niet op Franse boeken van Nicci (#523).
- **Naam valt niet meer weg.** "Detectives van Simenon" toonde alle detectives. De naam na van, door, by of from wordt nu de zoekterm, mits met hoofdletter geschreven; "biografieën van muzikanten" blijft een onderwerpvraag. Initialen, 't en apostroffen in namen en titels blijven staan ('t Hart, O'Brien, Witches' Brew) (#524).

## 5.73 — 2026-11-12

- **Lijkt op je vraag zoekt ook op onderwerp.** Typ je een zin als "Engelse thrillers die ik nog niet gelezen heb", dan toont de lijst de boeken met het onderwerp Thriller. Lijkt op je vraag vult die nu aan met Engelse, ongelezen boeken die op een thriller lijken maar dat onderwerp niet hebben, bijvoorbeeld met alleen Suspense of Crime. Boeken die al in de lijst staan, komen er niet nog eens in (#520).
- **Zoekbalk op Start wijst op Enter.** Typ je een zin met AI-zoeken aan, dan staat in de zoekbalk "↵ AI": pas na Enter maakt Apple Intelligence er filters van. Wis je het veld en typ je dezelfde zin opnieuw, dan staat de aanwijzing er weer (#519).

## 5.72 — 2026-11-12

- **Lijkt op je vraag houdt zich aan je filters.** Typ je op Start een zin als "Engelse thrillers die ik nog niet gelezen heb", dan toont de sectie Lijkt op je vraag nu alleen boeken binnen dezelfde taal, onderwerpen en leesstatus als de kaart Boeken bij je vraag. Zolang de zin nog begrepen wordt, verschijnen er geen treffers die daarna weer wegspringen (#519).

## 5.71 — 2026-11-11

- **Knop Lezen heet in het Engels Read.** Op het boekscherm stond in het Engels "Reading"; dat is nu "Read". De kop boven de kolommeninstelling in Instellingen › Lezen en luisteren heet voortaan Leesweergave (#518).

## 5.69 — 2026-11-09

- **Omdat je … leest.** Met AI-zoeken aan staat op Start een rij met boeken die lijken op het boek dat je nu leest, onder Recent toegevoegd. Boeken die je al begon of uitlas staan er niet in, en ook geen delen uit dezelfde serie. Heeft het bovenste boek uit Lees verder geen vergelijkbare boeken, dan kijkt de rij naar het volgende (#517).

## 5.68 — 2026-11-08

- **Vraag Siri hoe ver je bent.** Zeg "Hoe ver ben ik in Grim Reader" of "Hoe ver ben ik met De Kameleon in Grim Reader" en Siri noemt het percentage en, als je het boek al een tijdje leest, hoe lang je nog bezig bent. De app hoeft daarvoor niet open (#505).
- **Boeken in Spotlight.** Vanaf iOS 18 vind je je boeken via de zoekfunctie van iOS, ook die op de server en op WebDAV. Een tik opent het boek. Een bron die even niet bereikbaar is, blijft gewoon vindbaar (#505).
- **Luisterboek bedienen met Siri.** "Speel mijn luisterboek verder", "Pauzeer mijn luisterboek", "Zet een slaaptimer van 20 minuten" (of tot het einde van het hoofdstuk) en "Volgend hoofdstuk" werken zonder de app te openen, ook op het vergrendelscherm. Via Instellingen › Actieknop › Opdracht kun je ze ook aan de Actieknop hangen (#505).
- **Lees voor met Siri.** "Lees voor in Grim Reader" opent het boek dat je leest en begint meteen voor te lezen vanaf je leesplek (alleen EPUB) (#505).
- **Lijkt op dit boek houdt boeken van andere schrijvers.** Een boek met dezelfde titel van een andere schrijver werd als kopie weggelaten; dat gebeurt nu alleen nog bij dezelfde schrijver (#516).

## 5.67 — 2026-11-07

- **Zoeken in gewone taal.** Met AI-zoeken aan en Apple Intelligence beschikbaar kun je in Zoeken een zin typen als "Engelse thrillers die ik nog niet gelezen heb". Na Enter maakt Apple Intelligence daar filters van: taal, onderwerp, leesstatus en eventueel een schrijver of titel. Die staan als knoppen boven de lijst; tik er een weg om dat filter los te laten, of kies "Zoek letterlijk" om gewoon op de zin te zoeken. Op het homescherm verschijnt na Enter een kaart "Boeken bij je vraag" die naar dezelfde lijst leidt. Een losse naam of titel zoekt zoals altijd (#514).
- **Lijkt op dit boek: hooguit zes boeken.** De vergelijkbare boeken staan nu in één kolom onderaan de boekpagina (#511).

## 5.66 — 2026-11-07

- **Grim Reader met Siri en Opdrachten.** Zeg "Ga verder met lezen in Grim Reader" en je boek gaat open op je leesplek. Met "Open een boek in Grim Reader" kies je een boek uit je bibliotheek. In de Opdrachten-app vind je ook "Zoek boeken": kies een taal, onderwerp en leesstatus en je krijgt de boeken die passen, bijvoorbeeld Engelse boeken die je nog niet gelezen hebt. Staat er nog een boek open, dan gaat dat eerst dicht, met je leesplek bewaard. Werkt in het Nederlands, Engels en Duits (#513).
- **Lees verder slaat luisterboeken niet meer over.** Luister je veel, dan bleef de rij Lees verder op de startpagina soms leeg terwijl je wel een boek aan het lezen was (#513).
- **Lijkt op dit boek als raster.** De vergelijkbare boeken op de boekpagina staan nu in kolommen, net als in de boekenlijsten, in plaats van in een rij die half uit beeld scrolde (#511).

## 5.65 — 2026-11-07

- **Lijkt op dit boek.** Met AI-zoeken aan staat op de boekpagina een rij boeken die inhoudelijk op dit boek lijken. Het boek zelf, de andere delen van de serie en kopieën op een andere bron staan er niet in; boeken in andere talen wel. Er is geen apart zoekmodel voor nodig, en zonder treffers blijft de rij weg (#511).
- **De boekenlijst houdt zijn plek.** Na het openen of bewerken van een boek sprong de lijst terug naar boven. Nu blijf je staan waar je was, ook als een boek op de server is aangepast of als je iets via het contextmenu deed (#510).

## 5.64 — 2026-11-07

- **Waar was ik? binnen een halve minuut, en waar je echt was.** Apple Intelligence leest nu de laatste pagina's voor je leesplek en zegt in een paar korte zinnen waar je bent, wat er net gebeurde en bij welke zin je stopte. Dat duurt meestal 10 tot 20 seconden in plaats van een paar minuten. De samenvatting per hoofdstuk komt daarna op de achtergrond binnen; breek je die af, dan blijft Waar was ik? staan en maak je de hoofdstukken later alsnog. In een bundel losse verhalen gaat het over het verhaal dat je leest (#489).
- **Zoeken: een boek onder "Lijkt op je vraag" aantikken werkt.** Op de iPad verdween het aangetikte boek uit de lijst en schoof de rest op. Nu opent het boek in het paneel rechts, net als bij de gewone treffers (#509).
- **Het vinkje voor voorbereide boeken blijft staan.** Terug in de app liep de app eerst al je boeken na en stond de balk zolang vol. Nu kijkt hij alleen boeken na die veranderd zijn; de balk komt alleen terug bij nieuwe boeken (#507).

## 5.63 — 2026-11-07

- **Gewoon zoeken en zoeken op betekenis in één.** Met AI-zoeken aan zoekt het zoekveld op het homescherm en in Zoeken nu allebei. Bovenaan staan de treffers op titel, schrijver en serie, zoals altijd. Daaronder staat "Lijkt op je vraag" met boeken die inhoudelijk passen, zonder de boeken die er al boven staan. Zijn er veel gewone treffers, dan zie je de eerste pagina en een regel "Alle N treffers" naar de volledige lijst. De treffers op betekenis komen uit je geïmporteerde en WebDAV-boeken (#509).
- **Betere treffers op betekenis.** Onderwerpen tellen nu mee, afkortingen als "sf" en "ya" worden voluit begrepen, en zwakke treffers vallen weg. Je boeken worden na de update één keer opnieuw voorbereid; het model wordt niet opnieuw gedownload (#508).
- **Vinkje als alles voorbereid is.** In Instellingen → AI staat een vinkje in plaats van een volle voortgangsbalk zodra al je boeken klaar zijn voor zoeken op betekenis (#507).

## 5.62 — 2026-11-07

- **Zoeken op betekenis.** Onder Instellingen → AI zet je AI-zoeken aan. De app downloadt dan eenmalig een klein zoekmodel (66 MB) en bereidt je boeken voor; de voortgang staat erbij. Daarna zoek je in de serverlijst met "Op betekenis" naast titel en schrijver: je beschrijft waar een boek over gaat en krijgt de boeken die er inhoudelijk het meest op lijken. Alles gebeurt op het toestel. Met Verwijderen haal je het model weer weg (#498).
- **Waar was ik? leest van nieuw naar oud.** De samenvatting zet het nieuwste hoofdstuk nu overal bovenaan. Een klare samenvatting klap je in met de knop naast de kop; Waar was ik? opent hem weer zonder dat de app opnieuw moet rekenen (#489).

## 5.61 — 2026-11-06

- **Waar was ik?** Ligt een boek een tijdje stil, dan vat Apple Intelligence in het boekdetail samen wat je tot nu toe las: het vorige hoofdstuk en het lopende tot je leesplek, met de eerdere hoofdstukken inklapbaar eronder. De laatste paar pagina's voor je leesplek slaat de samenvatting over, en wat daarna komt staat er nooit in. Alles gebeurt op het toestel; afgeronde hoofdstukken worden bewaard, dus een tweede keer gaat veel sneller. Alleen voor EPUB, en alleen op toestellen met Apple Intelligence (#489).
- **Leesplek van de server in de juiste eenheid.** Een leesplek die van Grimmory werd overgenomen, stond op het toestel in procenten in plaats van als fractie. De voortgang van luisterboeken in de lijst klopt nu ook voor wat je op dit toestel beluisterde (#489).
- **Versleutelde lettertypen in EPUB's.** Boeken met lettertypen die volgens IDPF of Adobe zijn versluierd, tonen nu het bedoelde lettertype in plaats van een vervangend (#484).

## 5.60 — 2026-11-06

- **Ogg Vorbis-luisterboeken.** Luisterboeken in `.ogg` en `.oga` spelen nu af. De app zet ze, net als Opus, om naar M4A, zodat duur, hervatten en hoofdstukken kloppen. Bij boeken in meerdere delen schuiven de deelmarkers mee met de echte begintijden (#503).
- **Noten en bijlagen buiten de leesvolgorde zijn bereikbaar.** Sommige EPUB's zetten eindnoten of aanhangsels buiten de gewone volgorde (`linear="no"`). Een link ernaartoe opent nu een apart venster in je eigen thema en lettergrootte; je leesplek blijft staan. Ook in de inhoudsopgave staan ze weer (#476).
- **Leesplek van de server klopt bij zulke boeken.** Een leesplek die van Grimmory of een andere app komt, landde in een boek met zulke noten soms een hoofdstuk te ver. Dat is opgelost (#504).
- **Een geïmporteerd Opus-bestand opent in de speler.** Het opende eerder als PDF en gaf "Can't open PDF" (#502).

## 5.59 — 2026-11-06

- **Status en waardering voor je eigen boeken.** Geïmporteerde en WebDAV-boeken krijgen een leesstatus (niet begonnen, bezig, uitgelezen, afgebroken) en een waardering van 1 tot 5 sterren. De status volgt je voortgang tot je hem zelf kiest; met Automatisch laat je dat weer los. Na het sluiten van een uitgelezen boek vraagt de app één keer wat je ervan vond. In de bibliotheek filter je op status en waardering en sorteer je op Mijn waardering. Alles blijft op dit toestel (#490).
- **Opus-luisterboeken kloppen tot op de seconde.** iOS gaf bij Opus een te lange duur op en spoelde op een schatting, waardoor hervatten, bladwijzers en hoofdstukken tot 13 seconden naast konden zitten. De app zet Opus nu zonder kwaliteitsverlies om naar M4A; de duur en hoofdstukken komen uit het bestand zelf. Een extern Opus-bestand wordt daarvoor eerst gedownload in plaats van gestreamd (#487).
- **PDF vult het hele scherm.** Op de iPad zijn de randen boven en onder weg en staat de pagina niet meer te hoog (#492).
- **Dichte bediening is echt dicht.** In de PDF- en striplezer verdwijnen ook de sluitknop, de teller en de menuknop als je de bediening verbergt (#493).

## 5.58 — 2026-11-04

- **PDF's met een wachtwoord.** Een beveiligde PDF vraagt nu om het wachtwoord in plaats van niet te openen. Desgewenst onthoudt de app het; verwijder je het boek, dan gaat het onthouden wachtwoord mee (#478).
- **Duidelijke melding bij DRM en onleesbare bestanden.** Een EPUB of PDF met DRM-beveiliging, of een bestand dat niet te lezen is, geeft nu een begrijpelijke melding in plaats van een lege lezer (#479).
- **Hoofdstukken in eigen luisterboeken.** Een lokaal M4B- of MP3-bestand toont nu de hoofdstukken die in het bestand staan (#477).
- **Arabische en Hebreeuwse boeken bladeren van rechts naar links.** De EPUB-lezer volgt de leesrichting van het boek; vegen en de schuif draaien mee, en de leesplek blijft goed bewaard (#481).
- **Geen rode tekst meer in Gutenberg-boeken.** In sommige oudere EPUB's van Project Gutenberg werd bij een tik alle tekst rood. Die hoofdstukken worden nu goed ingelezen (#475).
- Onder de motorkap: de app is overgezet naar Swift 6 (#488).

## 5.57 — 2026-11-03

- **Geen kapotte omslagen meer bij Franse edities.** De BnF geeft voor elke editie een omslagadres, ook als er geen plaatje is. Bij het zoeken naar gegevens kijkt de app nu elke omslag na zodra die in beeld komt. Ontbreekt de afbeelding, dan zoekt de app op ISBN bij Google Books en Open Library. De gegevens blijven van de BnF; staat de omslag ergens anders vandaan, dan zie je dat. Bewaren wacht tot de gekozen omslag binnen is, en een omslag die je zelf hebt gekozen wordt niet overschreven (#153).
- **Leesliniaal beter zichtbaar.** De band van de leesliniaal heeft nu een rand en een lichte tint (#371).

- **Lettertype naar je eigen smaak.** Onder Weergave in de EPUB-lezer stel je nu ook de marge, de letterafstand en de woordafstand in. De uitlijning heeft drie standen: zoals het boek, uitgevuld of links uitgelijnd. Met Vettere tekst wordt de broodtekst zwaarder, koppen blijven zoals ze zijn. Je blijft op dezelfde passage als je iets verandert, en Herstel standaard zet alle leesinstellingen in één keer terug (#371).
- **Leesliniaal.** Zet in de EPUB-lezer de leesliniaal aan: een band van één tot drie regels blijft helder en de rest van de pagina wordt gedimd. Tik op een regel om de liniaal daarheen te zetten, of sleep hem aan de greep. Bladeren met vegen en tikken werkt gewoon door. Met VoiceOver verschuif je de liniaal per regel (#371).
- **Knoppen in het leesmenu reageren op hun hele vlak.** De knop Zoeken reageerde alleen op het pictogram; nu op de hele knop.
- **PDF-lezer.** Een waarschuwing bij het sluiten van een PDF tijdens het laden is opgelost (#472).

## 5.55 — 2026-11-02

- **Bladwijzers in alle lezers.** In de EPUB-, PDF- en striplezer zet of haal je met één tik op het lint naast het kruisje een bladwijzer op de huidige pagina. De luisterboekspeler heeft een knop Bladwijzer. Per boek is er een overzicht: tik om terug te springen, veeg om te verwijderen, en zet er desgewenst een notitie bij. Een EPUB-bladwijzer blijft kloppen als je de lettergrootte verandert (#374).
- **Markeringen met notitie.** Selecteer tekst in een EPUB of PDF en kies Markeer of Markeer met notitie. Tik op een markering om de notitie te lezen of de markering te verwijderen. Markeringen staan samen met de bladwijzers in het overzicht (#374).

## 5.54 — 2026-10-30

- **Werkt met elke Grimmory-gebruiker, ook zonder beheerdersrechten.** Wie geen beheerder was, kreeg op Grimmory 3.4 en 3.5 een serverfout bij het ophalen van de bibliotheken. De app gebruikt nu de vaste Grimmory-API in plaats van de verouderde app-API, die Grimmory binnenkort weghaalt. Oudere Grimmory-versies blijven werken via de oude route (#471).
- **Voortgang klopt meteen in de lijsten.** De voortgangsbalk onder een Grimmory-boek liep een bladzijde achter of bleef leeg. Voortgang gaat nu op dezelfde manier naar Grimmory als vanuit de webversie (#471).
- **Series met een komma in de naam.** Een serie als "Jan, Jans en de kinderen" gaf een fout bij het openen; die opent nu gewoon (#471).
- **Luisterboeken starten weer.** Een groot luisterboek van de server kon een time-out geven, ook als het hele bestand al binnen was. De speler krijgt het bestand nu in stukken door en begint meteen (#470).

## 5.53 — 2026-10-29

- **Grote sprongen met de schuif lopen niet meer vast.** Sprong je in een EPUB met de schuif onderin ver vooruit of terug, dan kon de lezer blijven heen en weer springen tussen twee hoofdstukken: het paginanummer knipperde en de pagina bleef leeg tot je de app opnieuw opende. De lezer volgt een eigen, verouderde hoofdstuklading nu niet meer als link (#469).

## 5.52 — 2026-10-29

- **De paginateller springt niet meer.** Bij een nieuw hoofdstuk kon het paginanummer in een EPUB ineens verspringen, bijvoorbeeld van 120 naar 146, omdat alleen het open hoofdstuk echt geteld was. De app telt nu op de achtergrond elk hoofdstuk en onthoudt dat per boek en per weergave. Zolang dat tellen loopt, zie je alleen de pagina binnen het hoofdstuk. Is alles geteld, dan zie je het paginanummer in het hele boek, en elke bladzijde gaat precies één verder (#468).
- **Tekst blijft leesbaar bij het thema Systeem.** Sommige boeken zetten hun tekst vast op zwart of wit, waardoor die in donkere of lichte modus onzichtbaar werd. Tekst met te weinig contrast wordt nu zwart of wit; leesbare kleuren van de uitgever blijven staan. De themakiezer heeft een zichtbaar label en de themanamen zijn vertaald.
- **Meerdere boeken tegelijk verwijderen.** Onder Op dit apparaat kun je nu boeken aanvinken en in één keer verwijderen, net als bij Schrijvers.

## 5.51 — 2026-10-27

- **Schrijvers verrijken op één plek.** Onder Bibliotheekbeheer heet "Schrijversgegevens aanvullen" nu "Schrijvers verrijken". Het scherm zet de drie stappen in volgorde onder elkaar: koppelen aan Wikidata, gegevens aanvullen en landen aanvullen. Koppelen en landen aanvullen stonden eerst onder Back-up en herstel, waar je ze niet zocht. Ze zijn nu ook te gebruiken als je alleen boeken op dit apparaat hebt (#466).
- **Back-up en herstel is opgeruimd.** Het scherm heeft nu dezelfde naam als in de lijst. Bovenaan staat het schrijven van de indexen naar de servers, daaronder het terugzetten (#466).

## 5.50 — 2026-10-27

- **Schrijvers koppelen aan Wikidata.** Bij de meeste schrijvers in een grote bibliotheek was geen land bekend, waardoor het landfilter weinig te kiezen had. Onder Bibliotheekbeheer → Back-up en herstel zoekt "Schrijvers koppelen aan Wikidata" in één ronde alle schrijvers zonder koppeling op naam op. Je ziet eerst wat er gevonden is, in drie bakken: zeker, twijfel (jij kiest de juiste persoon, met de omschrijving en levensjaren naast je eigen boektitels) en niet gevonden. Alleen wat je goedkeurt krijgt een Wikidata-ID en een land; bio en foto blijven zoals ze waren. Een voortgangsbalk toont hoe ver het zoeken is, en wie de app verlaat gaat later verder waar hij was, met de keuzes die hij al maakte (#465).
- **Schrijversgegevens aanvullen houdt bestaande gegevens vast.** Een schrijver met een profiel zonder bio of foto wordt nu ook aangevuld, en wat er al in dat profiel stond, blijft staan (#465).
- **Kaft zoeken vindt meer.** Online een kaft zoeken gaf vaak niets, omdat de hele zoektekst als titel naar de bronnen ging. Titel en schrijver worden nu apart gezocht, en wat je zelf typt wordt als vrije zoektekst gebruikt (#464).

## 5.49 — 2026-10-27

- **Je eigen foto blijft echt staan.** Koos je bij online zoeken een treffer met een levensbericht, dan kon een fotoadres zonder foto erachter je eigen foto alsnog vervangen; je zag dan een leeg vak. Het adres wordt nu eerst nagekeken (#463).
- **Foto zoeken toont alleen echte foto's.** "Online zoeken naar een foto" gaf vaak een rij lege silhouetten. Een adres zonder foto erachter telt nu niet meer mee, en de app zoekt dan verder bij Wikidata en Wikipedia (#463).

## 5.48 — 2026-10-26

- **Land kiezen bij een schrijver werkt.** Een gekozen land bleef niet staan: na terugkomen uit de landenlijst was het weer weg. Je kunt nu meer landen aanvinken en sluit de lijst met Gereed; bij Opslaan blijven ze bewaard (#462).
- **Je eigen foto blijft staan.** Vond online zoeken wel gegevens over een schrijver maar geen foto, dan verdween de foto die je zelf had gekozen. Die wordt nu alleen vervangen als er online echt een foto is (#463).
- **Landen in elke taal.** Een profiel dat in het Duits of Engels was opgeslagen, krijgt na een wijziging in het Nederlands geen dubbele landnamen meer. Historische staten zoals Pruisen hebben nu ook een Duitse naam. Eerdere staatsvormen van Sudan, Malta en Irak horen voortaan bij dat land, met vlag, in plaats van onder Onbekend (#461).
- **Landen aanvullen ververst de lijst.** Na "Landen bij schrijvers aanvullen" toont het landfilter meteen de nieuwe landen. Een profiel dat je intussen zelf had aangepast, wordt niet overschreven (#461).

## 5.47 — 2026-10-26

- **Schrijvers filteren op land.** Bij Schrijvers staat naast Sorteren een wereldbol. Kies een land en je ziet alleen de schrijvers die daarvandaan komen. De lijst toont alleen landen die echt in je bibliotheek voorkomen, met vlag en aantal; schrijvers zonder bekend land staan onder Onbekend. Tik op het land boven de lijst om het filter weer weg te halen (#461).
- **Strips in CBR-formaat krijgen een omslag.** Een CBR-strip van een WebDAV-server bleef zonder omslag. Bestaande strips worden bij de volgende scan opnieuw bekeken (#437).

## 5.46 — 2026-10-26

- **Landen bij schrijvers.** Het profiel van een schrijver toont elk land met vlag en naam in de taal van de app; wie meer nationaliteiten heeft, krijgt ze allemaal. Een land dat niet meer bestaat, zoals Pruisen, staat er zonder vlag bij. Bij het bewerken kies je landen uit een doorzoekbare lijst in plaats van ze in te typen, zodat "Duitsland" en "Germany" voortaan hetzelfde land zijn. Onder Onderhoud vult "Landen bij schrijvers aanvullen" de bestaande profielen in één keer aan (#461).
- **Schrijvers scrollen soepel.** In een grote bibliotheek met duizenden schrijvers haperde de lijst bij het scrollen. Die wordt nu één keer opgebouwd en loopt daarna vlot door (#460).
- **Beoordeel Grim Reader.** In Instellingen staat een rij om de app te beoordelen. Heb je een tijdje gelezen, dan vraagt de app na het sluiten van een boek hooguit één keer per versie om een beoordeling (#411).
- **Strip alleen van je toestel verwijderen.** Bij een van WebDAV gedownloade strip staat onder Meer nu ook "Verwijderen van dit toestel", net als bij boeken (#459).
- **EPUB op de iPhone Duo.** De tekst loopt niet langer onder de balk aan de zijkant door (#457).

## 5.45 — 2026-10-24

- **Zonder server meteen aan de slag.** Heb je nog geen server ingesteld en geen boeken, dan meldt Boeken niet langer "Kan niet laden — Geen serveradres ingesteld". De app werkt dan gewoon met de bibliotheek op je toestel (#455).
- **Wegwijzer als er nog niets is.** Boeken en Start tonen zolang er geen enkele bron is drie wegen naar binnen: boeken toevoegen, een server toevoegen (WebDAV, OPDS of Grimmory) of eerst de demo proberen. Op iPad wijst het keuzemenu van Server toevoegen naar de knop zelf (#455).

## 5.44 — 2026-10-24

- **Het menu van strips en PDF's glijdt zacht.** Het leesmenu opent en sluit in strips en PDF's nu met dezelfde rustige beweging als in EPUB-boeken, in plaats van snel weg te schieten. Tik je op de paginateller onderin, dan glijdt het menu ook omhoog in plaats van in één keer te verschijnen.

## 5.43 — 2026-10-24

- **Strips en PDF's openen zonder menu.** Net als bij EPUB-boeken zie je bij het openen meteen de pagina; tik om het leesmenu te tonen. Sluit het menu, met een tik of vanzelf na vier seconden, dan glijdt het nu naar beneden weg in plaats van in één keer te verdwijnen. Dat geldt in alle drie de lezers.

## 5.42 — 2026-10-24

- **Het leesmenu gaat vanzelf weg.** In boeken, PDF's en strips verdwijnt het menu onderin na vier seconden als je het niet aanraakt; je hoeft niet meer ergens anders te tikken. Het blijft staan zolang er een paneel, de inhoudsopgave of het paginaraster open is, je vinger op het menu ligt of VoiceOver aanstaat.
- **Afspelen opent de luisterspeler.** Start of hervat je een luisterboek op Start, in de bibliotheek of bij Luisterboeken, dan opent meteen het scherm Luisteren (#452).
- **Beter op de iPhone Duo.** Halfopen toont de app dezelfde schermen als plat open, in plaats van alles in de bovenste helft te proppen (#447, #453). Opengevouwen houd je de vijf vertrouwde tabbladen in plaats van acht piepkleine (#454). Het detailpaneel van Series en de paneelgrens op Start vallen netjes op de vouw (#443, #451), en Strips heeft een eigen icoon zodat je het niet meer met Series verwart.
- **Vertaald.** De tekst bij een lege Favorieten-lijst en de labels bij schrijversinformatie staan nu ook in het Engels (#449).

## 5.41 — 2026-10-22

- **Netjes verdeeld op de iPhone Duo.** Op de opengevouwen Duo valt de grens tussen de lijst en het detailpaneel nu precies op de vouw: op Start, Favorieten, Op dit apparaat, Bibliotheek, Strips en Luisterboeken. Ook de twee kolommen van een boek verdelen zich om de vouw. Op iPad blijft alles zoals het was (#443).
- **Twee kolommen lezen op iPad en Duo.** EPUB-boeken staan op iPad en de open Duo voortaan standaard in twee kolommen als het scherm liggend is. Staand blijft het één kolom, en op een gewone iPhone verandert er niets. Heb je de instelling zelf uitgezet, dan blijft hij uit (#444).
- **Geen crash meer bij Series op de Duo.** Een tik op Series in de zijrail van de opengevouwen Duo liet de app afsluiten. Dat is verholpen (#445).

## 5.40 — 2026-10-22

- **De app merkt sneller dat je NAS weg is of terug.** Wissel je van wifi, of gaat je NAS uit of weer aan terwijl je toestel op hetzelfde netwerk blijft, dan meet de app dat nu opnieuw. Zolang de app open is, kijkt hij elke drie minuten of je servers bereikbaar zijn (#349).
- **Je hoort waarom een boek niet is bijgewerkt.** Lukt het niet om een boek aan te passen bij het samenvoegen van uitgevers, het hernoemen of samenvoegen van schrijvers of bij Meerdere aanpassen, dan noemt de melding het boek en de reden, ook voor boeken op je toestel. Die boeken blijven onder de oude naam staan, en de rest wordt gewoon bijgewerkt (#350, #442).

## 5.39 — 2026-10-21

- **Verwijderen zoals je verwacht.** In het Meer-menu van een boek staat nu "Verwijderen van dit toestel" voor elk boek dat je op je toestel hebt, met een waarschuwing als het je eigen import is (dan is dit het enige exemplaar). Bij een boek van WebDAV kun je daarnaast kiezen voor "Verwijderen van toestel en server".
- **Meerdere schrijvers in één keer.** In Meerdere aanpassen kies je nu net zoveel schrijvers als bij het bewerken van één boek. De taal wordt nu ook in strips (CBZ) weggeschreven (#441).
- **Series kloppen na bewerken.** Een bewerkte serie ververst meteen. Staat er geen deelnummer in het boek, dan blijft die kolom leeg in plaats van een volgnummer te tonen, en tijdens het verversen blijft de lijst gewoon staan.
- **Stevigere bibliotheek.** Een update van de bibliotheekindex die halverwege misgaat, maakt de index niet meer blijvend onbruikbaar (#440). Een zeldzame "database is bezet"-fout bij het openen is verholpen.
- **Strengere controle van ZIP-bestanden.** Een beschadigde EPUB of CBZ wordt herkend en netjes geweigerd in plaats van half uitgepakt (#439).

## 5.38 — 2026-10-16

- **CBR-strips op oudere iPhones.** Het omzetten van een CBR gebruikt nu hooguit een kwart van het werkgeheugen van eerst. Een archief dat toch meer vraagt, meldt de app als "te groot (onvoldoende geheugen)" in plaats van dat de app afsluit. Strips worden ook in de hele app één voor één omgezet, dus een strip die je via "Open in…" opent tijdens een bulkimport wacht netjes op zijn beurt (#438).
- **Betrouwbaarder uitpakken van RAR.** De RAR-lezer is bijgewerkt naar SwiftRAR 0.2.0, met een fix voor sommige oudere RAR4-archieven en zuiniger geheugengebruik bij PPMd-compressie.
- **Verscherpen is terug in beeld.** In het weergavepaneel van de striplezer viel de schakelaar Verscherpen onder de rand. Hij staat nu boven Leesrichting.

## 5.37 — 2026-10-13

- **Strips in CBR-formaat.** Een CBR (een strip in een RAR-archief) kun je nu importeren, vanaf WebDAV openen en uit een OPDS-catalogus downloaden. De app zet hem bij het binnenhalen eenmalig om naar een CBZ, met een voortgangsbalk "Strip voorbereiden", en daarna leest hij als elke andere strip. Dat werkt voor RAR4 en RAR5, ook voor "solid" archieven. Een CBR met een wachtwoord of in meerdere delen kan de app niet lezen; dat meldt hij dan netjes. De RAR-lezer is in Swift geschreven en draait helemaal op je toestel (#435).
- **Manga leest van rechts naar links.** Een strip die in ComicInfo.xml als manga staat aangemerkt, begint rechts en bladert naar links, en de paginaschuif draait mee. In het weergavepaneel kies je per boek zelf de leesrichting. Een pagina die als omslag is aangemerkt wordt de omslag, ook als hij niet vooraan staat, en een dubbele pagina blijft één plaat (#253).
- **Geen "te groot" meer bij gewone strips.** Sommige ZIP-programma's schrijven de maat van een bestand in een apart veld. Een strip van 7 MB heette daardoor 4 GB groot en werd geweigerd. De app leest nu de echte maat (#436).

## 5.36 — 2026-10-12

- **Het leesmenu van de striplezer staat op zijn plek.** Het menu stond midden in het scherm en was altijd zwart. Het staat nu onderaan en volgt licht of donker van je toestel, net als bij PDF en EPUB. De knop Weergave heeft hetzelfde icoon als in de PDF-lezer.
- **Scherpere strips met weinig pixels.** Oude scans zijn soms maar 768 pixels breed, en dan werd kleine tekst in de ballonnen wazig. Zet in het paneel Leesweergave "Verscherpen" aan: de app vergroot zo'n pagina dan zelf tot schermmaat en maakt lijnen en letters strakker. Strips met genoeg pixels blijven zoals ze zijn. De schakelaar staat standaard uit.
- **Statusbalk in de PDF-lezer.** De klok en de batterij bovenin verdwijnen als je het leesmenu sluit, net als in de striplezer.

## 5.35 — 2026-10-12

- **Eén leesmenu in alle lezers.** De PDF-lezer en de striplezer hebben nu hetzelfde zwevende leesmenu als de EPUB-lezer, met de pagina en hoe ver je bent bovenin. De PDF-lezer heeft geen balk bovenin meer, en de striplezer krijgt een paginaoverzicht met miniaturen.
- **Sluiten werkt overal hetzelfde.** Zoeken, Vertalen, een voetnoot, het paginaoverzicht en de PDF-inhoud sluit je met een kruisje rechtsboven. De inhoudsopgave en de panelen van het leesmenu kun je ook omlaag vegen. Het zoekveld heeft zelf een wisknop, dus de losse Wis-knop is weg.
- **Grotere knoppen bij voorlezen.** Afspelen en pauzeren zit in een grote ronde knop in het midden, met terug en vooruit ernaast en een eigen stopknop eronder. Dat geldt ook voor de ingesproken audio van een boek.

## 5.34 — 2026-10-12

- **De voorleesstem die je kiest, hoor je ook.** Koos je tijdens een pauze een andere stem of snelheid, dan las de app na het hervatten nog zo'n tien zinnen voor in de oude stem. De nieuwe keuze geldt nu meteen vanaf de eerste zin. En "Automatisch" kiest nu echt de beste stem op je toestel: een verbeterde of premium stem gaat voor, ook als die uit een andere regio komt, zoals een Vlaamse stem voor een Nederlands boek. Alleen bij gelijke kwaliteit gaat je eigen regio voor (#434).
- **Voetnoten in een venster.** Een tik op een voetnootverwijzing in een EPUB toont de noot in een venster boven de pagina. Je blijft waar je was, in plaats van naar het eind van het boek te springen (#433).
- **Het leesmenu nog eenvoudiger.** Vertalen heeft een eigen knop in de balk en het Meer-paneel is weg. In het voorleespaneel staan snelheid en stem meteen onder Start voorlezen. "Terug naar de link" verschijnt alleen nadat je een link in het boek hebt gevolgd.

## 5.33 — 2026-10-12

- **Een rustiger leesmenu in EPUB-boeken.** De brede balk onderin is vervangen door een compacte, zwevende balk. Bovenin staan het hoofdstuk, de pagina en hoe ver je bent. Daaronder vijf knoppen: Inhoud, Zoeken, Voorlezen, Weergave en Meer. Voorlezen, Weergave en Meer openen elk een eigen paneel boven de balk, en er staat er altijd maar één open. Vertalen en "Terug naar de link" staan nu onder Meer. De boektitel staat niet meer dubbel in beeld, en alle knoppen zijn groter en makkelijker te raken. Een tik naast de inhoudsopgave sluit die nu ook (#432).
- **Kies zelf de voorleesstem.** In het voorleesmenu staat onder Snelheid nu Stem. Je kiest Automatisch of een van de stemmen op je toestel in de taal van het boek, ook uit een andere regio. De keuze geldt per taal. Verwijder je die stem later, dan kiest de app weer zelf. Grapstemmen zoals Zarvox vallen weg (#430).
- **De omslag blijft na het downloaden van een PDF.** Bij een PDF van Internet Archive is de eerste pagina vaak de kale band. De app gebruikt nu de omslag uit de catalogus, en alleen als die er niet is de eerste pagina (#431).

## 5.32 — 2026-10-11

- **Boeken uit Open Library.** Een boek uit de catalogus van Open Library opende niets: er stond geen download. De app kijkt nu ook bij archive.org, waar Open Library het aanbod heeft staan. Een vrij boek is daar vaak als PDF te downloaden. Kan dat niet, dan zegt het boekscherm hoe het wel kan: "alleen online te lezen", met een knop die het boek in de browser opent, of "alleen te leen bij Internet Archive". Lenen kan de app niet (#421).
- **Voorlezen met de beste stem op je toestel.** Heb je in de iOS-instellingen een verbeterde of premium stem gedownload, dan leest de app daarmee voor in plaats van met de compacte standaardstem. Een stem uit je eigen regio gaat voor; een persoonlijke stem kiest de app nooit vanzelf (#430).

## 5.31 — 2026-10-09

- **Grim Reader in het Duits.** Staat je iPhone of iPad op Duits, of kies je Duits voor Grim Reader in de iOS-instellingen, dan spreekt de hele app Duits, ook in het toestemmingsvenster voor het lokale netwerk (#427).
- **"Mijn indeling" heet nu "Mijn lijsten".** De kop boven Favorieten, Collecties en Planken zegt nu wat eronder staat. In het Engels: "My lists".
- **Bewaren en annuleren als ✓ en ✕.** In de bewerkschermen van boeken, servers, catalogi en uitgeverijen staan de knoppen nu als symbool, zoals iOS dat zelf doet. Bij een lange vertaling verdween "Bewaar" anders achter een menuknop.
- **Een bibliotheek, plank of boek zonder naam staat in jouw taal.** "Naamloze bibliotheek", "Naamloze plank" en "Zonder titel" bleven in elke taal Nederlands (#428).

## 5.30 — 2026-10-09

- **Leesoverzicht.** Onder Instellingen zie je nu hoeveel je leest en luistert: je leestijd per dag of per maand, op welke dagen en momenten je leest, welke schrijvers, thema's en formaten de meeste tijd krijgen, en hoeveel dagen op rij je hebt gelezen. Bij de boeken die je nu leest staat hoe lang je nog bezig bent, op je eigen tempo. Alleen echte leestijd telt: lag het boek langer dan vijf minuten stil, dan loopt de klok niet door. De leestijd blijft op je apparaat en is in het overzicht te wissen. Het overzicht vult zich vanaf deze versie (#425).
- **Een luisterboekdeel met een heel lange titel wordt weer opgeslagen.** Een deeltitel vol emoji of letters met gestapelde accenten maakte de bestandsnaam te lang, en dan kwam dat deel nooit binnen.

## 5.29 — 2026-10-08

- **Luisterboeken uit een catalogus komen binnen.** Een luisterboek in een OPDS-catalogus kon de app niet downloaden. Dat gaat nu wel, of het nu één bestand is (MP3, M4B, M4A of AAC) of een boek in delen. Een boek in delen komt deel voor deel binnen, en na een onderbreking gaat "Verder downloaden" door bij het eerste deel dat ontbreekt. In de speler staan alle delen met hun eigen titel, of anders als "Deel 3". Een luisterboek met DRM (LCP) kan niet, en dat meldt het boekscherm (#416, #419).
- **Sorteren en filteren zoals de catalogus het aanbiedt.** Biedt een catalogus eigen keuzes aan, zoals "Nieuwste", "Populair" of een taal, dan staan die boven de lijst, met het aantal boeken erbij. Je ziet welke keuze actief is. In Modern zijn het knoppen, in Klassiek menu's. Komga, Kavita, Calibre-Web en Project Gutenberg doen dit (#417).
- **Een boek dat te koop is, wordt niet meer als download aangeboden.** Bood een catalogus een boek alleen aan om te kopen, te lenen of via een abonnement, of alleen als voorproefje, dan probeerde de app het toch als heel boek te downloaden. Het boekscherm meldt nu hoe het boek wordt aangeboden (#415).

## 5.28 — 2026-10-07

- **Strips lees je ook doorlopend van boven naar beneden.** Tik in de striplezer op de pagina en kies rechtsboven bij de leesweergave "Doorlopend verticaal" of, voor webtoons in lange stroken, "Doorlopend zonder ruimte". Alle pagina's staan dan op volle breedte onder elkaar en je scrolt er doorheen. Lange stroken blijven scherp, en ook een sprong met de paginaschuif naar het eind van een dikke strip gaat meteen. Je keuze geldt voor al je strips (#410).
- **Je leesvoortgang komt alsnog bij Grimmory aan na een onderbreking.** Las je zonder verbinding, of viel de verbinding weg, dan bleef de plek waar je was soms alleen op je toestel staan. De app stuurt die nu vanzelf na zodra de server weer bereikbaar is, en altijd naar de server waar het boek vandaan komt (#413).

## 5.27 — 2026-10-06

- **Een boek zonder download opent niet langer de lijst van de schrijver.** Bij Project Gutenberg brachten sommige luisterboeken je na een tik terug naar een cataloguslijst met boeken van dezelfde schrijver. Zo'n boek opent nu gewoon het boekscherm (#412).
- **Omslagen van een catalogus met inloggen blijven in beeld.** Bij onder meer Calibre met een account kwam elke omslag opnieuw van de server zodra je terugscrolde. De app onthoudt ze nu zolang ze open is, zonder iets op je toestel op te slaan (#414).

## 5.26 — 2026-10-05

- **Een boek uit een oudere catalogus opent zonder crash, in dezelfde indeling.** Een boek uit een OPDS 1-catalogus zoals Project Gutenberg kon de app de eerste keer laten crashen, en daarna stond het scherm in één kolom zonder beschrijving, schrijver en boekinformatie. Het scherm ziet er nu hetzelfde uit als bij OPDS 2: een beschrijving zonder herhaalde gegevens, de verschijningsdatum erbij, en "Text" niet meer als onderwerp (#407).

## 5.25 — 2026-10-05

- **Je leespositie komt goed aan bij Grimmory.** De app stuurde de plek in een EPUB in een eigen formaat naar de server. De webreader van Grimmory toonde dan een lege pagina, en andere apps konden niet verder lezen waar jij gebleven was. De positie gaat nu mee als standaard EPUB-verwijzing (#408).
- **Ook in oudere catalogi zijn schrijver en onderwerpen aan te tikken.** Catalogi zoals Project Gutenberg, die nog OPDS 1 gebruiken, openen nu ook met een tik de lijst van dezelfde schrijver of hetzelfde onderwerp (#407).
- **Ontbrekende Engelse vertalingen aangevuld.** Onder meer "Alle bibliotheekbronnen", "Hulp en info" en "Zonder titel" stonden in het Engels nog in het Nederlands (#409).

## 5.24 — 2026-10-05

- **Schrijver, onderwerpen en serie van een catalogusboek zijn aan te tikken.** Geeft een OPDS-catalogus bij een boek een verwijzing naar de schrijver, een onderwerp of de serie, dan opent een tik daarop de lijst met die boeken in dezelfde catalogus. Het boekscherm heeft nu ook een kaart met de schrijver en, als het boek bij een serie hoort, een seriekaart met het deelnummer. Zonder verwijzing blijven het gewone labels (#407).

## 5.23 — 2026-10-05

- **Voorlezen gebeurt in de taal van het boek.** Een Engels boek uit een catalogus, van een netwerkmap of uit een import werd voorgelezen met de stem van je toestel in plaats van een Engelse stem. De app gebruikt nu de taal uit de catalogus of uit het boek zelf. Hetzelfde geldt voor de brontaal bij vertalen (#406).

## 5.22 — 2026-10-05

- **Een boek uit een catalogus ziet eruit als een boek uit je eigen bibliotheek.** Boeken uit OPDS-catalogi openen nu in hetzelfde boekscherm als boeken van je netwerkmap of je toestel: omslag, titel en schrijver bovenaan, en daarnaast kaarten met de beschrijving, de onderwerpen en de boekinformatie (formaat, uitgever, verschijningsdatum, taal, ISBN, medewerkers, rechten). Op een brede iPad staan die in twee kolommen, en het scherm volgt je sjabloon, Modern of Klassiek. Ontbreekt een gegeven, dan blijft de kaart weg in plaats van leeg te staan (#405).

## 5.21 — 2026-10-04

- **Een boek opent weer op de pagina waar je het sloot.** Op de iPad ging de lezer bij elke keer sluiten en weer openen één pagina terug. Dat is verholpen (#403).

## 5.20 — 2026-10-04

- **Een boek blijft op de pagina waar je was, ook als je pas later terugkomt.** Op de iPad stond de lezer na terugkeer in de app soms één pagina terug, en bij elke volgende keer weer één, tot aan het begin van het hoofdstuk. Dat is verholpen (#403).

## 5.19 — 2026-10-04

- **Catalogi zien eruit als de rest van de app.** In de Modern-weergave tonen OPDS-catalogi boeken nu als omslagen in een raster, met de schrijver eronder. Met de knop rechtsboven wissel je tussen raster en lijst, en de app onthoudt je keuze. Mappen staan als kaarten met de uitleg van de server erbij, en rijen zoals "Most popular" verschijnen als planken met **Bekijk alles**. Op iPad staan de mappen naast elkaar. Klassiek blijft zoals het was (#402).

## 5.18 — 2026-10-04

- **Bladeren in een strip blijft nu altijd op één hele pagina staan.** Na het vegen bleef de strip soms tussen twee pagina's hangen, met van elke pagina de helft in beeld. De echte oorzaak is gevonden en verholpen, op iPad en iPhone, staand en liggend (#400).

## 5.17 — 2026-10-04

- **Bladeren in een strip loopt weer soepel.** Na het vegen naar de volgende pagina schoot de strip soms een stuk opzij en veerde dan terug naar het midden. Dat gebeurt niet meer (#400).

## 5.16 — 2026-10-04

- **Eén striplezer voor alles.** Strips van Grimmory, van een netwerkmap, uit Ontdek en van je eigen toestel openen nu in dezelfde lezer, met dezelfde bediening en voortgang. Knijp om in te zoomen, sleep alleen als je ingezoomd bent, en dubbeltik om rond je vinger in te zoomen of terug naar passend te gaan. Onderin staan een paginateller en een schuif om snel te springen. De sluitknop is altijd zichtbaar (#372).
- Laadt één pagina niet, dan kun je alleen die pagina opnieuw proberen.
- **Strips op je toestel openen meteen.** De app leest een pagina pas uit het bestand als je ernaartoe bladert, in plaats van eerst de hele strip uit te pakken. Dat scheelt wachten en geheugen bij dikke strips, en één beschadigde pagina houdt de rest niet meer tegen (#399).
- **Een catalogus toevoegen kan met alleen het serveradres.** Bij Instellingen → Servers zoekt de app zelf het juiste catalogusadres op, voor onder meer Komga, Stump, Grimmory, Ubooquity, COPS en Calibre. Een catalogus die zowel de oude als de nieuwe OPDS-vorm aanbiedt, gebruikt de nieuwe (#398).

## 5.15 — 2026-10-03

- **Boeken en strips van een Komga-server lezen.** De app begrijpt nu ook OPDS 2.0, de nieuwere vorm van een boekencatalogus die onder meer Komga gebruikt. Voeg de catalogus toe bij Instellingen → Servers (bij Komga het adres dat eindigt op `/opds/v2/catalog`), en je kunt bladeren, zoeken, downloaden en lezen (#397).
- Rijen zoals "Verder lezen" of "Nieuwste boeken" verschijnen als eigen kopjes, met **Meer** voor de volledige lijst. **Meer laden** werkt nu ook in lange lijsten met alleen mappen of series.
- **Strips (CBZ) uit een catalogus** kun je nu downloaden en openen in de stripslezer.
- Zoeken met tekens als `&`, `+` of `=` (bijvoorbeeld "C++" of "Asterix & Obelix") stuurt nu precies die zoekterm naar de server.
- Het boekscherm van een catalogusboek toont de grote omslag in plaats van het kleine lijstplaatje, en taal, uitgever, genres en ISBN uit de catalogus gaan mee met de download (#395).

## 5.14 — 2026-10-03

- **De eigen boekenserver van Calibre werkt nu met inloggen.** Een Calibre-contentserver met gebruikersaccounts vraagt thuis (over `http`) om een andere manier van inloggen dan de app gebruikte, waardoor je steeds "Deze catalogus vereist inloggen" zag. De app ondersteunt nu beide manieren (Basic en Digest), voor het bladeren, zoeken, de omslagen en het downloaden (#392).
- Je gebruikersnaam en wachtwoord gaan alleen nog naar het adres van de catalogus zelf. Een link of doorverwijzing naar een andere server krijgt ze niet meer mee.
- Omslagen van een catalogus met inloggen verschijnen nu ook in de boekenlijst.
- Klopt je wachtwoord niet, dan zegt de app dat nu, in plaats van alleen dat inloggen vereist is. Heeft je account geen toegang tot een boek, dan hoor je dat ook.
- **Beschrijvingen uit een Calibre-catalogus zijn niet langer leeg.** Calibre levert de beschrijving met opmaak aan, en die werd bij het inlezen weggegooid. Ze verschijnt nu gewoon bij het boek (#393).
- In een OPDS-zoekresultaat staan de gevonden boeken nu boven de mappen van de server, en een geopende map of een geopend boek springt niet meer vanzelf terug.

## 5.13 — 2026-10-03

- **Een geselecteerd boek is nu rustiger en duidelijker gemarkeerd.** Alleen de omslag wordt subtiel opgetild met een zachte schaduw, goudgloed en klein vinkje; titel en schrijver blijven zonder kader. Dit werkt consequent in boekrasters en op het startscherm.
- De korte selectieanimatie respecteert de toegankelijkheidsinstelling ‘Verminder beweging’.

## 5.12 — 2026-10-02

- **Boeken en schrijvers staan weer in een rustig, open raster.** De extra omlijning, kaartachtergrond en schaduw rond iedere omslag en schrijversfoto zijn verwijderd. De verbeterde typografie, drukfeedback en geselecteerde iPad-staat blijven behouden.

## 5.11 — 2026-10-02

- **Boeken, series en schrijvers vormen nu zichtbaar één ontwerpstijl.** Kaarten gebruiken dezelfde maatvoering, typografie, iconen, ontbrekende-afbeeldingweergave en drukfeedback, terwijl elk scherm zijn eigen passende indeling behoudt (#332).
- Op iPad is het gekozen boek of de gekozen serie duidelijk gemarkeerd en ook voor VoiceOver als geselecteerd herkenbaar.
- Series heeft niet langer twee sorteerknoppen. De overgebleven zoek-, sorteer- en filterbediening blijft bruikbaar met toetsenbord, VoiceOver en zeer grote tekst.
- De App Store-naam, ondertitel, sleutelwoorden en Duitse productpagina zijn verbeterd voor een duidelijkere vindbaarheid.

## 5.10 — 2026-10-01

- **Je plek in een EPUB blijft bewaard, ook als je de app direct na het omslaan wegveegt.** Voorheen kon de laatste pagina verloren gaan omdat het opslaan nog niet klaar was. De app legt elke nieuwe plek nu eerst meteen vast en zet hem bij de volgende start alsnog op de goede plek (#390).

## 5.09 — 2026-09-30

- **Het heropenen van je boek na het wegvegen is betrouwbaarder.** Alleen het kruisje in de lezer sluit het boek nog echt af. Zonder verbinding of bij een tijdelijke fout onthoudt de app het boek en probeert het de volgende keer opnieuw; een gedownload exemplaar opent ook offline. Tijdens het terugzetten zie je niet meer eerst even het startscherm (#390).
- Boeken die je opent via Ontdek, rechtstreeks uit een WebDAV-map of meteen na importeren, worden nu ook onthouden.
- Na springen via de inhoudsopgave, de voortgangsbalk, een link of een zoekresultaat wordt je plek in een EPUB meteen bewaard.

## 5.08 — 2026-09-30

- **Na het wegvegen van de app staat je boek weer open.** Voorheen begon de app daarna op het startscherm. Nu opent hij het boek dat je aan het lezen was, op je plek. Sluit je het boek zelf met het kruisje, dan begint de app de volgende keer gewoon op het startscherm. Geldt voor EPUB, PDF en strips (#390).

## 5.07 — 2026-09-30

- **Een EPUB opent na het wegvegen van de app weer op de plek waar je was.** Op iPad kon het boek een paar pagina's terug openen. Bij het naar de achtergrond gaan laat iOS de app kort in een ander formaat tekenen; de lezer mat dan een eerdere plek en bewaarde die. Metingen buiten beeld worden nu genegeerd, en bij een formaatwissel (ook draaien) blijft de lezer bij de laatst bekende plek (#389).
- De tijdelijke diagnoseregels uit 5.05 en 5.06 zijn weer weg.

## 5.06 — 2026-09-30

- Diagnosebuild, vervolg op 5.05: de rode regels in de EPUB-lezer tonen nu ook een logboek van elk bewaren (tijd, lezer, reden en plek), dat ook het wegvegen van de app overleeft. Verdwijnt weer zodra de oorzaak bekend is.

## 5.05 — 2026-09-30

- Tijdelijke diagnosebuild: de EPUB-lezer toont onderaan een kleine rode regel met de laatst bewaarde en gelezen leespositie. Bedoeld om na te gaan waarom een boek na het wegvegen van de app een paar pagina's terug kon openen; de regel verdwijnt weer in een volgende versie.

## 5.04 — 2026-09-30

- **Een EPUB bewaart je plek meteen na het omslaan.** Voorheen werd de nieuwe pagina pas na ruim een seconde vastgelegd; stopte de app in die tijd, dan opende het boek een pagina te vroeg. Nu is de plek bewaard zodra de pagina getekend is, en bij een nieuw hoofdstuk direct (#388).

## 5.03 — 2026-09-30

- **"Lees verder" op het startscherm opent het boek meteen, op de plek waar je gebleven was.** De knop ging eerst via het boekdetailscherm en kon op iPad op een eerdere pagina uitkomen. Hij gebruikt nu dezelfde route als "Verder lezen" in de rechterkolom; op iPhone slaat hij het detailscherm over (#387).
- Lukt het openen vanaf het startscherm niet, dan verschijnt er een melding in plaats van dat er niets gebeurt.

## 5.02 — 2026-09-30

- **Terugbladeren vanaf het begin van een hoofdstuk landt weer op de laatste pagina van het vorige hoofdstuk.** In veel boeken sprong de lezer nog naar het begin van dat vorige hoofdstuk, omdat het einde van het hoofdstuk op witruimte achter de laatste alinea werd gezocht (#386).

## 5.01 — 2026-09-29

- **Een heropend boek staat weer precies waar je gebleven was.** Begon de pagina waar je stopte met een nieuwe alinea, dan opende het boek één pagina eerder.
- **Terugbladeren in een EPUB springt niet meer naar het begin van het vorige hoofdstuk.** Bladerde je terug over een hoofdstukgrens, dan kon de lezer soms op de eerste in plaats van de laatste pagina van het vorige hoofdstuk landen — bij een boek dat grotendeels in één bestand staat, op de eerste pagina van het boek. Die verkeerde plek werd daarna ook als leespositie bewaard.

## 5.00 — 2026-09-28

- **De PDF-lezer loopt niet meer vast bij het wisselen naar doorlopend verticaal lezen.** Ook blijft het paginalabel na het schuiven met de voortgangsbalk niet meer op een oude pagina staan terwijl de PDF al ergens anders is.
- **"Op dit apparaat" hapert niet meer bij het scrollen naar "Uit een catalogus".** Het scherm kon daar lange tijd bevriezen.
- **De leesvoortgang op het boekdetailscherm is direct bijgewerkt** zodra je terugkomt uit de lezer.
- **Je leespositie wordt betrouwbaarder bewaard.** Sluit je een boek of vergrendel je het toestel, dan krijgt het bewaren nu de tijd om af te ronden, ook als de app naar de achtergrond gaat. Mislukt het bewaren toch, dan wordt dat vastgelegd in plaats van stil genegeerd.
- **Een EPUB kan geen verbinding meer maken met internet.** Afbeeldingen, scripts en andere inhoud van buiten het boek worden niet meer geladen, en een ingebed venster in een boek toont alleen nog bestanden uit dat boek zelf.
- Onder de motorkap: de code wordt nu streng gecontroleerd op fouten die ontstaan wanneer meerdere taken tegelijk dezelfde gegevens gebruiken.

## 4.99 — 2026-09-23

- **Een boek dat je net had geopend, kon een veel te hoge leesvoortgang tonen.** Voortgang onder de 1% (net begonnen) werd op het boekdetailscherm, in bibliotheeklijsten en bij series tot honderd keer te hoog weergegeven — 0,5% leek dan op de helft. Het startscherm ("Lees verder") toonde het al goed; dat klopt nu overal.
- **De toestemmingstekst voor toegang tot je lokale netwerk staat voortaan ook in het Engels**, in plaats van alleen Nederlands te tonen aan een Engelstalige gebruiker.
- Kleine correctie in de Engelse tekst: "catalog" en "catalogue" stonden door elkaar; nu overal hetzelfde.

## 4.98 — 2026-09-22

- **Een geopende EPUB die in de achtergrond wordt onderbroken, blijft niet langer blanco en onbeweeglijk staan.** iOS kon het WebKit-weergaveproces tijdens een achtergrondperiode beëindigen; de lezer bleef dan zichtbaar terwijl er niets meer inlas of reageerde, en alleen sluiten en opnieuw openen hielp. Terugkeer naar de voorgrond controleert nu of de weergave nog leeft: is dat zo, dan volgt alleen een gewone herindeling op dezelfde plek; is dat niet zo, dan wordt de weergave herbouwd op de laatst bekende leespositie. Bladeren, de inhoudsopgave en zoeken binnen het boek wachten daarbij tot de weergave weer klaar is.

## 4.97 — 2026-09-22

- **Je kunt nu zoeken binnen een geopend EPUB- of PDF-boek.** Resultaten tonen het hoofdstuk of de pagina met een tekstfragment en brengen je rechtstreeks naar de treffer. Daarna kun je met vorige en volgende door alle treffers bladeren zonder het zoekscherm opnieuw te openen. Zoeken gebeurt alleen lokaal op het apparaat; een PDF zonder tekstlaag krijgt een duidelijke uitleg in plaats van een lege lijst.
- **De teller bij het verwijderen van meerdere boeken blijft begrijpelijk.** Het oorspronkelijke totaal blijft tijdens de hele bewerking gelijk — bijvoorbeeld `3 van 14` — terwijl geslaagde en mislukte verwijderingen afzonderlijk worden bijgehouden.

## 4.96 — 2026-09-22

- **PDF's hebben nu een volwaardige leesbediening.** Tik op de pagina om het rustige bedieningspaneel te tonen, spring met de voortgangsbalk, paginaminiaturen of de ingebouwde inhoudsopgave naar een andere pagina en kies tussen losse horizontale pagina's en doorlopend verticaal lezen. De app onthoudt zowel de weergavestand als de juiste pagina bij sluiten of naar de achtergrond gaan.
- **Luisterboeken hebben een slaaptimer.** Kies een vaste tijd of stop aan het einde van het huidige hoofdstuk; de resterende tijd blijft zichtbaar en de timer stopt de speler vanzelf.
- **Een bewerkt boek laat geen gaten meer achter in het raster.** Nadat titel, taal of andere filtergegevens veranderen wordt de zichtbare lijst opnieuw ingedeeld, zodat boeken niet meer op oude rasterposities blijven staan.

## 4.95 — 2026-09-21

- **iPhone blijft weer altijd in portret.** De landschapsrichtingen die in 4.94 waren aangezet zijn teruggedraaid; draaien van de telefoon verandert de interface niet meer.
- **EPUB gebruikt op iPad alleen in landschap twee kolommen.** In portret blijft de lezer één rustige kolom tonen. Wanneer de instelling aanstaat, schakelt een breed liggend leesvenster naar twee kolommen en blijft bij draaien dezelfde tekstpassage in beeld.
- **De instellingen beschrijven de kolomkeuze nu nauwkeurig.** De optie en toelichting spreken voortaan over brede liggende leesvensters, zodat duidelijk is wanneer twee kolommen worden gebruikt.

## 4.94 — 2026-09-21

- **Grim Reader werkt nu ook in landschap op iPhone.** Start, Bibliotheek, Zoeken, Op dit apparaat, Meer, boekdetails en de luisterspeler blijven bij draaien op hetzelfde scherm; lees- en luisterpositie blijven behouden en bediening die door de lagere schermhoogte onder de vouw valt blijft bereikbaar door te scrollen.
- **Brede vensters gebruiken voortaan de beschikbare ruimte in plaats van het toesteltype.** De EPUB-lezer kan bij voldoende breedte twee kolommen tonen wanneer die voorkeur aanstaat, ook op nieuwe schermvormen en resizable vensters. Smalle vensters blijven één kolom en een herindeling houdt dezelfde tekstpassage in beeld.
- **De layoutconfiguratie wordt voortaan automatisch bewaakt.** De tests controleren dat iPhone portret en beide landschapsrichtingen houdt, dat iPad alle bestaande richtingen behoudt en dat `project.yml` en de gegenereerde plist niet uit elkaar lopen.

## 4.93 — 2026-09-16

- **Online zoeken naar een uitgeverij respecteert nu altijd je eigen gegevens.** Velden die je handmatig hebt ingevuld — ook een bewust leeg gemaakt veld — worden niet meer door een kandidaat overschreven. Kies je `Geen van deze`, zoek je opnieuw of annuleer je, dan blijven er geen afgewezen online waarden achter.
- **Alleen jouw bevestigde keuze wordt opgeslagen.** Het openen van boek- of uitgeverdetails kiest niet langer op de achtergrond een Wikidata-resultaat en schrijft ook geen mislukte zoekpoging weg. Opslaan gebeurt uitsluitend nadat je een kandidaat hebt gekozen en op `Bewaar` tikt.
- **De kandidatenlijst maakt vergelijken makkelijker.** De beste overeenkomst met de gezochte naam staat voor een rijk maar anders genoemd bedrijf, iedere rij toont hoeveel metadatavelden beschikbaar zijn en na selectie verschijnen een gevonden logo en aanvullende geschiedenis direct in de voorvertoning.

## 4.92 — 2026-09-16

- **"Ook online zoeken" bij een uitgeverij toont nu een lijst kandidaten in plaats van er zelf één te kiezen.** Eerder paste de app de eerste plausibele treffer automatisch toe en werd die al bewaard vóór je iets had gezien — Annuleren draaide dat niet terug. Je kiest nu zelf uit de kandidaten (of "Geen van deze"), ziet een korte preview van wat er verandert, en pas Bewaar zet iets vast.
- **Die zoekactie vindt nu ook meer uitgeverijen.** Er wordt in meer dan één taal gezocht, en een kandidaat met alleen een breed bedrijfstype (zoals "bedrijf" of "organisatie") wordt niet meer verworpen — hij staat gewoon lager in de lijst dan een echte uitgeverij.

## 4.91 — 2026-09-15

- **"Ook online zoeken" vindt nu ook uitgeverijen waarvan de naam "uitgeverij" als achtervoegsel heeft**, zoals "Westfriesland uitgeverij". Wikidata kent zulke uitgeverijen vaak onder de vorm "Uitgeverij X", en die poging werd eerder overgeslagen.

## 4.90 — 2026-09-15

- **"Ook online zoeken" bij een uitgeverij houdt nu rekening met wat je in het Naam-veld hebt getypt.** Eerder bleef de zoekactie de oorspronkelijke schrijfwijze gebruiken, ook nadat je die had gecorrigeerd — waardoor typen van bijvoorbeeld een volledigere naam niets leek te doen.
- **Uitgevers samenvoegen toont nu elke schrijfwijze apart, met een eigen kroon.** Schrijfwijzen die de app al zelf had samengevoegd (zoals bij "eburon") waren daarvoor onzichtbaar; je kon dus niet kiezen welke van die schrijfwijzen precies bewaard blijft.

## 4.89 — 2026-09-15

- **Zelf ingevulde uitgeverijgegevens gaan nu ook mee in een reservekopie van je toestel.** Eerder stonden je correcties bij een uitgeverij (bijvoorbeeld een aangepaste omschrijving of website) in een bestand dat bewust buiten de back-up viel; bij een herstel of een nieuw toestel verdwenen ze daardoor onterecht. Uitgeverijgegevens zelf werken verder precies zoals voorheen.

## 4.88 — 2026-09-15

- **Bekende uitgeverijen die eerder onvindbaar waren, worden nu wel gevonden.** Namen met een merkstreep zoals `Ambo|Anthos`, namen waar Wikidata het woord "Uitgeverij" wél in het label heeft staan (`Cossee`, `Atlas Contact`, `Wereldbibliotheek`), en een uitgeverij die alleen via het bijbehorende Wikipedia-artikel te vinden was, leveren nu allemaal de juiste gegevens op.
- **De uitgeverijenlijst opent lichter bij een grote bibliotheek.** Logo's werden tot nu toe allemaal vooraf gedecodeerd en voor de hele duur van het scherm in het geheugen gehouden, ook van uitgeverijen die nooit in beeld kwamen. Ze laden nu pas als een rij daadwerkelijk getoond wordt, in een begrensde cache.

## 4.87 — 2026-09-15

- **Uitgeverijen zijn nu rechtstreeks en volledig te bewerken.** De verborgen driepuntenknop is vervangen door een duidelijke knop `Bewerken`. In het bewerkscherm kun je de naam, omschrijving, oprichting, het land, de website, het moederbedrijf en de geschiedenis aanpassen. `Ook online zoeken` staat direct na de naam en vult ontbrekende gegevens aan via Wikidata en Wikipedia.
- **Een aangepaste uitgeversnaam kan naar alle bijbehorende boeken worden doorgezet.** Je kiest afzonderlijk of alleen het uitgeversprofiel verandert, of ook de boeken in je bibliotheek. Desgewenst schrijft Grim Reader de naam eveneens in EPUB- en CBZ-bestanden op WebDAV. De app toont daarbij voortgang en meldt welke bestanden niet konden worden aangepast.
- **Bibliotheekbeheer bevat geen dubbele route voor boeken verrijken meer.** `Alle boeken` staat al in de hoofdnavigatie en `Ontbrekende gegevens` heeft een eigen beheertaak; de extra verzamelpagina voegde dezelfde ingangen nogmaals toe en is daarom verwijderd.

## 4.86 — 2026-09-14

- **Navigeren vanuit `Bibliotheekbeheer` → `Ontbrekende gegevens` blijft nu overal op het gekozen boek.** Ook via `Boeken verrijken`, op iPhone en iPad, opent een boek zonder dat de resultatenlijst er weer overheen springt. Vanuit het boek kun je bovendien gewoon doorklikken naar de schrijver en onderwerpen, en teruggaan brengt je steeds naar het verwachte vorige scherm.

## 4.85 — 2026-09-14

- **Een boek aantikken in `Bibliotheekbeheer` → `Ontbrekende gegevens` opent dat boek weer.** Er gebeurde niets: je tikte een kaartje aan en bleef op de lijst staan. Nu opent het boekdetailscherm, en brengt terug je weer op de resultatenlijst.

## 4.84 — 2026-09-14

- **Zoeken in `Uitgeverijen` hapert niet meer.** Bij elke ingetikte letter ging de app voor élke uitgeverij opnieuw op schijf kijken of er een profiel bij hoorde — honderden keren per aanslag, en dat terwijl je aan het tikken was. De naam, het land en het logo staan nu klaar zodra de lijst geladen is; het zoeken zelf raakt de opslag niet meer aan.
- **Zoeken naar een schrijver of een serie bij het bewerken van een boek is een stuk sneller.** Het filter liep per ingetikte letter meer dan eens door je volledige namenlijst, met een tekstvergelijking die per naam tientallen keren duurder is dan nodig. Bij een grote bibliotheek liep het tikken daar merkbaar op achter; dat is nu weg.
- **Zoeken let niet meer op accenten.** Tik je `eluard`, dan vind je ook `Éluard`, en `transtromer` vindt `Tranströmer`. Dat geldt voor schrijvers, series en uitgeverijen.

## 4.83 — 2026-09-14

- **Is je server niet te bereiken, dan toont de bibliotheek alleen nog de boeken die op dit apparaat staan.** Dat hoorde al zo te werken, maar de app keek of je telefoon een verbinding had in plaats van of je server antwoordde. Onderweg met mobiel internet aan, of thuis met de NAS uit, stond de complete serverlijst dus gewoon in beeld — vol boeken die niet te openen zijn. Nu verdwijnen die regels uit `Alle boeken`, `Start`, `Schrijvers` en `Series` zodra de bron zwijgt, en komen ze terug zodra hij weer antwoordt. Gedownloade en zelf geïmporteerde boeken blijven altijd staan.
- **Heb je twee bronnen, dan telt elke bron apart.** Een NAS die niet reageert neemt de boeken van je andere server niet meer mee.
- **De app merkt nu ook dat een server wegvalt terwijl hij openstaat.** De bereikbaarheid werd alleen opnieuw gemeten bij in- of uitloggen of wanneer de verbinding helemaal wegviel. Nu ook bij het wisselen van wifi naar mobiel — het huis uit lopen — en bij terugkeren uit de achtergrond.
- **`Lees verder` toont geen boeken meer die je niet kunt openen.** Die lijst zoekt op leesvoortgang en liep om de bibliotheekfilter heen; een boek dat alleen op de stille server staat kwam daardoor vooraan op Start te staan.

## 4.82 — 2026-09-14

- **Je kunt uitgeverijen nu zelf samenvoegen.** Tik in `Uitgeverijen` rechtsboven op `Selecteer`, vink twee of meer uitgeverijen aan en kies met de kroon welke naam blijft — of typ een naam die er nog niet is, bijvoorbeeld de volledige bedrijfsnaam. Je vinkt een uitgeverij aan, niet een schrijfwijze: alle spellingen die er al onder vallen gaan mee. Met een schakelaar wordt de uitgever ook in de EPUB- en CBZ-bestanden zelf bijgewerkt; PDF heeft daar geen veld voor. Het bestaande scherm dat zelf dubbelen opspoort blijft bestaan — dat vindt wat de app herkent, dit is voor uitgevers die alleen jij als dezelfde herkent.
- **`Lees verder` op het startscherm opent en sluit zonder tussenscherm.** Bij het eerste boek zag je zowel bij het openen als het sluiten heel even het boekdetailscherm voorbijkomen. Dat scherm werd daar alleen gebruikt om de lezer te starten; nu zie je tijdens het openen alleen de omslag en de titel van het boek waar je op tikte, en na het sluiten kom je rechtstreeks op Start terug. Kan een boek niet geopend worden, dan verschijnt de volledige pagina met haar knoppen, zoals voorheen.

## 4.81 — 2026-09-13

- **Op iPhone staan de boekgegevens nu in dezelfde losse kaarten als op iPad.** `Over dit boek` en `Over de schrijver` plakten aan elkaar in één lange kaart; het zijn nu eigen kaarten, en de uitgever, de serie en de boekinformatie staan er ook op iPhone bij. Alleen de indeling verschilt nog: iPad zet ze in twee kolommen, iPhone onder elkaar.
- **Onderwerpen en serie staan direct onder het boek.** Waar het boek over gaat en waar het bij hoort staat nu bij elkaar, meteen onder de omslag. Het verhaal, de schrijver, de uitgever en de boekinformatie volgen daarna.
- **De kaart `Mijn boek` is weg.** De bibliotheek staat weer gewoon bij de boekinformatie, waar hij hoort.

## 4.80 — 2026-09-13

- **Boekdetails op iPad staan nu in losse kaarten die de ruimte echt vullen.** Links het boek met zijn bediening, met de onderwerpen er direct onder en daaronder je eigen gegevens: bibliotheek en of het boek op dit apparaat staat. Rechts staan `Over dit boek`, de schrijver, de serie, de uitgever, de boekinformatie en de planken elk in een eigen kaart. Beide kolommen lopen onafhankelijk door, dus een lang verhaal rechts laat links geen lege ruimte meer achter.
- **De uitgever heeft een eigen kaart gekregen.** Daarin staat wat er over de uitgeverij bekend is, met dezelfde doorklik naar al hun boeken, en de uitgever wordt niet nog een keer als gewone regel in de boekinformatie herhaald. Ook een uitgever zonder verder profiel is nu aantikbaar.
- **De serie opent nu overal.** Vanuit de nieuwe Serie-kaart kwam je vanuit Zoeken, Bibliotheken, Op dit apparaat en Luisterboeken nergens; die vier ingangen openen nu gewoon de serie.
- **Kaarten zonder inhoud blijven weg, en smalle schermen houden hun vertrouwde indeling.** Bij Split View, een smalle iPad en bij zeer grote letters zakt het scherm terug naar één kolom; iPhone en de klassieke sjablonen veranderen niet.

## 4.79 — 2026-09-13

- **De luisterboekspeler heeft een rustige, moderne indeling.** Titel, auteur en het hoofdstuk staan overzichtelijk bij elkaar, met de voortgangsbalk en de verstreken en resterende tijd eronder. Afspelen, 15 seconden terug en 30 seconden vooruit staan als één groep bediening in het midden; vorig en volgend hoofdstuk, de hoofdstukkeuze en de afspeelsnelheid zitten daaronder.
- **Je ziet nu waar de speler mee bezig is.** `Audioboek laden…` en `Bufferen…` staan als eigen regel in beeld, en een fout komt met een duidelijke melding in plaats van een speler die niets doet. Tikken tijdens bufferen pauzeert nu echt, in plaats van het afspelen nog een keer te starten.
- **Alle bediening blijft bereikbaar bij grote tekst.** Bij zeer grote letters gaat het scherm scrollen in plaats van knoppen weg te duwen, de knoppen houden een raakvlak van 44 punten en elke knop heeft een voorgelezen naam. De achtergrond blijft weg bij verminderde transparantie en verhoogd contrast.
- **Gedownloade en gestreamde audioboeken gebruiken dezelfde speler.** Alleen het omslagbeeld verschilt nog tussen de twee routes, zodat de bediening overal gelijk werkt.

## 4.78 — 2026-09-12

- **Het boekdetailscherm is rustiger en volgt de breedte van je scherm.** Op een brede iPad staan het boek met zijn bediening links en de beschrijving met de details rechts, in twee panelen naast elkaar. Op iPhone, in Split View en op een smalle iPad zakt alles terug naar één kolom. Kaarten, knoppen en marges volgen dezelfde vaste set als de rest van de app.
- **Je voortgang staat nu vóór de leesknop.** Eerst zie je waar je gebleven was, daarna één brede knop om verder te lezen of te luisteren. Lange titels, uitgeversnamen en categorieën lopen netjes door in plaats van geknepen te worden, en de omslagkleur geeft de bovenste kaart een zachte gloed — die blijft weg bij verhoogd contrast.
- **Alle boeken waar je in bezig bent zijn nu bereikbaar.** `Verder lezen` en `Luister verder` toonden alleen het laatste boek; er is nu per soort een eigen overzicht met alles wat openstaat.
- **Een mislukte laadpoging kun je opnieuw proberen.** De foutmelding bij een verbroken verbinding heeft een herlaadknop gekregen, zodat je niet meer uit het scherm hoeft te gaan en terug.

## 4.77 — 2026-09-12

- **Start begroet je en vraagt waar je verder wilt.** De appnaam was de grootste kop van het scherm, terwijl je die al kent. Er staat nu `Goedemorgen`, `Goedemiddag` of `Goedenavond` met `Waar wil je verdergaan?` eronder — of `Waar wil je beginnen?` als er niets openstaat. In de nacht groet de app met `Welkom terug`. Logo en appnaam blijven als kleine regel erboven staan.
- **Verder lezen en Luister verder staan op een brede iPad naast elkaar.** Dat gebeurt zodra er ruimte voor is: met de boekdetails dichtgeklapt, met de zijbalk ingeklapt of op een grote iPad. Op iPhone, in Split View en bij grote tekst blijven ze onder elkaar, zodat titels en knoppen niet worden geknepen.
- **Je ziet nu welk boek rechts in de boekdetails staat.** Tikte je op een omslag, dan veranderde het paneel aan de andere kant van het scherm terwijl het boek dat je aanraakte er hetzelfde uitzag. Het gekozen boek krijgt een duidelijke rand.
- **Kaarten, knoppen, marges en afrondingen volgen één vaste set.** Er stonden veertien verschillende hoekradii en vijftien schaduwregels door de schermen heen. Dat geeft nu een rustiger beeld, en de randen van kaarten en het zoekveld zijn beter zichtbaar — ook in donkere modus en bij hoog contrast.

## 4.76 — 2026-09-12

- **Samenvoegen en verwijderen zijn nu echt aparte taken.** Je ziet per taak alleen de keuzes en knoppen die daarbij horen, zodat verwijderen niet langer verstopt zit tussen de samenvoegopties.
- **Grim Reader helpt rommelige onderwerpen vinden zonder zelf iets te wissen.** Mogelijke verwijderingen zijn gegroepeerd op weinig gebruik, alleen cijfers, een vreemd begin of een ongebruikelijk lange naam. Je opent zo'n groep eerst om de onderwerpen en het aantal bijbehorende boeken te controleren.
- **De selectieknop past zich aan de geopende lijst aan.** Bijvoorbeeld `Selecteer alle 23` kiest alleen de onderwerpen in de huidige adviesgroep of zoekopdracht; daarna verandert de knop in `Deselecteer alle 23`.
- **Actieknoppen blijven tijdens het controleren in beeld.** Ook bij duizenden onderwerpen hoef je niet meer naar het einde van de lijst te scrollen om een selectie uit te voeren.

## 4.75 — 2026-09-12

- **Onderwerpen selecteren is nu direct zichtbaar.** De lange lijst met mogelijke samenvoegingen stond boven de gewone onderwerpen en duwde de selecteerbare regels uit beeld. Die voorstellen staan nu compact ingeklapt, zodat de onderwerpen met hun selectieknoppen meteen zichtbaar zijn.
- **De selectieknoppen hebben meer contrast.** Iedere onderwerpregel heeft een duidelijke omrande cirkel; na aantikken wordt die gevuld met een vinkje en licht de hele regel op.
- **Verwijderen en samenvoegen zijn duidelijk afzonderlijke handelingen.** Het scherm legt de werkwijze boven de lijst uit. Eén onderwerp kun je verwijderen; voor samenvoegen kies je minimaal twee onderwerpen.

## 4.74 — 2026-09-12

- **Onderwerpen beheren verschuift niet meer onder je handen.** Bij het openen verscheen de sectie "Mogelijke varianten" pas na de tweede laadronde, en omdat die bovenaan staat schoof de onderwerpenlijst — met de aantikrondjes — op dat moment naar beneden uit beeld. Alles staat er nu vanaf het eerste moment.
- **Je onderwerpenlijst verdwijnt niet meer door een tijdelijke fout.** Ging het opvragen mis terwijl er bijvoorbeeld gescand werd, dan toonde het scherm "Nog geen onderwerpen" alsof je bibliotheek leeg was. Nu blijft staan wat er al stond.
- **Een voorstel dat je hebt samengevoegd komt niet meer terug.** Schrijfwijzen die alleen in hoofdletters of accenten verschillen zijn voor de app al hetzelfde onderwerp; die werden voorgesteld, maar samenvoegen veranderde er niets aan en het voorstel verscheen telkens opnieuw. Echte varianten als "Science-Fiction" worden nog wel voorgesteld.

## 4.73 — 2026-09-11

- **Onderwerpen verwijderen kan nu.** Kies in Bibliotheekbeheer → Onderwerpen beheren een of meer onderwerpen en haal ze in één keer weg bij alle boeken die ze dragen. Andere schrijfwijzen van hetzelfde onderwerp gaan mee, anders zou het onderwerp meteen weer opduiken.
- **Je kiest zelf hoe ver het gaat.** Standaard verdwijnt het onderwerp alleen uit Grim Reader en blijven je boekbestanden ongemoeid; die keuze blijft bewaard, ook na opnieuw scannen. Zet je de schakelaar om, dan wordt het onderwerp ook uit de bestanden zelf gehaald — EPUB en PDF, lokaal en op een WebDAV-server. Vóór je begint zie je om hoeveel boeken en hoeveel bestanden het gaat.
- **Een aangevinkte regel is nu ook echt te zien** in de onderwerpenlijst, en de knoppenbalk verschijnt zodra je er één kiest.
- **Bij het wegschrijven blijft in beeld wat er misging.** Boeken die niet bijgewerkt konden worden blijven in de lijst staan met de reden erbij, en met "Opnieuw" probeer je alleen die nog eens. Bestanden die zijn overgeslagen — een strip waarvan het onderwerp in het Tags-veld staat, bijvoorbeeld — worden apart gemeld: bij die boeken is het onderwerp wel uit de app gehaald, maar het bestand niet aangepast.
- **Het laatste trefwoord uit een PDF wissen werkt echt.** Voorheen bleef dat ene trefwoord staan.
- **Een verwijderd onderwerp blijft geen favoriet** en verdwijnt dus ook van Start.

## 4.72 — 2026-09-10

- **Het onderwerpenscherm laadt niet meer minutenlang.** Om het aantal boeken per samengevoegd onderwerp te bepalen werd een aparte zoekopdracht per onderwerp gedaan; bij een bibliotheek met veel schrijfwijzen naast elkaar waren dat er honderden. Dat gebeurt nu in één keer. Ook wachtte het scherm eerst tot de hele catalogus opnieuw was doorgelopen — dat hoeft niet om een lijst te tonen.
- **Onderwerpen, Beheer en de tegels op Start tonen nu eerst wat er al is** en vullen daarna aan zodra de bibliotheek is bijgewerkt. Bij een verse installatie blijft de laadmelding staan tot er echt iets te tonen valt, in plaats van ten onrechte "Nog geen onderwerpen".

## 4.71 — 2026-09-10

- **Onderwerpen zijn een volwaardig onderdeel van je bibliotheek geworden.** Boekbestanden noemen hetzelfde ding steeds anders — een EPUB heeft onderwerpen, een PDF trefwoorden, een strip genres en tags — waardoor "Science Fiction", "science fiction" en "SF" naast elkaar ontstaan. Je vindt ze nu onder Bladeren op → Onderwerpen, met per onderwerp alle bijbehorende boeken.
- **Onderwerpen opschonen kan via Bibliotheekbeheer → Onderwerpen beheren.** Je ziet alle onderwerpen met hun aantal boeken, kunt zoeken en sorteren, en varianten samenvoegen onder één naam. De app stelt waarschijnlijke varianten voor maar voegt nooit zelf samen: schrijfwijzen die op elkaar lijken hoeven niet hetzelfde te betekenen. Vóór het samenvoegen zie je hoeveel boeken het raakt, en losmaken kan later weer.
- **Je samenvoegingen blijven staan.** Ze overleven opnieuw scannen, de app herstarten en zelfs het herbouwen van de boekenindex — het is jouw keuze en geen scanresultaat.
- **Onderwerpen bij een boek zijn aantikbaar** en openen dezelfde lijst.
- **Favoriete onderwerpen staan op Start.** Maximaal vier tegels met naam en aantal boeken, in je eigen volgorde, en één tik opent ze. Hernoem of voeg je een onderwerp samen, dan blijft het favoriet.
- **Bij het bewerken van een uitgeverij kun je nu ook online zoeken.** Net als bij schrijvers haalt de app omschrijving, oprichtingsjaar, land, website en logo op; wat je zelf hebt ingevuld blijft staan.
- **De schrijverskiezer klapt niet meer dicht** voordat je een naam kon kiezen.

## 4.70 — 2026-09-10

- **Een boek bewerken en meteen weer op het pennetje tikken toont nu je wijziging.** Het bewerkscherm begon opnieuw bij de gegevens van vóór je aanpassing. Een veld leegmaken werkt nu ook echt: een gewiste reeks, taal of beschrijving blijft gewist.
- **De schrijverskiezer opent meteen.** Hij wachtte tot de bibliotheekcatalogus opnieuw was doorgelopen — precies wat het bewerken van een boek in gang zet — terwijl hij alleen een lijst namen nodig had. Hetzelfde gold voor de seriekiezer.
- **Onder Op dit apparaat werkt Bestanden kiezen weer.** Twee bestandskiezers op één scherm verdroegen elkaar niet; er is er nu één voor zowel bestanden als een map of USB-stick.
- **Een boekenlijst valt niet meer halverwege stil bij het scrollen.** Kwam het verzoek om de volgende pagina samen met een nog lopende ronde, dan werd het weggegooid en gebeurde er niets meer tot je opnieuw scrolde.
- **Vanuit de rechterkolom naar een schrijver gaan opent niet meer eerst de schrijverspagina opnieuw.** Die knop navigeerde anders dan dezelfde knop in het linkermenu.
- **De twee lege regels onder Op dit apparaat zijn weg uit de iPad-zijbalk.** Ze waren aantikbaar en lieten Bibliotheekbeheer en Instellingen tevoorschijn komen.
- **Uitloggen terwijl je op Planken of Bibliotheken staat laat je niet meer op een leeg scherm achter.**

## 4.69 — 2026-09-09

- **Zonder Grimmory-server staan Planken en Bibliotheken niet meer in het menu.** Ze leidden naar een scherm dat meldde dat ze niet beschikbaar waren. Dat geldt op iPad in de zijbalk en op iPhone in het bibliotheekscherm; een sectie die daardoor leeg zou raken verdwijnt mee.
- **Bibliotheekbeheer toont alleen nog taken die je ook echt kunt uitvoeren.** Taken waarvoor je geen bron hebt — bijvoorbeeld serveronderhoud zonder Grimmory-server — worden weggelaten in plaats van als doodlopende optie getoond.
- **De waarschuwing over risico staat nu waar het risico zit.** Ze stond boven het onderhoudsscherm, dat juist terugzet wat er op je servers staat. Ze hoort bij Gegevens verbeteren en Opschonen en samenvoegen, want dáár worden gegevens aangepast en kunnen bestanden gewijzigd of verwijderd worden.

## 4.68 — 2026-09-09

- **Op iPad staat Bibliotheek niet meer dubbel in de zijbalk.** Dat menupunt leidde naar een verzamelpagina met precies de ingangen die er direct onder al uitgeklapt stonden.
- **Bibliotheekbeheer is opgeruimd.** De kop "Geavanceerd en herstel" was woordelijk gelijk aan de enige regel eronder; die twee zijn samengevoegd tot één sectie Onderhoud. De taak zelf heet nu Back-up en herstel, wat beter dekt wat er gebeurt: de boekenindex en je schrijvers van de servers terugzetten.
- **Een taak waarvoor je geen bron hebt, is niet meer aan te tikken.** Je kwam dan op een scherm met dezelfde titel dat "Niet beschikbaar" meldde. De reden staat nu gewoon in de lijst, zonder doodlopende doorstap.
- **Bij het verwijderen van een eigen bestand belooft de app niet meer te veel.** Er stond dat het boek alleen op dit toestel bestond en dat verwijderen onomkeerbaar was. Grim Reader maakt bij het toevoegen echter een kopie, dus je origineel in Bestanden of iCloud Drive blijft gewoon staan — of dat er nog is, kan de app niet weten. De knop heet nu "Uit Grim Reader verwijderen" en de melding zegt wat er werkelijk gebeurt.
- **Bij een boek van je NAS of uit een catalogus staat nu de bronnaam.** Met meerdere servers of catalogi zag je wel dat een boek van een NAS kwam, maar niet van welke.

## 4.67 — 2026-09-09

- **De app is opnieuw ingedeeld.** Alle ingangen naar je bibliotheek staan nu bij elkaar, bibliotheekbeheer zit op één taakgerichte plek en de instellingen zijn geordend naar voorkeuren en bronnen. Op iPhone en iPad gedraagt de hoofdnavigatie zich hetzelfde.
- **Op dit apparaat laat nu zien waar elk boek vandaan komt.** Je downloads stonden door elkaar met bestanden die je zelf had geopend, in één alfabetische rij. Ze staan nu in groepen — zelf toegevoegd, van je NAS, van je server, uit een catalogus — met per groep wat dat betekent voor je boeken.
- **Weggooien zegt nu wat het weggooit.** Overal stond "Verwijderen", terwijl dezelfde knop bij een download alleen de offline kopie weghaalt en bij een eigen bestand je enige exemplaar. Er staat nu "Van dit toestel verwijderen" tegenover "Boek verwijderen", met een bevestiging die vertelt wat er achterblijft.
- **Een serveradres zonder https:// werkt eindelijk zoals het scherm beloofde.** Er stond dat je zonder schema een beveiligde verbinding kreeg, maar de app maakte er onversleuteld verkeer van. Naar een server op een eigen domein blokkeerde iOS dat verzoek nog vóór het je toestel verliet: je zag "geen verbinding" terwijl je server niets binnenkreeg. Adressen op je eigen netwerk blijven gewoon http.
- **Netwerkproblemen vertellen nu wat er mis is.** Een certificaat dat niet klopt, een adres dat niet bestaat, een dichte poort en een server die zwijgt gaven allemaal dezelfde melding: "Geen verbinding met de server." Elk van die gevallen heeft nu een eigen tekst.
- **Je kunt eigen HTTP-headers meesturen naar je server.** Handig als er een proxy met eigen toegangscontrole voor staat, zoals Cloudflare Zero Trust, Authelia of Authentik. Ze worden veilig bewaard op je toestel en alleen naar je eigen server gestuurd, nooit naar andere diensten.
- **Boekinformatie toont alle schrijvers**, niet alleen de eerste.

## 4.66 — 2026-09-09

- **Een boek met meerdere schrijvers kun je nu ook bewerken.** Bij het aanpassen staat er per schrijver een aparte regel met een plusknop, en elke regel opent dezelfde kiezer als elders: zoeken in de schrijvers die je al hebt, of de ingetikte naam als nieuwe schrijver overnemen. Verslepen bepaalt de volgorde, en de bovenste schrijver bepaalt waar het boek in je lijsten staat. Dit werkt bij boeken van je NAS, je eigen imports en boeken van een Grimmory-server.
- **Een naam als "Christie, Agatha" wordt niet meer als twee schrijvers gelezen.** Eerder werden de namen bij het bewerken met komma's aan elkaar geplakt en daarna weer gesplitst, waardoor die schrijfwijze uiteenviel — en bij het opslaan van een boek met twee schrijvers verdween de tweede.
- **Meerdere schrijvers werden al herkend bij scannen en verrijken; dat blijft nu ook staan.** Een tweede schrijver toevoegen, verwijderen of de volgorde wijzigen wordt bewaard als jouw keuze, zodat een volgende verrijkingsronde het niet meer overschrijft.

## 4.65 — 2026-09-09

- **Een EPUB opent niet meer met een absurd paginatotaal.** Sommige boeken begonnen op zo'n 20.000 pagina's om na een paar keer bladeren naar een normaal getal te zakken. De oorzaak was de omslag of het titelblad: een hoofdstuk van een paar tekens telde als volle pagina en bepaalde daarmee de schatting voor het hele boek. Alleen echte teksthoofdstukken bepalen die schatting nu, en verborgen opmaak- en scripttekst telt niet meer mee.

## 4.64 — 2026-09-08

- **De schrijver opent op iPad weer vanuit boekdetails.** De iPad-bronweergave gebruikte een eigen navigatieroute, waardoor een tik op de schrijversnaam niets deed terwijl dezelfde actie op iPhone wel werkte. Boekdetails toont nu bovendien dezelfde schrijverskaart als de rechterkolom, met foto, biografie en een vaste knop naar de schrijver en al diens boeken.
- **De lokale boekenindex kan op een drukke koude start niet meer half geopend achterblijven.** Wanneer het eerste scherm precies tijdens de SQLite-initialisatie al een boeknummer nodig had, kon de schema-opbouw te vroeg stoppen. De verbinding wacht nu vanaf de allereerste database-opdracht en een mislukte initialisatie wordt volledig opnieuw geprobeerd.

## 4.63 — 2026-09-08

- **WebDAV-bibliotheken flitsen tijdens Vernieuwen niet meer leeg.** Met twee bibliotheken reageerden beide schermen op iedere achtergrondwijziging van één scan. De boeken waren niet uit de database verdwenen, maar het raster maakte zichzelf tijdens iedere SQLite-query kort leeg. De bestaande lijst blijft nu staan tot de verse gegevens klaar zijn en alleen de betreffende WebDAV-bron reageert; filters, geladen pagina's en scrollpositie blijven behouden.

## 4.62 — 2026-09-08

- **Een boek dat niet op het opgeslagen adres blijkt te staan, wordt nu meteen teruggevonden.** De app vraagt dan alleen die ene map opnieuw op en legt het actuele adres vast — geen volledige scan van je bibliotheek. Dat geldt bij openen, downloaden, strips, luisterboeken en het terugschrijven van metadata. Lukt het niet, dan hoor je hoeveel boeken het betreft in plaats van dat ze stil onbereikbaar blijven.
- **Een hele map die uit beeld valt wordt niet meer opgeruimd.** Losse boeken verdwijnen omdat je ze weggooit; een complete map verdwijnt meestal omdat de server hem even niet teruggaf. Ook een auteursmap met allemaal kleine seriemapjes telt als één geheel. Je krijgt te zien om welke map het gaat; klopt het werkelijk, dan ruimt "Boekenindex herbouwen" onder Onderhoud hem op.
- **Een boek dat niet gevonden wordt kost geen zinloze pogingen meer.** Zo'n boek werd behandeld als een tijdelijke netwerkfout en drie keer opnieuw geprobeerd op hetzelfde adres. Ook audioboeken doen daar niet meer aan mee; bij een luisterboek met meerdere delen wordt alleen het getroffen deel hersteld.

## 4.61 — 2026-09-08

- **Boeken die elkaars gegevens toonden worden bij het bijwerken vanzelf hersteld.** Boeken die door de fout uit 4.60 hun interne nummer misten, kregen er alle hetzelfde — waardoor je bij het ene boek de titel, schrijver, omschrijving en omslag van een ander zag. Die krijgen nu eenmalig alsnog een eigen nummer. Je leesvoortgang, favorieten, collecties, eigen correcties en schrijversprofielen blijven daarbij ongemoeid; er wordt alleen iets bijgezet.
- **Boeken verdwijnen niet meer uit je bibliotheek na één onvolledige serverlijst.** Een scan die een map oversloeg zonder een fout te melden, kon de boeken uit die map meteen opruimen. Voortaan gaat een boek pas weg als een tweede, onafhankelijke scan het opnieuw mist, en je ziet hoeveel boeken er op die bevestiging wachten.
- **Boeken die "niet gevonden" gaven terwijl ze op de NAS stonden.** Bij een herscan bewaarde de app het oude adres, ook als het bestand zojuist op een nieuw adres was gevonden — bijvoorbeeld na een gewijzigd serveradres. Nu wordt het actuele adres vastgelegd, zonder je eigen correcties te overschrijven.

## 4.60 — 2026-09-07

- **Twee boeken konden elkaars gegevens tonen.** Je zag dan de titel, schrijver, omschrijving en omslag van een ánder boek, terwijl het openen wél gewoon het juiste boek gaf. Dat kwam doordat twee delen van de app tegelijk een intern nummer konden uitdelen en op hetzelfde getal uitkwamen; het boek bleef dan zonder nummer achter, en alle boeken zonder nummer vielen samen. **Boeken die dit al is overkomen komen goed met "Boekenindex herbouwen" onder Onderhoud** — die deelt alle nummers opnieuw uit.
- **"Schrijversgegevens van de servers terugzetten" meldt nu wat er werkelijk gebeurde.** Een onbereikbare server, een onleesbare index en een mislukte opslag op dit toestel werden alle drie gemeld als "er stond niets terug te zetten". Ook telt alleen nog wat echt duurzaam is bewaard als hersteld.

## 4.59 — 2026-09-07

- **Boeken die je van je NAS had verwijderd konden terugkomen in je bibliotheek.** Het opruimen deed zijn werk goed, maar een verrijking die op dat moment nog liep zette het boek daarna gewoon opnieuw in de catalogus. Verrijken, terugschrijven en handmatig corrigeren kunnen nu geen boeken meer aanmaken; dat blijft het werk van een scan en van importeren.
- **Bij het aanpassen van een boek kun je nu ook de uitgever kiezen**, net als de schrijver: typen zoekt in de uitgevers die je al hebt, en staat er niets tussen, dan maak je er met dezelfde tik een nieuwe aan. Ook bij het aanpassen van meerdere boeken tegelijk. De lijst toont de samengevoegde schrijfwijzen, zodat je niet per ongeluk een tweede variant van dezelfde uitgever aanmaakt.

## 4.58 — 2026-09-07

- **"Uitgevers samenvoegen" sloot de app af zodra je het aantikte.** Dat gebeurde zodra je bibliotheek dezelfde uitgeversnaam met een accent in twee schrijfwijzen bevatte — precies het soort rommel waarvoor dat scherm bedoeld is.
- **Een boek dat je aan het lezen was kon bij het begin openen.** Je positie was niet zoekgeraakt maar overschreven: tussen het omslaan van een pagina en het moment dat de lezer je exacte plek heeft gemeten zit een klein venster, en sloot je het boek precies dan — of ging het scherm op slot, want dat bewaart ook — dan verving een grove paginapositie je exacte plek. Boeken die dit al is overkomen openen nog één keer bij het hoofdstuk en onthouden daarna weer gewoon waar je bent.
- **Hetzelfde kon bij PDF's**, met een ander venster: daar werd de positie bewaard voordat de opgeslagen pagina was teruggezet.

## 4.57 — 2026-09-07

- **Verschillende schrijfwijzen van dezelfde uitgeverij kun je nu echt samenvoegen.** Onder Onderhoud staat een nieuwe functie die per groep de uitgever met de rijkste metadata voorstelt, met het boekenaantal als tweede criterium. Groepen staan standaard uit en kunnen afzonderlijk of allemaal worden geselecteerd.
- **De gekozen uitgeversnaam kan ook in de boeken zelf worden gezet.** EPUB en CBZ worden optioneel één voor één bijgewerkt met zichtbare voortgang. Lukt een bestand niet, dan blijft dat boek veilig onder de oude uitgever staan; de overige bibliotheekgegevens, lokale boeken en downloads worden wel consequent bijgehouden.

## 4.56 — 2026-09-07

- **Een boek dat op je NAS staat én is gedownload stond twee keer in "Lees verder".** Het telt nu als één boek, en je krijgt de kopie op het toestel te zien — die opent ook zonder verbinding.
- **Elk boek achter "Zie meer" heeft nu een volledige kaart**, met dezelfde opbouw als op het startscherm: omslag, titel, schrijver, de voortgangsbalk met percentage, en wanneer je het boek voor het laatst las.

## 4.55 — 2026-09-07

- **Bij "Lees verder" op het startscherm zit nu "Zie meer".** Daarachter staan de boeken waar je in bezig bent onder elkaar, het laatst gelezen boek voorop, elk met zijn voortgang. Dat scheelt vooral in het Modern-sjabloon: daar was alleen het bovenste boek zichtbaar, dus wie meerdere boeken tegelijk leest kwam bij de rest niet meer.
- **Een hoofdstuk kiezen in de inhoudsopgave van een EPUB springt nu echt naar dat hoofdstuk.** De lezer kon de gekozen plek nog met pagina 1 overschrijven voordat hij hem had gemeten.

## 4.54 — 2026-09-07

- **Je leespositie staat voortaan altijd lokaal in SQLite.** Dit geldt voor geïmporteerde boeken, WebDAV en Grimmory en voor EPUB, PDF, strips en audioboeken. De Grimmory-server blijft synchroniseren, maar kan een nieuwere toestelpositie niet meer terugzetten. Bestaande lokale voortgang uit oudere versies wordt automatisch overgenomen en een herstel van de catalogus bewaart de leesposities.
- **Snel een boek sluiten of het scherm vergrendelen bewaart de actuele plek betrouwbaarder.** EPUB voorkomt dat de nog aanwezige positie van de vorige pagina wint terwijl de WebView de nieuwe plek bepaalt; PDF en strips leggen hun laatste pagina ook vast wanneer de app inactief wordt.
- **Uitgeverijen hebben een eigen overzicht gekregen.** Varianten van dezelfde uitgeverij worden bij elkaar gezet en je ziet per uitgeverij eerst de beschikbare metadata en daarna alle bijbehorende boeken, ongeacht vanuit welk scherm je het overzicht opent.

## 4.53 — 2026-09-06

- **Mijn boeken gebruikt nu dezelfde boekkolom als de rest van de bibliotheek.** Ook bij lokale boeken zie en bedien je voortaan dezelfde details en acties, zonder een afwijkend zijpaneel.
- **Een lokaal boek selecteren blokkeert niet meer tijdens het bijwerken van de catalogus.** De detailkolom kan niet langer kort het vorige boek tonen, op iPhone wordt dezelfde veilige laadroute gebruikt en bij een fout verschijnt een knop om het opnieuw te proberen.

## 4.52 — 2026-09-05

- **Een boek aantikken bij "Ontbrekende gegevens" opent nu meteen dat boek.** Op iPad kwam er eerst een tweede kopie van het overzicht overheen; het aangetikte boek stond er dan één scherm onder.

## 4.51 — 2026-09-05

- **Een map of USB-stick importeren is nu van begin tot eind te volgen.** Eerst zie je dat Grim Reader de mappen doorzoekt, daarna de voortgang en huidige bestandsnaam per boek. Na afloop staat er een overzicht van alle geïmporteerde titels. De importactie en het voortgangsscherm hebben bovendien een herkenbaar externe-schijf-icoon.
- **Een USB-import maakt geen tweede lokale kopie meer, ongeacht waar de eerste vandaan kwam.** De inhoud wordt vergeleken met boeken die eerder zijn geïmporteerd of via OPDS, WebDAV of een Grimmory-server zijn gedownload. Ook dubbele bestanden binnen dezelfde gekozen map worden overgeslagen. EPUB, PDF, CBZ, MP3, M4B, M4A, AAC en Opus doen allemaal mee, inclusief bestanden in submappen.
- **Ontbrekende gegevens blijft verdergaan als je het scherm verlaat.** Kandidaten, voortgang en de lopende taak horen nu bij één gedeelde sessie; terugnavigeren of tussendoor een boek bekijken bouwt de hele ronde niet opnieuw op.
- **Boeken van dezelfde uitgeverij staan werkelijk bij elkaar.** Varianten als “Prometheus”, “Uitgeverij Prometheus” en verschillen in hoofdletters worden vóór paginering samengevoegd. Daardoor kloppen ook het totaal, de taalfilters en “Selecteer alles”, zowel voor lokale/WebDAV-boeken als bij een Grimmory-server.

## 4.50 — 2026-09-05

- **Favorieten van WebDAV-boeken werken nu ook als ze eerder verkeerd zijn opgeslagen.** Er bleek nog een tweede oorzaak: de verwijzing werd soms met een gecodeerd adres bewaard terwijl de bibliotheek het gedecodeerde adres gebruikt, waardoor het hartje wel gevuld bleef maar het boek onvindbaar was. Bestaande favorieten worden bij het opstarten omgezet — anders dan bij 4.49 gemeld hoef je ze dus **niet** opnieuw aan te vinken.
- **De EPUB-controle beoordeelt strenger en eerlijker.** De controle keek alleen of het inhoudsbestand aanwezig was; nu wordt het ook echt gelezen, met dezelfde ontleding als de lezer zelf gebruikt. Een boek waarvan dat bestand onleesbaar is gold daardoor ten onrechte als in orde.
- **Ontbrekende gegevens begint niet meer ongevraagd opnieuw.** Terugkeren naar het scherm na een afgeronde ronde startte de zoektocht opnieuw wanneer er niets gevonden was, en een gewone bibliotheekwijziging kon dat ook doen. Alleen de eerste keer start hij vanzelf; daarna gebruik je "Opnieuw".

## 4.49 — 2026-09-05

- **Favorieten werkten niet goed voor je eigen boeken en schrijvers.** Een boek van een WebDAV-server verscheen soms helemaal niet in je favorieten, een boek op dit toestel kon er twee keer in staan, en een favoriete schrijver bleef weg. De oorzaak was één en dezelfde: de verwijzing die bij het hartje werd bewaard kon een vorm krijgen die nergens naar wees. Bestaande favorieten die zo zijn opgeslagen komen niet vanzelf terug — die moet je opnieuw aanvinken.
- **Bij het zoeken naar ontbrekende gegevens zie je weer hoever hij is:** "1.234 van 5.678 bekeken", met een balk erbij.

## 4.48 — 2026-09-05

- **"Ontbrekende gegevens" liep vast bij het doorlopen van de bibliotheek.** Een fout in 4.47: bij het bepalen of een gedownload boek een omslag heeft, werd per boek de hele downloadmap uitgelezen. Bij een bibliotheek van enige omvang bleef het scherm daardoor staan op "Bibliotheek doorlopen…". Het scherm blijft nu ook reageren terwijl de ronde loopt.

## 4.47 — 2026-09-05

- **Boekenlijsten laden merkbaar sneller.** De app las bij het opbouwen van een lijst elk omslagbestand van schijf om alleen te bepalen *dát* er een omslag is. Bij een grote bibliotheek ging dat om honderden megabytes per lijst. Nu wordt er alleen gekeken of het bestand bestaat.
- **Boeken controleren ruimt zelf op wat verdwenen is.** Staat een boek niet meer op de server, dan gaat het vanzelf uit je bibliotheek — er wordt niets verwijderd, het bestand was er al niet meer. Met de nieuwe schakelaar "Ook naar nieuwe boeken zoeken" wordt de server eerst doorzocht; nieuw gevonden boeken worden gecontroleerd vóórdat ze in je bibliotheek blijven staan, en beschadigde exemplaren komen er niet in. Van de server verwijderen blijft een bewuste keuze.
- **Een lopende controle blijft doorlopen als je naar een ander scherm gaat**, en je ziet bij terugkomst gewoon de voortgang of het rapport. In het onderhoudsscherm is te zien dat er een controle loopt.
- **Ontbrekende gegevens: een boek aantikken opent nu het detailscherm.** Dat deed voorheen niets. En na het aanpassen van een boek begint de zoekronde niet meer opnieuw — alleen dat ene boek wordt opnieuw bekeken en verdwijnt uit de lijst zodra het compleet is.

## 4.46 — 2026-09-05

- **Meerdere boeken tegelijk toevoegen, of een hele map.** De knop bij Mijn boeken is een menu geworden: bestanden kiezen — nu meerdere in één keer — of een map scannen, zoals een USB-stick die je op je iPad aansluit. Alles eronder wordt doorlopen, inclusief submappen per schrijver of serie. Boeken die je al hebt worden overgeslagen, dus dezelfde stick nog eens aansluiten kan geen kwaad.
- **Boeken met ontbrekende gegevens opzoeken en aanvullen.** Onder Instellingen → Ontbrekende gegevens staan de boeken zonder schrijver of zonder omslag, met de aantallen erbij. Je kunt ze per stuk bewerken, of een selectie in één keer: zelf een waarde invullen, of de gegevens laten opzoeken. Boeken waar "Unknown" of "Onbekend" als schrijver staat tellen ook mee — dat is immers geen schrijver.
- **Beschadigde EPUB's opsporen.** Onder Bronnen → Onderhoud loopt "Boeken controleren" de EPUB's van een bibliotheek na op bestanden die niet meer bestaan of niet meer te openen zijn. Per boek worden maar een paar kilobyte opgehaald, niet het hele bestand. Je krijgt een overzicht met de reden per boek en kiest zelf wat er weg mag; boeken die niet gecontroleerd konden worden blijven altijd met rust.

## 4.45 — 2026-09-05

- **Favorieten uit je eigen boeken raakten zoek zodra je een Grimmory-server had.** Maakte je een schrijver (of boek) uit een geïmporteerd of WebDAV-boek favoriet, dan bleef het hartje wel gevuld, maar in het favorietenoverzicht verscheen hij niet: dat keek alleen bij de Grimmory-server, en daar bestaat zo'n boek niet. Beide bronnen worden nu altijd geraadpleegd. Je bestaande favorieten komen vanzelf terug — er is niets kwijtgeraakt.
- **Schrijversgegevens kun je nu ook terugzetten vanaf je servers.** Onder Bronnen → Onderhoud stond alleen "Boekenindex terugzetten", terwijl juist bij schrijvers het handwerk zit: zelfgekozen foto's en biografieën. De nieuwe knop leest de authors.yaml van elke server en haalt terug wat hier ontbreekt, foto's inbegrepen. Wat je op dit toestel later hebt aangepast wordt niet overschreven.
- **Het thuisscherm is bij het starten meteen gevuld.** Tot nu toe keek je bij elke start een tel of twee naar een draaiend rondje; de rijen van de vorige keer worden nu bewaard en direct getoond, terwijl ze op de achtergrond worden ververst. Wissel je van server, dan begint het scherm bewust wél leeg — anders zou je de boeken van je vorige bibliotheek zien staan.

## 4.44 — 2026-09-04

- **De uitgeverij is nu een ingang naar je bibliotheek.** Tik in de details van een boek op de uitgeverij en je ziet alle boeken die je van die uitgeverij hebt — ook wanneer de naam per boek anders geschreven staat ("Prometheus", "Uitgeverij Prometheus", "Prometheus/Bert Bakker").
- **Bij de uitgeverij staat nu ook een stuk geschiedenis.** Tot nu toe was er hooguit één regel ("Nederlandse uitgeverij"); daar komt de achtergrond van het Wikipedia-artikel bij, in de taal waarin de app draait en anders in het Engels. Is het een lang verhaal, dan staat het ingeklapt met een knop om verder te lezen. Uitgeverijen die je al eerder hebt bekeken krijgen die tekst er vanzelf bij zodra je online een boek van ze opent; ondertussen blijft staan wat er al was, ook zonder verbinding.

## 4.43 — 2026-09-04

- **Uitgeverijen met een generiek woord in hun naam worden weer gevonden.** Namen als "Standaard Uitgeverij" leverden geen website, oprichtingsjaar of logo op: de app zocht alleen op de ingekorte naam, en die is voor zulke uitgeverijen te algemeen om iets te vinden. Er wordt nu eerst op de volledige naam gezocht en pas daarna op de korte vorm. Uitgeverijen die hierdoor eerder gemist werden, krijgen bij het volgende boek dat je opent vanzelf een nieuwe kans.

## 4.42 — 2026-09-04

- **De inhoudsopgave blijft nu ook op een echt toestel openstaan.** De vorige poging in 4.41 loste het stapelen van twee sheet-presentaties op, maar op een toestel kon de inhoudsopgave alsnog verdwijnen bij een WebView-, audio-, anker- of layoutwijziging. Ze draait daarom niet langer als een systeem-sheet, maar als een eigen laag binnen de lezer die alleen sluit via een hoofdstukkeuze of **Klaar**.

## 4.41 — 2026-09-04

- **De inhoudsopgave blijft weer openstaan.** In 4.40 kon ze verschijnen en meteen weer dichtklappen. De lezer gebruikte twee sheet-presentaties naast elkaar, en een toestandswijziging tijdens het openen kon de ene wegtrekken; dat is nu één presentatie. Ook de hoogtemeting van het bedieningspaneel schrijft alleen nog als er werkelijk iets verandert.

## 4.40 — 2026-09-04

- **Eén sluitknop, overal op dezelfde plek.** Elke lezer had zijn eigen uitgang: een tekstknop linksboven bij PDF, strips en luisterboeken, en in de EPUB-lezer helemaal geen zichtbare knop tot je het verborgen paneel had gevonden. Nu staat in alle lezers hetzelfde kruisje rechtsboven.
- **De leesbediening is te vinden zonder te zoeken.** Rechtsonder in de EPUB-lezer staat een klein bedieningsicoon. De tik onderin blijft werken, maar was tot nu toe de enige ingang en niets liet zien dat die er was.
- **Het bedieningspaneel past altijd op het scherm.** Met de weergave-instellingen uitgeklapt, actieve audio en een grote tekstinstelling kon het paneel hoger worden dan het scherm, waardoor de bovenste knoppen — sluiten en de inhoudsopgave — buiten beeld vielen. Het paneel scrollt nu binnen het scherm; past alles, dan verandert er niets.
- **De schuif bedient het hele boek.** De teller toonde de boekpagina terwijl de schuif eronder alleen het huidige hoofdstuk doorliep: naar het einde slepen bracht je naar het hoofdstukeinde in plaats van het boekeinde. Beide gebruiken nu dezelfde schaal, en de schuif verschijnt ook in doorlopende scrollmodus.
- **De inhoudsopgave houdt tussenkoppen.** Boeken met meerdere hoofdstukken in één bestand toonden één regel per bestand, en kiezen sprong altijd naar het begin daarvan. Elke tussenkop is nu een eigen regel die naar de juiste plek springt, met de niveaus zichtbaar ingesprongen.
- **Ingesproken boeken slaan geen hoofdstukken meer over.** Ontbrak de audio bij één hoofdstuk, dan stopte het afspelen daar — ook als alle hoofdstukken erna wél ingesproken waren. Vooruit en terug zoeken nu allebei het eerstvolgende hoofdstuk mét audio; een onleesbaar fragment wordt overgeslagen in plaats van dat het afspelen vastloopt.
- **Het aantal boeken bij een schrijver klopt weer** nadat je er een verwijdert of het auteursveld aanpast.
- EPUB-voorlezen en EPUB3 Media Overlays beginnen nu bij de zichtbare leespassage in plaats van vooraan in het hoofdstuk. Exacte tekstoffsets en SMIL-ankers krijgen voorrang; oudere EPUB's vallen voorspelbaar terug op de hoofdstukvoortgang. Bladeren of scrollen terwijl audio actief is verplaatst de audio mee, en de markering onderscheidt herhaalde zinnen op hun inhoudspositie.
- Interactieve inhoud in EPUB's is niet langer afgedekt door schermbrede readerlagen. Voetnoot- en hoofdstuklinks, knoppen, eenvoudige formulieren en video-/audiobediening krijgen nu voorrang; afbeeldingen en EPUB-geluidstriggers blijven werken zonder dubbele afhandeling. Swipen op gewone tekst bladert nog steeds, de onderste tikzone opent de bediening en een terugknop brengt je na een interne link terug naar de oorspronkelijke passage. Externe links openen uitsluitend via het veilige systeembeleid voor http en https.
- Doorlopend scrollen in de EPUB-lezer loopt nu automatisch vooruit en achteruit over hoofdstukgrenzen. De aangrenzende passage wordt als inhoudsanker hersteld, VoiceOver volgt dezelfde grensroute en de lezer houdt maximaal één spine-hoofdstuk tegelijk geladen. Scrollmodus schrijft bovendien niet langer een fictieve meting van één pagina over de echte paginatelling heen.

## 4.39 — 2026-09-01

- Een vers geïmporteerd lokaal boek wordt op een schone installatie nu bij de eerste algemene bibliotheekquery in SQLite opgenomen, ook als de catalogus de oorspronkelijke importmelding nog niet kon ontvangen. Het boek verschijnt daardoor meteen in Start, Alle boeken, Schrijvers, Series, Strips of Luisterboeken en hoeft niet eerst bewerkt te worden.
- De EPUB-lezer bewaart de zichtbare tekstpositie voortaan als inhoudsgebonden tekenlocatie met hoofdstuk-href en lokale progressie, niet als een paginanummer uit de huidige layout. Lettergrootte, leesfont, regelafstand, thema, kolommen, rotatie en schermformaat projecteren daardoor opnieuw naar dezelfde passage. Bestaande `grimmory:ch;pg`-posities migreren na de eerste weergave en echte EPUB-CFI's worden niet langer genegeerd.

## 4.38 — 2026-09-01

- Een bibliotheek met uitsluitend lokale, geïmporteerde boeken krijgt nu dezelfde volledige hoofdnavigatie als een serverbibliotheek: Start, Alle boeken, Schrijvers, Series, Strips en Luisterboeken. De bron- en bereikbaarheidscontrole draait voortaan ook op de compacte iPhone-indeling; eerder zat die alleen aan de iPad-sidebar, waardoor op iPhone soms uitsluitend **Lokale boeken** en **Meer** overbleven.

## 4.37 — 2026-09-01

- Een boek dat je vanuit de rechterkolom kiest met **Downloaden en openen** blijft nu open. De download ververst nog steeds de bibliotheek, maar de reader houdt voortaan zijn eigen vaste momentopname van boek, bestand, formaat en voortgangsbron; een lijstverversing kan hem daardoor niet meer na enkele tellen sluiten of naar een ander boek laten springen.
- De foutgevoelige WebDAV-verbindingscontrole, gerichte mapscan, volledige scan, checkpoints en indexsynchronisatie zijn uit de grote bibliotheekfacade gehaald en draaien nu als afzonderlijk geteste onderdelen. Een mislukte catalogusbatch, checkpoint of afrondingswrite kan niet langer als een voltooide scan worden gemeld of opruiming starten; annuleren tijdens het afronden ruimt eveneens niets op.
- De verantwoordelijkheden voor WebDAV-catalogusgegevens, gebruikerscorrecties, omslagen, verrijkingswachtrij en gedeelde indexbestanden hebben nu afgedwongen schrijfpoorten rond één databaseactor. Daarmee blijven transacties atomair terwijl scan- en herstelgedrag rechtstreeks in de gewone testsuite kan worden gecontroleerd.

## 4.36 — 2026-08-31

- De eerste opening van Schrijvers en Series is sneller bij grote bibliotheken. SQLite groepeert, zoekt en sorteert nog steeds de volledige catalogus, maar levert alleen de zichtbare pagina aan het scherm; auteurs en omslagen van series worden eveneens uitsluitend voor die pagina opgebouwd.
- Het luisterboekscherm toont de eerste pagina meteen en vult de lijst daarna verder aan. Ook Start toont iedere rij zodra die eigen query klaar is, zodat een trage sectie de rest van het scherm niet langer tegenhoudt.
- De bereikbaarheidstest en automatische metadata-verrijking beginnen pas nadat de lokale index en het eerste scherm tijd hebben gehad om te laden. De achtergrondwachtrij draait bovendien met lagere prioriteit, zodat koud openen niet met onderhoudswerk concurreert.

## 4.35 — 2026-08-31

- Wisselen tussen Start, Alle boeken, Schrijvers, Series, Strips, Luisterboeken en bronoverzichten begint niet meer telkens vanaf een leeg scherm met een grote laadrotator. De app toont de laatst geladen SQLite-resultaten direct en ververst verouderde inhoud op de achtergrond; taalfilters, zoekopdrachten en sorteringen houden daarbij elk hun eigen resultaat.
- Een bezoek aan een bibliotheekscherm start niet langer zelf een WebDAV-bereikbaarheidscontrole of volledige achtergrondverrijking. Dat werk wordt één keer appbreed gecoördineerd, zodat navigeren niet met NAS-verkeer en databasewerk concurreert.

## 4.34 — 2026-08-30

- Het opslagoverzicht telt alleen echte boek- en luisterboekbestanden mee en rekent downloads van een Grimmory-server bij de juiste categorie. Uitgepakte EPUB-caches worden nu meteen verwijderd met het lokale boek; achtergebleven caches uit oudere versies worden bij de eerste start eenmalig opgeruimd. Daardoor kan **Boeken** niet meer ruim een gigabyte blijven melden nadat alle lokale boeken zijn verwijderd.
- Het seriescherm toont bij ieder boek voortaan de reeks en het deelnummer, en houdt de boeken in leesvolgorde: eerst op deelnummer, bij gelijke nummers op titel en boeken zonder nummer achteraan.
- Import, OPDS, WebDAV en Grimmory-downloads bewaren voortaan dezelfde volledige metadataset. Bestandsmetadata en cataloguscorrecties blijven als aparte lagen bewaard; taal, beschrijving, reeks, genres, ISBN, bijdragers, rechten, doelgroep, paginatal en ComicInfo verdwijnen daardoor niet meer door de gekozen downloadroute of een latere armere lijstverversing. Oudere onvolledige Grimmory-sidecars worden aangevuld zodra de server weer bereikbaar is.
- Schrijvers samenvoegen laat nu vooraf zien hoeveel groepen en schrijfwijzen kunnen worden samengevoegd. Iedere volledige naamregel is een ruime tikzone en toont een lege of gevulde kroon, zodat de te behouden schrijfwijze direct en betrouwbaar gekozen kan worden.

## 4.33 — 2026-08-30

- Opstarten en wisselen tussen bibliotheekschermen is lichter: de app decodeert en sorteert bij de opstartcontrole niet meer de volledige lokale bibliotheek, ComicInfo-verrijking gooit geen ongewijzigde taal- en schrijversfacetten meer weg en veroorzaakt niet langer een algemene herlaadronde. Ook een dubbele herlaadactie in Schrijvers is verwijderd.
- De stripeditor toont bij Serie alleen nog het deelnummer. Het verwarrende veld **Totaal** is verdwenen; een bestaande `Count` in `ComicInfo.xml` blijft gewoon behouden en een metadatazoekresultaat kan hem nog steeds bijwerken.
- Een bewust leeggemaakt stripveld wordt nu ook uit `ComicInfo.xml` verwijderd, terwijl een veld dat een online bron niet levert bestaande metadata ongemoeid laat. Dit geldt voor lokale en WebDAV-strips via dezelfde writer.
- Batchverrijking schrijft een gekozen uitgever en verschijningsjaar nu werkelijk naar de WebDAV-catalogus en, wanneer gevraagd, naar het boekbestand. Eerder stonden deze wijzigingen wel in het voorstel maar bereikten ze de schrijfroute niet.

## 4.32 — 2026-08-30

- De Grand Comics Database-zoeker zoekt na de reeks nu gericht naar het exacte stripnummer. Een GCD-kandidaat kan daardoor de echte albumtitel, publicatiejaar, land, uitgever, paginatal, synopsis, genres, makers en cover tonen; hoofdissues gaan vóór herdrukvarianten en de aanvraag blijft tot vijf details begrensd.
- Stripdetails lezen, tonen en bewerken nu rijke ComicInfo 2.0-metadata: uitgavegegevens, makersrollen, verhaalbogen, personages, teams, locaties, technische gegevens en beoordelingen. De informatie blijft bewaard in SQLite en de optionele serverindex en wordt via dezelfde centrale writer veilig naar lokale en WebDAV-CBZ-bestanden geschreven; ontbrekende API-velden laten bestaande waarden ongemoeid.
- Een handmatig gewijzigd deelnummer van een WebDAV-strip blijft nu staan. Eerder werd alleen een gewijzigde reeksnaam als correctie gemarkeerd; daardoor verscheen een nieuw nummer kort in beeld en won bij de volgende catalogusverversing opnieuw de oude waarde.

## 4.31 — 2026-08-29

- De online stripzoeker herkent nu ook het generieke Grimmory-type CBX en CB7, niet alleen CBZ en CBR. Grand Comics Database staat bij een strip vóór Apple Books en wordt ook geraadpleegd als er al een reeks in ComicInfo staat. Een gevonden reeks en deelnummer worden bij een Grimmory-serverboek en bij batchverrijking voortaan werkelijk opgeslagen en direct in het scherm bijgewerkt.

## 4.30 — 2026-08-29

- Een boek dat je vanuit de rechterkolom bewerkt verandert nu direct mee in de middelste boekenlijst. Een bibliotheekmelding die tijdens pagineren binnenkomt wordt daarna alsnog verwerkt, en herladen springt niet meer terug naar het eerste boek.
- Bij een luisterboek heet de voortgang in de rechterkolom en op de detailpagina voortaan **Luistervoortgang** in plaats van **Leesvoortgang**.
- Boeken zonder reeks kunnen via de metadatazoeker nu een reeks en deelnummer uit Wikidata krijgen. De app volgt de taal van het boek, houdt een handmatige correctie altijd intact en gebruikt waar mogelijk de schrijfwijze die al in je bibliotheek staat.
- Schrijvers uit verschillende online bronnen worden betrouwbaarder gekoppeld via hun NTA-, VIAF-, GND-, ISNI-, BnF-, Wikidata- en Open Library-identiteiten. Daardoor is een gelijkende naam veel minder snel genoeg om de gegevens of foto van de verkeerde persoon over te nemen.
- De onderhoudsactie voor schrijvers gebruikt nu dezelfde rijke bronnen als handmatig zoeken, werkt ook zonder WebDAV-server en bewaart de gevonden identiteiten. De aanvragen worden gedoseerd; bij afknijpen of volledige bronuitval stopt de ronde met een zichtbare melding in plaats van stil door te lopen.
- Strips kunnen metadata opzoeken in de Grand Comics Database. Reeks, nummer, totaal aantal delen en uitgever worden als herkenbare GCD-kandidaat aangeboden en kunnen ook naar `ComicInfo.xml` in een lokaal of WebDAV-CBZ-bestand worden geschreven.
- Grote bibliotheken worden sneller in SQLite bijgewerkt doordat terugkerende database-instructies worden hergebruikt. In de releaseproef daalde het schrijven van 100.000 rijke boekrecords van 41,0 naar 25,2 seconden; taal- en schrijversgroepen worden vooraf opgebouwd en daarna hergebruikt.

## 4.29 — 2026-08-29

- Na het bewerken van een boek vanuit een schrijver wordt de boekenlijst van die schrijver meteen opnieuw uit de catalogus geladen. Titel, taal en schrijver blijven daardoor niet meer oud totdat je het scherm of de app opnieuw opent.
- Tijdelijke onbereikbaarheid van een WebDAV-server wordt niet meer aangezien voor ontbrekende verwijderrechten. Verwijderen blijft beschikbaar wanneer schrijfrecht eerder is vastgesteld, terwijl een onbekende of losgekoppelde server een duidelijke melding geeft.
- De Release-build is weer schoon onder de volledige Swift 6-concurrencycontrole. Omslagcache, bestandswrites, tijdelijke bestanden, verwijderrondes en parallelle zoekresultaten hebben nu expliciete, controleerbare isolatie.

- Boekmetadata heeft nu één gelaagde schrijfroute voor losse bewerkingen, bulk, verrijking en auteurs-/seriesamenvoeging. Handmatige waarden winnen per veld van geaccepteerde externe metadata en bestandsmetadata; ontbrekende API-velden wissen niets. Schrijven naar EPUB/PDF/CBZ rapporteert pas succes nadat het bestand veilig is vervangen, en een zelfgekozen omslag blijft buiten de wisbare covercache bewaard.
- Een WebDAV-luisterboek dat van één bestand naar meerdere delen groeit behoudt nu zijn identiteit. Favoriet, collectie, luistervoortgang en omslag blijven gekoppeld; een onbekend of vervangen bestand kan die identiteit niet zomaar erven.
- Grote reeksen bibliotheekmeldingen blijven nu aantoonbaar begrensd: duizenden WebDAV-indexwijzigingen starten geen lokale bestandsscan, terwijl duizenden lokale imports of verwijderingen tot één scanronde worden samengevoegd. De echte productiemeldingen delen voortaan één expliciete, geteste domeingrens; vijfduizend wijzigingen worden ook in de zichtbare boekenlijsten tot precies één schermverversing gebundeld.
- Bij het verplaatsen of hernoemen van een map met dubbele boeken blijft nu aantoonbaar het exemplaar zichtbaar dat je bij het ontdubbelen koos. Ook de winnaar krijgt een padonafhankelijk kenmerk; migratie van oudere catalogi en groepen met drie of meer kopieën kiezen niet langer op toevallige databaserijvolgorde.
- Handmatige boekcorrecties zijn nu volledig verliesvrij bij een herscan, catalogusherbouw en migratie van een bestaande database: ook meerdere auteurs, bewust leeggemaakte velden, genres, ISBN en bijdragers blijven behouden. Een fout bij het vooraf redden van gegevens wordt niet langer ten onrechte als een geslaagd herstel gemeld.
- Vastgelegd welk onderdeel eigenaar is van boekmetadata, gebruikerscorrecties, schrijversgegevens, omslagen, voortgang, favorieten, collecties, scanstatus en tijdelijke bestanden. De contracttest koppelt iedere SQLite-gebruikersoverlay nu aan haar concrete tabel en bewijst via een echte catalogusherbouw dat handmatige boekcorrecties, genegeerde dubbelen en schrijversprofielen behouden blijven.
- Tijdelijke bestanden zijn nu ook racevrij bij gelijktijdige indexuploads en meerdere geopende stripvensters: registratie gebeurt vóór de eerste schrijfactie, gedeelde paden tellen hun gebruikers en een werkmap wordt pas verwijderd wanneer niemand hem meer gebruikt.
- Een meerdelig WebDAV-luisterboek behoudt ook na een gedeeltelijk mislukte verwijdering zijn identiteit wanneer één bekende track overblijft; favorieten, collecties en luistervoortgang blijven daardoor na de volgende scan gekoppeld.
- De zichtbare teller van een hervatte WebDAV-scan wordt nu samen met de mappenwachtrij in het echte checkpoint bewaard en kan bij het afronden niet meer kort teruglopen.

## 4.28 — 2026-08-28

- **Een luisterboek van meerdere bestanden verwijderen haalt nooit meer de hele map leeg.** De map is bij zo'n boek het "adres", en die verwijderen nam alles mee wat er verder in stond — een omslag, aantekeningen, een ander boek. Nu gaan precies de audiobestanden van dat boek weg, en de map alleen als er aantoonbaar niets meer in staat.
- **Lukt het verwijderen maar half, dan klopt je bibliotheek daarna met wat er echt nog staat.** Eerder bleef het boek alle onderdelen vermelden terwijl een deel al van de NAS was.
- **Je eigen correcties overleven het opnieuw opbouwen van de catalogus.** Titel, schrijver, taal, samenvatting, reeks, uitgever en genres die je zelf hebt aangepast zonder ze naar het bestand terug te schrijven, kwamen daarbij niet terug — een scan leest immers het bestand dat je juist corrigeerde. Schrijversprofielen en weggestreepte dubbelen worden net zo behandeld.
- **Weggestreepte dubbele boeken blijven weg**, ook na een synchronisatie, een herstel vanaf de server, of nadat je het bestand hebt verplaatst of hernoemd.
- **Schrijversgegevens werken nu ook zonder NAS-server.** Bio, foto, website en identiteiten zijn bibliotheekbreed en werden zonder server niet geladen; opslaan bouwde dan een leeg profiel over je gegevens heen. Het bewerkscherm wacht nu tot je gegevens ingeladen zijn voordat je kunt opslaan.
- **Bij een online gekozen schrijversfoto wordt bewaard waar hij vandaan komt**, met een verwijzing naar de Wikimedia-bestandspagina waar de maker en de licentie staan. Dat staat onder het portret in het schrijversscherm. Kies je daarna een eigen foto, dan verdwijnt de oude foto én zijn bronvermelding.
- **"Deze map doorzoeken" ruimt niets meer op als de map niet goed te lezen was.** Een share die tijdelijk een lege lijst teruggeeft, wiste eerder de boeken die eronder stonden. Een map die werkelijk leeg is wordt na een tweede scan alsnog opgeruimd.
- **De app blijft vlot bij het importeren of verwijderen van veel boeken.** Elke wijziging startte een volledige scan van je toestelopslag; die worden nu gebundeld tot één ronde.
- **Een hervatte scan telt door** in plaats van opnieuw vanaf nul, zowel op het scherm als in het eindverslag.
- **Tijdelijke bestanden worden alleen nog opgeruimd als ze van Grim Reader zijn** en er niet aan gewerkt wordt. Een lopende import of upload wordt niet meer onder zijn eigen voeten weggehaald, en bestanden van andere apps worden met rust gelaten.
- De catalogus gaat weer mee in de iCloud-backup; daar staan inmiddels gegevens in die een herscan niet terughaalt.
- Bestanden verplaatsen werkt nu ook wanneer de app op het tweede serveradres zit.
- Pseudoniemen van meerdere woorden uit de KB-schrijversbron blijven heel ("Mary Westmacott" werd "Mary" en "Westmacott").

## 4.27 — 2026-08-27

- **De knoppen om gekozen boeken aan te passen of te verwijderen zijn weer zichtbaar.** Ze stonden in de systeembalk onderin, en die gaat schuil achter de tabbalk van de app. Nu staan ze direct onder je selectie.
- **Bij het verwijderen van gekozen boeken kun je kiezen** of je ze van dit toestel haalt of van je NAS, net als bij één boek. Staat er ook iets bij dat op een Grimmory-server leeft, dan verschijnt daar een aparte knop voor.
- Het filter "Zonder taal" toonde in de selectiebalk een kaal streepje in plaats van zijn naam.

## 4.26 — 2026-08-27

- **Kiezen van meerdere boeken wijst zichzelf beter.** Zodra je begint te kiezen staat er boven de lijst hoeveel je hebt gekozen, een knop om alles of niets te kiezen, en een duidelijke knop **Gereed**. Die laatste zat rechtsboven tussen de andere knoppen en was op een iPhone makkelijk te missen.
- **Alles kiezen kan nu ook zonder taalfilter.** Die knop verscheen alleen als je op een taal had gefilterd, terwijl hij het zonder filter net zo goed doet.

## 4.25 — 2026-08-27

- **Een scan ruimt niet meer op als hij verdacht weinig ziet.** Kon een server maar een handjevol boeken tonen — bijvoorbeeld omdat een gedeelde map niet beschikbaar was — dan werd de rest als "verdwenen" beschouwd en uit je bibliotheek gehaald. Voortaan houdt Grim Reader dat tegen en zegt hij wat hij zag en wat er stond, zodat je eerst kunt kijken wat er met de server aan de hand is.
- **Nieuw: "Boekenindex van de servers terugzetten"** in Onderhoud. Zijn er boeken uit je bibliotheek verdwenen, dan haalt deze knop ze terug uit de index die op je server staat. Wat je op dit toestel hebt aangepast blijft daarbij staan.
- **De app bevriest niet meer bij het één voor één verwijderen van boeken.** Bij elke verwijdering werd de hele bibliotheek opnieuw ingelezen, en herlaadden alle lijsten tegelijk. Nu gebeurt dat op de achtergrond en worden opeenvolgende wijzigingen samengevat.
- **De praktijkmeting is uit Onderhoud verdwenen**, en bovenaan die sectie staat nu duidelijk dat deze hulpmiddelen je bibliotheek veranderen en dat sommige acties niet ongedaan te maken zijn.
- Acht meldingen die nog in het Nederlands verschenen — foutteksten over de index en de server — zijn nu ook in het Engels beschikbaar.

## 4.24 — 2026-08-27

- **De taalbalk staat er nu altijd, ook bij één taal — en er is een filter "Zonder taal".** Daarmee vind je in één tik de boeken waar nog geen taal bij staat, wat precies de boeken zijn die je wilt aanvullen. Je kunt het ook combineren: Nederlands én de boeken zonder taal.
- **De gegevens van een schrijver zijn nu te corrigeren.** Geboortejaar, plaatsen, nationaliteit, beroepen, prijzen en website staan als velden in het bewerkscherm. Klopt er iets niet uit de bronnen, dan pas je het aan — en een volgende zoekopdracht overschrijft jouw tekst niet.
- **Schrijversgegevens en -foto's reizen mee naar een tweede apparaat.** De nieuwe velden staan in de `authors.yaml` op je server, en je zelfgekozen foto's komen in een map ernaast te staan.
- **Je eigen schrijversfoto's konden verdwijnen.** Ze stonden in een map die iOS mag legen als de opslag krap wordt, en die niet meegaat in de iCloud-backup. Ze staan nu bij de rest van je gegevens.
- **Je handwerk gaat weer mee in de iCloud-backup.** De catalogus werd overgeslagen omdat hij "opnieuw op te bouwen" was, maar er staan inmiddels ook aangepaste schrijversgegevens in en welke dubbele boeken je hebt opgeruimd. Dat komt met een nieuwe scan niet terug.

## 4.23 — 2026-08-27

- **Schrijversgegevens worden niet meer bij het openen opgehaald.** Grim Reader ging tot nu toe het internet op zodra je een schrijver opende zonder bewaarde gegevens. Dat gebeurt niet meer: alles komt uit je eigen bibliotheek, en ophalen doe je zelf.
- **Daarvoor in de plaats staat er een knop "Gegevens ophalen"** in het schrijversscherm. Die vult alleen lege velden aan — een biografie of foto die je zelf hebt gekozen blijft staan. Vindt hij niets, dan zegt hij dat.

## 4.22 — 2026-08-27

- **Een bewerking is meteen zichtbaar.** Paste je een boek aan, dan bleef het scherm waar je stond de oude titel tonen tot je zelf ververste. Alle boekenlijsten en de rechterkolom bewegen nu mee: Alle boeken, de bibliotheeklijst, schrijvers, series, collecties, favorieten, luisterboeken en het startscherm.
- **Een schrijver krijgt niet langer de biografie en foto van iemand anders.** Grim Reader zocht op Wikipedia in de tekst van artikelen in plaats van op de naam, en nam de eerste treffer over. Bij A.G. Riddle leverde dat de foto en het levensverhaal van Val Kilmer op. Er wordt nu gecontroleerd of het gevonden artikel werkelijk over die schrijver gaat — en zo niet, dan blijft het veld leeg. Dat is beter dan een geloofwaardige onwaarheid.
- **Meer over een schrijver:** geboorte- en sterfplaats, literaire prijzen en een aantikbare link naar zijn eigen website. Die stonden al in Wikidata, maar werden niet opgehaald.

## 4.21 — 2026-08-26

- **Apple Books is erbij gekomen als boekenbron, en wordt als eerste geraadpleegd.** Voor Nederlandse uitgaven is dat verreweg de rijkste gratis bron: een Nederlandstalige beschrijving, genres, het jaar van uitgifte en een omslag. De nationale bibliotheek blijft ernaast staan voor wat Apple niet levert — ISBN, uitgever, omvang en serie — en dezelfde uitgave uit beide bronnen wordt één treffer met het beste van allebei.
- **Er wordt gezocht in de winkel die bij het boek hoort.** Een Nederlands boek in de Nederlandse, een Frans boek in de Franse. Weet de app de taal niet, dan die van jou. Dit was de reden dat er zelden een omslag werd gevonden: er werd altijd in de Amerikaanse winkel gezocht, en die kent de Nederlandse uitgaven grotendeels niet.
- **Omslagen worden ook op ISBN gezocht.** Dat wijst precies jouw editie aan in plaats van de hele familie eromheen.
- **Bij elk zoekresultaat staat nu waar het vandaan komt.**
- **Opgehaalde boekdetails verdwijnen niet meer** als je een ander boek kiest en terugkomt.

## 4.20 — 2026-08-26

- **Een aangepaste zoekterm werkt nu echt.** Vond Grim Reader niets en paste je de zoekterm aan — precies wat het scherm je aanraadt — dan bereikte die aanpassing alleen de algemene bronnen. De Koninklijke Bibliotheek bleef zoeken op de titel zoals die in het bestand staat, en dat is meestal juist de reden dat er niets gevonden werd.
- **Rommel in de titel wordt weggelaten bij het zoeken.** Een titel uit een bestandsnaam sleept van alles mee: het jaartal vooraan, de oorspronkelijke titel tussen haakjes, een formaat- of taalaanduiding. Daar vindt een catalogus niets bij. Grim Reader zoekt nu op de kale titel, en je ziet in het zoekveld waarop gezocht wordt zodat je het kunt bijstellen.
- **Schrijvers worden veel vaker gevonden.** Staat een schrijver in je bibliotheek als "Achternaam, Voornaam" — zoals catalogi en veel e-boeken hem bewaren — dan vonden Wikidata en Wikipedia daar niets bij. De naam wordt nu omgedraaid voor de bronnen die dat nodig hebben.
- **VIAF is als bron vervallen**; die dienst weigert al zijn verzoeken en liet zonder melding een deel van de resultaten wegvallen. De naamvarianten die het leverde komen nu uit de Koninklijke Bibliotheek, inclusief pseudoniemen.
- **Sorteren in het serieoverzicht doet weer wat het zegt.** Op aantal boeken, naam, recent toegevoegd of voortgang — geen van vieren werkte, alleen bij "Naam" viel dat niet op.

## 4.19 — 2026-08-26

- **Nederlandse boeken worden veel vaker gevonden.** Grim Reader vraagt de Koninklijke Bibliotheek nu ook als de taal van een boek nog niet bekend is — en dat is precies de situatie waarin je metadata gaat zoeken. Hij raadt de taal uit de titel; zit die gok ernaast, dan gebeurt er niets bijzonders en zoekt hij verder zoals eerst. Ter illustratie: van "De zeven wijzerplaten" van Agatha Christie kent de KB zeventien uitgaven, terwijl Open Library er geen enkele heeft.
- **Schrijversgegevens uit de Nederlandse Thesaurus van Auteursnamen.** Bij "Ook online zoeken" wordt nu ook de naamsautoriteit van de KB geraadpleegd: een Nederlandstalig levensbericht, geboorte- en sterfjaar en pseudoniemen. Daar hangt vaak een Wikidata-verwijzing aan, en daarmee komt ook de foto binnen. Staat de app in het Nederlands, dan wint een Nederlandse tekst voortaan van een langere Engelse.
- **Voorlezen werkt nu ook bij Nederlandse boeken die niet in UTF-8 zijn opgeslagen.** Bij zulke boeken — vooral oudere uitgaven — kwam er geen tekst uit het bestand, waarna het voorlezen zonder melding niets deed terwijl het boek gewoon te lezen was. Grim Reader herkent de tekencodering nu zelf. En als er werkelijk geen tekst te halen valt, zegt hij dat voortaan in plaats van stil te blijven.
- **Meerdere boeken in één keer verwijderen.** Kies je meerdere boeken, dan staat er naast "Aanpassen" nu een prullenbak. Je kiest of je de kopieën van dit toestel weghaalt — die zijn opnieuw te downloaden — of de bestanden definitief van je NAS. Met een teller en een stopknop, en zonder schrijfrechten is de NAS-optie uitgeschakeld met de reden erbij.

## 4.18 — 2026-08-26

- **Het boekmenu zit nu ook in de schermen waar het nog ontbrak:** bij een schrijver, in de boekenlijst van een bibliotheek, bij zoekresultaten op het startscherm en bij luisterboeken. Houd een boek ingedrukt om het aan een collectie toe te voegen of te verwijderen — van dit toestel, van je NAS of van de server, net wat er bij dat boek kan.

## 4.17 — 2026-08-26

- **Na het opruimen van dubbele boeken wordt je bibliotheek niet opnieuw doorzocht.** Dat gebeurde wel, en bij een grote bibliotheek kostte dat minuten wachten op iets wat de app al wist: van een opgeruimde groep blijft één versie over, dus die groep is geen groep meer. Breek je het opruimen halverwege af, dan blijft de rest van de lijst gewoon staan.

## 4.16 — 2026-08-26

- **Het ontdubbelen bevriest niet meer.** Bij een grote bibliotheek liep de app vast zodra hij dubbele boeken ging zoeken: het wegen van de versies deed per vergelijking een schijfcontrole, en dat liep op de hoofdthread. Het vergelijken gebeurt nu op de achtergrond en elke versie wordt nog maar één keer gewogen.
- **Je ziet nu wat hij doet, en je kunt stoppen.** Het scherm toont de fase — boeken ophalen, vergelijken — met een teller erbij, en er is een stopknop tijdens zowel het zoeken als het opruimen. Tijdens het opruimen zie je hoeveel boeken er al weg zijn.
- **"Alles selecteren" staat nu standaard uit**, zoals bij schrijvers samenvoegen. Een lijst waarin alles al aanstaat nodigt uit tot één tik op opruimen zonder te kijken, en daar verdwijnen bestanden van je NAS mee.

## 4.15 — 2026-08-26

- **Dubbele boeken opruimen.** Onder Instellingen > Onderhoud servers zoekt Grim Reader boeken die meer dan één keer in je bibliotheek staan — zelfde titel én schrijver, waarbij hoofdletters, accenten en leestekens niet meetellen — en stelt per groep voor welke versie je houdt. Die keuze kijkt naar hoeveel er is ingevuld, of er een omslag is en welk formaat het is, en staat erbij zodat je ziet waarom. Je kunt per groep een andere versie kiezen of alles in één keer selecteren.
- **Ook zonder schrijfrechten bruikbaar.** Zijn de bestanden op je server niet te verwijderen, dan staat die schakelaar uit met de reden erbij. De niet-gekozen versies verdwijnen dan alleen uit je bibliotheek — en komen bij een volgende scan niet terug, ook al staan de bestanden er nog.
- **Hetzelfde boekmenu in elk scherm.** Toevoegen aan een collectie, van dit toestel verwijderen, van de NAS verwijderen en van de server verwijderen zitten nu overal waar een boek staat. Wat je ziet hangt af van het boek: van de NAS alleen bij een server waar de app op mag schrijven, van de server alleen met beheerdersrechten.
- **"Van dit toestel verwijderen" is nieuw.** Op een server waar je niet mag schrijven was dat het enige wat je kon opruimen, en het kon nergens. Bij een boek dat ook op een server staat gaat alleen de kopie weg; bij een boek dat je zelf hebt geïmporteerd waarschuwt de app dat het echt weg is.

## 4.14 — 2026-08-25

- **Je kunt nu kiezen hoe lang omslagen bewaard blijven.** Bij een grote bibliotheek bewaart de app een omslag voor elk boek, terwijl je er maar een deel van bekijkt. In Instellingen > Opslag kies je tussen alles bewaren (zoals het was) of alleen wat je de laatste 7, 30, 90 of 365 dagen hebt gezien. Onder de keuze staat meteen hoeveel er buiten die termijn valt en wat het oplevert. Kom je zo'n boek weer tegen, dan wordt de omslag opnieuw opgehaald; je boeken en gegevens blijven ongemoeid.
- **De catalogus geeft niet meer op als hij even bezet is.** Er wordt op twee manieren in de database geschreven, en botsten die, dan gaf dat direct een fout in plaats van een korte pauze. Dat kon zich voordoen tijdens een scan terwijl je door je bibliotheek bladerde.

## 4.13 — 2026-08-25

- **Afgebroken downloads laten geen gigabytes meer achter.** Een download zet eerst een bestand in de tijdelijke map; bij een goede afloop verhuist dat naar je bibliotheek, maar bij een mislukking of als je hem afbrak bleef het staan — bij een strip of een luisterboekdeel honderden megabytes per keer, en niets ruimde het ooit op. Elke download ruimt nu zijn eigen bestand op, en bij het starten wordt opgeruimd wat er nog stond.
- **Omslagen en schrijversfoto's worden als HEIC bewaard.** Gemeten op echte omslagen scheelt dat nog eens 39% ten opzichte van JPEG, bij dezelfde kwaliteit. Bestaande omslagen worden omgezet zodra je ze comprimeert en houden ondertussen gewoon hun beeld. Kan een toestel geen HEIC maken, dan blijft het JPEG.
- **Omslagen van gedownloade en geïmporteerde boeken worden nu ook verkleind.** Die gingen buiten de verkleiner om en werden op volle grootte bewaard.
- **Een verwijderde server laat geen halve scanronde meer achter.** Voegde je diezelfde server later opnieuw toe, dan pakte de scan de oude ronde op en ruimde daardoor verdwenen boeken niet op.

## 4.12 — 2026-08-25

- **Het opslagscherm telt nu alles.** Het keek alleen naar de mappen die het zelf kent en sloeg de caches en tijdelijke bestanden over, waardoor het minder meldde dan je toestel. Het totaal komt nu uit de hele map van de app, met de bekende posten eraf getrokken — zo klopt de optelsom altijd.
- **Drie posten erbij, alle drie op te ruimen.** Uitgepakte boeken (elk EPUB dat je opent wordt uitgepakt en blijft staan zodat het de volgende keer meteen opent), overige caches (afbeeldingen van het web en voorleesbestanden) en tijdelijke bestanden (restanten van downloads die niet zijn opgeruimd). Er is een knop om die drie in één keer weg te gooien; ze worden vanzelf opnieuw gemaakt.

## 4.11 — 2026-08-25

- **Omslagen van verdwenen boeken worden opgeruimd.** Verdween een boek van je server, dan wiste de scan wel het boek uit de bibliotheek maar bleef de bewaarde omslag staan — voorgoed. Hetzelfde bij een boek dat verhuist naar een andere map. Bij een grote bibliotheek stapelt dat stil op. De scan ruimt ze nu mee op, en in Instellingen > Opslag verschijnt een knop zodra er omslagen zijn die bij geen enkel boek meer horen, met hoeveel het er zijn en wat het oplevert. Staat er niets in de catalogus, dan gebeurt er niets: dan is niet vastgesteld dát iets verweesd is.

## 4.10 — 2026-08-25

- **Een luisterboek van meerdere bestanden speelt weer af.** Zo'n boek wordt als één boek getoond, maar de tracklijst werd op sommige plekken niet meegelezen. De app dacht dan dat het boek uit één bestand bestond — en dat "bestand" is de map waar de delen in zitten. Afspelen deed niets, er was geen titel en bewerken lukte niet, terwijl de schrijver wél zichtbaar was.
- **Nietszeggende tags maken niet langer de titel kapot.** Bij luisterboeken met per hoofdstuk getagde bestanden werd het meest voorkomende album blind als boektitel genomen; staat daar overal een streepje, dan heette je boek een streepje. Een waarde moet nu door minstens de helft van de delen gedeeld worden en gaat door een zeef die streepjes, losse cijfers en verzamelnamen als "unknown" of "various" weigert. Zegt het album niets, dan blijft de mapnaam de titel. Dat voorkomt ook dat een hoofdstuknaam als schrijver in je bibliotheek belandt.
- **Alles wat opnieuw op te halen is blijft uit je iCloud-backup.** Niet alleen de omslagen en schrijversfoto's, maar ook de serverindexen en de catalogusdatabase. Bij een grote bibliotheek scheelt dat tientallen gigabytes in je backup. Je collecties en de schrijversfoto's die je zelf hebt gekozen blijven er wel in; die zijn niet terug te halen. In Instellingen > Opslag staat nu of het aanstaat.
- **Comprimeren werkt nu ook bij tienduizenden omslagen.** Het liep één bestand tegelijk en stopte zodra je het scherm verliet. Nu vier tegelijk, met een voortgangsbalk en een stopknop, en het gaat door als je wegnavigeert. Afbeeldingen worden iets kleiner bewaard dan eerst, wat bij een grote bibliotheek ruwweg de helft scheelt zonder zichtbaar verschil.

## 4.09 — 2026-08-25

- **Instellingen > Opslag laat zien waar de ruimte op je toestel heen gaat.** Per soort: luisterboeken, boeken, omslagen, schrijversfoto's, de catalogus en de rest, met een streepje voor de verhouding. Zonder dat is er geen antwoord op "de app neemt gigabytes in beslag" — en of dat nu gedownloade audio of omslagen zijn, maakt voor wat je eraan kunt doen alle verschil.
- **Omslagen en schrijversfoto's worden nu verkleind bewaard.** Wat er stond was wat de bron toevallig gaf: de omslag zoals hij in het EPUB zit, bij een strip de eerste pagina op volle scanresolutie, een portret op 800 pixels breed. In beeld komt daar een rastercel van een paar honderd punten van terecht. Nieuwe afbeeldingen worden meteen verkleind, en met één knop haal je ook wat er al staat door de verkleiner — inclusief teller van wat er is vrijgemaakt. Afbeeldingen met doorzichtigheid blijven ongemoeid, en wat al klein genoeg is wordt overgeslagen, zodat een tweede ronde geen kwaliteit kost.
- **Omslagen en foto's kunnen in één keer gewist worden.** Ze worden opnieuw opgehaald zodra je een boek of schrijver bekijkt. Je boeken, leesvoortgang, favorieten en zelf gekozen schrijversfoto's blijven ongemoeid.
- **De cachemappen gaan niet meer mee in je iCloud-backup.** Het zijn gegevens die opnieuw op te halen zijn; die hoeven je backup niet groter te maken. De catalogus blijft er bewust wél in, want daarin staan de nummers waar je favorieten en leesvoortgang aan hangen.

## 4.08 — 2026-08-25

- **Het tweede serveradres voor onderweg werkt nu echt.** In 4.07 werd er alleen naar dat adres uitgeweken als je toevallig de serverlijst in Instellingen had geopend; ging je meteen naar je boeken, dan bleef Grim Reader op het onbereikbare thuisadres proberen. Het uitwijken zit nu in elk verzoek: loopt de verbinding stuk, dan gaat het tweede adres eenmalig op de proef en wordt het bij succes onthouden. Bij het starten van de app wordt bovendien meteen uitgezocht welk van de twee antwoordt, zodat je niet eerst een time-out van tientallen seconden uitzit. Een afgekeurd wachtwoord telt niet als verbindingsprobleem, en werken beide adressen niet, dan krijgt het thuisadres bij de volgende poging weer de voorkeur.

## 4.07 — 2026-08-25

- **Een server kan nu een tweede adres krijgen voor onderweg.** Ben je niet thuis maar via Tailscale of een VPN met je NAS verbonden, dan wijkt Grim Reader uit naar dat tweede adres zodra het eerste niet antwoordt. Je bibliotheek verandert er niet van: er wordt niets opnieuw doorzocht en je leesvoortgang en favorieten blijven staan. Beide adressen moeten wel op dezelfde map wijzen — alleen het IP of de hostnaam mag verschillen.
- **Vanuit de mappenweergave kun je nu één map doorzoeken.** Handig als je één map met boeken hebt toegevoegd: dat scheelt de minuten die een volledige scan van een grote bibliotheek kost. Boeken buiten die map blijven ongemoeid, ook als daar intussen iets is verdwenen.
- **Zoeken in het schrijversscherm doorzoekt eerst je eigen bibliotheek.** Online bronnen zijn een aparte knop geworden, zodat je niet op Open Library, VIAF, Wikidata en Wikipedia hoeft te wachten voor de vraag die er meestal toe doet: staat deze schrijver er al onder een andere schrijfwijze?
- **Een schrijver kiezen neemt nu ook zijn beschrijving en foto over.** Eerder veranderde alleen de naam en bleven de gegevens van de vorige schrijver staan. Heeft de gekozen schrijver geen beschrijving, dan wordt dat veld leeggemaakt in plaats van de oude tekst te laten staan.
- **Meer schrijvers krijgen een foto bij het zoeken.** Treffers uit Open Library tonen nu hun portret, en wie er dan nog geen heeft krijgt er alsnog een uit Wikidata. Schrijvers die al in je bibliotheek staan tonen hun eigen foto in de zoeklijst.

## 4.06 — 2026-08-24

- **Mappen met meerdere audiobestanden verschijnen nu als één luisterboek.** Grim Reader groepeert MP3-, M4A-, M4B-, AAC- en OPUS-delen per diepste map, sorteert op disc-/tracktags met natuurlijke bestandsvolgorde als terugval en bewaart de afspeellijst in SQLite en `books.yaml`. De speler loopt zonder onderbreking door alle delen, bewaart één totale positie, toont de delenlijst en ondersteunt hervatbare downloads van het hele boek voor offline gebruik.
- **Bij schrijvers samenvoegen kun je nu ook ‘Achternaam, Voornaam’ behouden.** Een komma-naam en dezelfde naam in gewone volgorde komen in één groep. Naast het voornaam-eerstvoorstel toont Grim Reader een netjes opgemaakte komma-variant als afzonderlijke doelkeuze.

## 4.05 — 2026-08-24

- **Lokale downloads en imports worden nu crashveilig bewaard.** Grim Reader vervangt boekbestand, metadata en omslag als één transactie met automatisch herstel na een schrijffout of onderbroken app. Een bestaande leesbare kopie blijft behouden en onvolledige boek/metadata-paren verschijnen niet in de bibliotheek.
- **WebDAV-verrijking herstelt nu van tijdelijke leesfouten.** Een mislukte Range-aanvraag of download wordt niet langer als voltooid opgeslagen en verlaagt de openstaande teller niet. Korte storingen krijgen begrensde retries met wachttijd; bewust niet ondersteunde audioformaten blijven wel een geldige eindtoestand.
- **Lees- en luistervoortgang kan niet meer terugspringen door trage netwerkwrites.** EPUB, PDF, strips en audioboeken gebruiken één geordende wachtrij per boek en mediatype. Er loopt maximaal één PUT tegelijk, tussentijdse posities worden samengevoegd tot de nieuwste en een mislukte laatste positie krijgt begrensde retries.
- **Definitief verwijderde boeken verdwijnen nu overal.** Eén centrale cleanup verwijdert na een geslaagde Grimmory-, WebDAV-, import- of OPDS-delete de stabiele boeksleutel uit zowel favorieten als alle collecties. Een mislukte serverdelete of het verwijderen van alleen een offline kopie behoudt die koppelingen juist.
- **Oude zoekantwoorden kunnen actuele lijsten niet meer overschrijven.** Start en het moderne iPad-luisterboekenscherm gebruiken beheerde taken plus een monotone generatie voor zoekterm, taal, sortering en alle pagina's. Zelfs wanneer een backend te laat op annulering reageert, mag alleen de nieuwste aanvraag nog boeken, metadata, foutstatus of selectie wijzigen.
- **Grote bestanden blokkeren “Open met Grim Reader” niet meer.** Kopiëren, fingerprinting, boekgegevens/omslag uitlezen en crash-veilig opslaan draaien buiten de hoofdthread. De import toont de fasen kopiëren, lezen en opslaan, kan vóór het opslaan veilig worden geannuleerd en serialiseert gelijktijdig aangeboden bestanden.
- **Runtime-meldingen volgen nu werkelijk de app-taal.** Fouten, onderhoudsresultaten en automatisch gemaakte hoofdstuk- en deelnamen worden als gelokaliseerde strings opgebouwd in plaats van Nederlandse modeltekst. De vertaaltest bewaakt voortaan ook zichtbare String-state en bekende model-fallbacks, terwijl technische identifiers en logs buiten beschouwing blijven.

## 4.04 — 2026-08-24

- **Oude schrijvers verdwijnen nu betrouwbaar na hernoemen of samenvoegen.** Ook wijzigingen van alleen hoofdletters en alle schrijfwijzen die alleen in hoofdletters verschillen worden meegenomen. De auteurslijst, het open schrijversdetail, foto's en verrijkte profielen verversen direct en verhuizen naar de nieuwe naam.
- **Meerdere echte schrijvers blijven afzonderlijk bewaard.** SQLite, `books.yaml`, downloads en de EPUB-writer gebruiken voortaan een auteurslijst in plaats van tekst op komma's te splitsen. Daardoor blijft `Achternaam, Voornaam` één schrijver, terwijl alle afzonderlijke `dc:creator`-elementen wel behouden en gericht herschreven worden. Ook series toont namen met komma's correct.
- **De upgrade van bestaande schrijversindexen is veiliger.** De v9→v10-migratie herstelt fout gesplitste WebDAV-namen zonder echte auteursrelaties van lokale boeken te wissen. Onderhoud werkt op de fysieke NAS-regel, ook als hetzelfde boek al is gedownload, en een SQLite-schrijffout kan een bulkbewerking niet meer eindeloos laten herhalen.

## 4.03 — 2026-08-24

- **De schrijverslijst toont direct de nieuwe naam na hernoemen of samenvoegen.** Het overzicht krijgt na een voltooide auteurswijziging een gericht ververssignaal en wacht bij lokale boeken tot SQLite werkelijk is bijgewerkt, ook wanneer het totale boekaantal gelijk blijft.

## 4.02 — 2026-08-24

- **De actie ‘Samenvoegen’ blijft altijd zichtbaar.** In het schrijversscherm staat de knop voortaan in een vaste onderbalk, samen met de actuele voortgang en resultaatmelding, zodat je bij een lange lijst niet meer naar beneden hoeft te scrollen.
- **Samengevoegde schrijvers blijven ook na een herstart samengevoegd.** De nieuwe auteursnaam wordt voortaan als een bewuste metadatawijziging beschermd tegen oude gegevens uit `books.yaml` of een ongewijzigd boekbestand. Het scherm wacht bovendien tot lokale en gedownloade boeken daadwerkelijk in SQLite zijn bijgewerkt, zodat verwerkte schrijfwijzen ook direct verdwijnen.

## 4.01 — 2026-08-24

- **De recent toegevoegde schermen zijn nu volledig in het Engels vertaald.** Dit omvat het zoeken naar bestaande schrijvers, schrijvers samenvoegen, voortgang van bulkbewerkingen, EPUB-reparatie en selectie onder een taalfilter.

## 4.00 — 2026-08-24

- **Het boekaantal op een schrijverspagina volgt nu het gekozen taalfilter.** Zowel de kop als ‘Boeken van …’ tonen het aantal boeken in de geselecteerde taal in plaats van het totale aantal van de schrijver.
- **Een schrijver zoeken controleert voortaan eerst je eigen bibliotheek.** In het bewerkscherm verschijnen bestaande schrijvers uit de lokale SQLite-catalogus direct bovenaan, inclusief hun boekaantal en een duidelijke melding dat kiezen de namen samenvoegt. Resultaten van Wikipedia en andere online bronnen volgen daaronder.
- **Schrijvers samenvoegen volgt nu een vaste naamstijl en vereist een bewuste selectie.** De optie om boekbestanden bij te werken staat bovenaan, iedere schrijversgroep staat standaard uit en met één schakelaar kun je alles selecteren. De voorgestelde naam gebruikt hoofdletters voor voor- en achternamen, kleine Nederlandse tussenvoegsels, punten na initialen zonder tussenliggende spaties en nooit losse interpunctie aan het einde van de naam.

## 3.99 — 2026-08-24

- **Schrijvers samenvoegen toont nu iedere verwerkingsstap.** Na het herschrijven van de boekbestanden zie je afzonderlijk de voortgang van de catalogusupdate en daarna de afronding van lokale gegevens, schrijversfoto's en de vernieuwde schrijverslijst. Daardoor lijkt een grote bewerking niet meer stil te staan wanneer de eerste teller klaar is.
- **Bulkbewerkingen tonen voortaan ook de voortgang ná het schrijven van de bestanden.** Bij onder meer het wijzigen van de taal zie je afzonderlijk het voorbereiden, herschrijven van boekbestanden, bijwerken van de SQLite-bibliotheek en vernieuwen van de boekenlijsten.
- **Metadataresultaten zijn beter te vergelijken.** Iedere kandidaat vermeldt hoeveel en welke details de bron levert. ‘Over dit boek’ krijgt een eigen bronvermelding en, wanneer direct beschikbaar, een korte voorvertoning.

## 3.98 — 2026-08-24

- **EPUB-reparatie kan voortaan optioneel ondubbelzinnige technische metadatafouten opruimen.** De nieuwe instelling staat standaard uit. Zet je hem aan, dan verdwijnen lege en dubbele identifiers, krijgen geldige ISBN's het juiste schema, krijgen makerrollen geldige OPF-prefixen en worden herkenbare datum/tijdwaarden een gewone ISO-datum. Met de instelling uit wordt alleen een daadwerkelijk gewijzigd veld gerepareerd; een gekozen taal wordt bijvoorbeeld één consequente standaardcode. Taalmarkeringen van echte anderstalige passages blijven behouden.
- **Alle boeken onder een actief taalfilter zijn in één keer te selecteren.** De actie neemt ook resultaten mee die nog niet in beeld of geladen zijn en werkt in algemene boekenlijsten, schrijverdetails en afzonderlijke WebDAV-bronnen.
- **Ook de testcode is vrij van waarschuwingen die onder Swift 6 compileerfouten worden.**
- **Dubbele WebDAV-schrijvers kunnen optioneel ook in de boekbestanden worden samengevoegd.** De nieuwe schakelaar staat standaard uit. Met de optie aan worden EPUB-, CBZ- en PDF-bestanden veilig één voor één herschreven; een mislukt bestand blijft met zijn oude schrijver in de catalogus staan en wordt in het resultaat genoemd.

## 3.97 — 2026-08-24

- **EPUB-metadata wordt bij het bewaren automatisch opgeschoond.** Grim Reader bewaart voortaan precies één canonieke taalcode en maakt bestaande taalmarkeringen in het boek en de inhoudsopgave consequent. Ontbreekt de technische omslagverwijzing terwijl er een duidelijke coverafbeelding aanwezig is, dan wordt die veilig hersteld.
- **Alle lokale en WebDAV-bewerkingsroutes gebruiken dezelfde EPUB-writer.** Ook oudere bewerkingsschermen geven de volledige bestaande metadata mee, zodat een wijziging van alleen titel, schrijver of omslag niet ongemerkt taal, serie of genres verliest. De Grimmory-serverroute is niet gewijzigd.

## 3.96 — 2026-08-23

- **Taalfilters tonen na iedere appstart dezelfde complete selectie.** Verschillende schrijfwijzen voor dezelfde taal, zoals `nl`, `nld` en `Dutch`, blijven één Nederlandse chip maar worden bij het zoeken allemaal meegenomen. Daardoor verdwijnen of verschijnen niet langer willekeurig boeken wanneer je Grim Reader opnieuw opent.

## 3.95 — 2026-08-23

- **YAML-indexen worden alleen nog op jouw verzoek naar de NAS geschreven.** Scannen, bewerken, verwijderen, schrijvers verrijken en omslagen ophalen werken voortaan uitsluitend de lokale SQLite-catalogus bij. Onder Instellingen → Onderhoud servers staat de nieuwe actie ‘Schrijver- en boekenindexen naar servers schrijven’. Die schrijft `books.yaml` en `authors.yaml` bewust naar alle ingestelde WebDAV-servers en toont de voortgang en eventuele fouten per server.

## 3.94 — 2026-08-23

- **Taalfilters zijn nu beschikbaar in meer bibliotheekschermen.** Je kunt ook bij schrijvers, favorieten, strips en afzonderlijke bronnen op taal filteren. De aantallen en resultaten komen rechtstreeks uit de catalogus en lege talen worden niet getoond.
- **Schrijverspagina's verschijnen merkbaar sneller.** De kop en reeds bekende schrijversinformatie worden direct getoond; de beschrijving en boekenlijst laden daarna onafhankelijk van elkaar, zodat het scherm niet op het langzaamste onderdeel hoeft te wachten.
- **Verrijkte schrijversgegevens staan voortaan in de lokale database.** Biografie, foto-URL, levensdata en externe identifiers zijn offline beschikbaar zonder eerst een serverbestand te lezen. Een schrijver heeft één bibliotheekbreed profiel, ook als diens boeken op meerdere bronnen staan. Bestaande caches worden automatisch overgezet en `authors.yaml` blijft gebruikt voor synchronisatie tussen toestellen.

## 3.93 — 2026-08-23

- **Het gekozen audioboek blijft in de rechterkolom staan.** Afspelen vanaf Start selecteert het audioboek en na pauzeren springt de inspector niet meer terug naar het eerder gelezen EPUB-boek. De actuele luistervoortgang blijft wel meelopen.
- **Meerdere boeken aanpassen rondt netjes af.** Na een geslaagde bulkbewerking sluit het aanpasscherm automatisch. Alleen bij een gedeeltelijke bestandsfout blijft het open om de fout te tonen.
- **Coverdownloads schrijven de gedeelde boekenindex niet meer onnodig weg.** Het ophalen van toestel-eigen omslagen verandert `books.yaml` op de NAS niet meer. Alleen werkelijk gewijzigde gedeelde metadata wordt gebundeld gepubliceerd.
- **Lege taalfilters verdwijnen direct.** Na het verplaatsen van boeken naar een andere taal worden de taaltellingen opnieuw opgebouwd, oude cachewaarden verwijderd en talen met nul boeken niet meer getoond.

## 3.92 — 2026-08-23

- **Audioboeken spelen direct af vanaf Start en de rechterkolom.** De afspeelknop opent niet langer eerst het detailscherm en verandert tijdens het afspelen meteen in Pauzeren. Open je na een gewoon boek een audioboek, dan blijft bovendien het gekozen audioboek actief in plaats van terug te springen.
- **Boeken die je bekijkt krijgen voorrang.** Zichtbare boeken op Start en in de bibliotheek halen hun omslag en aanvullende gegevens als eerste op; achtergrondwerk hoeft daar niet meer op te worden afgewacht.
- **Bulkbewerkingen van taal blijven bewaard.** Na het wijzigen van meerdere boeken worden de filters direct ververst, lege taalfilters verdwijnen en de oude taal keert na een herstart niet terug.
- **WebDAV-bronnen laden volledig en tonen eerlijk waar een scan mee bezig is.** De bronlijst stopt niet meer na de eerste pagina en aan het einde zie je aparte fasen voor verwerken, indexeren en afronden in plaats van een schijnbaar vastgelopen laatste map.
- **Het hervatten van ontbrekende boekgegevens is duidelijker.** De app legt beter uit welke achtergrondtaak wordt voortgezet en wat al voltooid is.

## 3.91 — 2026-08-23

- **Grote WebDAV-bibliotheken gebruiken nog minder geheugen.** De laatste volledige boekenkopie is uit het geheugen verwijderd; boeken, schrijvers en series komen nu rechtstreeks en in pagina's uit SQLite. Ook het gedeelde `books.yaml` wordt in stukken opgebouwd.
- **Scans zijn veiliger en hervatbaar.** Pauzeren en doorgaan begint niet opnieuw, een onleesbare map wist geen geldige bibliotheek en de app laat zien hoeveel boeken nieuw, gewijzigd of verwijderd zijn.
- **Book Details toont beschikbare gegevens onafhankelijk van de bron.** ISBN-10, ISBN-13 en EAN krijgen het juiste label. Een gedownload boek vult ontbrekende beschrijving, taal, genres, uitgever, serie, medewerkers en rechten aan uit het lokale bestand, ook zonder NAS-verbinding.
- **De laatst bekende bibliotheek blijft offline beschikbaar.** Alle boeken, schrijvers en series blijven zichtbaar wanneer de NAS onderweg niet bereikbaar is; alleen een niet-gedownload bestand zelf kan dan niet worden geopend.
- **Praktijkmeting voor grote bibliotheken.** Onder Instellingen → Onderhoud servers staat een meetpaneel voor boekenaantal, SQLite-querytijden, geheugen, scans en offline herstart. Het rapport kan rechtstreeks worden gedeeld.
- **Betrouwbaardere tests.** Testcatalogi zijn geïsoleerd en asynchrone catalogusupdates lopen niet meer door naar een volgende test.

## 3.90 — 2026-08-22

Onder de motorkap. Deze versie bereidt de app voor op hele grote bibliotheken — tienduizenden tot honderdduizend boeken op een NAS. Je ziet er weinig van, behalve dat het sneller en rustiger hoort te zijn.

- **Je bibliotheek staat nu in een database op je toestel.** Tot nu toe werd de hele boekenlijst als één bestand ingelezen en weer weggeschreven. Bij een grote bibliotheek kostte dat bij elke start seconden en veel geheugen. Nu wordt alleen opgehaald wat nodig is. Je bestaande lijst wordt bij de eerste start automatisch overgezet; er gaat niets verloren.
- **De app haalt niet meer elk boek op voor gegevens die hij al heeft.** Na het inlezen van de gedeelde index werd alsnog elk boek van de server gedownload om titel en omslag uit het bestand te halen — bij tienduizenden boeken eindeloos. Wat de index al weet wordt nu overgeslagen, en omslagen worden alleen opgehaald voor de boeken die je in beeld hebt. Wegnavigeren stopt dat werk ook echt.
- **Zoeken en filteren op een serverlijst gaan door de database.** Bij een lange lijst wordt er per keer een stuk geladen in plaats van alles tegelijk, en filteren gebeurt niet meer door de hele lijst na te lopen. Typ je snel achter elkaar, dan verschijnt niet meer kort het resultaat van je vorige zoekterm.
- **Je scrollpositie blijft staan tijdens het doorzoeken van een server.** De lijst sprong terug naar boven zodra er boeken bijkwamen.
- **Een boek houdt zijn plek na een herstart.** Boeken kregen intern bij elke start een nieuw nummer; dat is nu vast.

## 3.89 — 2026-08-22

- **Een boek dat je op je iPad aanpast verschijnt nu ook op je iPhone.** Je toestellen delen een index op de NAS, maar die werd alleen gelezen als een toestel nog helemaal geen bibliotheek had. Daardoor bleef je tweede toestel op oude gegevens staan, ook al klopte alles op de NAS allang. Nu kijkt elk toestel bij verbinding of er een nieuwere versie klaarstaat en neemt die over — één klein bestand, geen volledige doorzoeking. Een boek dat je op dat moment open hebt staan wordt meteen bijgewerkt.
- **Wat je zelf hebt ingevuld blijft van jou, op al je toestellen.** Paste je op de iPad een titel of beschrijving aan, dan was die op de iPhone niet beschermd en kon een herinlezing van het bestand hem alsnog overschrijven. Dat gaat nu mee.
- **Twee toestellen overschrijven elkaar niet meer.** Werken je iPhone en iPad kort na elkaar bij, dan wordt dat opgemerkt en samengevoegd in plaats van dat de laatste het wint.
- **Is de NAS onbereikbaar, dan blijft je bibliotheek gewoon staan.** Ook bij een time-out, een aanmeldfout of een beschadigd indexbestand: er wordt niets gewist en je boeken, talen, series en omslagen blijven zichtbaar.

## 3.88 — 2026-08-22

- **Boekgegevens komen nu van de nationale bibliotheek van je boek.** Zoek je gegevens bij een Nederlands boek, dan wordt eerst de Koninklijke Bibliotheek geraadpleegd; bij een Duits boek de Deutsche Nationalbibliothek en bij een Frans boek de Bibliothèque nationale de France. Die weten van vertaalde uitgaven veel meer dan de algemene diensten: de juiste uitgever, het jaar, de vertaler, de reeks, het aantal pagina's en de oorspronkelijke titel. Levert de nationale bibliotheek niets op, dan wordt alsnog bij Open Library en Google Books gekeken. In het zoekscherm kun je de bron ook zelf kiezen.
- **Het zoekscherm laat zien wat voor uitgave je voor je hebt.** Een verzamelband of een stripbewerking van een roman is als zodanig gemarkeerd, en de vertaler, de reeks en het paginatal staan erbij. Bij een strip komen stripbewerkingen juist bovenaan, bij een gewoon boek juist niet.
- **Alle zichtbare boeken in één keer verrijken.** Nieuw in de werkbalk van je boekenlijsten en bij een NAS-server. Het gaat over de boeken die op dat moment in de lijst staan, dus filteren op schrijver of taal bepaalt wat er meegaat. Je ziet eerst per boek en per veld wat er zou veranderen en wat er nu staat, en vinkt zelf af wat je toepast. Boeken waarover twijfel bestaat staan uit tot je er zelf naar kijkt, en een veld waarover de bibliotheek niets weet blijft staan zoals het was. Je kiest of alleen Grim Reader wordt bijgewerkt of ook de boekbestanden zelf.
- **Een boek dat je buiten de app hebt aangepast wordt nu helemaal opnieuw ingelezen.** Veranderde je op de NAS de serie of haalde je de taal of de beschrijving eruit, dan bleef de oude waarde staan. Nu volgt alles het bestand — behalve wat je zelf in de app hebt ingevuld, dat blijft van jou.
- **Het bewerkscherm toont de omschrijving die je al had staan.** Die bleef leeg, waardoor je hem per ongeluk kon wissen door gewoon te bewaren.
- **Een wijziging is meteen te zien.** Na Bewaar toonde het boekdetailscherm soms nog even de oude titel of omschrijving.

## 3.87 — 2026-08-22

- **Een boek dat je buiten de app hebt aangepast wordt bij het doorzoeken opnieuw ingelezen.** Bleef het pad hetzelfde, dan hield de app de oude gegevens vast — ook als je het bestand intussen had bijgewerkt. Nu wordt aan de grootte en de wijzigingsdatum gezien dat er iets veranderd is.
- **De taal van een WebDAV-boek komt nu uit het bestand zelf.** Die werd alleen ingevuld als je hem met de hand had ingesteld.
- **Bij het zoeken zie je de serie ook als je op een boektitel zoekt.** Zoek je op de naam van een deel, dan staat de serie waar het bij hoort nu boven de losse boeken.
- **De schrijverskaart in de zoekresultaten toont de foto.** Die keek alleen naar de foto van een Grimmory-server; heb je je schrijvers via WebDAV verrijkt, dan zag je een silhouet.

## 3.86 — 2026-08-22

- **Zoeken vindt nu ook series en schrijvers.** Tik je een serienaam of een schrijver in, dan staan die bovenaan als aparte kaart — een serie van tien delen is zo één resultaat in plaats van tien. Tik op een schrijver en je gaat naar zijn pagina. De losse boeken staan er daaronder.
- **De omschrijving van een boek heet overal hetzelfde.** In het bewerkscherm stond "Samenvatting" en in het boekdetail "Over dit boek", terwijl het om hetzelfde veld gaat. Dat heet nu overal "Over dit boek", en op de iPhone staat die kop er nu ook boven.

## 3.85 — 2026-08-22

- **Het boekdetailscherm toont veel meer van wat er in je bestanden staat.** Bij een strip komen nu de samenvatting, taal, verschijningsjaar, leeftijdscategorie, het aantal pagina's en de tekenaars erbij — inkt, kleuren, letters, omslag en redactie, elk met wat diegene gedaan heeft. Bij een PDF zie je het aantal pagina's en de datum, en bij een boek met meerdere schrijvers staan ze er nu allemaal in plaats van alleen de eerste.
- **Genres en de uitgeverij werken nu ook bij strips.** ComicInfo bevat die gegevens al lang; de app keek er alleen niet naar. Je kunt er dus ook op filteren.
- **De genres staan bovenaan bij het boek**, direct onder de titel en de schrijver, in plaats van halverwege de pagina.
- **Bij een luisterboek wordt de voorlezer niet langer als schrijver getoond.** Die stond in een veld dat de app als auteur las. Ook album, uitgever, genre, jaar en de beschrijving worden nu uit luisterboeken gehaald.

## 3.84 — 2026-08-22

- **Genres uit je boeken, en filteren daarop.** De app leest nu de genres uit een EPUB en toont ze bij het boek. Onder Alle boeken kun je er via het filter op zoeken, en je kunt ze zelf aanpassen — je wijziging gaat het boekbestand in.
- **Meer gegevens in het boekdetailscherm.** ISBN, leeftijdscategorie, medewerkers zoals de vertaler of illustrator, en de rechten. Die stonden vaak wel in het bestand maar werden nooit uitgelezen; voor ISBN en genres lag de weergave er zelfs al klaar.
- **Doorzoeken van een WebDAV-server haalt nu alles op.** Voorheen moest je een boek eerst downloaden om die gegevens te zien. Ze worden ook meegeschreven naar je server, zodat een tweede toestel ze meteen heeft. Bestaande bibliotheken vullen zich bij de volgende scan.
- **Informatie over de uitgeverij bij een boek.** Oprichtingsjaar, land, moederbedrijf en een link naar de website, met het logo als dat te vinden is. Eenmaal opgehaald blijft het op je toestel staan, dus het werkt ook zonder verbinding.

## 3.83 — 2026-08-21

- **De samenvatting en de taal worden nu echt in een EPUB opgeslagen.** Zet je "ook in het boekbestand zelf opslaan" aan, dan bleef je samenvatting soms weg zonder foutmelding — namelijk als het boek daar nog geen veld voor had, wat bij veel EPUB's zo is. Datzelfde gold voor de taal.
- **Ook de serie gaat mee bij je eigen boeken.** Bij een boek van een WebDAV-server werd de serie al in het bestand geschreven, bij een zelf geïmporteerd of gedownload boek niet. En je kon de serie daar niet eens invullen: het bewerkscherm heeft nu velden voor serienaam en deel, net als bij een WebDAV-boek.
- **Een net toegevoegde server geeft niet langer meteen "geen verbinding".** Bij de eerste keer vraagt iOS toestemming voor je lokale netwerk, en de scan die op dat moment al liep strandde daarop. De app probeert het nu vanzelf nog een keer, en er staat een knop "Opnieuw proberen" bij de foutmelding als het langer duurt.

## 3.82 — 2026-08-21

- **Een net toegevoegde server wordt meteen doorzocht.** Voorheen moest je daarna zelf het serverscherm opzoeken en op een knop tikken; deed je dat niet, dan bleef je bibliotheek leeg.
- **Het startscherm meldt geen verbindingsfout meer als er simpelweg nog niets is.** Na het toevoegen van een server stond er "Kan niet laden — geen verbinding met de server" terwijl de verbinding er prima was; de server was alleen nog niet doorzocht. Nu zie je waar je aan toe bent: dat er doorzocht wordt, dat er nog geen boeken zijn, of — als er écht iets mis is — wat de server terugmeldde.
- **Verbinden met een andere Grimmory-server ruimt nu op.** Twee servers geven hun boeken dezelfde nummers, waardoor een boek van de oude server kon doorschuiven naar de nieuwe en de app stil het verkeerde bestand opende. De app waarschuwt nu vooraf en verwijdert daarna de downloads, favorieten en collecties van de vorige server. Je eigen geïmporteerde boeken en alles van een WebDAV-server blijven staan.
- **De instelling voor serielengte begint bij 2 in plaats van bij een lege waarde.** Op een nieuwe installatie stond daar geen getal maar "Toon alle series", wat leest als een leeg veld. Eén boek met een serienaam is ook geen serie.
- **Losse Nederlandse teksten in de Engelse app zijn weg.** Vooral foutmeldingen, maar ook een bevestigingsvraag, een lege-staat en wat VoiceOver voorlas bleven Nederlands. Vijftig teksten toegevoegd aan de vertalingen.

## 3.81 — 2026-08-21

- **Een verse installatie legt nu uit hoe je begint.** Bij de eerste start stond er alleen dat je een boek kon downloaden of een bestand openen — terwijl de app juist om je eigen bibliotheek draait, en die werd nergens genoemd. Er staat nu een welkomstscherm met allebei de manieren: een WebDAV-server, OPDS-catalogus of Grimmory-server verbinden, of een bestand van je toestel openen. Met een knop voor elk, een knop naar de demo, en een link naar polderpijplijn.nl. Je ziet dit alleen zolang je nog nergens een bron hebt ingesteld.
- **De Grimmory-serverinstellingen werken zoals die van WebDAV en OPDS.** Er stond rechtsboven "Overslaan" — een overblijfsel van toen dit nog het inlogscherm bij de eerste start was — en annuleren kon niet. Nu staat "Annuleren" links en "Inloggen" rechts, en sluit het scherm zichzelf zodra het gelukt is. Voorheen bleef het ingevulde formulier gewoon staan en was niet te zien of het had gewerkt.
- **Twee teksten stonden in het Nederlands terwijl de app op Engels stond.** De uitleg onder "Ook in het boekbestand zelf opslaan" bleef bij een EPUB Nederlands, en het land van een schrijver werd altijd in het Nederlands opgehaald — "Verenigd Koninkrijk" in plaats van "United Kingdom". Schrijversgegevens en biografieën volgen nu de taal waarin je de app gebruikt.

## 3.80 — 2026-08-21

- **Een boek toont niet langer even de omslag van een ander boek.** Bij het scrollen kon een cel kort de afbeelding van zijn vorige bewoner laten zien — een strip van Jan Jans met de cover van iets anders, of een schrijversportret bij de verkeerde naam. Het boek zelf was gewoon goed; alleen het plaatje liep achter. Openen en teruggaan herstelde het, nu gebeurt het niet meer.
- **Een boek kan niet meer onder de verkeerde schrijver belanden.** Boeken en schrijvers kregen op je toestel nummers uit dezelfde reeks, waardoor die elkaar bij genoeg boeken konden inhalen — een boek van Asimov verscheen dan onder Pratchett tot je de app opnieuw opende. De twee reeksen staan nu zo ver uit elkaar dat ze elkaar niet kunnen raken.
- **De app blijft leesbaar bij de grootste tekstinstellingen van iOS.** Zet je de systeemtekst op een toegankelijkheidsgrootte, dan werden boektitels afgekapt tot "De Mist…" en schrijvers tot "Lena…", waardoor delen van dezelfde serie niet uit elkaar te houden waren. Het boekenraster gaat nu naar één brede kolom en gunt titel en schrijver meer regels; de "Lees verder"-kaart zet omslag en tekst onder elkaar; en het serveradres in Instellingen loopt door in plaats van af te kappen.

## 3.79 — 2026-08-20

- **Nieuwe optie "Vernieuwen en gegevens opnieuw inlezen" bij een WebDAV-server.** Gewoon vernieuwen kijkt alleen of er boeken bij zijn gekomen; boeken die de app al kent blijven staan zoals ze zijn. Wil je titel, schrijver, serie en omslag opnieuw uit de bestanden laten halen — bijvoorbeeld om striptitels op te halen die er eerder niet goed uit kwamen — dan kan dat nu met deze extra optie. De app vraagt eerst om bevestiging: het haalt elk boek op, en gegevens die je zelf hebt aangepast worden overschreven door wat er in het bestand staat.

## 3.78 — 2026-08-20

- **Bij een strip zie je weer de titel van het album in plaats van de serienaam.** Een strip met serie "Storm", deel 2 en titel "De Laatste Vechter" heette in de app "Storm 2"; die titel raakte je kwijt. Serie en titel staan nu netjes apart. Strips die je al in je bibliotheek had houden hun huidige naam tot je die opnieuw laat doorzoeken — doe dat op elk toestel, anders verschilt het per apparaat.
- **De titel van een strip aanpassen overschrijft niet langer de serienaam.** Wijzigde je de titel van een album dat bij een serie hoorde, dan belandde die tekst in het serieveld — waarmee de hele reeks werd hernoemd.

## 3.77 — 2026-08-20

- **Bij een strip kun je nu kiezen of de nieuwe omslag de eerste pagina vervangt.** Standaard komt hij er als extra pagina vóór, zodat er niets verloren gaat. Begint de strip al met een covertekening, dan zag je die daardoor dubbel — zet de nieuwe schakelaar aan en de bestaande eerste pagina wordt overschreven. Die keuze maak je per strip, want overschrijven kan niet ongedaan worden gemaakt.
- **De getoonde omslag van een strip klopt nu altijd met de eerste pagina in de lezer.** Bij archieven met meerdere submappen, of met paginanamen zonder bestandsextensie, kon de omslag een andere plaat zijn dan de pagina waarmee de strip opent.

## 3.76 — 2026-08-20

- **Een gewijzigde omslag wordt nu ook in het boekbestand zelf opgeslagen.** Tot nu toe bleef die alleen in de app: je zag je nieuwe cover hier wel, maar in elke andere lezer de oude. Bij een EPUB gaat dat zonder aan de inhoud te komen. Een strip heeft geen apart omslagveld — daar wordt de nieuwe omslag als extra eerste pagina toegevoegd, zodat er niets van je bestand verloren gaat; dat staat ook in het bewerkscherm vermeld. Strips waarvan je de omslag al eerder had aangepast moet je één keer opnieuw opslaan.
- **Sommige PDF's konden niet worden bijgewerkt.** Bij een deel van de bestanden — vooral ingescande strips — meldde de app dat bijwerken niet lukte. Die weigering was terecht bedoeld als vangrail (er is nooit een beschadigd bestand weggeschreven), maar de oorzaak was een fout in de app zelf. Dit type PDF werkt nu gewoon.

## 3.75 — 2026-08-20

- **Metadata bijwerken in een PDF laat de rest van het bestand nu met rust.** De app bouwde een PDF bij het opslaan opnieuw op, en daarbij verdwenen dingen die er wél in stonden: de taal en de structuur waar schermlezers op leunen. Bladwijzers bleven gelukkig behouden. Voortaan blijft je originele bestand onaangeroerd en wordt de wijziging er netjes achter gezet, zoals het PDF-formaat daar zelf voor bedoeld is.
- **De taal van een boek wordt nu ook echt in een PDF opgeslagen** — en weer teruggelezen als je hem opnieuw inleest. PDF heeft daar een eigen veld voor dat we tot nu toe niet gebruikten.
- **"Meerdere aanpassen" werkte niet voor PDF's.** Selecteerde je een stapel PDF's en paste je de schrijver of serie aan met "ook in de boekbestanden bijwerken", dan gebeurde er in de bestanden niets — zonder melding. Ook een taalwijziging kwam nooit in het bestand terecht.
- **Bronnen opent hetzelfde boekscherm als de rest van de app.** Via Bronnen → je server → een boek kreeg je een ander, eenvoudiger scherm dan bij "Alle boeken".
- **Bij Bibliotheek staat nu de naam die je je bron zelf hebt gegeven** in plaats van "Op de server" — handig zodra je er meer dan één hebt.
- **Een gedownloade strip toont zijn omslag in "Mijn boeken".** Die bleef leeg, terwijl dezelfde strip één tik verderop wél een omslag had.
- **Spreek je geen Nederlands of Engels, dan is de app nu Engels in plaats van Nederlands.** Wie iOS op bijvoorbeeld Duits of Frans heeft staan kreeg tot nu toe een Nederlandse interface.

## 3.74 — 2026-08-19

- **Metadata bijwerken op een lokaal EPUB, CBZ of PDF schrijft nu ook echt in het bestand zelf.** Deze functie bestond al voor WebDAV; via "Ook in het boekbestand zelf opslaan" in het bewerkscherm werkt hij nu ook voor geïmporteerde bestanden zonder server. Bij een strip staat dit altijd aan, omdat ComicInfo.xml daar de primaire metadata is.
- **Je ziet nu een balkje wanneer een boekbestand wordt bijgewerkt**, met een duidelijke melding als het lukt of mislukt. Deze terugkoppeling bestond al in de mappenbrowser, maar niet op de plek waar je 'm waarschijnlijk het vaakst tegenkomt: de "Bewerk"-knop op het boekdetailscherm. Een mislukte poging bleef daar tot nu toe helemaal onopgemerkt.
- **PDF's met alleen een eigenaarswachtwoord (rechten beperken, vrij leesbaar) kunnen weer bijgewerkt worden.** Kwam vaak voor bij e-books en werd tot nu toe onterecht geweigerd, alsof het bestand écht vergrendeld was.
- **Eerste opstart vraagt niet meer om een Grimmory-login.** Je komt meteen in de app terecht, met lege secties tot je zelf iets toevoegt. Inloggen bij Grimmory kan nog gewoon later via Instellingen.

## 3.73 — 2026-08-19

- **Een handmatig aangepaste titel of auteur van een WebDAV-boek springt niet meer terug naar de oude waarde.** Opslaan leek te lukken, maar de wijziging kwam later — bijvoorbeeld na het bezoeken van Series — stilletjes weer terug op wat er nog in het bestand stond. Gold ook voor "Meerdere aanpassen" (bv. onder een schrijver) en het hernoemen van een schrijver.
- **De tekst bij "Ook in de boekbestanden bijwerken" (bulkbewerking) noemt nu ook PDF.** Dat werkte al net zo goed als bij EPUB en CBZ, maar de tekst zei nog "alleen EPUB en CBZ" en beloofde dus minder dan de app deed.

## 3.72 — 2026-08-19

- **Boekdetails zien er nu overal hetzelfde uit, ook in "Mijn boeken".** Een geïmporteerd of gedownload boek opende voorheen een ander, eenvoudiger scherm dan bijvoorbeeld "Alle boeken" — zonder leesvoortgang, series of categorieën. Nu krijg je overal hetzelfde volledige boekdetailscherm te zien. Bijvangst: "Download verwijderen" op zo'n boek deed voorheen niets; dat werkt nu wel.
- **Een PDF op je eigen server kun je nu ook echt bijwerken.** Titel, auteur, samenvatting en trefwoorden aanpassen ging al, maar de wijziging kwam nooit in het PDF-bestand zelf terecht. Via "Ook in het boekbestand zelf opslaan" gebeurt dat nu wél, met dezelfde veilige route als bij EPUB en strips: eerst een tijdelijke kopie, pas na een geslaagde controle het origineel vervangen. Een beveiligd of digitaal ondertekend PDF-bestand wordt geweigerd. Serie en deelnummer kun je er ook aan toevoegen; PDF heeft daar geen standaardveld voor, dus Grim Reader bewaart dat als een herkenbaar trefwoord.
- **Een audioboek zonder Grimmory-server toont nu zijn omslag** — in de speler en op het lockscreen tijdens afspelen op de achtergrond. Die ontbrak, wat er op sommige toestellen uitzag als een verschil tussen iPhone en iPad, maar in werkelijkheid gold voor alle geïmporteerde, WebDAV- en OPDS-audioboeken ongeacht toestel.
- **Foutmeldingen bij het bewerken van een EPUB of strip zijn nu leesbaar.** Ging er iets mis, dan stond er een kale technische melding in plaats van uitleg — en juist dan wil je weten dat je bestand ongewijzigd is gebleven.

## 3.71 — 2026-08-19

- **"Toon één versie per boek" werkt nu ook bij een bibliotheek met tienduizenden boeken.** De optie uit 3.70 maakte de app traag en kon hem laten vastlopen zodra je hem aanzette op een grote bibliotheek. De app controleerde per boek de omslag door het hele afbeeldingsbestand in te lezen, vergeleek ook boeken die helemaal geen dubbele hebben, en bouwde de boekenlijst bij elk schermonderdeel opnieuw op. Dat gebeurt nu allemaal veel zuiniger.

## 3.70 — 2026-08-19

- **Staat hetzelfde boek meerdere keren in je bibliotheek, dan kun je er nu één laten tonen.** Via Instellingen → Dubbele boeken zet je "Toon één versie per boek" aan. De app groepeert alleen boeken waarvan zowel de titel als de schrijver overeenkomen, en kiest het exemplaar waarin je al aan het lezen bent — en anders het prettigst leesbare bestand. Er wordt niets verwijderd: de andere exemplaren blijven gewoon op de server staan. Standaard staat de optie uit.

## 3.69 — 2026-08-19

- **De app blijft vlot reageren tijdens het doorzoeken van een grote bibliotheek.** Tijdens een scan werd het scherm bij élke doorzochte map opnieuw opgebouwd en de hele boekenlijst opnieuw gesorteerd. Dat gebeurt nu rustiger en op de achtergrond, waardoor het doorzoeken zelf ook sneller gaat.
- **Omslagen worden niet meer telkens opnieuw van schijf gelezen.** Bij het scrollen door een grote bibliotheek werd voor elk boekje in beeld steeds opnieuw het omslagbestand geopend; ze worden nu onthouden.
- **Een serienaam met een aanhalingsteken beschadigt het boekbestand niet meer.** Bewerkte je de serie van een EPUB en stond er een `"` in de naam, dan werden de gegevens ín het boek onleesbaar voor andere leesprogramma's. Bovendien controleert de app een bijgewerkt boek nu voordat het het origineel vervangt: klopt er iets niet, dan blijft het originele bestand staan.
- **Je bibliotheek en collecties raken niet meer beschadigd als de app onverwacht stopt.** Alle lijsten die de app zelf bijhoudt worden nu in één keer weggeschreven in plaats van gaandeweg, zodat er nooit een half bestand achterblijft.
- **Een collectie met veel boeken opent sneller.**

## 3.68 — 2026-08-19

- **Een WebDAV-server met tienduizenden boeken toevoegen laat de app niet meer vastlopen.** Na het inlezen van de boekenlijst van de server bleef de app hangen en werd hij door iOS afgesloten; bij de volgende start meldde die dat de app was gecrasht. Het inlezen van die lijst en het klaarzetten van de omslagen gebeuren nu op de achtergrond en veel efficiënter, zodat de app bedienbaar blijft.

## 3.67 — 2026-08-19

- **Op iPhone staat je WebDAV-bibliotheek er meteen weer na het opstarten.** Na het starten van de app — het duidelijkst na het installeren van een nieuwe versie — toonden Start, Bladeren en Schrijvers alleen de lokale boeken; je WebDAV-boeken verschenen pas zodra je zelf de server opende. Er ging niets verloren: de bewaarde lijst werd alleen niet ingelezen. Op iPad speelde dit niet.

## 3.66 — 2026-08-18

- **Op iPhone opent een boek weer wanneer je het aantikt na "Bekijk alles" op de startpagina.** Via Ontdek, Strips of Luisterboeken naar het volledige overzicht gaan en daar een boek aantikken deed niets; alle andere routes naar een boek werkten wel. Op iPad viel het niet op, omdat een tik daar de kolom ernaast vult.
- **De navigatie werkt nu overal op dezelfde manier.** De schermen achter de tab "Meer" — Favorieten, Bibliotheken, Zoeken en Instellingen — volgen dezelfde opzet als de rest van de app.
- **De app start vlot en zonder vastlopen bij een zeer grote WebDAV-bibliotheek.** De bewaarde boekenlijst wordt nu op de achtergrond ingelezen; bij tienduizenden boeken kon het inlezen de app bij het opstarten laten crashen. Ook het bewaren gebeurt voortaan op de achtergrond.

## 3.65 — 2026-08-18

- **Grote WebDAV-bibliotheken (tienduizenden boeken) scannen nu vlot en zonder vastlopen.** Bij zeer veel boeken werd tijdens het scannen en aanvullen telkens de complete lijst opnieuw gesorteerd en weggeschreven, waardoor het scannen eindeloos duurde en de app na verloop van tijd kon crashen. De app werkt de lijst nu gebundeld bij, zodat het doorzoeken van de mappen niet langer op zichzelf hoeft te wachten.

## 3.64 — 2026-08-18

- **Het boekdetailscherm toont geen leesstatusknop meer, maar je leesvoortgang.** Was je al in een boek bezig, dan staat er nu een balk die laat zien hoever je was — met "Pagina x van y" wanneer dat bekend is, anders het percentage. Nog niet begonnen boeken tonen niets.
- **Boeken op een WebDAV-server tonen nu ook uitgever, verschijningsdatum en beschrijving uit het EPUB-bestand zelf.** Deze gegevens werden al uit het bestand gelezen maar niet bewaard; bestaande bibliotheken lezen ze eenmalig alsnog in.
- **Twee Nederlandse teksten op het detailscherm die in de Engelse app bleven staan zijn vertaald** ("Onbekend" en "Op de server").
- **De rechterkolom van een boek toont geen losse scheidingslijntjes meer** wanneer een boek geen extra details heeft, en lokale boeken zonder schrijver krijgen een duidelijk "Schrijver onbekend"-blok met de hint dat je er zelf een kunt invullen.

## 3.63 — 2026-08-18

- **Een Details-knop in de rechterkolom opent het volledige boekscherm.** Op een brede iPad zet een tik op een omslag de selectie in de kolom ernaast; het uitgebreide scherm met alle gegevens, leesstatus en waardering was daardoor vanuit Start, Alle boeken, Favorieten en Lokale boeken niet meer te bereiken.

## 3.62 — 2026-08-18

- **Het boekdetailscherm gebruikt op een brede iPad de ruimte.** Links het boek met de bediening — omslag, titel, schrijver, serie, de hoofdknop, download verwijderen, leesstatus en de waardering — en rechts "Over dit boek" met daaronder de details als scanbare rijen met pictogram. Op iPhone en in een smal venster blijft de vertrouwde indeling.
- **Boekgegevens aanpassen kan nu ook vanuit de rechterkolom**, op Start en in de bibliotheekoverzichten. Dezelfde knop werkt voor je Grimmory-server, je eigen geïmporteerde boeken en boeken op je WebDAV-server, inclusief online zoeken naar gegevens en omslagen.
- **Een storing bij een naslagbron laat het zoeken niet meer vastlopen.** Toen openlibrary.org uit de lucht was, bleef een scan hangen omdat er een minuut op antwoord werd gewacht. Een bron die niet reageert wordt nu snel overgeslagen; de overige bronnen leveren gewoon hun resultaat.
- **"Pagina x van y" telt bij ieder boek weer het hele boek.** Bij sommige boeken kwam de teller niet verder dan ongeveer het aantal hoofdstukken.

## 3.61 — 2026-08-16

- **Favoriete boeken, strips en luisterboeken hebben op iPad ieder hun eigen correcte detailkolom.** De rechterkolom volgt nu altijd de actieve mediacategorie: bij Boeken kan geen luisterboek meer blijven staan, en onder Luisterboeken kun je een favoriet selecteren en direct in het detailpaneel bekijken.

## 3.60 — 2026-08-16

- **Boeken die je aan een collectie toevoegt zijn nu werkelijk in die collectie zichtbaar.** Collecties vinden lokale, gedownloade, WebDAV- en Grimmory-serverboeken terug; vanuit Alle boeken en andere boekrasters kun je via het contextmenu direct aan een collectie toevoegen.
- **WebDAV-series laden alleen opnieuw wanneer hun inhoud echt verandert.** Het openen of bewerken van één boek vraagt niet langer ongewijzigde series opnieuw op.
- **Serienaam en deelnummer zijn bewerkbaar bij WebDAV-boeken.** Bij EPUB kunnen deze gegevens ook in het boekbestand zelf worden opgeslagen als EPUB 3- en Calibre-metadata.
- **De rechterkolom van Series toont nu ook de schrijver bij ieder boek.** Dit sluit aan bij Alle boeken en de overige bibliotheekoverzichten.
- **WebDAV-boeken kunnen vanuit Series en de algemene boeklijsten definitief van de NAS worden verwijderd**, wanneer de server schrijfrechten bevestigt. Een aparte waarschuwing voorkomt onbedoeld verwijderen; index, omslag en eventuele lokale kopie worden pas na een geslaagde serveractie opgeruimd.

## 3.59 — 2026-08-16

- **WebDAV-series worden nu rechtstreeks uit de volledige serverbibliotheek opgebouwd.** Series combineert lokale en servergegevens, valt bij een onbereikbare Grimmory-server terug op WebDAV en herlaadt zodra de WebDAV-index beschikbaar komt.
- **Oudere WebDAV-indexen worden eenmalig opnieuw op seriegegevens gecontroleerd.** De analyse start vanuit het Series-scherm zelf; gevonden series verschijnen tijdens het proces en blijven lokaal en in de server-sidecar bewaard.
- **Collecties staat nu ook in de iPad-zijbalk**, met dezelfde collectie-interface en boeknavigatie als op iPhone.

## 3.58 — 2026-08-16

- **WebDAV-series bevatten nu de volledige bibliotheek.** Boeken uit de serverindex tellen mee en gedownloade exemplaren behouden hun serienaam en deelnummer.
- **Offline toont Grim Reader alleen boeken die werkelijk op het apparaat staan.** Niet-gedownloade WebDAV-boeken verdwijnen zodra de verbinding wegvalt en komen bij herstel automatisch terug.
- **Schrijversfoto's blijven offline zichtbaar.** Eenmaal opgehaalde Wikipedia- en Grimmory-portretten worden duurzaam lokaal bewaard.
- **Taalfilters zijn voortaan per scherm.** Een taalkeuze in ‘Alle boeken’ beïnvloedt Series, Schrijvers, Strips en Luisterboeken niet meer.
- **Lokale audioboeken met voortgang staan onder ‘Luister verder’** in plaats van onder ‘Lees verder’.
- **Gedownloade WebDAV-boeken verschijnen niet meer dubbel onder schrijvers**, ook niet wanneer hun serverpad percent-encoding bevat.
- **Rechtstreeks hervatten en sluiten verloopt zonder tussenliggende boekdetailflits.**

## 3.57 — 2026-08-16

- **Boeken hervatten zonder storende paginaflits.** EPUB en PDF worden pas zichtbaar nadat de opgeslagen leespositie is hersteld. Sluit je een boek dat je rechtstreeks via ‘Lees verder’ opende, dan keer je terug naar het scherm waar je vandaan kwam.
- **WebDAV scant nu ook diep geneste bibliotheken volledig.** De vaste limiet van acht mapniveaus is verwijderd, terwijl dubbele en cyclische mapbezoeken veilig worden voorkomen.
- **Opgeslagen schrijversfoto's verschijnen direct in het schrijversoverzicht**, zonder dat je een schrijver eerst afzonderlijk hoeft te openen.
- **De app is voorbereid op de strengere Swift 6-concurrencycontrole.** Alle waarschuwingen uit de strikte Release-build zijn opgelost in de reader, vertaling, audio, WebDAV-streaming en menutellers.
- **Het infoscherm beschrijft Grim Reader nu als zelfstandige bibliotheekapp** voor boeken, strips en luisterboeken uit bestanden, WebDAV en OPDS, zonder advertenties of tracking.

## 3.56 — 2026-08-15

- **Luisterboeken spelen nu rechtstreeks vanuit het Luisterboeken-scherm.** De afspeelknop verandert live in pauze, de voortgang volgt de echte luisterpositie en in het detailpaneel kun je terug- en vooruitspoelen of de tijdlijn verslepen. Lokale en WebDAV-audioboeken tonen hun omslag ook op het toegangsscherm.
- **Een auteursprofiel opent altijd met alle talen.** Een taalfilter uit een ander bibliotheekscherm kon de boeken van een schrijver ongemerkt verbergen terwijl de teller wel boeken aangaf.
- **Het Series-scherm blijft op iPhone niet meer blanco** wanneer de apparaatinstelling voor de minimale serielengte alle reeksen wegfiltert. Het scherm legt nu uit wat er gebeurt en biedt direct aan om alle series te tonen.

## 3.55 — 2026-08-15

- **Zoeken naar boekgegevens levert nauwkeurigere resultaten op.** Resultaten uit meerdere bronnen worden slimmer samengevoegd en gerangschikt op ISBN, titel en schrijver, terwijl een tijdelijke storing bij één bron de andere resultaten niet meer tegenhoudt.
- **Schrijvers worden betrouwbaarder herkend en samengevoegd** met blijvende VIAF- en Wikidata-identiteiten, alternatieve namen en aanvullende gegevens. Gelijknamige schrijvers blijven afzonderlijk als hun identiteit niet overeenkomt.
- **Het Series-scherm is volledig vernieuwd voor iPhone en iPad.** Series tonen hun omslagen, voortgang en het eerstvolgende ongelezen deel; op iPad staat de geselecteerde serie in een ruim detailpaneel volgens de mockup.
- **Luisterboeken hebben op iPad een eigen moderne bibliotheekweergave** met zoeken, taalfilter, sortering, luistervoortgang en directe bediening. Het detailpaneel toont de belangrijkste boek- en schrijversinformatie; op iPhone blijft het compacte raster behouden.

## 3.54 — 2026-08-15

- **‘Alle boeken’ opent weer betrouwbaar op iPhone.** De dubbele navigatiestack blokkeerde dit scherm en maakte daarna ook de andere opties onder Bladeren onbruikbaar.
- **Het auteursprofiel heeft op iPad een nieuwe ruime indeling** met een grotere foto, prominente naam, echt boekaantal en een beter leesbare, inklapbare biografie.
- **Boeken van een auteur staan in een herkenbare collectie-sectie** en kunnen worden gesorteerd op titel of publicatiejaar. Op iPhone blijft het profiel compact.

## 3.53 — 2026-08-15

- **Open EPUB-, PDF-, CBZ- en audiobestanden rechtstreeks in Grim Reader** vanuit Bestanden, Mail en andere apps.
- **De navigatie op iPhone en iPad gebruikt nu dezelfde bestemmingen.** Op iPhone blijven de onderste tabs compact via Bladeren en Meer.
- **"Lees verder" opent een aanwezige lokale kopie direct** op de opgeslagen positie en downloadt alleen als het bestand echt ontbreekt.
- **Favoriete strips en luisterboeken staan weer in hun eigen categorie**, ook voor WebDAV en lokale imports.
- **WebDAV-CBZ-metadata wordt veilig in ComicInfo.xml bewaard.** Eerst wordt een tijdelijke kopie geüpload; pas na succesvolle vervanging worden index en caches bijgewerkt.

## 3.52 — 2026-08-15

- **Een schrijver die je bij meerdere strips tegelijk invulde werd stilletjes teruggedraaid.** De app zag zo'n boek nog als "nog te bekijken" en haalde de oude gegevens later opnieuw uit het bestand. Wat je zelf invult wint nu.
- **Het filterscherm gaf een serverfout** als je geen Grimmory-server gebruikt. De filterkeuzes komen nu uit je eigen bibliotheek.
- **Een taal bleef in de balk staan nadat je hem bij het laatste boek had weggehaald.** En bij een serie stonden talen die geen enkel boek in die serie heeft.
- **Is een lijst leeg door een taalfilter, dan staat dat er nu bij** — met een knop om alle talen weer te tonen. Boeken zonder bekende taal vallen namelijk ook buiten zo'n filter.
- De opslaan-knop heette in het Engels "Keep"; dat is nu "Save". Kies je een schrijver bij het zoeken, dan wordt zijn naam meteen ingevuld.
- De naam van de app staat op iPad weer boven de boekenlijst, want in de zijbalk liep hij over twee regels.
- Enkele teksten die in het Engels Nederlands bleven, waaronder de favorietknop en een aantal labels die alleen VoiceOver voorleest.
- Gedimde regels in de keuzemodus waren te licht voor de toegankelijkheidsnorm; die zijn nu beter leesbaar.

## 3.51 — 2026-08-15

- **Bij een EPUB van je server werd je leespositie niet bewaard.** De app zocht het bestand op de plek waar alleen boeken van een Grimmory-server staan, en bood daardoor niets aan om te lezen. Nu werkt het en verschijnt de voortgangsbalk onder "Lees verder".
- **Twee boeken met dezelfde bestandsnaam overschreven elkaar** bij het toevoegen. Ze staan nu naast elkaar; hetzelfde boek nogmaals toevoegen vervangt het zoals voorheen.
- **Verbindingen met een Grimmory-server gaan standaard beveiligd.** Tik je een adres zonder "https://" ervoor, dan wordt dat nu een beveiligde verbinding. Kies je bewust voor een onbeveiligde verbinding, dan krijg je daar een waarschuwing bij.
- Je toegangssleutel staat niet langer in het adres van een audiostream, waar hij in logboeken van servers terecht kan komen.
- De app biedt zichzelf niet meer aan voor CBR-bestanden, die hij niet kan openen.
- Na het downloaden van een boek schakelt de app meteen goed over als de serververbinding wegvalt.

## 3.50 — 2026-08-14

- **Schrijversfoto's verschijnen nu meteen** in plaats van langzaam in te druppelen; ze werden bij elke beweging opnieuw van schijf gelezen. Ook in Favorieten staan ze er nu bij.
- **Luisterboeken hebben een eigen tabblad onder Favorieten**, los van je boeken.
- **Meerdere boeken kiezen kan nu ook op het scherm van een schrijver.**
- **Een wijziging aan een strip leek niet bewaard** wanneer je hem vanuit de mappenbrouwer aanpaste: de map toonde nog de oude titel. Nu zie je je wijziging meteen.
- **Boeken delen vanuit een andere app werkt nu ook voor strips en audioboeken.** Bij een gedeelde strip worden de omslag en gegevens uit het bestand gehaald, net als bij boeken van je server.
- Op iPad staan de naam en het logo van de app bovenaan de zijbalk in plaats van boven de boekenlijst.
- Nog een reeks teksten die in het Engels Nederlands bleven, waaronder de koppen van Strips en Luisterboeken en "Verder lezen" in het detailpaneel.

## 3.49 — 2026-08-14

- **Modern is nu de standaardweergave.** Had je eerder bewust Klassiek gekozen, dan blijft dat zo; je wisselt via Instellingen.
- **Je leespositie werd bij de meeste boeken niet bewaard.** Bij een EPUB of PDF zonder Grimmory-server ging er helemaal niets naar je toestel, en bij strips en luisterboeken werd hij weggeschreven op een plek waar de app zelf niet zocht. Daardoor bleef "Lees verder" op hetzelfde boek staan. Posities van vóór deze versie zijn helaas niet terug te halen.
- **Favorieten bleven leeg als je geen Grimmory-server gebruikt.** Je hartjes waren wel bewaard, maar de lijst kon er niet bij. Ze staan er nu allemaal weer in.
- **Delen van de app bleven Nederlands als je hem op Engels zet**, waaronder de zijbalk, "Bekijk alles" en het hele detailpaneel rechts. Die zijn nu vertaald.

## 3.48 — 2026-08-14

- **De leesvoortgang was nergens te zien bij je eigen boeken.** De app bewaarde hem wel, maar gaf hem niet door aan het scherm — de balk op de "Lees verder"-kaart bleef daardoor altijd weg. Nu staat het percentage er weer bij, samen met wanneer je het boek het laatst open had.
- **Favorieten waren niet te bereiken zonder Grimmory-server.** Je kon een boek wel als favoriet markeren, maar de lijst nergens openen. Die verschijnt nu vanzelf zodra je je eerste favoriet hebt.
- **"Mijn boeken" heet voortaan "Lokale boeken".**
- De kleuren van de Modern-interface zijn aangepast zodat alle tekst en knoppen ook in donkere modus goed leesbaar zijn.
- De "Lees verder"-kaart heeft rustiger verhoudingen: kleinere omslag en compacte knoppen in plaats van knoppen over de volle breedte.

## 3.47 — 2026-08-14

- **"Lees verder" begint nu bij het boek dat je het laatst open had.** Die rij stond in een willekeurige volgorde, omdat de app wel bijhield dát je ergens gebleven was maar niet wanneer. Dat wordt nu vastgelegd zodra je een boek sluit. Boeken die je vóór deze versie las hebben nog geen tijdstip en staan erachter.

## 3.46 — 2026-08-14

- **Het Modern-startscherm en het detailpaneel zijn verder bijgewerkt** naar het beoogde ontwerp, met een eigen kleuraccent voor knoppen.
- **"Bekijk alles" werkt nu overal**: elke sectie op het startscherm brengt je naar de bijbehorende volledige lijst.
- Bij Mijn boeken staat het zoekveld nu boven de boekenlijst in plaats van over het hele scherm, zodat het detailpaneel ernaast blijft staan.
- De leesvoortgang in het paneel klopt weer.
- Instellingen staat op de iPad onderaan de zijbalk, los van de bibliotheekonderdelen.

## 3.45 — 2026-08-14

- **Het detailpaneel van Modern zit nu ook bij Alle boeken, Favorieten en Mijn boeken**, niet alleen op het startscherm. Overal waar je een boekenraster ziet, staat naast je selectie dezelfde context.
- **Nieuw in het paneel: informatie over de schrijver**, opgehaald uit de bronnen die de app al gebruikt en in je eigen taal. Die wordt per boek opnieuw geladen, dus wisselen blijft snel.
- De omslag wisselt nu netjes mee wanneer je een ander boek aantikt.
- In de zijbalk staat Series nu ook bij een WebDAV-server, en een losse pijl is verdwenen.

## 3.44 — 2026-08-14

- **Modern op iPad is verder afgemaakt.** De detailkolom is nu in te klappen, de indeling volgt de werkelijke breedte (dus ook bij draaien of een gesplitst scherm), en je opent een boek rechtstreeks vanuit het paneel.
- Leesvoortgang wordt duidelijker weergegeven, en "Verder lezen" loopt weer gelijk met wat er in het paneel staat.
- De zijbalk is opgeruimd en houdt rekening met je WebDAV-servers.

## 3.43 — 2026-08-14

- **Modern op iPad gebruikt de breedte nu echt.** Naast je bibliotheek staat een vast paneel met het boek dat je hebt aangetikt: omslag, schrijver, serie, taal, leesvoortgang en de omschrijving, met knoppen om te lezen of het boek te bewaren. Op iPhone blijft het rustige startscherm zoals het was.

## 3.42 — 2026-08-14

- **Nieuwe, optionele interface: Modern.** Een rustiger, contentgericht startscherm voor iPhone en iPad. De vertrouwde weergave blijft de standaard en heet nu Klassiek; je wisselt ertussen via Instellingen.
- **Meerdere boeken kiezen kan nu ook tijdens het bladeren door mappen**, en vanuit het scherm van een schrijver of een serie. Voorheen kon dat alleen in het serveroverzicht, terwijl een map met strips juist de plek is waar je een hele reeks in één keer wilt bijwerken. Submappen blijven gewoon te openen terwijl je kiest; alleen boeken zijn aan te vinken.
- Boeken die je via de mappenbrowser aanpast worden meteen aan je bibliotheek toegevoegd, ook als je de server nog nooit hebt doorzocht.
- **Het openen van boekbestanden is grondig beveiligd.** Een geprepareerd boek kon de app dwingen enorme hoeveelheden geheugen te reserveren; er gelden nu grenzen aan de grootte, het aantal bestanden en de compressieverhouding. Een beschadigd bestand meldt zich als beschadigd in plaats van half of leeg te openen, en een schrijffout op je toestel — bijvoorbeeld een volle schijf — blijft niet langer onopgemerkt.
- Boeken die met een wachtwoord beveiligd zijn, of een archief- of compressievorm gebruiken die de app niet kent, worden nu herkend en geweigerd met uitleg.
- Verwijzingen binnen een boek — inclusief de audiobestanden bij voorlezen — kunnen niet meer buiten het boek wijzen. Dezelfde controles gelden bij het rechtstreeks van je server lezen, waarbij verdachte bestanden worden geweigerd vóórdat er iets wordt opgehaald.
- **Wachtwoorden en toegangssleutels blijven op je toestel** en gaan niet meer via iCloud naar je andere Apple-apparaten. Je serveradres en gebruikersnaam nog wel — die typ je liever niet opnieuw. Bestaande gegevens worden bij het opstarten automatisch teruggehaald.
- Bij een serveradres dat met `http://` begint verschijnt nu een waarschuwing dat je gegevens onbeschermd over het netwerk gaan.

## 3.38 — 2026-08-14

- **Bij het bewerken van een boek kies je de schrijver nu uit een lijst** van wie je al in je bibliotheek hebt, met het aantal boeken erbij. Een nieuwe naam intik je gewoon in hetzelfde zoekveld. Zo houd je dezelfde schrijfwijze aan en levert een tikfout geen tweede schrijver meer op.
- **Meerdere boeken tegelijk aanpassen.** Kies in het serveroverzicht *Meerdere aanpassen*, vink de boeken aan en zet in één keer de schrijver en/of de taal. Ook hier kun je kiezen om de schrijver meteen in de boekbestanden zelf te schrijven.
- **Series worden nu uit je boeken gelezen** en verschijnen in het Series-scherm, net als bij een Grimmory-server. Voor EPUB leest de app zowel de officiële EPUB 3-manier als de velden die Calibre schrijft; voor strips de Series- en Number-velden uit ComicInfo.xml.
- **Series instellen kan in het scherm voor meerdere boeken.** Je kiest een serie die je al hebt of tikt een nieuwe naam, en kunt de gekozen boeken in één keer doornummeren vanaf een startgetal.
- De serie wordt desgewenst ook in de bestanden zelf geschreven — bij een EPUB in beide vormen tegelijk, zodat zowel Calibre als andere e-readers hem zien.
- Een PDF kent geen serieveld; daar blijft de serie in de app bewaard.

## 3.36 — 2026-08-14

- **Een verkeerd wachtwoord zag eruit als een lege bibliotheek.** Ging het doorzoeken van je server mis, dan werd de fout stilzwijgend ingeslikt en bleef er niets over om naar te kijken. Nu staat er wat er misging, met een knop om het opnieuw te proberen. Stond er al een lijst van een eerdere keer, dan zie je erboven dat de laatste poging mislukte.
- **Na een afgekeurd wachtwoord probeerde de app alsnog omslagen op te halen** — acht tegelijk, allemaal kansloos. Dat gebeurt nu niet meer.
- **Een boek openen voelde traag als je veel boeken op je toestel hebt staan.** De app las bij elke handeling opnieuw de hele map van schijf; dat gebeurt nu één keer en daarna alleen nog als er echt iets verandert.
- **De titel van een boek aanpassen kon in zeldzame gevallen het boekbestand beschadigen.** Bij een EPUB met een leeg titelveld werd niet dat veld maar alles wat erop volgde overschreven. Nu wordt zo'n leeg veld overgeslagen.
- **Een audioboek dat rechtstreeks van je server speelt kon blijven hangen** als je het spelerscherm sloot terwijl er nog een stuk werd opgehaald. Ook konden twee gelijktijdige aanvragen elkaar in de weg zitten.
- Mislukte downloads lieten geen tijdelijke bestanden meer achter op je toestel.
- **Sommige audioboeken misten hun titel of hadden een afgekapte schrijversnaam.** De app las de lengtevelden in het metadatablok op één manier, terwijl een deel van de programma's die zo'n bestand maakt ze anders wegschrijft. Beide manieren worden nu herkend, en één beschadigd veld kost niet langer alles wat erachter staat.
- **Een server verwijderen terwijl hij nog aan het inlezen was, liet de app doorwerken** aan een bibliotheek die niet meer bestond. Dat stopt nu meteen.
- Knoppen op het toegangsscherm melden niet langer dat ze iets deden als de speler al was afgesloten.
- Door mappen bladeren is soepeler bij mappen met veel boeken.
- **Een schrijver hernoemen paste alleen de boeken op je server aan.** Boeken die je zelf had toegevoegd of gedownload bleven onder de oude naam staan, zodat je die schrijver daarna twee keer in de lijst had. Nu gaan al je boeken mee, ook bij het samenvoegen van schrijvers in het onderhoudsscherm.
- Een zelfgekozen schrijversfoto verhuist mee bij het hernoemen. Voeg je twee schrijvers samen, dan blijft de foto van degene die je behoudt staan.
- Het aantal boeken dat bij het hernoemen wordt genoemd klopt nu; dat telde eerder alleen je serverboeken.
- Een schrijver hernoemen werkt nu ook zonder server ingesteld te hebben.
- **Bij het hernoemen van een schrijver kun je nu kiezen om de naam ook in de boekbestanden zelf te schrijven**, zodat andere programma's hem ook zien. Staat uit tenzij je hem aanzet; je ziet vooraf om hoeveel boeken het gaat en tijdens het bijwerken hoe ver het is.
- **Strips in CBZ kunnen nu ook worden bijgewerkt.** Titel en schrijver gaan naar het ComicInfo.xml in het bestand, dat wordt aangemaakt als het er nog niet was. Voorheen kon alleen een EPUB worden aangepast.

## 3.31 — 2026-08-14

- **Strips van je server tonen nu hun eigen titel, serie en tekenaar** in plaats van alleen de bestandsnaam, als die gegevens in het bestand staan. Je ziet het bij strips die na deze versie worden gescand.
- **Bij het zoeken van een schrijver staat er nu een vinkje** bij degene die je gekozen hebt. Kies je iemand zonder beschrijving of foto, dan worden de oude gegevens ook echt gewist in plaats van te blijven staan.
- **Schrijversfoto's zijn na een herstart meteen zichtbaar** in plaats van pas na een tel; ze worden nu bewaard in plaats van elke keer opnieuw opgehaald.
- **De omslag van sommige audioboeken bleef leeg** wanneer er een accent of ander bijzonder teken in de omschrijving van de omslag stond. Die worden nu goed gelezen.
- **De tijdbalk van een audioboek van je server sleepte stroef en belastte je server**: tijdens het slepen werd bij elke beweging opnieuw gezocht. Nu gebeurt dat pas als je loslaat.

## 3.3 — 2026-08-13

- **Delen van de app stonden nog in het Nederlands als je hem in het Engels gebruikte**, waaronder het schrijversscherm, het onderhoudsscherm en de nieuwe knoppen rond strips en audioboeken. Die zijn nu vertaald.
- Op het scherm om een schrijver te bewerken heet "Levensbericht" nu "Beschrijving".

## 3.2 — 2026-08-13

- **Een strip die nog niet op je toestel staat wordt nu automatisch opgehaald** wanneer je hem opent. Voorheen kon je op een melding belanden waar je niet meer uit kwam. De strip wordt bewaard, dus de volgende keer opent hij meteen.
- **Audioboeken van je eigen server spelen nu door op de achtergrond en op het toegangsscherm**, met de omslag en de bedieningsknoppen erbij — net als audioboeken van een Grimmory-server. Sluit je het spelerscherm terwijl het speelt, dan loopt het gewoon door.
- **Het inlogscherm is opgeruimd.** WebDAV, thema en de demo stonden op het Grimmory-inlogscherm terwijl het app-brede instellingen zijn; die vind je nu allemaal onder Instellingen. De demoknop staat daar bovenaan.

## 3.1 — 2026-08-13

- **Een audioboek vanaf het startscherm openen gaf een serverfout.** Het ging langs de speler die bij een Grimmory-server hoort; nu wordt het net als vanuit het serveroverzicht afgespeeld — van je toestel als het er staat, anders rechtstreeks van je server.
- **Strips openden soms met "het archief kon worden geopend maar bleek leeg".** Een interne padcontrole liep mis op de iPhone, waardoor er niets werd uitgepakt. Opgelost.
- **Een boek van je server verwijderen** kan nu, via het menu in het boekdetail. Het bestand wordt van je server gehaald; dit kan niet ongedaan gemaakt worden.
- **Schrijversgegevens aanvullen laat nu eerst zien wat er gevonden is.** Je keurt per schrijver goed, of alles in één keer, en kunt er één aanpassen voordat er iets bewaard wordt. Wijkt de gevonden pagina af van de naam, dan staat daar een waarschuwing bij — dan heeft de bron mogelijk de verkeerde persoon.
- **Bij een schrijver zoeken kies je nu uit meerdere kandidaten**, met aantal boeken en jaartallen erbij, uit Open Library naast Wikipedia. Handig als er automatisch een verkeerde pagina bij is gezocht.
- **Je kunt zelf een foto voor een schrijver kiezen**, uit je fotoalbum of als bestand.
- Schrijversfoto's die in de lijst ontbraken terwijl ze op het scherm van de schrijver wél stonden, verschijnen nu overal, en vullen hun rondje netjes in plaats van er verloren in te zweven.
- Nieuwe strips en audioboeken verschijnen meteen op het startscherm na een scan, in plaats van pas nadat je de app opnieuw opent.

## 3.0 — 2026-08-13

- **Een audioboek rechtstreeks van je server afspelen werkte niet.** De app vertelde de speler wel hoe groot het bestand was, maar stuurde nooit de audio zelf — die vraag werd met het verkeerde antwoord afgedaan.
- **De speler onthield niet waar je gebleven was.** Bij een boek van je eigen server werd de tijdwaarnemer overgeslagen, en juist die houdt je positie bij en bewaart hem. Daardoor stond de schuifbalk ook stil.
- **Strips: "geen pagina's gevonden".** Of een bestand als pagina meetelt wordt nu bepaald door te kijken of het werkelijk een afbeelding is, in plaats van af te gaan op de bestandsnaam. Komt er alsnog niets uit, dan vertelt de app wat er wél in het archief zat.
- **Een schrijver bewerken was niet te openen.** De potloodknop op het schrijversscherm was gekoppeld aan een beheerdersrol op een Grimmory-server; zonder zo'n server bleef hij verborgen. Nu kun je naam, levensbericht en foto aanpassen — handig als er een verkeerde Wikipedia-pagina bij is gezocht.
- **Eigen rijen voor Audioboeken en Strips op het startscherm**, zodat ze niet tussen de rest verdwijnen. Werkt ook met een Grimmory-server.
- **"Recent toegevoegd" toont nu ook boeken van je server.** Die hadden geen datum en belandden daardoor altijd achteraan; de app gebruikt nu de datum van het bestand op de server. Dit geldt voor boeken die na deze versie zijn doorzocht.

## 2.99 — 2026-08-12

- **Strips en audioboeken op je server worden nu gevonden.** De app keek alleen naar EPUB en PDF; al het andere werd bij het doorzoeken overgeslagen. CBZ-strips en audiobestanden (mp3, m4b, m4a, aac) staan nu gewoon in je bibliotheek. CBR blijft buiten beeld: dat is een RAR-archief en daar kan de app niet in kijken — zichtbaar maken wat je niet kunt openen leek ons vervelender dan weglaten.
- **Strips lezen** met bladeren per pagina, knijp-zoomen en dubbeltikken om in te zoomen. De app onthoudt op welke pagina je gebleven was.
- **Audioboeken kun je afspelen zonder ze eerst binnen te halen.** Een audioboek is al gauw honderden megabytes; met "Luisteren" begin je meteen en wordt alleen opgehaald wat er op dat moment nodig is. Wil je hem offline kunnen horen, dan kan downloaden nog steeds.
- **De speler onthoudt waar je gebleven was**, ook zonder Grimmory-server.
- **Omslag, titel en schrijver van een audioboek** worden uit het bestand zelf gehaald — uit alleen de eerste tienduizenden bytes, niet het hele bestand. Werkt voor mp3 en voor m4b/m4a.

## 2.98 — 2026-08-12

- **Een schrijver uit je eigen bibliotheek kun je nu bewerken, met opzoeken erbij.** Via het potlood op het schrijversscherm pas je de naam, het levensbericht en de foto aan; met de zoekknop haal je die gegevens van Wikipedia. **Verander je de naam, dan wordt die in alle boeken van die schrijver meteen meeveranderd** — en bestaat de nieuwe naam al, dan worden de twee samengevoegd.
- **De foto van een schrijver staat nu ook in het rondje in de schrijverslijst**, niet alleen op het scherm van de schrijver zelf. Wat de app nog niet heeft opgehaald blijft leeg; met "Schrijversgegevens aanvullen" in het onderhoudsscherm haal je ze in één keer op.

## 2.97 — 2026-08-12

- **Het schrijversscherm toont nu ook de foto en het levensbericht van schrijvers uit je eigen bibliotheek.** Die gegevens werden al opgehaald en naast je boeken bewaard, maar je zag ze alleen bij een boek — het schrijversscherm zelf bleef leeg.
- **Onderhoud voor je eigen servers**, in Instellingen. Drie hulpmiddelen die eerder alleen met een Grimmory-server bestonden:
  - **Schrijvers samenvoegen** — "P.G. Wodehouse", "P. G. Wodehouse" en "p g wodehouse" worden als één schrijver herkend; jij kiest welke schrijfwijze blijft.
  - **Schrijversgegevens aanvullen** — haalt van al je schrijvers in één keer de foto en het levensbericht op, in plaats van pas wanneer je toevallig een boek van ze opent.
  - **Taalcodes standaardiseren** — brengt "nl", "nl-NL" en "Dutch" onder één noemer, zodat filteren op taal klopt.
- Deze hulpmiddelen werken op de gegevens die de app naast je boeken bewaart; je boekbestanden worden er niet door aangepast.

## 2.96 — 2026-08-12

- **"Ook in het boekbestand zelf opslaan" werkte alleen als je het boek via je server opende.** Bewerkte je hetzelfde boek vanuit Schrijvers of Start, dan werd de instelling genegeerd en bleef het bestand ongemoeid. Beide wegen doen nu hetzelfde.

## 2.95 — 2026-08-12

- **Je kunt de gegevens nu ook in het boekbestand zelf laten opslaan.** Tot nu toe werden je wijzigingen naast het boek bewaard, zodat andere programma's de oude titel bleven tonen. Zet je in het bewerkscherm "Ook in het boekbestand zelf opslaan" aan, dan worden titel, schrijver, taal en samenvatting in het EPUB geschreven. Het boek wordt daarvoor opgehaald, aangepast en teruggezet op je server. Alleen voor EPUB; de instelling blijft onthouden en staat standaard uit.
- Bij het aanpassen van een boekbestand blijft het origineel op je server staan tot de nieuwe versie volledig is geüpload. Valt de verbinding weg, dan is je boek ongemoeid en ligt er hooguit een tijdelijk bestand naast. Alles in het boek behalve de metadata wordt ongewijzigd overgenomen — er wordt niets opnieuw ingepakt.

## 2.94 — 2026-08-12

- **Het aantal boeken achter een schrijver liep niet mee.** De schrijverslijst werd één keer opgebouwd en daarna niet meer; kwamen er boeken bij, dan bleven de getallen op de oude stand staan terwijl het openen van die schrijver wél alles liet zien. De lijst werkt nu bij zodra er boeken bijkomen, en je kunt hem omlaagtrekken om te vernieuwen.
- **Achter elke server in het zijpaneel staat nu hoeveel boeken de app van die server kent**, net als bij de bibliotheken.

## 2.93 — 2026-08-12

- **Een boek bewerken zonder Grimmory-server gaf "Serverfout (401)".** Het opslaan van de gegevens ging goed, maar de omslag werd daarna alsnog naar een Grimmory-server gestuurd die je niet hebt. Datzelfde gold voor het wijzigen van de taal en de schrijver. Die gaan nu allemaal naar je eigen opslag of naar je WebDAV-server, net als de rest van de bewerking.

## 2.92 — 2026-08-12

- **Een boek bewerken kan nu ook zonder Grimmory-server.** De potloodknop was gekoppeld aan een beheerdersrol op die server, en verscheen dus nooit als je alleen je eigen bestanden of een WebDAV-server gebruikt. Vanuit Schrijvers, Start of waar dan ook kun je nu titel, schrijver, taal en samenvatting aanpassen. Voor een geïmporteerd bestand blijft dat op je toestel; voor een boek van je WebDAV-server gaat het naar die server, zodat je andere toestellen het ook zien.
- **Je bewerking wordt nu meteen naar je server geschreven.** Dat gebeurde pas twintig seconden nadat het stil werd, wat bedoeld is voor het massaal aanvullen van omslagen — sloot je de app in die tijd, dan was je wijziging weg.
- **Een boek bewerken dat je via de mappenbrowser had gevonden ging verloren.** Stond het boek niet in een doorzochte index, dan werd alleen de omslag bewaard en verdwenen titel en schrijver zonder melding. Het boek wordt nu alsnog aan de index toegevoegd.
- **Alles downloaden in één keer**, bij een schrijver en in een servermap. Boven de twintig boeken wordt eerst gevraagd of je het zeker weet, en tijdens het downloaden zie je de voortgang met een stopknop. In een map worden alleen de boeken in die map gepakt, niet die in de submappen.
- **Het aantal boeken naast een schrijver klopte niet.** Schrijvers werden voor die telling op hun exacte schrijfwijze gegroepeerd, terwijl het openen van een schrijver hoofdletters juist negeert. "Stephen King" en "STEPHEN KING" stonden daardoor als twee regels met elk een deel van de boeken, terwijl je bij het openen van één van beide het volledige aantal kreeg. Ze worden nu als één schrijver geteld.
- **Bij het bladeren door de mappen van je server kun je kiezen tussen een lijst en een raster met omslagen.** De keuze blijft bewaard.
- **Open je een boek vanuit de mappenbrowser, dan zie je nu meteen de omslag, de titel en de schrijver.** Die waren al opgehaald voor het overzicht, maar werden niet doorgegeven aan het detailscherm — dat begon daardoor blanco.

## 2.90 — 2026-08-12

- **Je boeken op een WebDAV-server tellen nu overal mee.** Start, Schrijvers en Collecties lieten alleen zien wat je zelf had geïmporteerd of al had gedownload — de duizenden boeken die de app op je server had gevonden zaten er niet bij, en waren dus alleen via het serveroverzicht te vinden. Nu maakt het niet meer uit waar een boek vandaan komt: het staat gewoon onder zijn schrijver. Tik je zo'n boek aan, dan wordt het op dat moment van je server gehaald.
- Een boek dat je al hebt binnengehaald verschijnt niet meer dubbel naast zijn versie op de server.
- De schrijversnaam van een serverboek komt uit het boekbestand zelf; zolang de app dat nog niet heeft opgehaald staat het boek onder "Onbekende schrijver" en schuift het vanzelf op zijn plek zodra dat gebeurd is.

## 2.89 — 2026-08-12

- **Door de mappen van je server bladeren, zonder te wachten op het doorzoeken.** Rechtsboven in het boekenoverzicht van een server staat nu een mapknop. Daarmee loop je je server door zoals je dat op je computer zou doen: elke map wordt opgehaald op het moment dat je hem opent, dus je kunt meteen een boek zoeken en lezen. Van de boeken in de map die je openslaat worden de omslag, de titel en de schrijver erbij gehaald terwijl je kijkt. Bij een bibliotheek van duizenden mappen is dat het verschil tussen direct beginnen en minutenlang wachten. Het doorzoeken van de hele bibliotheek blijft bestaan en blijft nodig voor zoeken, de schrijverslijst en het Start-scherm.
- **Een nieuwe server wordt niet meer ongevraagd helemaal doorzocht.** Voorheen begon dat vanzelf zodra je zijn boeken opende, wat bij een grote bibliotheek minuten stil wachten betekende zonder dat je erom had gevraagd. Nu krijg je de keuze: doorzoeken, of meteen door de mappen bladeren. Bewaarde de app al eerder een boekenindex op de server zelf, dan wordt die nog steeds vanzelf geladen — dat is één bestand en zo gebeurd.

## 2.88 — 2026-08-12

- **Omslagen en schrijversnamen ophalen kost nu een kwart van het dataverkeer.** De app haalde per boek het hele bestand van je server op om er een plaatje en een naam uit te vissen en gooide de rest weg; bij een grote bibliotheek liep dat in de gigabytes. Nu wordt alleen het stukje opgehaald dat er werkelijk toe doet. Op een verzameling van bijna tienduizend boeken scheelt dat ruwweg vijf gigabyte. Servers die dit niet ondersteunen werken gewoon zoals voorheen.
- **Het aanvullen van omslagen wacht nu tot het doorzoeken klaar is.** Beide gebeurden tegelijk en gebruikten dezelfde verbinding met je server, waarbij de zware boekdownloads de lichte mapopvragingen in de weg zaten — waardoor juist het doorzoeken, dat je als eerste wilt zien, langzaam ging.

## 2.87 — 2026-08-12

- **Het doorzoeken van een WebDAV-server gaat ongeveer vier keer zo snel.** De app vroeg de mappen één voor één op en wachtte telkens op het antwoord voor hij verder ging; nu vraagt hij er acht tegelijk op. Op een bibliotheek van zo'n vierduizend mappen scheelt dat ruwweg vier en een halve minuut wachten tegenover iets meer dan één. Servers die de hele mappenboom in één keer kunnen leveren gebruikten die snelle weg al — maar veel servers, waaronder Synology, staan dat niet toe en waren dus altijd op de trage manier aangewezen.
- **Het ophalen van omslagen en schrijversnamen gaat eveneens sneller**, om dezelfde reden: acht boeken tegelijk in plaats van drie.

## 2.86 — 2026-08-11

- **Favorieten op je eigen geïmporteerde boeken wezen na een herstart een ander boek aan.** Die boeken krijgen bij elke start een nieuw intern nummer toegekend, in de volgorde waarin ze op schijf gevonden worden — en juist dat nummer werd als favoriet opgeschreven. Startte je de app opnieuw, dan hoorde het bij een ander boek. Favorieten worden nu bewaard op iets dat niet verandert: het bestand zelf, net zoals collecties dat al deden. Favorieten op boeken van je server werkten wel goed en blijven behouden; die op geïmporteerde boeken zijn niet te herstellen en beginnen opnieuw.
- **Favorieten beloofden synchronisatie tussen je apparaten, maar deden dat nooit.** De app schreef ze naar iCloud zonder daar toestemming voor te hebben aangevraagd, waardoor iOS het stilzwijgend negeerde. Je favorieten werkten al die tijd op de lokale kopie — dat verandert dus niets — maar de app belooft nu niets meer wat hij niet waarmaakt.
- **Vijf teksten stonden nog in het Nederlands als je de app in het Engels gebruikte**, waaronder drie voorleeslabels voor VoiceOver.

## 2.85 — 2026-08-11

- **Je server werd onterecht als "alleen-lezen" aangemerkt** (het slotje in Instellingen). De app testte zijn schrijfrechten met een bestandje dat met een punt begon, en veel servers — waaronder QNAP met Apache — weigeren zulke verborgen bestanden standaard. De boekenindex zelf heeft geen punt en werd wél geaccepteerd, dus de test mat iets anders dan wat de app werkelijk doet. Het testbestand heet nu `write-test.tmp`.
- **Mislukt het bijwerken van de index op je server, dan zegt de app dat nu ook.** Die fout werd volledig weggeslikt; je kon het alleen ontdekken door op je NAS naar de datum van het bestand te kijken. De reden staat nu in de regel bovenaan het serverscherm.

## 2.83 — 2026-08-11

- **Je WebDAV-server wordt niet meer bij elke start opnieuw doorzocht.** De bewaarde lijst werd genegeerd doordat een scan die niet helemaal afmaakte — bij een grote bibliotheek bijna altijd — als "nooit gescand" gold. De app toont nu wat hij van je server kent en jij bepaalt zelf wanneer je ververst. Stond er nog helemaal niets, dan zoekt hij wel vanzelf.
- **Boeken verdwenen tijdens het opnieuw zoeken.** Een herscan begon met een lege lijst en vulde die gaandeweg, waardoor nog niet teruggevonden boeken tijdelijk uit beeld waren — en blijvend als de scan afbrak. Inclusief hun al opgehaalde omslag en schrijver. De scan begint nu bij wat er al is.
- **Aantal boeken naast de servernaam**, in Instellingen en in het serveroverzicht.
- **Omslagen en schrijvers worden nu voor je hele bibliotheek opgehaald**, niet alleen voor de boeken die je toevallig in beeld hebt gehad. Dat gebeurt rustig op de achtergrond en blijft bewaard, dus het is eenmalig werk per boek. De regel bovenaan laat zien hoeveel er nog te gaan zijn.
- **De app schrijft veel minder naar je server.** Grim Reader houdt op je WebDAV-server een boekenindex bij (`.grimreader/books.yaml`) zodat een tweede toestel niet opnieuw hoeft te zoeken. Die werd bij élk aangevuld boek opnieuw geüpload; bij een grote bibliotheek werden dat duizenden uploads van een steeds groter bestand. Nu wordt dat gebundeld tot één keer.
- Op de iPad stonden je OPDS-catalogi dubbel: als eigen onderdeel én bij de servers. Nu alleen nog bij de servers, net als op de iPhone.

## 2.82 — 2026-08-11

- **Zoeken in een OPDS-catalogus gaf "Kan niet laden … requires the use of a secure connection".** Catalogi geven hun zoekadres vaak nog als `http://` op, ook als ze zelf allang via `https://` draaien (Project Gutenberg doet dat), en iOS blokkeert zo'n onbeveiligde aanroep. De app zet dat adres nu om naar `https` wanneer de catalogus zelf ook beveiligd is. Een server op je eigen netwerk die bewust over `http` draait blijft ongemoeid.

## 2.81 — 2026-08-11

- **Je eigen OPDS-catalogi staan nu bij je WebDAV-servers onder "Servers"**, in plaats van in een aparte tab "Mijn catalogi". Het zijn allebei bronnen die je zelf toevoegt, dus die horen bij elkaar — en het scheelt een tab in de onderbalk.
- **Zoeken in een OPDS-catalogus werkt nu vanzelf.** Voorheen moest je bij het toevoegen met de hand een zoek-URL invullen; deed je dat niet, dan was er simpelweg geen zoekbalk en zag je niet waarom. De app vraagt de catalogus nu zelf om zijn zoekadres (via de zoeklink in de feed, en zo nodig de OpenSearch-beschrijving daarachter). Het handmatige veld blijft bestaan voor het geval een catalogus dat niet netjes publiceert.

## 2.80 — 2026-08-11

- **Eigen collecties.** Onder Bladeren → Collecties maak je zelf groepen ("Sciencefiction", "Nog lezen") om je boeken te ordenen. Toevoegen doe je vanuit Mijn boeken: houd een boek ingedrukt en kies "Toevoegen aan collectie". Een boek kan in meerdere collecties zitten, en er wordt niets verplaatst of hernoemd op schijf. Werkt voor zowel geïmporteerde bestanden als van je server gedownloade boeken.
- **Je eigen OPDS-catalogus kan weer.** Onder Instellingen → Servers voeg je het adres van je eigen bron toe, bijvoorbeeld een Calibre-Web-server — net zoals je dat met WebDAV en Grimmory doet. De app levert zelf geen catalogi mee; de tab "Mijn catalogi" verschijnt pas zodra je er een hebt toegevoegd.
- **Een scan van een WebDAV-server stopt niet meer als je van tab wisselt, en toont gevonden boeken meteen.** De scan hing aan het scherm en werd door het systeem afgebroken zodra je wegklikte, waarna al het werk verloren was en hij bij terugkomst weer bij nul begon. De scan loopt nu los van het scherm door, en boeken verschijnen in de bibliotheek zodra ze gevonden zijn in plaats van pas aan het eind.
- **Van je server gedownloade boeken staan nu ook onder Start en Schrijvers als je offline bent.** Ze zaten in een andere opslag dan geïmporteerde bestanden, en alleen die laatste werd gebruikt om die schermen te vullen — een gedownload boek was daardoor onderweg alleen via Mijn boeken te vinden. Wie uitsluitend downloadt zag die schermen zelfs helemaal leeg.
- **Boeken zonder schrijver in hun metadata (vaak PDF's) verdwenen uit de schrijverslijst.** Die staan nu onder "Onbekende schrijver".
- Het sorteermenu bij Schrijvers (naam, aantal boeken, recent toegevoegd) deed niets zolang je zonder server werkte. Dat werkt nu.

## 2.79 — 2026-08-11

- **"Overslaan"-knop op het inlogscherm.** Bij een verse installatie oogde het inlogscherm als een verplichte instellingenpagina: twee secties met (lege) inlogvelden vóór je "WebDAV-server toevoegen" of "Offline demo" tegenkwam. Rechtsboven staat nu direct een "Overslaan"-knop die naar een leeg hoofdscherm gaat — geen voorbeeldboeken zoals de demo, gewoon een lege "Mijn boeken" voor wie eigen bestanden importeert of een WebDAV-server toevoegt.
- **De app valt nu terug op lokale boeken als de server niet bereikbaar is, ook al heeft het toestel internet.** Weg van huis met mobiel internet aan dacht de app eerder dat hij bij de Grimmory-server kon (het toestel heeft immers internet), en elk scherm probeerde de server alsnog te bereiken — tot 20 seconden per verzoek, zonder nette terugval. Er is nu een aparte, snelle proef (5s) die de server zelf test in plaats van alleen de internetverbinding van het toestel; is de server onbereikbaar, dan schakelt de app meteen om naar lokaal geïmporteerde/gedownloade boeken. Werkt ook beter in vliegtuigmodus.

## 2.78 — 2026-07-18

- **Tikken op een plaatje in een EPUB speelt nu het bijbehorende geluid én opent het plaatje schermvullend** (met knijp-zoom). Twee bugs hielden het geluid daarvoor stil: het pad naar het audiobestand werd relatief doorgegeven in plaats van als volledige URL, en de vergelijking op tagnaam ging mis omdat XHTML als XML wordt gelezen (kleine letters in plaats van hoofdletters).

## 2.77 — 2026-07-18

- Een tik op een plaatje bereikte de leesweergave helemaal niet: er ligt een onzichtbare laag overheen die veegbewegingen opvangt om te kunnen bladeren, en die slokte de tik op. De app vraagt nu bij een tik aan de pagina of daar een plaatje met geluid zit — zonder het bladeren te breken.

## 2.76 — 2026-07-18

- Geluid dat in een EPUB aan een plaatje hangt (`epub:trigger`) wordt nu door de app zelf afgespeeld. Rechtstreeks afspelen vanuit de pagina werkt niet betrouwbaar op iOS.

## 2.75 — 2026-07-08

- Internetboeken (OPDS/Gutenberg) verwijderd uit de App Store-build.

## 2.74 — 2026-07-02

- **Tekst en bediening vallen op de iPhone niet meer weg aan de zijkanten tijdens het voorlezen.** De bedieningsrij was met zes knoppen breder dan het scherm en rekte daardoor de hele leesweergave op; de weergave-knop (AA) wijkt nu zolang het voorlezen speelt.
- Het parkeren van de leesweergave bij achtergrond-voorlezen (2.73) is teruggedraaid: het loste het iPad-beginscherm-geval niet op en veroorzaakte alleen een onnodige pagina-heropbouw bij terugkeer. Eindstand: audioboeken spelen overal door op iPhone en iPad; voorlezen speelt op de iPhone overal door en op de iPad in de app en met het scherm op slot.

## 2.73 — 2026-07-02

- **Voorlezen speelt nu ook op de iPad door na het wegvegen naar het beginscherm.** De leesweergave (webweergave) wordt tijdens achtergrond-voorlezen tijdelijk geparkeerd, zodat iPadOS de audio niet meer meetrekt bij het slapend maken van die weergave — op de iPhone werkte dit al. Bij terugkeer bouwt de pagina zich opnieuw op.
- **Engelse vertaling gerepareerd:** ruim honderd teksten (waaronder de voorleesknop, vertalen, catalogi en zoeken) toonden in de Engelse interface nog Nederlands.
- **Voorlezen toont boektitel, auteur en omslag op het toegangsscherm**, net als de audioboekspeler.
- **De voorleesknop rekt niet meer uit** zodra het voorlezen speelt: tijdens het afspelen toont hij alleen het stop-icoon.

## 2.72 — 2026-07-02

- **Diagnoseregel uit het voorleespaneel verwijderd** — het achtergrond-onderzoek is afgerond. Eindstand: voorlezen speelt door met het scherm op slot, met bediening op het toegangsscherm; alleen naar het beginscherm navigeren stopt het nog, door een bekende WebKit-beperking waarvoor geen nette oplossing bestaat. Audioboeken spelen overal door, ook op het beginscherm.

## 2.71 — 2026-07-02

- **De leesweergave geeft de audiobesturing niet meer uit handen.** De ingebouwde webweergave kreeg altijd rechten om media automatisch af te spelen (voor video's in EPUB's), en claimde daarmee het audiosessiebeheer van de app — met als gevolg dat iOS de audio bij het verlaten van de app uitschakelde. Die rechten gelden nu alleen nog voor boeken die daadwerkelijk video of audio bevatten.
- **Voorlezen heeft nu bediening op het toegangsscherm**: afspelen/pauzeren en zin vooruit/terug, net als de audioboekspeler.

## 2.70 — 2026-07-01

- **Voorlezen fundamenteel herbouwd voor betrouwbaar doorspelen op de achtergrond.** Zes pogingen om de live spraakmotor op de achtergrond aan de praat te houden strandden op hetzelfde iOS-gedrag: de volgende zin start simpelweg niet meer, hoe correct de audio-instellingen ook staan. Het voorlezen rendert de zinnen nu vooraf als kleine audiofragmenten en speelt die naadloos af via dezelfde afspeeltechniek als audioboeken — die aantoonbaar wél feilloos doorspelen. Bediening, zin-oplichting, hoofdstukdoorloop en snelheid werken zoals voorheen.

## 2.69 — 2026-07-01

- **Voorlezen op de achtergrond, volgende poging:** de spraakstem gebruikt nu een eigen, door iOS beheerde audiosessie (de bekende oplossing van de Apple-ontwikkelaarsforums voor "leest één zin en valt dan stil"). De diagnose uit 2.68 bewees dat de app-sessie zelf al die tijd correct stond, dus het probleem zit in de spraakmotor zelf.
- Diagnoseregel uitgebreid: toont bij terugkeer in de app nu ook of de spraakmotor nog leefde en bij welke zin hij stond.

## 2.68 — 2026-07-01

- **Voorlezen op de achtergrond: de echte oorzaak gevonden en verholpen.** De diagnose uit 2.67 wees uit dat de audiosessie al die tijd correct stond — het probleem is dat de spraakstem tussen twee zinnen een fractie van een seconde stil is, en iOS de app precies in dat gaatje als "speelt niets" aanmerkt, waarna de volgende zin nooit meer start. Een onhoorbare achtergrondloop houdt de audio nu continu, zodat het voorlezen ook op de achtergrond gewoon doorleest.

## 2.67 — 2026-07-01

- **Voorlezen op de achtergrond: terug naar de bewezen werkende aanpak.** De slimmere sessie-afhandeling uit 2.66 bleek de verse start juist te breken; het voorlezen herstelt de audiosessie nu altijd expliciet vóór het starten, exact zoals in de versie waar dit aantoonbaar werkte.
- **Tijdelijke diagnoseregel in het voorleespaneel** die laat zien wat de audiosessie werkelijk deed — ook van de vorige app-sessie, mocht de app op de achtergrond zijn beëindigd. Wordt weer verwijderd zodra het achtergrond-voorlezen op alle paden bevestigd werkt.

## 2.66 — 2026-07-01

- **Voorlezen bij een verse start speelt weer door op de achtergrond.** De leesweergave zelf (de webweergave die de boekpagina toont) claimt bij het laden de audiosessie, waardoor het voorlezen in 2.65 op de achtergrond stilviel en de app zelfs afgesloten kon worden. Het voorlezen en de ingesproken-audiospeler zetten de sessie nu eerst expliciet terug — behalve wanneer die net door de audioboekspeler is overgedragen, want dat pad werkte juist al.

## 2.65 — 2026-07-01

- **Voorlezen na een audioboek werkt weer op de achtergrond.** In 2.64 stopte het voorlezen op de achtergrond (na de lopende zin, en de app kon zelfs afgesloten worden) als er eerder in dezelfde sessie een audioboek had gespeeld — de audiosessie-wissel tussen de twee kon stilletjes mislukken. De overdracht houdt de sessie nu actief.
- **De EPUB-lezer sluiten stopt een op de achtergrond spelend audioboek niet meer**: opruim-stops laten de audiosessie voortaan met rust als ze zelf niets afspeelden.

## 2.64 — 2026-07-01

- **Audioboeken spelen door als je de speler sluit.** Het spelerscherm sluiten stopt het afspelen niet meer: je kunt verder bladeren door je bibliotheek terwijl het boek doorloopt, met bediening op het toegangsscherm. Het boek opnieuw openen koppelt weer aan de lopende weergave, op de juiste positie.
- **Ingesproken boeken (zoals van Grim Books) spelen betrouwbaarder door met het scherm op slot**, en pauzeren nu netjes bij een telefoontje of Siri — met automatisch hervatten na afloop. Voorheen bleef de voorlezing na zo'n onderbreking stil hangen.
- **Veiligheid en stabiliteit:** een kwaadaardig EPUB-bestand kan niet langer bestanden buiten zijn eigen cache-map schrijven; twee verschillende boeken met dezelfde bestandsnaam tonen niet langer elkaars inhoud; en de app declareert nu een privacy-manifest (geen tracking, geen dataverzameling).

## 2.63 — 2026-07-01

- **Voorlezen speelt weer betrouwbaar door op de achtergrond.** De lockscreen-bediening uit 2.62 bleek de achtergrond-audio te verstoren (het voorlezen stopte zodra je naar het beginscherm ging); die toevoeging is teruggedraaid. Het voorlezen loopt nu weer ononderbroken door op de achtergrond en met het scherm op slot, zoals in 2.61.

## 2.62 — 2026-07-01

- **Voorlezen heeft nu bediening op het toegangsscherm en in Bedieningspaneel.** Titel, auteur en omslag van het boek verschijnen in het "speelt nu"-paneel, met knoppen voor afspelen/pauzeren en de vorige/volgende zin — ook met het scherm op slot. Voorheen had alleen de audioboek-speler dit.

## 2.61 — 2026-07-01

- **Voorlezen speelt nu door op de achtergrond en met het scherm op slot.** Voorheen las de voorleesstem één zin, stopte en wachtte — waardoor iOS de app op de achtergrond schorste en het geluid na de eerste zin stilviel. De resterende zinnen van een hoofdstuk worden nu in één keer klaargezet, zodat het voorlezen ononderbroken doorloopt.
- **Lees-sjablonen** staan in Instellingen nu als een navigeerbare lijst in plaats van een keuzemenu.

## 2.60 — 2026-07-01

- **De app is niet meer kaal zonder Grimmory-server:** Start (Lees verder/Recent toegevoegd) en Schrijvers vullen zich nu met je eigen lokaal geïmporteerde of via WebDAV gedownloade boeken, ook zonder serververbinding. Series blijft voorlopig leeg — dat vraagt nog nieuwe metadata die nog niet uit boeken gelezen wordt.
- **Boeken toevoegen via bestandskiezer:** een "+"-knop in "Mijn boeken" opent de Bestanden-app als alternatief voor "Open met…".

## 2.59 — 2026-07-01

- **Bug uit 2.58 hersteld: bladeren via swipe deed het niet meer.** De vorige release liet tikken op knoppen/video-bediening in de pagina doorvallen naar de webweergave, maar die wijziging blokkeerde per ongeluk ook de swipe-gesture zelf. Bladeren werkt weer; knoppen/video-bediening in de pagina zijn (net als vóór 2.58) bereikbaar na het openen van de bedieningsbalk.
- **Taal, leeftijdscategorie, uitgever, datum en beschrijving** uit het boek zelf worden nu gelezen en getoond bij geïmporteerde/WebDAV-boeken, inclusief boeken die de nieuwere `dcterms:`-metadatavorm gebruiken in plaats van de klassieke `dc:*`-elementen.

## 2.58 — 2026-07-01

- **Knoppen/links in de paginatekst weer aantikbaar:** de vorige swipe-only-wijziging blokkeerde per ongeluk óók gewone knoppen, video-bediening en links in de pagina zelf, niet alleen het bladeren. Tikken vallen nu door naar de webweergave; swipen blijft gewoon werken om te bladeren.
- **`<epub:trigger>` ondersteund:** boeken die knoppen declaratief koppelen aan acties (afspelen/pauzeren/dempen van video of audio, zonder eigen script) deden voorheen niets — geen enkele browser-engine interpreteert dit uit zichzelf. Grim Reader bekabelt dit nu zelf (play/resume/pause/stop/mute/unmute/show/hide).

## 2.57 — 2026-06-30

- **Bladeren alleen via swipe:** een tik ergens op de pagina liet altijd óf direct naar de vorige/volgende pagina springen, óf (op video-pagina's) de bedieningsbalk opspringen — allebei voelde onvoorspelbaar, vooral als je een verkennende tik deed op een pagina met video. Tikken doet nu niets meer behalve de onderste strook die de balk opent; bladeren gaat voortaan uitsluitend via swipe.

## 2.56 — 2026-06-30

- **`navigator.epubReadingSystem` toegevoegd:** boeken met eigen scripts (EPUB3 "scripted content") kunnen nu detecteren wat de lezer ondersteunt, zoals de spec voorschrijft. Gemeld als geen muis-events (een touch-toestel heeft er geen), zodat scripts die daarop letten netjes terugvallen op native bediening.
- **`linear="no"`-pagina's overgeslagen:** een omslagpagina die in de spine buiten de normale leesvolgorde staat (zoals bij het EPUB3-voorbeeldbestand "A Shared Culture") verscheen voorheen ten onrechte als gewone eerste pagina, dubbel op met het al aparte omslagscherm van de app. Wordt nu overgeslagen, zoals de spec voorschrijft.

## 2.55 — 2026-06-30

- **Video in EPUB's speelt nu af:** `autoplay`-video startte nooit vanzelf (WKWebView blokkeert dat standaard zonder gebruikersactie), en de onzichtbare bladerlaag onderschepte ook elke tik bedoeld voor de eigen afspeelknop van de video. Beide zijn gefixt: autoplay-video start nu vanzelf, en op pagina's met video maakt de bladerlaag plaats na de eerste tik zodat de video-bediening bereikbaar wordt.

## 2.54 — 2026-06-30

- **EPUB3 Media Overlays (voorlezing met echte audio):** boeken die per pagina een ingesproken audiospoor + SMIL-synchronisatie bevatten (zoals Grim-books die genereert) tonen nu een "Voorlezing afspelen"-knop met de eigen audio van het boek, in plaats van alleen de robotstem-voorleesfunctie. Speelt automatisch door naar de volgende pagina als die ook audio heeft, met pauzeren en vorig/volgend fragment.

## 2.53 — 2026-06-30

- **Elegantere offline-weergave:** zonder internetverbinding verbergt de app nu tabs en secties die een server nodig hebben (Start, Alle boeken, Series, Schrijvers, Favorieten, Zoeken, Servers en Internet boeken) in plaats van overal losse "Kan niet laden"-foutmeldingen te tonen. "Mijn boeken" en Instellingen blijven gewoon werken; zodra de verbinding terugkomt, verschijnen de andere tabs vanzelf weer.
- **Achtergrondafbeelding ook bij geïmporteerde boeken:** de template-instelling `image_book_card_bg` werkte al op de detailpagina van serverboeken, maar niet bij boeken die je zelf importeert of download. Dat is nu gelijkgetrokken.

## 2.52 — 2026-06-30

- **Cover bij geïmporteerde boeken:** EPUB's die je via "Open met…" of AirDrop importeert tonen nu hun ingebedde omslag (plus titel en auteur uit het bestand) in de bibliotheek, net als bij WebDAV. Voorheen bleef de cover leeg.

## 2.51 — 2026-06-28

- **Achtergrondafbeelding op de boekdetailpagina:** `image_book_card_bg` in het template vult nu de bovenste kaart (omslag + titel + auteur) op de detailpagina. Aanbevolen afmeting: ≥ 1290 × 900 px.

## 2.5 — 2026-06-27

- **Commentaar in template-JSON:** je kunt nu `//` en `/* */` commentaar in `template.json` zetten; de app negeert dit netjes bij het inlezen.
- **Template verwijderen schakelt direct terug naar Standaard:** als je het actieve template verwijdert, springt de app meteen naar het Standaard-template.

## 2.4 — 2026-06-27

- **Transparantie van boekenkaarten instelbaar:** voeg `"card_opacity"` (0.0–1.0) toe aan je template om de secties "Lees verder", "Recent toegevoegd" enz. doorzichtig te maken zodat een achtergrondafbeelding doorschijnt.
- **Templates verwijderen:** in Instellingen verschijnt een verwijderknop zodra je een zelfgemaakt template selecteert. Ingebouwde templates kunnen niet verwijderd worden.
- **Kerst-template verwijderd:** het ingebouwde kerstthema is uit de app gehaald.

## 2.3 — 2026-06-27

- **Achtergrondafbeelding van geïmporteerde templates werkt nu correct:** na het importeren toonde de achtergrondafbeelding soms niet. Dit is verholpen.
- **Vorig gekozen template wordt onthouden:** de app herinnert na herstarten welk template je had geselecteerd.

## 2.2 — 2026-06-27

- **Templates importeren via .grimtemplate-bestanden:** deel een `.grimtemplate`-bestand via AirDrop, Mail of de Bestanden-app, of gebruik de importknop in Instellingen → Weergave. Het bestand is een gewone zip met een `template.json` en optionele afbeeldingen.
- **OpenDyslexic-ondersteuning:** stel `"font_body": "opendyslexic"` in om het ingebouwde OpenDyslexic-lettertype in te schakelen — de EPUB-lezer schakelt automatisch mee.
- **Meerdere templates:** je kunt meerdere templates installeren en via de picker in Instellingen wisselen.

## 2.1 — 2026-06-27

- **Achtergrondafbeelding in templates:** voeg `"image_background"` toe aan je template voor een eigen foto of illustratie als achtergrond van het startscherm. Aanbevolen afmeting: ≥ 1290 × 2800 px.

## 2.0 — 2026-06-27

- **Templates passen nu de volledige app-stijl aan:** kleuren, lettertypen, hoekradius en slagschaduw uit het template worden toegepast in het startscherm en de boekdetailpagina. Het Standaard-template blijft het systeem-uiterlijk volgen (inclusief donkere modus).

## 1.98 — 2026-06-26 *(eerste App Store-release)*

- **Onderhoud opgeschoond:** de opties "Boeken zonder auteur aanvullen" en "Boeken
  zonder cover aanvullen" zijn verwijderd (werkten nog niet betrouwbaar).
- **Onder de motorkap:** compiler-waarschuwingen weggewerkt (actor-isolatie in de
  audioboekspeler en wat ongebruikte code), zodat de build schoon is en Swift 6-klaar.

## 1.97 — 2026-06-26

- **Diagnose-weergave verwijderd:** nu de eerste tik op Vertalen betrouwbaar de
  juiste paginatekst pakt, is de tijdelijke "Diagnose (tijdelijk)"-sectie en de
  bijbehorende interne meet-code weggehaald.

## 1.96 — 2026-06-26

- **Eerste tik op Vertalen pakt nu meteen de juiste paginatekst:** het
  vertaalscherm werd geopend via een aparte aan/uit-schakelaar terwijl de tekst in
  losse toestand stond, waardoor de sheet die tekst soms nog leeg inlas (de "0
  tekens / geen debug"-meldingen). De paginatekst reist nu mee als het item dat het
  scherm opent, dus het scherm krijgt gegarandeerd precies de uitgelezen pagina.

## 1.95 — 2026-06-26

- **Vertalen leest de pagina nu zonder reflow-race uit:** de uitlezing zette vlak
  vóór het meten de pagina-transform tijdelijk uit en mat soms op de oude posities,
  waardoor de eerste tikken leeg terugkwamen en hij op het hele hoofdstuk terugviel.
  De transform wordt nu niet meer aangeraakt; de paginapositie wordt rechtstreeks
  uit de live-transform berekend, robuust voor 1 én 2 kolommen. (Diagnose staat nog
  één build aan om dit te bevestigen.)

## 1.94 — 2026-06-26

- **Tijdelijke diagnose terug in de vertaalweergave:** toont de interne
  leestoestand (o.a. scroll-modus, pagina, kolommen, lengte) om te achterhalen
  waarom het vertalen nog het hele hoofdstuk pakt. Wordt na de fix weer verwijderd.

## 1.93 — 2026-06-26

- **Vertalen pakt nu correct de huidige pagina, ook met twee kolommen:** de
  paginatekst werd bepaald door af te ronden op één staprondte, waardoor de tweede
  kolom (en soms de hele pagina) buiten beeld viel en hij terugviel op het hele
  hoofdstuk (traag). De zichtbare tekst wordt nu bepaald op de x-band van de pagina,
  met een terugval op wat letterlijk in beeld staat. De korte herpoging is ingekort.

## 1.92 — 2026-06-26

- **Vertalen pakt nu betrouwbaar de huidige pagina, ook bij de eerste tik:** de
  oorzaak was een timing-race — bij de eerste tik was de pagina-uitlezing nog niet
  gereed, waardoor hij leeg terugkwam en op het hele hoofdstuk terugviel (traag). De
  app probeert de zichtbare paginatekst nu kort opnieuw tot die beschikbaar is.
- **Tijdelijke diagnose verwijderd** nu de oorzaak gevonden is.

## 1.91 — 2026-06-26

- **Diagnose aangescherpt:** de tijdelijke diagnose-info wordt nu synchroon vastgelegd
  vóór het ophalen van de paginatekst, zodat zichtbaar wordt of de uitlees-koppeling
  tussen de lezer en de vertaalweergave wel aankomt. Helpt om te bepalen waarom de
  paginatekst leeg bleef. Wordt na de fix weer verwijderd.

## 1.90 — 2026-06-26

- **Tijdelijke diagnose in de vertaalweergave:** toont onder "Diagnose (tijdelijk)"
  hoeveel paginatekst wordt opgehaald, om te achterhalen waarom het vertalen het hele
  hoofdstuk pakte in plaats van de huidige pagina. Wordt in een volgende versie weer
  verwijderd.

## 1.89 — 2026-06-26

- **Vertalen pakt nu daadwerkelijk alleen de huidige pagina:** de vorige poging las
  de zichtbare tekst nog niet goed uit en viel terug op het hele hoofdstuk (traag).
  De paginatekst wordt nu betrouwbaar bepaald, zodat alleen wat op het scherm staat
  vertaald wordt.

## 1.88 — 2026-06-26

- **Vertalen pakt nu echt alleen de huidige pagina:** in 1.87 viel hij soms terug
  op het hele hoofdstuk (en was daardoor traag). De app leest nu betrouwbaar alleen
  de tekst die op het scherm staat, ongeacht de paginaopmaak.

## 1.87 — 2026-06-26

- **Vertalen vertaalt nu alleen de huidige pagina:** voorheen ging de hele
  hoofdstuktekst eronderdoor, wat lang duurde. De app pakt nu precies de tekst die
  je op het scherm ziet.
- **Voortgangsbalk in plaats van een tollend wieltje:** je ziet nu hoe ver het
  vertalen is (met percentage), en bij de eerste keer dat een taalpakket nog
  gedownload moet worden de melding "Taalpakket voorbereiden…".

## 1.86 — 2026-06-26

- **OPDS-catalogi met inloggen:** vereist je eigen OPDS-bron een gebruikersnaam en
  wachtwoord, dan kun je die nu invullen bij de catalogus (Instellingen → Servers). De
  app stuurt ze mee bij bladeren en downloaden; het wachtwoord staat veilig in de
  Keychain. Vraagt een bron om inloggen en heb je niets ingevuld, dan zie je een
  duidelijke melding in plaats van een onbekende fout. https blijft vereist.
- **Vertalen (proef) robuuster:** de brontaal wordt nu netjes uit de boekgegevens of de
  tekst afgeleid (ook als de metadata een afwijkende taalcode bevat), en bij een niet-
  ondersteunde talencombinatie krijg je een melding in plaats van een eindeloos
  draaiend wieltje.

## 1.85 — 2026-06-26

- **Downloaden van eigen OPDS-catalogi werkt nu:** boeken van een zelf-gehoste OPDS-bron
  (bijvoorbeeld Calibre-Web) die over http draait, gaven een beveiligingsfout. De app
  staat nu verbindingen met je eigen opgegeven servers toe, net als bij je NAS.
- **OPDS-catalogi bij je servers:** je eigen OPDS-bronnen voeg je nu toe onder Instellingen
  → Servers, samen met je Grimmory- en WebDAV-servers, via één "Server toevoegen"-knop.
- **"Ontdek" heet nu "Internet boeken":** duidelijker waar je gratis boeken van het
  internet vindt.

## 1.84 — 2026-06-26

- **Je blijft langer ingelogd op je Grimmory-server:** een tijdelijke serverhapering
  (bijvoorbeeld als de NAS net even herstart) meldt je niet meer onnodig af. Pas als je
  aanmelding echt is verlopen, kom je terug op het inlogscherm.
- **Vertalen (proef) werkt nu echt:** koos je een taal die je nog niet had, dan bleef het
  bij een tollend wieltje. iOS vraagt nu netjes om het taalpakket te downloaden, en de
  brontaal wordt uit de boekgegevens gehaald (of anders automatisch herkend).

## 1.83 — 2026-06-26

- **Eigen OPDS-catalogi:** voeg in Instellingen je eigen OPDS-bron toe (bijvoorbeeld een
  Calibre-Web-server of een andere OPDS-feed). Die verschijnen onder Ontdek naast de
  ingebouwde bronnen, met bladeren, zoeken en downloaden.
- **VoiceOver houdt je leespositie beter vast:** schakel je VoiceOver in tijdens het lezen,
  dan blijft de lezer nu staan waar je was in plaats van naar het begin van het hoofdstuk te
  springen.
- **Vertalen (proef):** op iOS 18 en nieuwer kun je een hoofdstuk on-device laten vertalen
  via een nieuwe knop in de leesbalk. Dit is een eerste experiment — de tekst wordt zonder
  opmaak getoond.

## 1.82 — 2026-06-26

- **Swipen om te bladeren:** veeg in de EPUB-lezer naar links voor de volgende pagina en
  naar rechts voor de vorige — naast het bestaande tikken links/rechts. De veegbeweging
  werkte voorheen niet doordat de tekstweergave hem opslokte; dat is nu verholpen.

## 1.81 — 2026-06-25

- **VoiceOver houdt je leespositie vast:** zet je VoiceOver aan (of weer uit) terwijl je
  een EPUB leest, dan blijft de lezer nu staan waar je was, in plaats van terug te springen
  naar het begin van het hoofdstuk. De positie wordt bij het wisselen tussen kolom- en
  doorlopende voorleesweergave bewaard.

## 1.80 — 2026-06-25

- **Uitloggen houdt je in de app:** log je uit van je Grimmory-server, dan kom je nu
  netjes terug in het hoofdmenu (met Mijn boeken, Ontdek en je WebDAV-servers) in plaats
  van vast te lopen op het accountscherm. En na een herstart word je niet meer naar het
  Grimmory-inlogscherm gedwongen zodra je de app eenmaal hebt gebruikt — opnieuw inloggen
  kan altijd via Instellingen.

## 1.79 — 2026-06-25

- **De app werkt nu ook zonder Grimmory-server:** wil je alleen boeken van een
  WebDAV-server (NAS, Nextcloud e.d.) lezen, dan kun je vanaf het inlogscherm meteen
  een WebDAV-server toevoegen zonder eerst op een Grimmory-server in te loggen. De
  Grimmory-specifieke onderdelen (Start, Series, Schrijvers, Bibliotheken, Zoeken,
  Onderhoud …) blijven dan netjes verborgen; je ziet enkel je servers, Mijn boeken en
  Ontdek. Log je later alsnog in op een Grimmory-server, dan verschijnt alles vanzelf.
- **Onderhoud opgeruimd in Instellingen:** de beheerdersfuncties voor je Grimmory-
  bibliotheek (duplicaten, samenvoegen, metadata aanvullen …) staan nu samen onder één
  "Onderhoud"-knop in plaats van los onder elkaar.
- **Geen storende balk meer:** de rode "geen verbinding"-strook onderaan is verdwenen;
  schermen die niet kunnen laden tonen zelf al een melding.

## 1.78 — 2026-06-25

- **Boeken van een WebDAV-server bewerken:** open je een boek van een WebDAV-server,
  dan kun je nu via het potlood titel, auteur, taal en omschrijving aanpassen — net
  als bij je eigen boeken in "Mijn boeken". Je kunt ook de cover vervangen via een
  online zoekopdracht, een foto of een bestand. De wijzigingen worden bewaard in de
  `books.yaml` op de server zelf, zodat ze op al je toestellen verschijnen; heb je het
  boek gedownload, dan worden de gegevens daar meteen mee bijgewerkt.
- **Rustiger overzicht:** het mapicoon ("Bladeren per map") is uit het serverboeken-
  raster gehaald; het scherm toont nu enkel je boeken.

## 1.77 — 2026-06-25

- **Voortgang tijdens het scannen van een WebDAV-server:** loopt de app map voor
  map door de server, dan zie je nu live "X mappen doorzocht · Y boeken" onder de
  spinner, en een balkje bovenaan als je een al gevulde lijst vernieuwt — zodat je
  ziet dat hij nog bezig is in plaats van enkel een tollend wieltje.
- **Bibliotheek laadt direct op een tweede toestel:** na een scan bewaart de app de
  hele boekenstructuur als `books.yaml` op de server zelf (naast `authors.yaml`).
  Open je dezelfde server op een ander toestel, dan verschijnt de bibliotheek meteen
  uit die index in plaats van opnieuw de hele mappenboom te scannen; covers vullen
  daarna vanzelf aan. Op een alleen-lezen share blijft het bij de gewone scan.

## 1.76 — 2026-06-25

- **Schrijversinfo bij WebDAV-boeken:** open je een boek van een WebDAV-server, dan
  zoekt de app de schrijver op (Wikipedia) en toont een portret met een korte bio.
  Die gegevens worden bewaard in een eigen `authors.yaml` op de server zelf, zodat ze
  bij je bibliotheek horen en op al je toestellen beschikbaar zijn — en offline in een
  lokale cache. Op een alleen-lezen share blijft het bij de lokale cache.
- **Overal hetzelfde openen:** tik nu op de cover van een boek om het te openen — bij
  je eigen boeken en WebDAV-boeken net zoals bij de Grimmory-bibliotheek.
- **Sneller scannen van grote WebDAV-bibliotheken:** de app probeert de hele mappenboom
  in één keer op te halen. Staat je server dat niet toe, dan valt hij automatisch terug
  op de vertrouwde map-voor-map-scan.

## 1.75 — 2026-06-25

- **Alle boeken van een server in één overzicht:** elke WebDAV-server toont nu een
  raster met álle boeken uit de hele mappenboom, mét cover en titel/auteur. De lijst
  wordt op je toestel onthouden zodat hij niet elke keer opnieuw hoeft te scannen;
  met "Vernieuwen" zoek je opnieuw, en "Bladeren per map" blijft beschikbaar.
- **Eén plek voor al je servers:** in Instellingen staan je Grimmory-bibliotheek en
  WebDAV-servers nu samen onder "Servers". Naast elke server zie je of hij bereikbaar
  is; bij een WebDAV-server geeft een potlood aan dat de app er een eigen mapje voor
  metadata mag bijhouden. Toevoegen gaat via één knop met de keuze Grimmory of WebDAV.

## 1.74 — 2026-06-25

- **Lees boeken van een WebDAV-server:** voeg in Instellingen één of meer WebDAV-
  servers toe (NAS, Nextcloud e.d.) met gebruikersnaam en wachtwoord, blader door de
  mappen en download EPUB- en PDF-boeken. Het wachtwoord staat veilig in de Keychain,
  en met "Verbinding testen" controleer je de server meteen.
- **Covers uit de bestanden zelf:** voor WebDAV-downloads haalt de app de cover uit
  het EPUB of toont de eerste PDF-pagina. De boeken verschijnen bij "Mijn boeken" en
  blijven offline beschikbaar, net als catalogus-downloads.

## 1.73 — 2026-06-25

- **De tekst springt niet meer als je het paneel opent:** tik je tijdens het lezen
  onderaan om de bediening te tonen, dan blijft de pagina nu staan. Eerder schoof de
  statusbalk mee waardoor het boek opnieuw werd ingedeeld en de tekst versprong.
- **Gewijzigde schrijversfoto verandert direct overal:** pas je een auteur aan
  (foto, naam of een online match), dan ververst de portretfoto meteen op elk scherm,
  ook in de lijst "Schrijvers" — net zoals boekkaften dat al deden. Voorheen zag je
  de nieuwe foto pas na het herstarten van de app.

## 1.72 — 2026-06-25

- **You're back where you stopped reading:** when you leave a book and come back,
  it now reliably reopens on the exact page you left off. Before, it could land a
  page or two earlier — for PDFs the very last page turn wasn't always saved before
  closing, and for EPUBs the restored page could get nudged back while the page was
  still re-laying out.
- **Tap the cover to open a book:** on a book's page you can now tap the cover image
  itself to start reading (or listening, or to download it first) — the same as the
  button below it.

## 1.71 — 2026-06-24

- **A new cover stays put when you go back:** after you change the cover of a book
  from your Grimmory server, the new image now shows immediately on every screen,
  including the library grid one step back. Previously the cover could briefly go
  blank there and only fill in later, because the app re-fetched it from the server
  before the server had finished saving it. It now reuses the image you just picked.

## 1.70 — 2026-06-24

- **A search bar on every book screen:** every screen with books now has a search
  bar pinned at the top that searches within that screen — All books, each
  library, shelf and smart shelf, a series, an author's books, and My books.
- **Search everything from the home screen:** a search field right under the
  Grim Reader logo searches your whole library.
- **Search bar pinned on the Authors screen** so it's always in reach.
- **Faster edit screen:** opening the edit screen from a book's details no longer
  stalls while it re-formats the description.
- **Covers no longer disappear after you change them:** the new cover is uploaded
  directly instead of asking the server to fetch it, which could fail and wipe the
  existing cover. Missing covers in a library grid also retry instead of staying
  blank.

## 1.69 — 2026-06-24

- **Covers from your Grimmory server refresh straight away:** after you replace
  the cover of a server book, the library updates immediately instead of only
  after restarting the app.
- **More cover choices when searching:** the online cover search now also looks
  on Apple Books, alongside Open Library and Google Books — handy for modern
  titles the others don't have.

## 1.68 — 2026-06-24

- **Author and series pages now show their books:** when an author or series had
  stray spaces in its stored name, the page showed a book count but no books.
  It now falls back to searching, so the books appear just like they do when you
  search for them.
- **Covers refresh straight away:** after you edit a book and change its cover,
  "My books" now updates immediately instead of only after restarting the app.

## 1.67 — 2026-06-24

- **Pick the language from a list:** when editing a book you now choose the
  language from a searchable list of languages instead of typing free text, so
  it's always stored consistently.
- **Edit Grimmory books too:** administrators can now edit the title, author,
  language and description of books from your Grimmory server — including the
  online "search the whole book" auto-fill and online cover search — just like
  for your own local books.
- **Read-aloud now scrolls and highlights:** starting read-aloud switches the
  reader to scroll mode and highlights the sentence being spoken; the highlight
  is now visible in every theme.

## 1.66 — 2026-06-24

- **Edit metadata for your own books:** for books that don't come from your
  Grimmory server you can now edit the title, author, language and description
  from a pencil button on the book screen.
- **Auto-fill book details online:** search Open Library and Google Books for the
  whole book and fill in the title, author, language, description and cover in one
  go — you can still tweak everything by hand afterwards.
- **Change the cover three ways:** an online cover search, a photo from your
  library, or an image file.

## 1.65 — 2026-06-24

- **"Open with …" for EPUB/PDF:** open an EPUB or PDF file from Files or the
  share sheet straight into Grim Reader. The file is saved to your local
  library and opened right away — even when you're not signed in to the server.
- **"Downloaded" becomes "My books":** server downloads and locally added or
  catalogue-downloaded books now sit together in a single grid. Books from your
  own Grimmory server carry a NAS badge on the cover.
- The Discover tab now shows only the catalogues; the downloads section moved
  to "My books".

## 1.64 — 2026-06-23

- **New Discover tab with DRM-free catalogues (Project Gutenberg):** browse
  over 70,000 free public-domain books, download them and read them offline in
  the app. Works independently of your Grimmory server.

## 1.62 — 2026-06-23

- The iPad sidebar no longer jumps back to Favourites: the selected shelf or
  library now stays put.
- The connection check no longer refreshes the view unnecessarily.

## 1.61 — 2026-06-23

- Improvements to the offline demo.

## 1.60 — 2026-06-23

- Renamed the demo button to "Offline demo".
- Polished, code-drawn covers for the demo books.
