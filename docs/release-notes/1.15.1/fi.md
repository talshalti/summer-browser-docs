# Summer Browser 1.15.1

Julkaistu 20. heinäkuuta 2026

Summer Browser 1.15.1 tuo Summer-sovelluksiin asetukset ja pienoissovellukset sekä kattavan ”Nyt toistetaan”-järjestelmän. Selain täydentää nyt automaattisesti maksu- ja monikielisiä profiilitietoja. Summer on valmisteltu Mac App Store -jakelua varten.

## Tärkeimmät uudistukset

- Lisättiin ”Nyt toistetaan”-pienoissovellus, joka seuraa käynnissä olevaa ääntä ja videota välilehtien välillä, näyttää kuvituksen tai suoran videoesikatselun ja tarjoaa toiston, toistokohdan, äänenvoimakkuuden, lähteen vaihdon ja kohdistuksen säätimet.
- Lisättiin sovellusten pienoissovellukset, jotka toimivat eristetyssä ympäristössä. Ne tukevat isäntäohjelman välittämiä toimintoja, mukautuvia valmiskokoja, vetämistä, kelluvaa näyttöä, telakointia, irrottamista, tilan tallentamista ja automaattista näkyvyyden hallintaa.
- Lisättiin Summer-sovellusten deklaratiiviset asetukset, kuten osiot, ehdolliset kentät, tietojen tarkistus, salaiset arvot, nollaus ja sovellustietoihin upotetut asetukset.
- Lisättiin tallennettujen maksukorttien automaattinen täyttö ja turvallinen paikallinen tallennustila, korttien hallinta, kenttien tunnistus ja asetuskäyttöliittymä.
- Lisättiin Mac App Store -paketointi, sovellusoikeudet, eristyksen huomioiva suoritusympäristö ja automatisoidut julkaisutyökalut.

## Summer-sovellukset ja pienoissovellukset

- Sovellukset voivat nyt sisältää yhden tai useita pienoissovelluksia ja tarjota ne ”Sovellukset ja widgetit”-asetuksissa.
- Lisättiin uudelleenkäytettävä pienoissovellusten SDK sovelluskontekstille, isäntäohjelman toiminnoille, vetämiselle, lepotilan ulkoasulle ja piirtoalustan ruutujen suoratoistolle.
- Pienoissovelluksille lisättiin käyttöoikeusrajat. Sovellusten HTML, komentosarjat, tyylit, resurssit ja isäntäkomennot tarkistetaan.
- Lisättiin pienoissovellusten dokumentaatio, skeeman testikattavuus, esimerkkejä ja automaattiset elinkaaren, telakoinnin, eristyksen ja median testit.
- CaptainWord sai muokattavat asetukset, ja sen valinnat siirrettiin Summer-sovellusten asetussopimukseen.
- Sovellustietoihin lisättiin ”Asetukset”-välilehti. Kuvaukset, metatiedot, tilamerkinnät, toiminnot, kuvien esikatselut ja upotetut asetukset ovat luettavissa vaaleassa tilassa.

## Automaattinen täyttö ja selaintietojen tuonti

- Lisättiin maksukorttiprofiilit, korttimerkin näyttö, muokkaus ja poistaminen sekä luottokorttilomakkeiden automaattinen täyttö.
- Nimi-, osoite-, yhteys- ja maksukentät tunnistetaan entistä useammissa käytännön lomakerakenteissa.
- Englannin-, heprean- ja arabiankielisten lomakkeiden automaattista täyttöä parannettiin, mukaan lukien käännetyt kenttäotsikot, osoitteiden järjestys ja profiilien esitys.
- Tallennettujen profiilien hallintaa yksinkertaistettiin. Lisättiin selkeämmät profiilikuvat ja yhteenvedot, tyhjien näkymien tilat ja mukautuvat asettelut.
- Selaintietojen tuonti lisättiin ensimmäisen käynnistyksen opastukseen. Tuontitoiminnot näkyvät myös selaimessa, jossa ei ole kirjanmerkkejä.

## macOS ja Mac App Store

- Lisättiin Mac App Store -koontikohteet, tuki allekirjoitusprofiileille ja sovellusoikeuksille, yleispätevä paketointi, validointi ja julkaisudokumentaatio.
- Lisättiin eristetyssä ympäristössä turvalliset lataukset, istunnot ja tiedostojen käyttö sekä rajatuin käyttöoikeuksin toimivien kirjanmerkkien käsittely.
- Safari-kirjanmerkkien siirtoa ja siirron vianmääritystä parannettiin.
- Lisättiin macOS:n oletusselainasetuksen tuki ja täydellinen Chromium-yhteensopiva selaintunniste.
- Paketoiduissa macOS-koonneissa parannettiin sivuhakua, välilehtien palautusta, pienoissovellusten toimintaa ja alkuopastuksen testikattavuutta.

## Selaimen ja median parannukset

- Lisättiin sisäinen `summer://error`-sivu siirtymisvirheille.
- Parannettiin mediaistuntojen seurantaa ja selaimen mediasäätimiä, kun välilehti aktivoidaan tai siirrytään sivulle.
- Kaupan luomat työpöydän pikakuvakkeet säilyvät sovelluspäivityksissä ja käynnistys niiden kautta toimii paremmin.
- Asennetuille sovelluksille ja aktiivisille pienoissovelluksille lisättiin oma ”Sovellukset ja widgetit”-asetusosio.

## Korjaukset

- Korjattiin päivitysten tunnistus, joka saattoi ilmoittaa päivityksestä jo asennetulle versiolle.
- Korjattiin tallennettujen salasanojen automaattisen täytön kuvakkeen kontrasti.
- Korjattiin Summer-sovellusten tietojen kontrasti vaaleassa teemassa. Tärkeimpien korostettujen toimintojen edustaväri mukautuu teemaan.
- Korjattiin automaattisen täytön profiilien järjestys ja esitys vasemmalta oikealle ja oikealta vasemmalle kirjoitettavissa kielissä.
- Korjattiin työpöydän pikakuvakkeet niin, että kaupan hallinnoimat asennukset avaavat tarkoitetun kohteen päivityksen jälkeenkin.

## Kehitys ja julkaiseminen

- Dokumentoitiin Summer-sovellusten asetus- ja pienoissovellussopimukset ja laajennettiin sovellusmanifestin skeemaa.
- Lisättiin kohdennettuja testejä, jotka kattavat kortit, automaattisen täytön profiilit, pienoissovellukset, sovellusasetukset, CaptainWordin, mediasäätimet, macOS-integraation, Safari-siirron, päivityskäytännöt ja julkaisuprosessit.
- Julkaisukäyttöliittymän tyypintarkistusasetukset korjattiin, jotta kaikki laatutarkistukset voi ajaa puhtaasta työkopiosta.
