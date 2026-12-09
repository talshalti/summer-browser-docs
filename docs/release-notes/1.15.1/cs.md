# Summer Browser 1.15.1

Vydáno 20. července 2026

Summer Browser 1.15.1 přidává do aplikací Summer nastavitelné funkce a widgety spolu s kompletním systémem „Právě se přehrává“. Prohlížeč umí automaticky vyplňovat platby i vícejazyčné profily a připravuje se na distribuci v Mac App Store.

## Nejdůležitější změny

- Přibyl widget „Právě se přehrává“, který sleduje aktivní zvuk a video napříč kartami, zobrazuje ilustraci nebo živý náhled videa a ovládá přehrávání, pozici, hlasitost, změnu zdroje a zaměření.
- Přibyly widgety poskytované aplikacemi s izolovaným spuštěním, akcemi zprostředkovanými hostitelem, přednastavenými přizpůsobivými velikostmi, přetahováním, plovoucím zobrazením, ukotvením, odpojením, zachováním stavu a automatickým řízením viditelnosti.
- Přibylo deklarativní nastavení aplikací Summer včetně oddílů, podmíněných polí, ověřování, tajných hodnot, ovládání resetu a vložené konfigurace v informacích o aplikaci.
- Přibylo automatické vyplňování uložených platebních karet s bezpečným místním úložištěm, správou karet, rozpoznáním polí a rozhraním nastavení.
- Přibylo balení pro Mac App Store, oprávnění aplikací, podpora běhového prostředí s ohledem na izolaci a automatické nástroje pro vydávání.

## Aplikace Summer a widgety

- Aplikace nyní mohou obsahovat jeden či více widgetů a nabídnout je v nastavení „Aplikace a widgety“.
- Přibylo opakovaně použitelné SDK pro widgety s kontextem aplikace, akcemi hostitele, přetahováním, vzhledem v klidu a streamováním snímků plátna.
- Přibyly hranice oprávnění widgetů a ověřování HTML, skriptů, stylů, prostředků a příkazů hostitele dodávaných aplikacemi.
- Přibyla dokumentace widgetů, pokrytí schématu, příklady a automatické testy životního cyklu, ukotvení, izolace a médií.
- Přibylo konfigurovatelné nastavení CaptainWord a jeho volby byly převedeny na smlouvu pro nastavení aplikací Summer.
- Informace o aplikaci dostaly kartu „Nastavení“. Popisy, metadata, stavové odznaky, akce, náhledy obrázků a vložená nastavení jsou plně čitelné ve světlém režimu.

## Automatické vyplňování a import z prohlížečů

- Přibyly profily platebních karet, zobrazení značky karty, ovládání úprav a odstranění a automatické vyplňování formulářů pro kreditní karty.
- Rozšířilo se rozpoznávání jmen, adres, kontaktních a platebních údajů ve více typech skutečných formulářů.
- Zlepšilo se automatické vyplňování anglických, hebrejských a arabských formulářů, včetně přeložených popisků polí, řazení částí adresy a zobrazení profilů.
- Zjednodušila se správa uložených profilů. Přibyly přehlednější profilové obrázky, souhrny, prázdné stavy a přizpůsobivé rozložení.
- Při prvním spuštění lze importovat data z jiného prohlížeče. Nabídka importu se zobrazí také v prohlížeči bez záložek.

## macOS a Mac App Store

- Přibyly cíle sestavení pro Mac App Store, podpora podpisových profilů a oprávnění aplikací, univerzální balení, validace a dokumentace vydávání.
- Přibyla stahování, relace a přístup k souborům bezpečné v izolovaném prostředí a podpora záložek s omezeným bezpečnostním rozsahem.
- Zlepšila se migrace záložek ze Safari a diagnostika migrace.
- Přibyla integrace výchozího prohlížeče pro macOS a úplná identita prohlížeče kompatibilní s Chromium.
- V balených sestaveních pro macOS je spolehlivější hledání na stránce, obnova karet a chování widgetů. Rozšířilo se pokrytí úvodního seznámení.

## Vylepšení prohlížeče a médií

- Přibyla integrovaná stránka `summer://error` pro chyby navigace.
- Zlepšilo se sledování relací médií a jejich ovládání při aktivaci karet a změnách navigace.
- Zástupci na ploše vytvoření obchodem se při aktualizaci zachovávají a spolehlivěji spouštějí aplikaci.
- Přibyla samostatná část nastavení „Aplikace a widgety“ pro nainstalované aplikace a aktivní widgety.

## Opravy

- Byla opravena kontrola aktualizací, která mohla nesprávně oznámit aktualizaci pro již nainstalovanou verzi.
- Byl opraven kontrast ikony automatického vyplňování uložených hesel.
- Byl opraven kontrast informací o aplikacích Summer ve světlém motivu. Hlavní zvýrazněné akce dostaly barvu popředí přizpůsobenou motivu.
- Bylo opraveno pořadí a zobrazení profilů automatického vyplňování v jazycích psaných zleva doprava i zprava doleva.
- Zástupci na ploše byli opraveni, aby instalace spravované obchodem po aktualizaci nadále otevíraly správný cíl.

## Vývoj a vydávání

- Byly zdokumentovány smlouvy nastavení aplikací Summer a widgetů a rozšířeno schéma manifestu aplikace.
- Přibyly cílené testy karet, profilů automatického vyplňování, widgetů, nastavení aplikací, CaptainWord, ovládání médií, integrace macOS, migrace ze Safari, pravidel aktualizací a postupů vydávání.
- Byla opravena konfigurace typové kontroly rozhraní vydávání, aby bylo možné spustit úplnou kontrolu kvality z čisté pracovní kopie.
