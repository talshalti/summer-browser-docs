# Summer Browser 1.15.1

Utgitt 20. juli 2026

Summer Browser 1.15.1 utvider Summer-apper med innstillinger og widgeter og legger til et komplett «Spilles nå»-system. Nettleseren får autofyll for betaling og flerspråklige profiler. Summer klargjøres for distribusjon gjennom Mac App Store.

## Høydepunkter

- Lagt til widgeten «Spilles nå», som følger aktiv lyd og video på tvers av faner, viser illustrasjon eller direkte videoforhåndsvisning og gir kontroller for avspilling, posisjon, volum, bytte av kilde og fokus.
- Lagt til appwidgeter med isolert kjøring, handlinger formidlet av verten, responsive forhåndsinnstilte størrelser, draing, flytende visning, dokking, frakobling, bevart tilstand og automatisk synlighetsstyring.
- Lagt til deklarative innstillinger i Summer-apper, med seksjoner, betingede felt, validering, hemmelige verdier, tilbakestilling og innebygd konfigurasjon i appinformasjonen.
- Lagt til autofyll for lagrede betalingskort med sikker lokal lagring, kortbehandling, feltgjenkjenning og innstillingsgrensesnitt.
- Lagt til Mac App Store-pakking, apprettigheter, støtte for isolert kjøring og automatiserte utgivelsesverktøy.

## Summer-apper og widgeter

- Apper kan nå inkludere én eller flere widgeter og gjøre dem tilgjengelige i innstillingsområdet «Apper og widgeter».
- Lagt til et gjenbrukbart widget-SDK for appkontekst, vertshandlinger, draing, utseende i hvile og strømming av lerretsbilder.
- Lagt til tillatelsesgrenser for widgeter og validering av HTML, skript, stiler, ressurser og vertskommandoer fra appene.
- Lagt til widgetdokumentasjon, skjemadekning, eksempler og automatiske tester av livsløp, dokking, isolasjon og medier.
- Lagt til konfigurerbare innstillinger for CaptainWord og flyttet valgene til kontrakten for Summer-appinnstillinger.
- Appinformasjonen har fått fanen «Innstillinger». Beskrivelser, metadata, statusmerker, handlinger, bildeforhåndsvisninger og innebygde innstillinger er fullt leselige i lys modus.

## Autofyll og nettleserimport

- Lagt til betalingskortprofiler, visning av kortmerke, redigering, sletting og autofyll av kredittkortskjemaer.
- Utvidet gjenkjenningen av navn, adresse, kontakt- og betalingsfelt til flere vanlige skjematyper.
- Forbedret autofyll i engelske, hebraiske og arabiske skjemaer, med oversatte feltetiketter, adresserekkefølge og profilvisning.
- Forenklet håndteringen av lagrede profiler og lagt til tydeligere profilbilder, sammendrag, tomme visninger og responsive oppsett.
- Lagt til import av nettleserdata ved første oppstart. Importhandlinger vises når nettleseren ikke har bokmerker.

## macOS og Mac App Store

- Lagt til Mac App Store-byggemål, støtte for klargjøringsprofiler og apprettigheter, universelle pakker, validering og utgivelsesdokumentasjon.
- Lagt til nedlastinger, økter og filtilgang som fungerer sikkert i det isolerte miljøet, samt håndtering av bokmerker med avgrenset sikkerhetstilgang.
- Forbedret migrering av Safari-bokmerker og diagnostikk for migrering.
- Lagt til integrasjon med standardnettleservalget i macOS og fullstendig Chromium-kompatibel nettleseridentitet.
- Styrket søk på siden, fanegjenoppretting, widgetadferd og testdekningen av førstegangsintroduksjonen i pakkede macOS-bygg.

## Nettleser- og medieforbedringer

- Lagt til den innebygde `summer://error`-siden for navigasjonsfeil.
- Forbedret sporing av medieøkter og nettleserens mediekontroller når faner aktiveres eller navigasjonen endres.
- Skrivebordssnarveier fra butikken beholdes etter oppdateringer, og oppstart via snarveiene er forbedret.
- Lagt til et eget «Apper og widgeter»-innstillingsområde for installerte apper og aktive widgeter.

## Rettelser

- Rettet oppdateringssjekken som kunne rapportere en oppdatering for versjonen som allerede var installert.
- Rettet kontrasten på ikonet for autofyll av lagrede passord.
- Rettet kontrasten i informasjon om Summer-apper i lyst tema. Primære fremhevede handlinger har fått en forgrunnsfarge tilpasset temaet.
- Rettet rekkefølge og visning av autofyllprofiler for språk fra venstre mot høyre og høyre mot venstre.
- Rettet skrivebordssnarveier slik at butikkadministrerte installasjoner fortsatt åpner riktig mål etter oppdatering.

## Utvikling og utgivelse

- Dokumentert kontraktene for innstillinger og widgeter i Summer-apper og utvidet appmanifestets skjema.
- Lagt til målrettede tester av kort, autofyllprofiler, widgeter, appinnstillinger, CaptainWord, mediekontroller, macOS-integrasjon, Safari-migrering, oppdateringsregler og utgivelsesflyt.
- Rettet oppsettet for typesjekk av utgivelsesgrensesnittet slik at alle kvalitetskontroller kan kjøres fra en ren arbeidskopi.
