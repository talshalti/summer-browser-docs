# Summer Browser 1.15.1

Objavljeno 20. srpnja 2026.

Summer Browser 1.15.1 proširuje aplikacije Summer prilagodljivim postavkama i widgetima te uvodi cjelovit sustav „Trenutačna reprodukcija”. Preglednik dobiva automatsko popunjavanje podataka za plaćanje i višejezičnih profila, a Summer se priprema za distribuciju putem Mac App Storea.

## Najvažnije promjene

- Dodan je widget „Trenutačna reprodukcija”, koji prati aktivan zvuk i video među karticama, prikazuje ilustraciju ili video uživo i omogućuje upravljanje reprodukcijom, položajem, glasnoćom, izvorom i fokusom.
- Dodani su widgeti koje pružaju aplikacije, s izvršavanjem u izoliranom okruženju, radnjama posredstvom domaćina, prilagodljivim zadanim veličinama, povlačenjem, plutajućim prikazom, sidrenjem, odvajanjem, spremanjem stanja i automatskom vidljivošću.
- Dodane su deklarativne postavke za aplikacije Summer s odjeljcima, uvjetnim poljima, provjerom, tajnim vrijednostima, vraćanjem postavki i ugrađenom konfiguracijom u informacijama o aplikaciji.
- Dodano je automatsko popunjavanje spremljenih platnih kartica, uz sigurnu lokalnu pohranu, upravljanje karticama, prepoznavanje polja i sučelje postavki.
- Dodani su pakiranje za Mac App Store, prava aplikacije, podrška za izvršavanje u izoliranom okruženju i automatizirani alati za izdavanje.

## Aplikacije Summer i widgeti

- Aplikacije sada mogu sadržavati jedan ili više widgeta te ih nuditi u području postavki „Aplikacije i widgeti”.
- Dodan je višekratni SDK za widgete za kontekst aplikacije, radnje domaćina, povlačenje, izgled u mirovanju i prijenos okvira platna.
- Dodane su granice dopuštenja widgeta i provjera HTML-a, skripti, stilova, resursa i naredbi domaćinu koje pružaju aplikacije.
- Dodani su dokumentacija za widgete, pokrivenost sheme, primjeri i automatizirani testovi životnog ciklusa, sidrenja, izolacije i medija.
- Dodane su prilagodljive postavke za CaptainWord, a njegove su opcije prenesene u ugovor za postavke aplikacija Summer.
- U informacije o aplikaciji dodana je kartica „Postavke”. Opisi, metapodaci, oznake stanja, radnje, pretpregledi slika i ugrađene postavke potpuno su čitljivi u svijetlom načinu rada.

## Automatsko popunjavanje i uvoz iz preglednika

- Dodani su profili platnih kartica, prikaz marke kartice, uređivanje i brisanje te automatsko popunjavanje obrazaca kreditnih kartica.
- Imena, adrese, podaci za kontakt i plaćanje prepoznaju se u većem broju stvarnih vrsta obrazaca.
- Poboljšano je automatsko popunjavanje obrazaca na engleskom, hebrejskom i arapskom, uključujući prevedene oznake polja, redoslijed dijelova adrese i prikaz profila.
- Pojednostavljeno je upravljanje spremljenim profilima uz preglednije profilne slike i sažetke, prikaze bez podataka i prilagodljive rasporede.
- Uvoz podataka preglednika dodan je u uvod pri prvom pokretanju. Mogućnosti uvoza prikazuju se i kad nema knjižnih oznaka.

## macOS i Mac App Store

- Dodani su ciljevi izrade za Mac App Store, podrška profilima za potpisivanje i pravima aplikacije, univerzalno pakiranje, provjera i dokumentacija izdanja.
- Dodani su preuzimanja, sesije i pristup datotekama sigurni u izoliranom okruženju te rukovanje knjižnim oznakama s ograničenim sigurnosnim opsegom.
- Poboljšano je preseljenje knjižnih oznaka iz Safarija i dijagnostika preseljenja.
- Dodani su integracija s postavkom zadanog preglednika na macOS-u i potpuni identitet preglednika kompatibilan s Chromiumom.
- U paketima za macOS poboljšani su traženje na stranici, obnavljanje kartica i ponašanje widgeta te je prošireno testiranje početnog postupka.

## Poboljšanja preglednika i medija

- Dodana je ugrađena stranica `summer://error` za neuspjelu navigaciju.
- Poboljšano je praćenje medijskih sesija i upravljanje medijima pri aktiviranju kartica i promjeni navigacije.
- Prečaci na radnoj površini koje stvara trgovina zadržavaju se nakon ažuriranja. Poboljšano je pokretanje s pomoću tih prečaca.
- Dodano je zasebno područje postavki „Aplikacije i widgeti” za instalirane aplikacije i aktivne widgete.

## Ispravci

- Ispravljeno je prepoznavanje ažuriranja koje je moglo prijaviti ažuriranje za već instaliranu verziju.
- Ispravljen je kontrast ikone za automatsko popunjavanje spremljenih lozinki.
- Ispravljen je kontrast informacija o aplikacijama Summer u svijetloj temi. Glavne istaknute radnje dobile su boju prednjeg plana prilagođenu temi.
- Ispravljeni su redoslijed i prikaz profila automatskog popunjavanja na jezicima koji se pišu slijeva nadesno i zdesna nalijevo.
- Ispravljeni su prečaci na radnoj površini kako bi instalacije kojima upravlja trgovina i nakon ažuriranja otvarale ispravan cilj.

## Razvoj i izdavanje

- Dokumentirani su ugovori za postavke aplikacija Summer i widgete te je proširena shema manifesta aplikacije.
- Dodani su ciljani testovi za kartice, profile za automatsko popunjavanje, widgete, postavke aplikacija, CaptainWord, medijske kontrole, integraciju macOS-a, migraciju iz Safarija, politiku ažuriranja i izdavanje.
- Ispravljena je konfiguracija provjere tipova u sučelju za izdavanje kako bi se potpuna provjera kvalitete mogla pokrenuti iz čiste radne kopije.
