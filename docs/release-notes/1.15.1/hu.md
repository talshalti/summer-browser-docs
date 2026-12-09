# Summer Browser 1.15.1

Megjelent 2026. július 20.

A Summer Browser 1.15.1 beállításokkal és widgetekkel bővíti a Summer-alkalmazásokat, és teljes „Most játszott” rendszert hoz. A böngésző automatikusan kitölti a fizetési adatokat és a többnyelvű profilokat. A Summer felkészült a Mac App Store-on keresztüli terjesztésre.

## Kiemelt újdonságok

- Új a „Most játszott” widget, amely követi a lapokon aktív hangot és videót, képet vagy élő videó-előnézetet mutat, és vezérli a lejátszást, pozíciót, hangerőt, forrásváltást és fókuszt.
- Az alkalmazások widgetjei elkülönítve futnak, műveleteiket a gazdaalkalmazás közvetíti. Támogatják a rugalmas méretbeállításokat, húzást, lebegtetést, dokkolást, leválasztást, állapotmentést és automatikus láthatóságot.
- A Summer-alkalmazások deklaratív beállításokat kaptak szakaszokkal, feltételes mezőkkel, ellenőrzéssel, titkos értékekkel, visszaállítással és az alkalmazásadatokba ágyazott beállításokkal.
- A mentett fizetési kártyák automatikus kitöltése biztonságos helyi tárolást, kártyakezelést, mezőfelismerést és beállítási felületet kapott.
- Új a Mac App Store-csomagolás, az alkalmazásjogosultságok, a homokozóhoz igazodó futtatási támogatás és az automatizált kiadási eszközök.

## Summer-alkalmazások és widgetek

- Az alkalmazások egy vagy több widgetet mellékelhetnek, és megjeleníthetik őket a „Alkalmazások és widgetek” beállításoknál.
- Új, újrafelhasználható widget-SDK készült az alkalmazáskörnyezethez, gazdaműveletekhez, húzáshoz, tétlen megjelenéshez és a vászon képkockáinak továbbításához.
- Jogosultsági határok kerültek a widgetekhez. A rendszer ellenőrzi az alkalmazástól kapott HTML-t, szkripteket, stílusokat, erőforrásokat és gazdaparancsokat.
- A widgetekhez külön dokumentáció, sémalefedettség, példák és automatizált életciklus-, dokkolási, elkülönítési és médiatesztek készültek.
- Új, módosítható CaptainWord-beállítások készültek. A beállítások átkerültek a Summer-alkalmazások beállítási szerződésére.
- Az alkalmazásadatok új „Beállítások” lapot kaptak. Világos módban teljesen olvashatóak a leírások, metaadatok, állapotjelvények, műveletek, kép-előnézetek és beágyazott beállítások.

## Automatikus kitöltés és böngészőimport

- Újak a fizetésikártya-profilok, a kártyamárka kijelzése, a szerkesztés és törlés, valamint a hitelkártyaűrlapok automatikus kitöltése.
- Több valós űrlapszerkezetben ismerhetők fel a név-, cím-, kapcsolattartási és fizetési mezők.
- Javult az angol, héber és arab űrlapok automatikus kitöltése, a lefordított mezőcímkék, a címek sorrendje és a profilok megjelenítése.
- Egyszerűbb lett a mentett profilok kezelése. Egyértelműbb profilképek és összefoglalók, üres nézetek és rugalmas elrendezések készültek.
- Az első indítás bevezetőjébe bekerült a böngészőadatok importálása. Az importálási lehetőségek könyvjelzők nélkül is megjelennek.

## macOS és Mac App Store

- Újak a Mac App Store buildcélok, az aláírási profilok és alkalmazásjogosultságok támogatása, az univerzális csomagolás, az ellenőrzés és a kiadási dokumentáció.
- A letöltések, munkamenetek és fájlhozzáférések biztonságosan működnek az elkülönített környezetben. Megoldott a biztonsági hatókörrel rendelkező könyvjelzők kezelése is.
- Javult a Safari-könyvjelzők átvitele és a diagnosztika.
- Új a macOS alapértelmezett böngészőbeállításának támogatása és a teljes Chromium-kompatibilis böngészőazonosítás.
- A csomagolt macOS buildben megbízhatóbb az oldalon belüli keresés, a lapok visszaállítása és a widgetek működése, valamint teljesebb a bevezetés tesztelése.

## Böngésző- és médiafejlesztések

- Új a beépített `summer://error` oldal navigációs hibákhoz.
- Javult a médiamunkamenetek nyomon követése és a böngésző médiavezérlése lapaktiválásnál és navigációváltásnál.
- Az áruház által létrehozott asztali parancsikonok alkalmazásfrissítés után is megmaradnak, és megbízhatóbban indítanak.
- Új, külön „Alkalmazások és widgetek” beállítási oldal kezeli a telepített alkalmazásokat és az aktív widgeteket.

## Javítások

- A frissítéskeresés már nem jelez tévesen frissítést a telepített verzióhoz.
- Javult a mentett jelszavak automatikus kitöltési ikonjának kontrasztja.
- Világos témában javult a Summer-alkalmazások adatainak kontrasztja. Az elsődleges kiemelt műveletek előtérszíne igazodik a témához.
- Javult az automatikus kitöltési profilok sorrendje és megjelenítése a balról jobbra és jobbról balra írt nyelveken.
- Az asztali parancsikonok frissítés után is a kívánt célt nyitják meg az áruház által kezelt telepítéseknél.

## Fejlesztés és kiadás

- Dokumentáltuk a Summer-alkalmazások beállítási és widget-szerződéseit, és kibővítettük az alkalmazásjegyzék sémáját.
- Célzott tesztek készültek kártyákhoz, automatikus kitöltési profilokhoz, widgetekhez, alkalmazásbeállításokhoz, CaptainWordhöz, médiavezérléshez, macOS-integrációhoz, Safari-adatátvitelhez, frissítési szabályokhoz és kiadáshoz.
- Javítottuk a kiadási felület típusellenőrzésének beállítását, hogy a teljes minőség-ellenőrzés tiszta munkapéldányból is futtatható legyen.
