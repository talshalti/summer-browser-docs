# Summer Browser 1.15.1

Pubblicato il 20 luglio 2026

Summer Browser 1.15.1 estende le app Summer con impostazioni e widget e aggiunge un sistema completo «In riproduzione». Il browser supporta la compilazione automatica di dati di pagamento e profili multilingue. Summer è pronto per la distribuzione tramite Mac App Store.

## Novità principali

- Aggiunto il widget «In riproduzione», che segue audio e video attivi tra le schede, mostra un’immagine o un’anteprima video in diretta e offre controlli di riproduzione, posizione, volume, cambio di sorgente e messa a fuoco.
- Aggiunti widget forniti dalle app, con esecuzione isolata, azioni mediate dall’host, dimensioni predefinite adattive, trascinamento, visualizzazione mobile, ancoraggio, distacco, conservazione dello stato e visibilità automatica.
- Aggiunte impostazioni dichiarative per le app Summer, con sezioni, campi condizionali, convalida, valori segreti, ripristino e configurazione integrata nelle informazioni dell’app.
- Aggiunta la compilazione automatica delle carte di pagamento salvate, con archiviazione locale sicura, gestione delle carte, rilevamento dei campi e interfaccia delle impostazioni.
- Aggiunti pacchetti per Mac App Store, autorizzazioni dell’app, supporto per l’esecuzione in ambiente isolato e strumenti di rilascio automatico.

## App Summer e widget

- Le app possono includere uno o più widget e renderli disponibili nelle impostazioni «App e widget».
- Aggiunto un SDK riutilizzabile per i widget, con contesto dell’app, azioni dell’host, trascinamento, aspetto in inattività e streaming dei fotogrammi dell’area di disegno.
- Aggiunti limiti di autorizzazione dei widget e verifica di HTML, script, stili, risorse e comandi host forniti dalle app.
- Aggiunti documentazione dei widget, copertura dello schema, esempi e test automatici su ciclo di vita, ancoraggio, isolamento e contenuti multimediali.
- Aggiunte impostazioni configurabili per CaptainWord e migrate le relative opzioni al contratto delle impostazioni delle app Summer.
- Le informazioni dell’app includono la scheda «Impostazioni». Descrizioni, metadati, indicatori di stato, azioni, anteprime e impostazioni integrate sono leggibili in tema chiaro.

## Compilazione automatica e importazione dal browser

- Aggiunti profili per le carte di pagamento, visualizzazione del circuito, modifica, eliminazione e compilazione automatica dei moduli delle carte di credito.
- Il rilevamento dei campi per nome, indirizzo, contatti e pagamento copre più strutture di moduli reali.
- Migliorata la compilazione automatica dei moduli in inglese, ebraico e arabo, con etichette tradotte, ordine dei campi di indirizzo e presentazione dei profili.
- Semplificata la gestione dei profili salvati, con avatar e riepiloghi più chiari, schermate senza dati e layout adattivi.
- Aggiunta l’importazione dei dati del browser nella procedura iniziale. Le azioni di importazione sono visibili se il browser non contiene segnalibri.

## macOS e Mac App Store

- Aggiunti target di compilazione per Mac App Store, supporto per provisioning e autorizzazioni, pacchetti universali, convalida e documentazione di rilascio.
- Aggiunti download, sessioni e accesso ai file sicuri nell’ambiente isolato, oltre alla gestione dei segnalibri con ambito di sicurezza.
- Migliorate la migrazione dei segnalibri Safari e la relativa diagnostica.
- Aggiunte l’integrazione con le impostazioni del browser predefinito di macOS e un’identità completa del browser compatibile con Chromium.
- Rafforzate la ricerca nella pagina, il ripristino delle schede, l’affidabilità dei widget e la copertura della procedura iniziale nelle versioni per macOS.

## Miglioramenti al browser e ai contenuti multimediali

- Aggiunta la pagina integrata `summer://error` per gli errori di navigazione.
- Migliorati il tracciamento delle sessioni multimediali e i comandi del browser quando si attivano schede o si passa a un’altra pagina.
- I collegamenti sul desktop creati dallo store sono conservati durante gli aggiornamenti dell’app, e il loro avvio è più affidabile.
- Aggiunta una sezione «App e widget» dedicata nelle impostazioni per app installate e widget attivi.

## Correzioni

- Corretto il rilevamento che poteva segnalare un aggiornamento per la versione già installata.
- Corretto il contrasto dell’icona di compilazione automatica delle password salvate.
- Corretto il contrasto delle informazioni delle app Summer nel tema chiaro. Il colore in primo piano delle azioni principali evidenziate segue il tema.
- Corretti l’ordine e la presentazione dei profili di compilazione automatica per lingue da sinistra a destra e da destra a sinistra.
- Corretti i collegamenti sul desktop in modo che le installazioni gestite dallo store continuino ad aprire la destinazione prevista dopo un aggiornamento.

## Sviluppo e rilascio

- Documentati i contratti per impostazioni e widget delle app Summer e ampliato lo schema del manifesto.
- Aggiunti test mirati per carte, profili di compilazione automatica, widget, impostazioni delle app, CaptainWord, comandi multimediali, integrazione macOS, migrazione Safari, criteri di aggiornamento e pubblicazione.
- Corretta la configurazione del controllo dei tipi nell’interfaccia di rilascio per eseguire tutti i controlli di qualità da una copia di lavoro pulita.
