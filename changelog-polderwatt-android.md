# Changelog — PolderWatt (Android)

All notable changes per release. Newest first.
Versions match the `vX.Y` tags and `versionName`.

## 5.02 — 2026-12-25
- **Laadkosten per uur (#19, Thuis#99).** Laadkosten rekenden altijd met het daltarief, ook overdag en bij een dynamisch contract. Elk uur telt nu tegen zijn eigen prijs: normaal of dal bij een vast contract, de uurprijs met belasting, opslag en btw bij een dynamisch contract. Sessiedetail, "Vandaag geladen" en de laadgeschiedenis gebruiken dezelfde berekening. Ontbreekt een uurprijs of je normaaltarief, dan zie je geen bedrag. Het lopende uur telt je zonnestroom nu direct mee.
- **Beste moment (#18, Thuis#100).** Een klein beetje verwachte zon verdringt het goedkoopste uur niet meer. Hoe meer zon er verwacht wordt, hoe zwaarder die meetelt.
- **Huisverbruik nu (#13).** Bleef 's nachts op een oude waarde staan zolang de zonsensor op 0 stond. Het volgt nu de netmeter.
- **Van demo of een andere Home Assistant naar je eigen (#15).** Gegevens van de vorige verbinding blijven niet meer staan, en ontbrekende sensoren worden meteen automatisch gekoppeld.
- **Verbinding (#16, #17).** Een oude herstelpoging breekt een nieuwe verbinding niet meer af. De melding "Ongeldig token" blijft staan en is vertaald.

## 5.01 — 2026-12-10
- **Ventilatie-advies (Thuis#91).** In een gewoon gestookt huis kwam steeds de tip om te koelen én te drogen. Koelen verschijnt nu pas vanaf 22° binnen (2° boven de vaste grens van 20°) als het buiten koeler is. Drogen verschijnt alleen als het binnen vochtig is (60% of meer) en de buitenlucht droger. iOS rekent vanaf de ingestelde binnentemperatuur; Android heeft die instelling niet.
- **Energie (#12).** De regel "Thuisbatterij verkennen" onderaan het tabblad is weg. De verkenning staat al onder Analyses → Verkenningen.

## 5.00 — 2026-12-03
- **Nieuw ontwerp: warm minimalisme (iOS Thuis#70).** Android krijgt het ontwerp dat iOS sinds 5.27 heeft. Het oude, donkere ontwerp met gloeiende kaarten is weg. Er zijn warme achtergronden die licht en donker van het systeem volgen, één groen accent voor knoppen en navigatie, en vaste kleuren voor zon, net en gas.
- **Vijf tabbladen.** Overzicht, Energie, Laden, Klimaat en Analyses, net als op iOS. Instellingen zit achter het tandwiel rechtsboven.
- **Overzicht.** Een hoofdkaart met het huisverbruik nu en daaronder zon, net en (tijdens het laden) de auto. Daarna vier dagtotalen (opgewekt, netto net, verbruikt, gas) en het beste moment voor stroomverbruik met 24 balkjes per uur. Onder "In huis" staan de laadpaal, de ventilatietip en het weer.
- **Energie.** Kies zon, net, huis of gas en zie de grafiek en details meteen op het tabblad. Onderaan staat een link naar de verkenning van een thuisbatterij.
- **Laden en Klimaat** staan nu als eigen tabblad, met dezelfde bediening als voorheen.
- **Analyses.** Vast vs. dynamisch als hoofdkaart, daaronder Verkenningen (thuisbatterij, warmtepomp, stookefficiëntie) en Historie (opbrengst door zon, verbruik per maand).

## 4.99 — 2026-12-02
- **Overzicht.** Bovenaan staat nu de naam PolderWatt, met een i-knop die het info-scherm opent. Daaronder staat "Je huis in beeld." of, als vrijwel al je stroom van de zon komt, "Je huis draait op zon.", net als op iOS.

## 4.98 — 2026-12-02
- **Nieuwe naam: PolderWatt (Thuis#20).** De app heet nu PolderWatt, onder het icoon en in het info-scherm. Het tabblad "Thuis" heet nu Overzicht, net als op iOS.
- **Locatie naar Open-Meteo afgerond (Thuis#87).** Ontbreekt een buitensensor met historie, dan vraagt de app historische buitentemperaturen op bij Open-Meteo. De locatie van je Home Assistant ging daarbij mee op ongeveer 11 meter nauwkeurig; die is nu afgerond op ongeveer een kilometer.
- **Info-scherm.** De privacysectie noemt nu ook Open-Meteo en EnergyZero, waar de app zelf gegevens ophaalt, en linkt naar de volledige privacyverklaring. De tip over meetgeschiedenis noemt Home Assistant in plaats van HomeWizard.

## 4.97 — 2026-11-27
- **Tariefkaart sneller (iOS #69).** De prijzencache haalt alleen de ontbrekende uren op, niet steeds het hele jaar. Lange prijshistorie en gasprijzen komen rechtstreeks van EnergyZero in plaats van via Home Assistant.
- **Klimaat (iOS #66).** De auto telt niet meer mee als sensor die aandacht vraagt. Sensoren van een auto-integratie worden ook herkend als Home Assistant geen apparaatregister levert.
- **Thuisbatterij.** De huisbatterij heet in de app nu thuisbatterij.

## 4.96 — 2026-11-26
- **Warmtepompcatalogus november 2026.** Nieuw in de keuzelijst: de nieuwe generatie Vaillant aroTHERM plus (VWL 8.1), de aroTHERM pro en de Hisense Hi-Hybrid R290 M. De NIBE S2125 staat er nu als twee modellen (8–12 en 16–20 kW), met cijfers uit het datablad van NIBE.

## 4.95 — 2026-11-22
- **Autoaccu en actieradius (#8, iOS #60).** Op het laadscherm staat onder de laadpaal nu een kaart van de auto zelf, met accupercentage, actieradius, laaddoel en of de auto laadt. De gegevens komen uit een auto-integratie in Home Assistant, zoals VW Group EU Data Act; de laadpaal levert geen accupercentage. De auto wordt herkend aan het type sensor, en de kilometerstand telt niet als actieradius. Zijn de gegevens ouder dan 2 uur, dan staat er "Verouderd" bij.
- **Kaart met actieradius.** Een OpenStreetMap-kaart toont een cirkel rond je huis op 80 % van de actieradius, omdat die over de weg geldt. "Openen in kaarten" opent de plek in je kaarten-app.

## 4.94 — 2026-11-01
- **Energiebelasting 2027 (iOS #49).** De app rekent vanaf 1-1-2027 met de nieuwe tarieven: 0,1065 per kWh stroom en 0,7457 per m³ gas (incl. btw), uit het Belastingplan 2027 dat de Eerste Kamer nog moet aannemen.
- **Kwartierprijzen.** Levert Home Assistant prijzen per kwartier, dan rekent de app met het gemiddelde per prijsblok.
- **Einde saldering.** Vanaf 1-1-2027 beschrijft de uitleg op Beste moment de situatie zonder saldering; de uitleg op Besparing noemt de terugleverkosten.
- **Adres op afstand alleen versleuteld (#6).** Het adres op afstand kon als http:// of ws:// worden opgeslagen, waardoor het token onversleuteld over het internet ging. Op afstand gebruikt de app nu alleen wss; een oud http/ws-adres wordt eenmalig omgezet en gemeld.

## 4.93 — 2026-10-28
- **Land kiezen (iOS #48).** In Instellingen staat nu een keuze voor het land. Op "Automatisch" neemt de app het land over uit Home Assistant. Belasting, btw, daluren, graaddagen, energielabel en standaardprijzen komen uit het profiel van dat land. Voorlopig is Nederland het enige profiel; voor andere landen rekent de app met de Nederlandse regels en zegt dat erbij.
- **Netto afgenomen en Verbruikt tellen laden weer mee (iOS #43).** De app kon de daltariefteller van de P1-meter pakken in plaats van de totaalteller, waardoor laden overdag ontbrak.
- **Sensorenoverzicht toont alleen echte sensoren.** Telefoons en tablets met de Companion-app en de kostensensoren van het Energie-dashboard staan er niet meer tussen.
- **Batterij bij de juiste sensor (iOS #46).** Ook zolang Home Assistant de apparatenlijst nog niet heeft gestuurd, hoort de batterij bij zijn sensor.

## 4.92 — 2026-10-18
- **Nieuw: Sensoren onder Instellingen.** Al je sensoren uit Home Assistant per verdieping en ruimte, met batterijstand en wanneer ze voor het laatst iets meldden. Sensoren met een bijna lege batterij of die al meer dan een dag zwijgen staan bovenaan; tik op een sensor voor fabrikant, model en alle metingen.
- **Het klimaatscherm waarschuwt als een sensor aandacht nodig heeft**, met een verwijzing naar het sensorenoverzicht.
- **De buitentemperatuur vindt weer-sensoren (zoals Buienradar) weer automatisch**, en tijdstippen uit Home Assistant worden op oudere Android-versies goed gelezen.

## 4.91 — 2026-07-30
- **De demo staat nu altijd in Instellingen**, niet alleen bij de allereerste start.
- **Je verliest je instellingen niet meer als je de demo probeert.** Eerder overschreef de demo je Home Assistant-adres; nu is het een losse schakelaar met een knop "Terug naar mijn Home Assistant".

## 4.90 — 2026-07-30
- **Het info-scherm zegt nu welke sensoren waarvoor nodig zijn.** Vochtsensoren stonden niet in de lijst met aanbevolen koppelingen, terwijl het klimaatscherm en het dauwpunt er wel op leunen.

## 4.89 — 2026-07-30
- **Taalkeuze in Instellingen.** De Engelse vertaling zat er sinds 4.87 in, maar Android bood de keuze niet aan omdat de app zijn talen nog niet formeel aanmeldde. Nu kun je de taal per app kiezen: via Instellingen → Taal in de app, of via Instellingen → Apps → Thuis → Taal in Android zelf. (Die keuze bestaat vanaf Android 13; op ouder volgt de app de systeemtaal.)

## 4.88 — 2026-07-30
- **De laadpaal stond op "Beschikbaar" terwijl de auto laadde.** Deze laadpaal houdt zijn echte status bij op de connector, niet op de paal zelf: die blijft "Beschikbaar" melden ook als er 4 kW doorheen gaat. De app las de verkeerde van de twee. Nu is de connector-status leidend, en blijft de correctie uit 4.80 gewoon staan.

## 4.87 — 2026-07-30
- **De app is nu ook in het Engels.** Staat je telefoon of tablet op Engels, dan is de hele app dat voortaan ook: alle schermen, knoppen, grafieklegenda's en uitlegteksten. Nederlands blijft de oorspronkelijke taal; je hoeft niets in te stellen, de app volgt de taal van je toestel. Je kunt de taal ook per app kiezen via Instellingen → Apps → Thuis → Taal.
- **Datums volgen nu ook de taal.** Weekdagen en maanden stonden op achttien plekken vast op Nederlands, dus die bleven staan als je de app op Engels zette.

## 4.86 — 2026-07-29
- **Uurprijzen komen nu uit je eigen Home Assistant als je de EnergyZero-integratie hebt.** De app haalde ze altijd zelf op bij EnergyZero, ook als je Home Assistant dat al deed. Draait die integratie, dan leest de app de prijzen voortaan daaruit — inclusief historie en de prijzen van morgen. Heb je de integratie niet, dan verandert er niets.

## 4.85 — 2026-07-29
- **"Bekijk de demo" op het welkomstscherm.** De demomodus bestond al, maar was alleen te bereiken door het woord "demo" als adres in te typen — dus onvindbaar. Nu kun je de app meteen met voorbeeldgegevens bekijken voordat je een Home Assistant-token aanmaakt.

## 4.84 — 2026-07-29
- **De ventilatietip bleef weg terwijl luchten wél zinvol was.** Sinds het dauwpunt meetelt was "buiten droger" een harde eis geworden bóvenop "buiten koeler" — dus bij 25 °C binnen en 20 °C buiten met even vochtige lucht kreeg je niets, terwijl een raam openzetten dan gewoon vijf graden scheelt. Koelen en drogen zijn nu twee losse redenen: elk is op zichzelf genoeg. Vochtige buitenlucht houdt de koeltip nog steeds tegen, maar alleen als die ook echt merkbaar vochtiger is.
- De tip zegt er nu bij wát je wint: koelen, drogen, of allebei.

## 4.83 — 2026-07-28
- **De automatische sensorherkenning kon het netvermogen op één fase leggen.** De fase-sensoren van een P1-meter passen op hetzelfde profiel als het totaal, en de keuze hing af van de volgorde waarin de sensoren binnenkwamen. Op een fase zonder verbruik bleef het dashboard dan op 0 W en "Net" staan terwijl je in werkelijkheid teruglevert. De keuze ligt nu vast en valt nooit meer op een losse fase.
- In demomodus meldt de statusregel niet langer dat de gegevens verouderd zijn — daar horen ze stil te staan.

## 4.82 — 2026-07-28
- **Stooklabel, graaddagen, gasgrafiek en warmtepompverkenning werken nu ook zonder eigen buitensensor.** Waar de app eerst niets liet zien als er geen gekoppelde buitentemperatuursensor met historie was, zoekt hij nu zelf een weersensor van je weer-integratie, en anders haalt hij de historische buitentemperatuur bij Open-Meteo op basis van de locatie die Home Assistant zelf rapporteert. De iOS-app deed dit al.
- **Het dashboard flikkert niet meer als een sensor kortstondig wegvalt.** Meldde een sensor even "unavailable", dan werd de laatst bekende goede waarde overschreven — waardoor bijvoorbeeld de zon op 0 sprong en de teruglevering te groot leek. Zulke tussenwaarden worden nu genegeerd.
- **De laadpaal valt weer netjes terug bij een haperend netwerk.** Een time-out bij het ophalen van het laadvermogen kon het hele laadpaalpaneel laten mislukken in plaats van terug te vallen op de berekende waarde.

## 4.81 — 2026-07-28
- **Het dashboard kon een bevroren stand tonen alsof die live was.** Zette het systeem de app in de achtergrond, dan kon de verbinding met Home Assistant stilvallen zonder dat de app dat merkte: de statusregel bleef "Live" melden terwijl de getallen eronder uren stil konden staan. Een teruglevering van vanochtend zag er dan uit als afname van nu. De app kijkt voortaan of er ook echt gegevens binnenkomen, herstelt de verbinding zodra die opdroogt, en zegt het eerlijk ("Gegevens van 20 min geleden") als dat niet lukt.

## 4.80 — 2026-07-27
- **Laadpaal bleef "Aan het laden" tonen na een sessie.** De app keek naast de status van de paal ook naar het gemeten vermogen, en PlugChoice blijft daar na afloop de laatste waarde teruggeven. Zegt de laadpaal nu "Beschikbaar" of "Gepauzeerd", dan is dat leidend en verdwijnt ook de spookladsnelheid.

## 4.79 — 2026-07-27
- Kolomkop boven de klimaatsensoren, zodat duidelijk is welk getal temperatuur, luchtvochtigheid en dauwpunt is — de iconen alleen waren niet zelfverklarend.

## 4.78 — 2026-07-27
- **Dauwpunt bij elke klimaatsensor**, binnen én buiten. Anders dan de luchtvochtigheid in procenten is het dauwpunt wél vergelijkbaar tussen kamers en met buiten: het zegt hoeveel vocht er absoluut in de lucht zit.
- **De ventilatietip klopt nu ook bij vochtig weer.** Hij keek alleen naar temperatuur, waardoor hij kon adviseren te luchten met buitenlucht die kouder maar vochtiger was — waarmee je het binnen juist klammer maakt. Zijn de dauwpunten bekend, dan moet de buitenlucht ook echt droger zijn, en de tip laat zien hoeveel.
- **Eigen buitenvochtsensor krijgt voorrang op de weersvoorspelling.** De app zoekt zelf de vochtsensor die bij je buitentemperatuur-sensor hoort; vindt hij die niet, dan gebruikt hij zoals voorheen de weer-entiteit.

## 4.77 — 2026-07-25
- Tikken op een warmtepomp opent nu een detailscherm: past deze pomp bij je berekende warmteverlies (inclusief pendelrisico), de volledige specificaties, het geluid met de afstand tot de erfgrens voor zowel de dag- als de nachtnorm, en de jaarkosten doorgerekend met déze pomp. Gelijk aan de iOS-versie.

## 4.76 — 2026-07-25
- Warmtepomplijst gelijkgetrokken met iOS (peildatum juli 2026): Quatt All-Electric toegevoegd en de hybride capaciteiten gecorrigeerd, Daikin Altherma 3 M vervangen door de Altherma 4 op propaan, en Weheat's Flint, Sparrow en Blackbird zijn nu alle drie zowel hybride als volledig elektrisch leverbaar. Panasonic en LG bijgesteld aan de hand van hun eigen documentatie.
- **Geluid toegevoegd bij elke pomp**: het geluidsvermogen van de buitenunit plus de afstand tot de erfgrens waarop de nachtnorm van 40 dB(A) gehaald wordt.

## 4.75 — 2026-07-22
- De app target nu Android 16 (API 36), zoals Google Play vereist.

## 4.74 — 2026-07-04
- New Climate screen: all indoor/outdoor temperature and humidity sensors, grouped by room and renameable, plus a dashboard tip that appears when it's a good moment to ventilate (indoors warm, outdoors cooler).
- Gas chart now overlays outdoor temperature (its own right-hand axis) and the 7-day average as a background band, on the day view.
- New "Analyses" tab: Savings, Home battery and Heat pump moved here from the bottom of the dashboard, grouped with a disclaimer that these are model-based estimates, not live readings.

## 4.73 — 2026-06-24
- New "Forecast accuracy" chart in the solar panel: predicted daily total vs. measured generation in kWh, shown as a line graph. The predicted line is dashed where it's reconstructed from history (an estimate) and solid once real, pre-frozen forecasts kick in — so you can see from when actual predictions count.
- The day's solar forecast is now frozen at a fixed early-morning moment (~3 AM) via a background refresh (WorkManager), so it no longer depends on when you first open the app (falls back to freezing on first open when the background task hasn't run).
- About screen: replaced the Forecast.Solar mention with the built-in self-learning forecast, and added a note that no rights can be derived from the accuracy of the data and that a longer HomeWizard history (ideally more than a year, because of the seasons) improves accuracy.
