# Summer Browser 1.15.1

Uitgebracht op 20 juli 2026

Summer Browser 1.15.1 breidt Summer-apps uit met instellingen en widgets en voegt een compleet ‘Wordt nu afgespeeld’-systeem toe. De browser vult nu betalingsgegevens en meertalige profielen automatisch in. Summer is voorbereid op distributie via de Mac App Store.

## Belangrijkste wijzigingen

- De widget ‘Wordt nu afgespeeld’ volgt actieve audio en video tussen tabbladen, toont afbeeldingen of een live videovoorbeeld en biedt bediening voor afspelen, positie, volume, bronkeuze en focus.
- Apps kunnen widgets leveren die in een afgeschermde omgeving draaien en acties via de host uitvoeren. Ze ondersteunen aanpasbare vooraf ingestelde formaten, slepen, zweven, vastzetten, losmaken, statusbehoud en automatische zichtbaarheid.
- Summer-apps krijgen declaratieve instellingen, waaronder secties, voorwaardelijke velden, validatie, geheime waarden, herstelopties en ingebedde configuratie in de appinformatie.
- Automatisch invullen van opgeslagen betaalkaarten toegevoegd, met veilige lokale opslag, kaartbeheer, veldherkenning en een instellingeninterface.
- Verpakking voor de Mac App Store, apprechten, ondersteuning voor uitvoering in een afgeschermde omgeving en geautomatiseerde releasehulpmiddelen toegevoegd.

## Summer-apps en widgets

- Apps kunnen een of meer widgets meeleveren en die aanbieden bij ‘Apps en widgets’ in de instellingen.
- Een herbruikbare widget-SDK toegevoegd voor appcontext, hostacties, slepen, de weergave bij inactiviteit en het streamen van canvasbeelden.
- Grenzen aan widgetmachtigingen toegevoegd, evenals controle van door apps geleverde HTML, scripts, stijlen, middelen en hostopdrachten.
- Documentatie voor widgets, schemadekking, voorbeelden en automatische tests voor levenscyclus, vastzetten, isolatie en media toegevoegd.
- Bewerkbare CaptainWord-instellingen toegevoegd en de opties overgezet naar de specificatie voor Summer-appinstellingen.
- Appinformatie heeft nu een tabblad ‘Instellingen’. Beschrijvingen, metadata, statuslabels, acties, afbeeldingsvoorbeelden en ingebedde instellingen zijn in lichte modus volledig leesbaar.

## Automatisch invullen en browserimport

- Betaalkaartprofielen, weergave van het kaartmerk, bewerken, verwijderen en automatisch invullen van creditcardformulieren toegevoegd.
- Naam-, adres-, contact- en betalingsvelden worden in meer praktijkformulieren herkend.
- Automatisch invullen in Engelse, Hebreeuwse en Arabische formulieren is verbeterd, met vertaalde veldlabels, juiste adresvolgorde en betere profielweergave.
- Opgeslagen profielen zijn eenvoudiger te beheren, met duidelijkere profielafbeeldingen en samenvattingen, lege weergaven en aanpasbare indelingen.
- Import van browsergegevens toegevoegd aan de eerste start. Importacties worden ook getoond als er geen bladwijzers zijn.

## macOS en Mac App Store

- Builddoelen voor de Mac App Store, ondersteuning voor provisioning en apprechten, universele pakketten, validatie en releasedocumentatie toegevoegd.
- Downloads, sessies en bestandstoegang werken veilig binnen de afgeschermde omgeving. Bladwijzers met een afgebakend beveiligingsbereik worden ondersteund.
- Safari-bladwijzers overzetten en de diagnose bij problemen zijn verbeterd.
- Integratie met de standaardbrowserinstelling van macOS en een volledige Chromium-compatibele browseridentiteit toegevoegd.
- Zoeken op de pagina, tabbladen herstellen, widgetgedrag en de testdekking van de introductie zijn verbeterd voor verpakte macOS-builds.

## Verbeteringen aan browser en media

- De ingebouwde pagina `summer://error` voor navigatiefouten is toegevoegd.
- Het volgen van mediasessies en de mediabediening zijn verbeterd bij tabbladactivering en navigatiewijzigingen.
- Door de Store gemaakte bureaubladsnelkoppelingen blijven bewaard na app-updates en openen betrouwbaarder.
- Een apart instellingengedeelte ‘Apps en widgets’ voor geïnstalleerde apps en actieve widgets toegevoegd.

## Oplossingen

- De updatecontrole die een update voor de al geïnstalleerde versie kon melden is hersteld.
- Het contrast van het pictogram voor automatisch invullen van opgeslagen wachtwoorden is hersteld.
- Het contrast van Summer-appinformatie in het lichte thema is hersteld. Primaire accentacties krijgen een voorgrondkleur die bij het thema past.
- De volgorde en weergave van profielen voor automatisch invullen in talen van links naar rechts en van rechts naar links zijn hersteld.
- Bureaubladsnelkoppelingen openen na een update weer het bedoelde doel voor door de Store beheerde installaties.

## Ontwikkeling en releases

- De specificaties voor Summer-appinstellingen en widgets zijn gedocumenteerd. Het manifest-schema voor apps is uitgebreid.
- Gerichte tests toegevoegd voor kaarten, profielen voor automatisch invullen, widgets, appinstellingen, CaptainWord, mediabediening, macOS-integratie, Safari-migratie, updatebeleid en releaseprocessen.
- De configuratie voor typecontrole van de release-interface is hersteld, zodat alle kwaliteitscontroles vanuit een schone werkkopie kunnen draaien.
