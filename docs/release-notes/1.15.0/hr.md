# Summer Browser 1.15.0

Objavljeno 15. srpnja 2026.

Summer Browser 1.15.0 donosi cjelovitu svijetlu temu, brže upravljanje knjižnim oznakama, više informacija o aplikacijama, podršku za PDF i sigurnija dopuštenja web-mjesta.

## Najvažnije promjene

- Odaberite tamnu, svijetlu ili temu sustava za preglednik, stranicu dobrodošlice, postavke, sistemsku naslovnu traku i prozirni navigacijski sloj.
- Pregledajte mape knjižnih oznaka iz Chromea ili Safarija prije uvoza. U velikim zbirkama stranice se brže izmjenjuju, a slike se učitavaju po potrebi.
- Otvorite poveznice na PDF izravno u Summeru i iskoristite brže i pouzdanije preglede kartica.
- Pogledajte podrobnije podatke o aplikacijama Summer, uključujući opise, dopuštenja, poveznice, slike i dostupne radnje.
- Upravljajte zahtjevima WebAuthn prije otvaranja Sigurnosti u sustavu Windows. Odabiri dopuštenja pamte se za svako web-mjesto.

## Dodatna poboljšanja

- Dodan je pokazatelj učitavanja kartice, a animacije kartica i navigacije su uglađenije.
- Dodano je pretraživanje knjižnih oznaka i poboljšano uređivanje velikih zbirki.
- Dodan je `window.summi`, API za web-mjesta koji poštuje dopuštenja pri radu usluga među karticama i usmjeravanju e-pošte.
- Poboljšani su hebrejski prijevodi i dorađeni uvod, informacije o aplikacijama, ikone i prečaci na radnoj površini.
- Proširene su automatizirane provjere izdanja, uključujući ESLint, osnovne testove preglednika, pokrivenost nadogradnji profila i ciljane testove jedinica.

## Ispravci

- Ugrađena stranica dobrodošlice ponovno se pouzdano učitava i ima bolji kontrast u svijetloj temi.
- Ispravljene su uvezene knjižne oznake s URL-ovima koji nisu imali izričitu shemu.
- Ikone YouTubea zadržavaju se nakon ponovnog učitavanja ili neuspjele navigacije.
- Tipkanje ostaje odzivno kad je pokazivač nad prijedlozima navigacije. Zastarjeli upiti brišu se kada se zatvori kartica ispod pokazivača.
- Spremljeni podaci za prijavu više se ne brišu samo zato što postoje dvostruki unosi.
- Popravljen je razdjelnik koji je mogao nestati iz postavki i poboljšana je veličina obavijesti.
- Sistemske kontrole prozora i njihovo sigurno područje zrcalno su okrenuti u hebrejskom i arapskom rasporedu.
- Ispravljeno je označavanje verzija ažuriranja sustava Windows za izdanja nakon 1.14.0.
