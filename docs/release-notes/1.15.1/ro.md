# Summer Browser 1.15.1

Lansat pe 20 iulie 2026

Summer Browser 1.15.1 extinde aplicațiile Summer cu setări configurabile și widgeturi și adaugă un sistem complet „În redare”. Browserul primește completare automată pentru plăți și profiluri multilingve. Summer este pregătit pentru distribuție prin Mac App Store.

## Noutăți principale

- A fost adăugat widgetul „În redare”, care urmărește sunetul și videoclipurile active între file, afișează imagini sau o previzualizare video în timp real și oferă comenzi de redare, poziție, volum, schimbare a sursei și focalizare.
- Au fost adăugate widgeturi furnizate de aplicații, cu rulare izolată, acțiuni mediate de gazdă, dimensiuni prestabilite adaptive, glisare, afișare flotantă, andocare, detașare, păstrarea stării și controlul automat al vizibilității.
- Au fost adăugate setări declarative pentru aplicațiile Summer, cu secțiuni, câmpuri condiționale, validare, valori secrete, opțiuni de resetare și configurare integrată în informațiile aplicației.
- A fost adăugată completarea automată a cardurilor de plată salvate, cu stocare locală sigură, gestionare a cardurilor, detectare a câmpurilor și interfață de setări.
- Au fost adăugate pachete pentru Mac App Store, drepturi ale aplicației, suport pentru rulare izolată și instrumente de lansare automate.

## Aplicații Summer și widgeturi

- Aplicațiile pot include unul sau mai multe widgeturi și le pot pune la dispoziție în secțiunea „Aplicații și widgeturi” din setări.
- A fost adăugat un SDK reutilizabil pentru widgeturi, cu contextul aplicației, acțiunile gazdei, glisare, aspect în repaus și transmiterea cadrelor din zona de desen.
- Au fost adăugate limite pentru permisiunile widgeturilor și validarea conținutului HTML, a scripturilor, stilurilor, resurselor și comenzilor gazdei furnizate de aplicații.
- Au fost adăugate documentație pentru widgeturi, acoperirea schemei, exemple și teste automate pentru ciclul de viață, andocare, izolare și media.
- Au fost adăugate setări configurabile pentru CaptainWord, iar opțiunile sale au migrat la contractul de setări al aplicațiilor Summer.
- Informațiile aplicației au o filă „Setări”. Descrierile, metadatele, insignele de stare, acțiunile, previzualizările de imagini și setările integrate sunt lizibile în modul luminos.

## Completare automată și import din browser

- Au fost adăugate profiluri de card de plată, afișarea mărcii cardului, comenzi de editare și ștergere și completarea automată a formularelor pentru carduri de credit.
- Câmpurile de nume, adresă, contact și plată sunt recunoscute în mai multe structuri de formulare reale.
- Completarea automată în engleză, ebraică și arabă a fost îmbunătățită, inclusiv etichetele traduse ale câmpurilor, ordinea adresei și afișarea profilurilor.
- Gestionarea profilurilor salvate a fost simplificată. Au fost adăugate avatare și rezumate mai clare, ecrane fără date și aspecte adaptive.
- Importul datelor din browser a fost adăugat la prezentarea de la prima pornire. Acțiunile de import sunt afișate și când nu există marcaje.

## macOS și Mac App Store

- Au fost adăugate ținte de compilare Mac App Store, suport de provizionare și drepturi ale aplicației, pachete universale, validare și documentație de lansare.
- Au fost adăugate descărcări, sesiuni și acces la fișiere în siguranță în mediul izolat, precum și gestionarea marcajelor cu domeniu de securitate limitat.
- Migrarea marcajelor Safari și diagnosticarea migrării au fost îmbunătățite.
- Au fost adăugate integrarea cu alegerea browserului implicit în macOS și o identitate de browser completă, compatibilă cu Chromium.
- Pachetele macOS au căutare în pagină, restaurare a filelor și comportament al widgeturilor mai robuste. S-a îmbunătățit acoperirea verificărilor pentru prima pornire.

## Îmbunătățiri în browser și media

- A fost adăugată pagina integrată `summer://error` pentru erori de navigare.
- Urmărirea sesiunilor media și comenzile media ale browserului au fost îmbunătățite la activarea filelor și la schimbarea navigării.
- Comenzile rapide de pe desktop create de magazin se păstrează după actualizare, iar pornirea lor funcționează mai bine.
- A fost adăugată o secțiune „Aplicații și widgeturi” de setări pentru aplicațiile instalate și widgeturile active.

## Remedieri

- A fost corectată detectarea actualizărilor care putea semnala o actualizare pentru versiunea deja instalată.
- A fost corectat contrastul pictogramei de completare automată a parolelor salvate.
- A fost corectat contrastul informațiilor despre aplicațiile Summer pe tema luminoasă. Acțiunile principale evidențiate au o culoare de prim-plan adaptată temei.
- Au fost corectate ordinea și afișarea profilurilor de completare automată în limbile scrise de la stânga la dreapta sau de la dreapta la stânga.
- Au fost remediate comenzile rapide de pe desktop, astfel încât instalările gestionate de magazin să deschidă în continuare destinația corectă după actualizare.

## Dezvoltare și lansare

- Au fost documentate contractele pentru setările și widgeturile aplicațiilor Summer și a fost extinsă schema manifestului aplicației.
- Au fost adăugate teste specifice pentru carduri, profiluri de completare automată, widgeturi, setările aplicațiilor, CaptainWord, comenzi media, integrare macOS, migrare Safari, politica actualizărilor și procesele de lansare.
- A fost corectată configurația verificării tipurilor pentru interfața de lansare, astfel încât toate verificările de calitate să poată rula dintr-o copie de lucru curată.
