# Summer Browser 1.15.1

Vydané 20. júla 2026

Summer Browser 1.15.1 rozširuje aplikácie Summer o nastaviteľné funkcie a miniaplikácie a pridáva úplný systém „Práve sa prehráva“. Prehliadač podporuje automatické vypĺňanie platobných údajov a viacjazyčných profilov. Summer je pripravený na distribúciu prostredníctvom Mac App Store.

## Hlavné novinky

- Pribudla miniaplikácia „Práve sa prehráva“, ktorá sleduje aktívny zvuk a video medzi kartami, zobrazuje obrázok alebo živý náhľad videa a umožňuje ovládať prehrávanie, pozíciu, hlasitosť, zdroj a zameranie.
- Pribudli miniaplikácie poskytované aplikáciami s izolovaným spustením, akciami sprostredkovanými hostiteľom, prispôsobivými predvolenými veľkosťami, presúvaním, plávajúcim zobrazením, ukotvením, odpojením, uchovaním stavu a automatickou viditeľnosťou.
- Pribudli deklaratívne nastavenia aplikácií Summer vrátane častí, podmienených polí, overovania, tajných hodnôt, obnovenia a konfigurácie priamo v informáciách o aplikácii.
- Pribudlo automatické vypĺňanie uložených platobných kariet s bezpečným miestnym úložiskom, správou kariet, rozpoznávaním polí a rozhraním nastavení.
- Pribudlo balenie pre Mac App Store, oprávnenia aplikácií, podpora izolovaného prostredia spúšťania a automatické nástroje vydávania.

## Aplikácie Summer a miniaplikácie

- Aplikácie teraz môžu obsahovať jednu alebo viac miniaplikácií a poskytovať ich v časti nastavení „Aplikácie a widgety“.
- Pribudlo opakovane použiteľné SDK pre miniaplikácie s kontextom aplikácie, akciami hostiteľa, presúvaním, vzhľadom v nečinnosti a vysielaním snímok plátna.
- Pribudli hranice oprávnení miniaplikácií a overovanie HTML, skriptov, štýlov, prostriedkov a hostiteľských príkazov z aplikácií.
- Pribudla dokumentácia miniaplikácií, pokrytie schémy, príklady a automatické testy životného cyklu, ukotvenia, izolácie a multimédií.
- Pribudli konfigurovateľné nastavenia CaptainWord a jeho možnosti sa preniesli na zmluvu nastavení aplikácií Summer.
- Informácie o aplikácii majú kartu „Nastavenia“. Popisy, metadáta, označenia stavu, akcie, náhľady obrázkov a vložené nastavenia sú v svetlom režime čitateľné.

## Automatické vypĺňanie a import z prehliadača

- Pribudli profily platobných kariet, zobrazenie značky karty, úprava a odstraňovanie a automatické vypĺňanie formulárov pre kreditné karty.
- Polia mena, adresy, kontaktu a platby sa rozpoznávajú vo viacerých skutočne používaných štruktúrach formulárov.
- Zlepšilo sa automatické vypĺňanie pre anglické, hebrejské a arabské formuláre, vrátane preložených popisov polí, poradia adresy a zobrazenia profilov.
- Zjednodušila sa správa uložených profilov. Pribudli jasnejšie profilové obrázky, súhrny, prázdne zobrazenia a prispôsobivé rozloženia.
- Pri prvom spustení sa ponúka import údajov prehliadača. Možnosti importu sa zobrazia aj bez záložiek.

## macOS a Mac App Store

- Pribudli ciele zostavovania pre Mac App Store, podpora profilov podpisovania a oprávnení aplikácií, univerzálne balíky, validácia a dokumentácia vydávania.
- Pribudlo bezpečné sťahovanie, relácie a prístup k súborom v izolovanom prostredí a správa záložiek s obmedzeným bezpečnostným rozsahom.
- Zlepšil sa prenos záložiek Safari a diagnostika prenosu.
- Pribudlo prepojenie s nastavením predvoleného prehliadača macOS a úplná identita prehliadača kompatibilná s Chromium.
- V balíkoch pre macOS sa zlepšilo vyhľadávanie na stránke, obnovenie kariet a správanie miniaplikácií, pričom sa rozšírilo pokrytie testov prvého spustenia.

## Vylepšenia prehliadača a médií

- Pribudla vstavaná stránka `summer://error` pre chyby pri navigácii.
- Zlepšilo sa sledovanie relácií médií a ich ovládanie pri aktivácii kariet a zmenách navigácie.
- Odkazy na pracovnej ploche vytvorené obchodom sa po aktualizácii zachovajú a spoľahlivejšie spustia aplikáciu.
- Pribudla samostatná časť „Aplikácie a widgety“ pre nainštalované aplikácie a aktívne miniaplikácie.

## Opravy

- Opravila sa kontrola aktualizácií, ktorá mohla ohlásiť aktualizáciu už nainštalovanej verzie.
- Opravil sa kontrast ikony automatického vypĺňania uložených hesiel.
- Opravil sa kontrast informácií o aplikáciách Summer v svetlom motíve. Hlavné zvýraznené akcie majú farbu popredia prispôsobenú motívu.
- Opravilo sa poradie a zobrazenie profilov automatického vypĺňania v jazykoch písaných zľava doprava a sprava doľava.
- Opravili sa odkazy na pracovnej ploche, aby inštalácie spravované obchodom otvárali správny cieľ aj po aktualizácii.

## Vývoj a vydávanie

- Zdokumentovali sa zmluvy nastavení a miniaplikácií Summer a rozšírila sa schéma manifestu aplikácií.
- Pribudli cielené testy kariet, profilov automatického vypĺňania, miniaplikácií, nastavení aplikácií, CaptainWord, ovládania médií, integrácie macOS, prenosu Safari, pravidiel aktualizácií a postupov vydávania.
- Opravila sa konfigurácia typovej kontroly rozhrania vydávania, aby sa úplná kontrola kvality dala spustiť z čistej pracovnej kópie.
