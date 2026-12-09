# Summer Browser 1.15.0

Lansat pe 15 iulie 2026

Summer Browser 1.15.0 introduce o temă luminoasă completă, gestionare mai rapidă a marcajelor, informații mai bogate despre aplicații, suport PDF și permisiuni mai sigure pentru site-uri.

## Noutăți principale

- Alege tema întunecată, luminoasă sau cea a sistemului în browser, pagina de bun venit, setări, bara de titlu nativă și stratul translucid de navigare.
- Examinează dosarele cu marcaje din Chrome sau Safari înainte de import. Colecțiile mari au paginare mai rapidă și imagini care se încarcă la nevoie.
- Deschide linkuri PDF direct în Summer și folosește previzualizări ale filelor mai rapide și mai fiabile.
- Vezi informații mai detaliate despre aplicațiile Summer, inclusiv descrieri, permisiuni, linkuri, imagini și acțiuni disponibile.
- Controlează cererile WebAuthn înainte de deschiderea Securității Windows. Opțiunile de permisiuni sunt memorate pentru fiecare site.

## Alte îmbunătățiri

- A fost adăugat un indicator de încărcare a filelor. Animațiile cardurilor și ale navigării au devenit mai fluide.
- A fost adăugată căutarea în marcaje și a fost îmbunătățită editarea colecțiilor mari.
- A fost adăugat `window.summi`, un API pentru site-uri care respectă permisiunile pentru servicii între file și rutarea e-mailurilor.
- Au fost îmbunătățite traducerile în ebraică, introducerea, informațiile despre aplicații, pictogramele și comenzile rapide de pe desktop.
- Validarea automată a lansărilor a fost extinsă cu ESLint, teste de bază ale browserului, teste de actualizare a profilurilor și teste unitare țintite.

## Remedieri

- Pagina de bun venit integrată se încarcă din nou fiabil și are contrast mai bun în tema luminoasă.
- Au fost remediate marcajele importate cu adrese URL fără o schemă explicită.
- Pictogramele YouTube sunt păstrate după reîncărcare și după erori de navigare.
- Tastarea rămâne receptivă când indicatorul este peste sugestiile de navigare. Interogările vechi sunt șterse când se închide fila de sub indicator.
- Datele de autentificare salvate nu mai sunt eliminate doar pentru că există intrări duplicate.
- A fost remediat un separator care putea dispărea din setări și a fost îmbunătățită dimensionarea notificărilor.
- Comenzile native ale ferestrei și zona lor sigură sunt oglindite pentru dispunerile în ebraică și arabă.
- A fost corectată numerotarea actualizărilor Windows pentru versiunile ulterioare celei 1.14.0.
