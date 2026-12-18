# FructaanVandaag 0.7 – Android prototype

Nederlandstalig, lokaal weerwaarschuwingshulpmiddel voor mensen met hoefbevangenheidsgevoelige paarden. Geen klinische risicobepaling, geen fructaanmeting, geen veilige weideganggarantie. **Model v0.1 is niet wetenschappelijk gevalideerd.** Laat de modelparameters en drempels onafhankelijk toetsen voordat de app klinisch wordt ingezet.

## Download
[Download FructaanVandaag 0.7 voor Android](FructaanVandaag-0.7.apk). De APK kan als update over 0.6 worden geïnstalleerd.

## Gebruik
Installeer APK op Android 8 (API 26) of nieuwer, geef de waarschuwing/disclaimer een bevestiging en kies de locatie van de wei (plaatsnaam of coördinaten). Geef Android toestemming voor meldingen. Het beginscherm geeft het hoogste indicatieniveau gedurende de dag, een 24-uursbalk, eventuele relatief minst ongunstige periode (2 opeenvolgende uren; geen graasduurbepaling), alle factoren en een 7-daagse verwachting. De 28 kleine Scandinavische illustraties van Saffier en Ruben zijn gemaakt op basis van door de eigenaar aangeleverde foto’s. Het seizoen, de WMO-weercode, de actuele uurtemperaturen en optionele sneeuwdiepte van het weermodel bepalen het beeld; er is geen dag-nachtwissel. De uiteindelijke illustraties worden met toestemming van de eigenaar openbaar gedeeld; de oorspronkelijke privéfoto’s zijn niet opgenomen.

## Nieuw in 0.7
- Adaptief Android-icoon met Saffier en Ruben; de launcher bepaalt de uiteindelijke vorm. Het beeld vult de achtergrond van het icoon.
- Widget: compacte dagindicatie, gekleurde stip en tijdlijn; bij voldoende hoogte en breedte verschijnen de factoren en de update-tijd. Bij weinig hoogte komt de kop op één regel. De exacte afmetingen hangen af van de launcher en systeemlettergrootte.
- Legenda: echte gekleurde stippen in de kleuren van de tijdlijn, neutrale donkere tekst. Bij een smal scherm of grotere tekst schakelt de legenda naar meerdere rijen.
- Groter weerbeeld; extra verticale schermruimte op het dagscherm wordt verdeeld over weerbeeld, factoren en tijdlijn; het weekoverzicht laat de dagkaarten meegroeien. Bij onvoldoende ruimte blijft de inhoud scrollbaar.
- Model, weerbron, meldingslogica en de 28 weerillustraties zijn ongewijzigd.

## Nieuw in 0.6
- Factorenkaartjes hebben geen vaste hoogte meer: temperatuur, labels en eventueel meerdere tekstregels bepalen de hoogte. Kaartjes in dezelfde rij zijn even hoog. Bij een smal scherm of grotere systeemtekst verschijnen automatisch meer rijen.
- Ook het weerblok kan in de hoogte meegroeien.
- Rekenmodel, meldingen, widget en 28 weerillustraties zijn functioneel ongewijzigd.
- Openbare release. Er worden geen privésleutels, wachtwoorden of privéfoto’s meegeleverd.

## Nieuw in 0.5
- 28 nieuwe illustraties met Saffier (144 cm, bijna zwart, witte kroonrand linksachter) en Ruben (134 cm, bruine Welsh C), uiteenlopende poses: onder meer rollen, dutten, elkaar kriebelen, rennen, grazen en nieuwsgierig kijken. De illustraties zijn gestileerd; de verhoudingen zijn benaderingen van de referentiefoto's.
- Vijf basisbeelden per seizoen: helder, halfbewolkt, bewolkt, regen, mist. Lente, herfst en winter hebben bovendien een zonnig en bewolkt vorstbeeld. Twee sneeuwbeelden voor vallende sneeuw en een bestaand sneeuwdek. Geen dag-/nachtvariatie.
- De optionele Open-Meteo-waarde snow_depth (meters) wordt uitsluitend voor de illustratie gebruikt; bij ten minste 1 cm sneeuwdek en geen vallende sneeuw, regen of mist wordt het sneeuwdekbeeld gekozen. In oude caches of bij ontbrekende sneeuwdiepte wordt het reguliere weerbeeld gekozen. Een vorstillustratie gebruikt de temperatuur van het bekeken uur (lucht of grond ≤0°C); niet de historische risicofactor. Bij een niet-ondersteund veld (HTTP 400) volgt een aanvraag zonder snow_depth. De landschappen zijn illustratief en geen lokale waarneming.
- De berekening, risico-indeling, alertplanning, widget en het app-logo blijven ongewijzigd. De weerbeelden hebben geen invloed op de risico-indicatie.
- Spelling: het niveau is 'Verhoogd'; een risicofactor 'Verhoogt' of 'Verlaagt' het risico.

## Nieuw in 0.4
- Laag is petrolgroen; grijs is uitsluitend onbekend. Risicofactoren staan direct onder Hoogste vandaag, met pijlen en pictogrammen. Via Alle factoren blijft de volledige toelichting bereikbaar.
- Temperatuur is altijd zichtbaar als factor. Bij relevante voorafgaande nachtvorst, grondvorst of overige vorst toont de app dat signaal met de bijbehorende modeltemperatuur; anders de luchttemperatuur bij de dagpiek. De actuele luchttemperatuur staat bij de weerillustratie.
- Het afzonderlijke kaartje voor de laagste periode vervalt. Alleen wanneer een duidelijk lagere periode beschikbaar is, verschijnt deze direct onder de tijdbalk. De widget volgt dezelfde indeling voor vandaag.
- De korte disclaimer is niet langer op het beginscherm zichtbaar; de volledige waarschuwing blijft bij eerste gebruik en in Uitleg.
- Het rekenmodel, de weerbron en de meldingslogica zijn ongewijzigd ten opzichte van 0.3. De bestaande illustraties en het logo zijn eveneens behouden.

## Nieuw in 0.3
- Goedgekeurd app-logo: Saffier, Ruben, gras en zon. Compacte weerillustratie bovenaan het dagscherm.
- Risicocategorieën Laag, Verhoogd, Hoog, Zeer hoog en Onbekend. Eenvoudige labels Hoogste vandaag en Laagste vandaag; plaatsnaam en update-tijd zichtbaar. Geen opvulpictogram voor suikerbalans.
- Laagste vandaag herberekent de vergelijking van twee opeenvolgende uurblokken vanaf het huidige uur. Alleen een categorie die duidelijk lager is dan de dagpiek en onder hoog ligt wordt getoond. Als geen duidelijk lager moment beschikbaar is, geen venster. Dit is geen toegestane graasduur.
- Startschermwidget blijft uitsluitend voor vandaag, zonder foto's.
- Automatische Android-meldingen kijken maximaal 24 verstreken uren vooruit. Alleen hoog en zeer hoog, onderscheiden door aaneengesloten uren van hoge categorie. Directe waarschuwing zodra een afzonderlijke periode in de horizon valt, bij een hogere categorie, en na minstens 24 uur bij voortduren. Overlappende voorspelde periodes worden herkend, zodat dezelfde voorspelde periode niet iedere update opnieuw wordt gemeld. De eerste waarschuwing na installatie van 0.3 kan nieuw zijn: het oude meldingsregister kende geen periodegrenzen. Meldingen noemen dag en tijd, relevante factoren en het relatieve lage moment; geen weidegangadvies of disclaimertekst in de melding.
- Een aparte achtergrondcontrole zonder netwerkvereiste bewaakt de leeftijd van weerdata. Na zes uur zonder nieuwe data wordt één verouderingsmelding gegeven; na geslaagde update wordt deze status hersteld.
- Android bepaalt de feitelijke uitvoertijden: automatische updates en meldingen kunnen later komen of uitblijven bij batterijbesparing, geforceerd stoppen, gebrek aan toestemming en andere systeembeperkingen. Open de app één keer na installatie of update zodat beide achtergrondtaken worden gepland.
- De uurformule van het rekenmodel v0.1 is exact ongewijzigd. De tekst en selectie van de toekomstige lagere periode zijn aangepast, niet de onderliggende score of categoriegrenzen.

## Data
Open-Meteo forecast API, 7 voorafgaande dagen en 7 forecastdagen, timezone=auto. Hourly: temperature_2m, soil_temperature_0cm, soil_moisture_3_to_9cm, precipitation, et0_fao_evapotranspiration, shortwave_radiation, is_day; aanvullend weather_code (alleen voor de illustratie, niet voor de berekening). Data van het dichtstbijzijnde modelraster, niet gemeten op de wei. GeoNames via Open-Meteo voor plaatszoeken. Internetverbinding en Android-meldingen nodig. Geen account, geen tracking; locatie en weer worden lokaal opgeslagen. De gekozen coördinaten gaan naar Open-Meteo bij ophalen en plaatsnaam bij zoeken. Na zes uur zonder nieuwe data wordt geen actuele indicatie gegeven.

## Model (transparant, heuristisch)
Broncode: RiskModel.java. Intern wordt een dimensieloze voorraad bijgehouden.
- Startvoorraad 4; 7 dagen historische weerdata dienen als spin-up; na ontbrekende/inconsistente gegevens minimaal 72 aaneengesloten valide uren voordat er een indicatie wordt gegeven.
- Productie = 0.90 × begrensde zoninstraling / 550.
- Verbruik = 0.11 × voorraad × minimum van groei-afhankelijke lucht-/bodemtemperatuurfactor × droogtemodifier. Temperatuurrespons loopt op tussen ongeveer 4 en 12°C en is daaronder klein. Waterstress gebruikt combinatie van volumetrisch bodemvocht (3–9 cm) en positieve 7-daagse ET0−neerslagbalans. Grondsoort, werkelijke wortelzone, gewas, irrigatie en plantwaterstress zijn niet bekend. Geen onafhankelijke som van bodemvocht en droogte.
- Voorraad in [0,18]; weerindex = voorraad + 2 × droogtestress. Vorstsignaal lucht of bodem ≤0°C in laatste 48 uur legt indexminimum 6.5 op; koude omstandigheden kunnen verlaging afremmen. Korte dagen werken via zonne-energie, niet als afzonderlijk punt.
- Interne drempels voor indicatie: 3.5, 6.5, 10. Alle coëfficiënten en drempels zijn voorlopige ontwerpkeuzes; het zijn GEEN meeteenheden voor suiker of kansen op ziekte. Voorzichtig gekozen waarschuwing bij vorst, mogelijk veel waarschuwingen bij winterweer. De index kan factoren missen en ook te laag aangeven.
- Dag = maximum van de uurindicaties. Bij ontbrekende data is dag onbekend. Een venster wordt slechts getoond als twee opeenvolgende uren een relatieve lagere categorie hebben dan de dagpiek en beide minder dan hoog zijn. Het betekent nooit dat deze twee uren weidegang is toegestaan. Als geen duidelijk minder ongunstig tijdstip bestaat, geen gunstig moment.
- Factorenlijst toont invloeden bij het dagelijkse piekmoment plus dagcontext; labels zijn geen additieve individuele causale effecten.

## Onderbouwing (richting van effecten, niet de numerieke parameters)
Wulfes, Nyman & Kornher (1999), Modelling non-structural carbohydrates in forage grasses with weather data, doi:10.1016/S0308-521X(99)00028-1. Het oorspronkelijke model is niet geïmplementeerd; alleen het principe van een dynamische weersafhankelijke suikerbalans.
Kagan (2022), Water- and Ethanol-Soluble Carbohydrates of Temperate Grass Pastures, doi:10.1016/j.jevs.2022.103866.
Watts (2010), Pasture management to minimize the risk of equine laminitis, doi:10.1016/j.cveq.2010.04.007.
Penn State Extension, Sugars in Spring and Fall Pastures, https://extension.psu.edu/sugars-in-spring-and-fall-pastures
ECEIM consensus statement on equine metabolic syndrome (2019), doi:10.1111/jvim.15423.
Open-Meteo docs, https://open-meteo.com/en/docs.

## Waarschuwingen
Native Android JobScheduler vraagt ongeveer om de twee uur in de achtergrond nieuwe gegevens op (bij verbindingsmogelijkheid). Een netwerk-onafhankelijke controle is ongeveer ieder half uur gepland. Taken zijn persistent na herstart. Dit zijn automatisch gegenereerde **lokale Android-meldingen**, geen externe pushserver. Android kan het schema vertragen (batterijbesparing, netwerk, geforceerd stoppen); exacte tijden worden niet gegarandeerd. De nieuwe periodeherkenning stuurt een melding bij hoog of zeer hoog binnen 24 uur, bij verdere verhoging en bij een aanhoudende periode opnieuw na 24 uur. Een verouderingswaarschuwing volgt eenmaal bij zes uur zonder actuele gegevens. De app mag niet als enige waarschuwingssysteem worden gebruikt.

## Build
Android 35 platform jar, Android build-tools (aapt2, d8, zipalign, apksigner), JDK/ECJ, zip en keytool. Stel ANDROID_JAR, BUILD_TOOLS en indien javac niet aanwezig ECJ_JAR in en voer ./build.sh uit. Zonder opleveringssleutel maakt het script een lokale development-keystore in build/ aan; daarmee is een eigen testbuild mogelijk, maar geen update over de officiële APK. Voor officiële releases zijn APK_KEYSTORE, APK_KEY_ALIAS, APK_STORE_PASS en APK_KEY_PASS nodig. Ondertekeningssleutels en releasewachtwoorden worden nooit gepubliceerd. Bewaar de eigen ondertekeningssleutel veilig voor vervolgversies. APK is ondertekend, niet via Play Store gepubliceerd.

## Teststatus
RiskModelTest.java controleert synthetische scenarios en kan een CSV met echte uurwaarden testen (ISO lokale tijd,7 velden in bovenstaande volgorde). Getest: zachte/bewolkte omstandigheden, koud zonnig, vorst, droogte versus vochtig, onvolledige gegevens, daglengte/volledigheid, factorlijst, 7 dagen met echte Open-Meteo-gegevens voor Enschede. Dit is functionele modelverificatie, geen wetenschappelijke validatie. APK-ondertekening gecontroleerd. Versie 0.3: alle synthetische modeltests, tests voor illustratiekeuze en meldingslogica geslaagd, inclusief 24-uursgrens rond zomertijd, herhaling, verhoging, verschillende periodes, verouderingsmelding en selectie van een volgend lager moment. APK met hetzelfde certificaat als 0.1 en 0.2 opnieuw gebouwd. Geen fysiek apparaat/emulator beschikbaar om installatie, UI-layout, aflevermomenten van notificaties of Android-gedrag daadwerkelijk te testen.

Versie 0.4: alle 53 functionele tests geslaagd; extra tests voor temperatuur, nachtvorst, grondvorst, neutrale invloeden en kleuronderscheid. APK-versiecode 4 en identiek ondertekeningscertificaat gecontroleerd. Niet op een fysiek toestel geïnstalleerd.

Versie 0.5: 102 functionele tests geslaagd; alle 28 weerbeelden bereikbaar, sneeuwval en sneeuwdek onderscheiden, mist en vorst afzonderlijk, geen dag/nachtwisseling. De bronbestanden RiskModel.java, AlertPlanner.java, WeatherJob.java en DayWidget.java zijn byte voor byte identiek aan 0.4. De APK bevat 28 WebP-bestanden en is ondertekend met hetzelfde certificaat. Geen installatie of live-weerfetch op een fysiek toestel getest; de optionele sneeuwdiepte is in de Open-Meteo-documentatie gecontroleerd.

Versie 0.6: 107 functionele tests geslaagd; 5 extra tests voor het aantal kolommen bij verschillende schermbreedtes en systeemlettergroottes. APK-certificaat ongewijzigd. De layout is gecontroleerd in de code maar niet gerenderd op een echt toestel of emulator.

Versie 0.7: alle 115 functionele tests geslaagd; 8 extra tests voor legenda- en widget-indeling. APK-versiecode 7, ondertekeningscertificaat gelijk aan 0.6. Layout en launcherafmetingen niet op fysieke Android-toestellen getest.
