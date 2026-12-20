MY FINANCE 2027 — RELEASE COMPLETA (LOCALE)

CONTENUTO
- index.html: applicazione responsive completa
- manifest.webmanifest + sw.js: PWA installabile e cache offline dopo pubblicazione HTTPS
- supabase_schema.sql: schema database e policy RLS per sincronizzazione privata
- CONFIGURAZIONE.txt: istruzioni

FUNZIONI INCLUSE
Dashboard, flussi mensili, patrimonio netto, conti/carte e saldi iniziali, movimenti confermati e previsti, trasferimenti tra conti, immobili e altri beni, canoni lordi, debiti e rate, budget mensili, ricorrenze, generazione di previsioni mensili, proiezione a 12 mesi, report, import CSV, export CSV, backup/ripristino JSON.

AVVIO
1. Estrai lo ZIP in una cartella.
2. Apri index.html con Chrome, Edge, Firefox o Safari per usare la versione locale.
3. Per installazione PWA/offline, pubblica i file su un hosting HTTPS e apri il sito sul telefono. Da Chrome/Edge usa "Installa app"; su iPhone Safari > Condividi > Aggiungi alla schermata Home.

DATI E SINCRONIZZAZIONE
Questa release è pienamente utilizzabile in locale e salva i dati nel browser (localStorage). PC e telefono NON sincronizzano automaticamente i dati in questa modalità.
È incluso lo schema SQL Supabase per predisporre un archivio cloud privato con Row Level Security. La sincronizzazione cloud non è ancora attivata nel frontend: richiede un progetto Supabase, credenziali pubbliche, autenticazione e una successiva integrazione/test. Non inserire mai service_role key nel browser.
Per trasferire i dati fra dispositivi prima dell'attivazione cloud: Dati > Backup completo > Esporta backup JSON; trasferisci il file e usa Ripristina JSON sull'altro dispositivo.

APERTURA 2027
- La data di apertura è 01/01/2027.
- Prima inserisci i conti con il saldo effettivo iniziale.
- Poi inserisci attività patrimoniali e debiti residui.
- I saldi iniziali non sono entrate; immobili e altri beni non sono entrate; il debito residuo riduce il patrimonio netto.
- I canoni indicati nella scheda Patrimonio sono un dato informativo. Per includerli nei flussi previsionali crea anche una ricorrenza di entrata (evita di duplicare l'incasso nel registro).
- I rimborsi di capitale riducono debito e liquidità; gli interessi sono costi. La release consente di registrare le voci ma non crea automaticamente un piano di ammortamento bancario.

IMPORT CSV
Intestazioni minime: data;tipo;importo
Facoltative: categoria;conto;descrizione
Tipo supportato: Entrata o Uscita. Date nel formato YYYY-MM-DD. Il programma cerca duplicati identici per data, tipo, importo, conto e descrizione. I trasferimenti si inseriscono manualmente.

ATTENZIONE
- La previsione a 12 mesi usa ricorrenze mensili e rate indicate e non sostituisce una pianificazione fiscale o consulenza finanziaria.
- Conserva backup periodici, specialmente prima di importazioni o ripristini.
- Non inserire credenziali bancarie, PIN o numeri completi di carte.
- I valori e i saldi sono tutti da inserire e verificare dall'utente.


SINCRONIZZAZIONE CLOUD - VERSIONE COLLEGATA
- L'app usa Supabase Auth per registrazione/accesso con email e password.
- I dati vengono conservati nella tabella finance_data, con Row Level Security per isolare ogni account.
- La chiave sb_publishable_ nel frontend è una chiave pubblica; non inserire mai secret key o service_role.
- In Supabase > Authentication > URL Configuration imposta come Site URL:
  https://galgieri79.github.io/my-finance-2027/
  Aggiungi lo stesso indirizzo anche tra i Redirect URLs.
- Per il primo accesso, crea l'account dall'app e conferma l'email se richiesto.
- La sincronizzazione automatica avviene dopo le modifiche e l'app controlla aggiornamenti cloud ogni 20 secondi.
- Se esistono dati locali e cloud, l'app chiede quale versione conservare: OK usa il cloud; Annulla carica i dati locali sul cloud.
- Mantieni sempre un backup JSON periodico. La sincronizzazione non sostituisce un backup.
