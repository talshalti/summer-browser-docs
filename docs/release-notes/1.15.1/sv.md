# Summer Browser 1.15.1

Utgiven 20 juli 2026

Summer Browser 1.15.1 utökar Summer-apparna med inställningar och widgetar och lägger till ett komplett ”Spelas nu”-system. Webbläsaren får automatisk ifyllning av betaluppgifter och flerspråkiga profiler. Summer förbereds för distribution via Mac App Store.

## Viktigaste nyheterna

- Widgeten ”Spelas nu” följer aktivt ljud och video mellan flikar, visar bilder eller en liveförhandsvisning och har reglage för uppspelning, position, volym, källbyte och fokus.
- Appar kan tillhandahålla widgetar som körs isolerat och använder värdförmedlade åtgärder. De stöder responsiva förvalda storlekar, dragning, flytande visning, dockning, frånkoppling, bevarat tillstånd och automatisk visning.
- Deklarativa inställningar för Summer-appar har lagts till med avsnitt, villkorliga fält, validering, hemliga värden, återställning och inbäddade inställningar i appinformationen.
- Automatisk ifyllning av sparade betalkort har lagts till, med säker lokal lagring, korthantering, fältigenkänning och inställningsgränssnitt.
- Paketering för Mac App Store, appbehörigheter, stöd för isolerad körning och automatiserade utgivningsverktyg har lagts till.

## Summer-appar och widgetar

- Appar kan inkludera en eller flera widgetar och erbjuda dem under ”Appar och widgetar” i inställningarna.
- Ett återanvändbart widget-SDK har lagts till med appkontext, värdåtgärder, dragning, viloutseende och strömning av bilder från ritytan.
- Behörighetsgränser för widgetar har lagts till, liksom validering av HTML, skript, stilar, resurser och värdkommandon som kommer från appar.
- Widgetdokumentation, schematäckning, exempel och automatiska tester för livscykel, dockning, isolering och media har lagts till.
- CaptainWord har fått anpassningsbara inställningar som migrerats till Summer-apparnas inställningsspecifikation.
- Appinformationen har fått fliken ”Inställningar”. Beskrivningar, metadata, statusetiketter, åtgärder, bildförhandsvisningar och inbäddade inställningar är fullt läsbara i ljust läge.

## Automatisk ifyllning och webbläsarimport

- Betalkortsprofiler, visning av kortmärke, redigering och borttagning samt automatisk ifyllning av kreditkortsformulär har lagts till.
- Namn-, adress-, kontakt- och betalningsfält känns igen i fler vanliga formulärstrukturer.
- Automatisk ifyllning för engelska, hebreiska och arabiska formulär har förbättrats med översatta fältetiketter, adressordning och profilvisning.
- Hanteringen av sparade profiler är enklare med tydligare profilbilder och sammanfattningar, tomma vyer och responsiva layouter.
- Import av webbläsardata har lagts till vid första starten. Importåtgärder visas även när webbläsaren saknar bokmärken.

## macOS och Mac App Store

- Byggmål för Mac App Store, stöd för provisioneringsprofiler och appbehörigheter, universell paketering, validering och utgivningsdokumentation har lagts till.
- Hämtningar, sessioner och filåtkomst som fungerar säkert i sandlådan har lagts till, liksom hantering av bokmärken med avgränsad säkerhetsåtkomst.
- Migreringen av Safari-bokmärken och den tillhörande diagnostiken har förbättrats.
- Integration med standardwebbläsarvalet i macOS och en fullständig Chromium-kompatibel webbläsaridentitet har lagts till.
- Sökning på sidan, flikåterställning, widgetbeteende och testtäckning för introduktionen har förbättrats i paketerade macOS-versioner.

## Förbättringar i webbläsaren och media

- Den inbyggda sidan `summer://error` har lagts till för navigeringsfel.
- Spårning av mediasessioner och webbläsarens mediereglage har förbättrats vid flikaktivering och ändrad navigering.
- Skrivbordsgenvägar som skapats av butiken finns kvar efter appuppdateringar. Start från genvägarna är tillförlitligare.
- Ett eget inställningsavsnitt ”Appar och widgetar” har lagts till för installerade appar och aktiva widgetar.

## Rättningar

- Uppdateringskontrollen som kunde rapportera en uppdatering för den redan installerade versionen har rättats.
- Kontrasten för ikonen för automatisk ifyllning av sparade lösenord har rättats.
- Kontrasten i Summer-appinformationen har förbättrats i ljust tema. Primära markerade åtgärder har fått en förgrundsfärg anpassad till temat.
- Ordning och visning av ifyllningsprofiler har rättats för språk som skrivs från vänster till höger eller från höger till vänster.
- Skrivbordsgenvägar öppnar rätt mål även efter en uppdatering för installationer som hanteras av butiken.

## Utveckling och utgivning

- Specifikationerna för Summer-appinställningar och widgetar har dokumenterats, och appmanifestets schema har utökats.
- Riktade tester har lagts till för kort, ifyllningsprofiler, widgetar, appinställningar, CaptainWord, mediereglage, macOS-integration, Safari-migrering, uppdateringspolicy och utgivningsflöden.
- Typkontrollen för utgivningsgränssnittet har rättats så att alla kvalitetskontroller kan köras från en ren arbetskopia.
