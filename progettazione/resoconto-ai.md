# Resoconto del lavoro con l\'AI

## 25/11 — Completamento del Programma e integrazione del meteo

### 1\. Che cosa ho chiesto all\'AI

Ho chiesto aiuto per completare il sito Segnale\, in particolare per\:

- Controllare e migliorare il file `dati/SCHEMA.md`\.
- Organizzare correttamente i dati degli eventi e delle sedi nei file JSON\.
- Rendere dinamica la pagina `programma.html`\, caricando gli eventi e le sedi tramite `fetch`\.
- Integrare nella pagina `info.html` una sezione dedicata al meteo attuale di Torino\, utilizzando l\'API pubblica Open\-Meteo\.
- Sistemare il CSS per mantenere il riquadro del meteo allineato con il resto della pagina\.

### 2\. Che cosa ho utilizzato e modificato

Con l\'aiuto dell\'AI ho\:

- Controllato la struttura dello schema dei dati\, verificando le entità Evento e Sede\, i rispettivi campi\, le chiavi primarie e la relazione tramite `sede_id`\.
- Mantenuto i sei eventi e le tre sedi del festival\.
- Lavorato sulla pagina `info.html`\, aggiungendo una sezione intitolata \"Meteo a Torino adesso\"\.
- Inserito una richiesta JavaScript tramite `fetch` all\'API Open\-Meteo\.
- Predisposto la visualizzazione di temperatura\, velocità del vento e ora dell\'ultimo dato disponibile\.
- Aggiunto il collegamento alla fonte Open\-Meteo e l\'indicazione che i dati riguardano il meteo attuale\, non le date del festival\.
- Sistemato la struttura HTML per mantenere la sezione meteo all\'interno del contenitore principale della pagina\.
- Modificato il CSS per rendere il riquadro del meteo coerente con lo stile grafico del sito\.

### 3\. Che cosa ho modificato o scartato

Ho mantenuto lo stile originale del sito Segnale\, compresi colori\, font\, navigazione\, galleria fotografica e mappa\.

Ho sostituito la struttura precedente della sezione meteo con una versione più ordinata e ho corretto la posizione del riquadro\, che inizialmente risultava spostato rispetto al margine sinistro della pagina\.

### 4\. Come ho verificato il lavoro

Ho controllato il codice HTML e CSS insieme all\'AI\, verificando\:

- La posizione della sezione meteo all\'interno della pagina\.
- La presenza degli elementi necessari per mostrare i dati\.
- La corretta impostazione dell\'indirizzo dell\'API\.
- La gestione degli eventuali errori di caricamento\.
- La presenza dei collegamenti alla fonte dei dati meteo\.

Restano da verificare nel browser\, tramite Live Preview\, il caricamento effettivo dei dati\, il messaggio di errore in caso di mancata risposta dell\'API e la visualizzazione su telefono e computer\.

### 5\. Problemi incontrati e soluzioni

Il problema principale riguardava la posizione del riquadro del meteo\: compariva fuori dall\'allineamento del contenuto principale e non rispettava il margine sinistro della pagina\.

Con l\'aiuto dell\'AI abbiamo individuato la necessità di inserire la sezione meteo all\'interno del contenitore `.container` e di utilizzare le regole CSS coerenti con il resto del sito\.

Un altro aspetto affrontato è stato il controllo della struttura dei dati\, per assicurare che gli eventi potessero essere collegati alle rispettive sedi tramite il loro ID\.

### 6\. Risultato

Il lavoro ha permesso di organizzare meglio il codice del sito Segnale e di integrare una nuova funzionalità dinamica\, il meteo di Torino\, utilizzando un\'API pubblica\.

L\'obiettivo è mantenere il sito coerente con il progetto grafico originale\, rendendo allo stesso tempo i contenuti più facili da aggiornare e gestire\.







## 30\/11 — Migrazione dei dati su Google Fogli e integrazione delle notizie da Torino

### 1\. Che cosa ho chiesto all\'AI

Ho chiesto aiuto per collegare il sito Segnale a un foglio Google come sistema esterno di gestione dei dati, in particolare per:

- Capire come convertire e organizzare i dati locali in due file CSV separati \(`eventi.csv` e `sedi.csv`\) senza eliminare i file JSON di backup\.
- Pubblicare correttamente le schede del foglio Google sul web in formato CSV \(`output=csv`\)\.
- Integrare nella pagina `index.html` la sezione \"Notizie da Torino\" con relativo stile CSS e attivare l\'aggiornamento automatico orario del feed tramite Google Apps Script\.

### 2\. Che cosa ho utilizzato e modificato

Con l\'aiuto dell\'AI ho\:

- Preparato e importato nel foglio Google le schede `eventi` e `sedi`\, pubblicando ciascuna scheda singolarmente in formato CSV \(`output=csv`\)\.
- Integrato la libreria Papa Parse (da CDN) in programma.html per analizzare i flussi CSV  al posto dei precedenti file JSON locali.
- Aggiunto nella pagina `index.html` la sezione \"Notizie da Torino\" con caricamento dinamico via `fetch` e Papa Parse\, formattazione delle date in italiano \(`Intl.DateTimeFormat`\)\, link agli articoli originali \(`target="_blank" rel="noopener noreferrer"`\) e indicazione della fonte ANSA Piemonte\.
- Aggiornato `style.css` per uniformare le schede delle notizie allo stile del sito e corretto il selettore globale `* { box-sizing: border-box; }`\.
- Configurato uno script in Google Apps Script con attivatore temporale \(`attivaOgniOra`\) per aggiornare ogni ora il parametro `?v=` dell\'URL nella cella `A2` e forzare il ricaricamento del feed RSS\.



### 3\. Che cosa ho modificato o scartato

Ho mantenuto intatti i file dati/eventi.json e dati/sedi.json nella cartella del progetto come copia di backup, scollegandoli però dal caricamento attivo di programma.html. Ho scartato i primi collegamenti pubblicati in formato pagina web e i link provenienti da fogli separati, sostituendoli con i tre indirizzi CSV generati da un unico foglio Google. Ho inoltre filtrato eventuali celle di errore di Google Fogli in fase di lettura delle notizie per evitare che vengano mostrate in pagina.



### 4\. Come ho verificato il lavoro

Ho controllato ogni passaggio, verificando:

- L\'apertura diretta nel browser dei tre link CSV \(`eventi`\, `sedi` e `notizie`\) per accertarmi che restituissero testo separato da virgole e non codice HTML\.
- Il caricamento dei sei appuntamenti in `programma.html` tramite Live Server\, controllando immagini\, date in italiano e abbinamento corretto con le rispettive sedi\.
- La visualizzazione della sezione \"Notizie da Torino\" in `index.html` su Live Server \(con aggiornamento forzato per svuotare la cache\)\, verificando le cinque notizie\, i link esterni e i messaggi di stato\/errore\.



### 5. Problemi incontrati e soluzioni

Inizialmente avevo pubblicato una scheda come pagina web anziché come CSV e avevo creato link da documenti diversi; con l'aiuto dell'AI ho corretto l'esportazione selezionando il formato "Valori separati da virgola (.csv)" per ciascuna singola scheda sullo stesso foglio. Un secondo problema si è presentato nella sezione "Notizie da Torino" su Live Server, dove inizialmente compariva l'errore #VALUE! invece dei titoli delle notizie. Abbiamo verificato che l'errore proveniva da una copia temporanea in cache del CSV generata mentre il foglio stava ancora elaborando IMPORTFEED: una volta verificato il caricamento delle cinque notizie sul foglio e aggiornata forzatamente la pagina nel browser, i contenuti sono apparsi correttamente.



### 6. Risultato

Il sito Segnale ora utilizza Google Fogli come sistema esterno per gestire eventi\, sedi e notizie in tempo reale senza dover modificare il codice delle pagine HTML ad ogni aggiornamento\. L\'intero progetto mantiene intatta l\'identità visiva e l\'accessibilità originale\, aggiungendo contenuti dinamici aggiornati automaticamente anche sulla Home\.