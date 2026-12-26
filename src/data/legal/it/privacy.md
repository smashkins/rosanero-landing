---
title: Informativa sulla privacy
description: Quali dati personali tratta l'app Rosanero, perché, e quali diritti hai.
eyebrow: Legale · Privacy
updated: 2026-12-26
placeholder: false
toc:
  - { id: sez-1, label: "1. Titolare del trattamento" }
  - { id: sez-2, label: "2. Uso senza account" }
  - { id: sez-3, label: "3. Quali dati trattiamo" }
  - { id: sez-4, label: "4. Finalità e base giuridica" }
  - { id: sez-5, label: "5. Da dove arrivano i dati" }
  - { id: sez-6, label: "6. A chi comunichiamo i dati" }
  - { id: sez-7, label: "7. Trasferimenti fuori dal SEE" }
  - { id: sez-8, label: "8. Conservazione" }
  - { id: sez-9, label: "9. Cancellare l'account" }
  - { id: sez-10, label: "10. I tuoi diritti" }
  - { id: sez-11, label: "11. Minori" }
  - { id: sez-12, label: "12. Modifiche" }
---

Rosanero è un'applicazione **non ufficiale** dedicata ai tifosi del Palermo F.C. Non è affiliata, sponsorizzata o approvata dal Palermo F.C. né da alcuna lega o federazione. Questa informativa spiega quali dati personali trattiamo quando usi l'app, perché, e quali diritti hai.

<h2 id="sez-1">1. Titolare del trattamento</h2>

Il titolare del trattamento è **Vincenzo Stira**, contattabile all'indirizzo email [support@rosanero.app](mailto:support@rosanero.app), a cui puoi rivolgere qualsiasi richiesta relativa ai tuoi dati.

Non è stato nominato un responsabile della protezione dei dati (DPO), non ricorrendone i presupposti di legge.

<h2 id="sez-2">2. Puoi usare Rosanero senza account</h2>

Partite, risultati, classifiche, i risultati del voto dei tifosi, la classifica dei tifosi e i video della Community sono consultabili **senza registrarsi**, e anche la bacheca dei suggerimenti funziona senza account. Se non crei un account non trattiamo alcun dato identificativo: restano solo i dati tecnici e diagnostici descritti al § 3.3, la registrazione per le notifiche push (§ 3.6), le informazioni tecniche necessarie a consegnarti i contenuti, se usi la bacheca ciò che ci invii lì (§ 3.4), se guardi i video della Community i dati che raccoglie YouTube (§ 3.7) e, quando l'app mostra stemmi e foto, i dati tecnici che riceve il server di immagini del nostro fornitore (§ 3.9).

<h2 id="sez-3">3. Quali dati trattiamo</h2>

### 3.1 Dati dell'account

Se crei un account, trattiamo:

- **nome** e **indirizzo email**, e lo stato di verifica dell'email;
- il **link all'immagine del profilo** che fornisce Google, se accedi con Google: conserviamo solo l'indirizzo, l'app non scarica né mostra l'immagine;
- la **password**, se scegli l'accesso con email e password: non viene mai conservata in chiaro, ma solo come hash crittografico;
- i **codici di verifica a 6 cifre** (OTP) inviati per email, conservati solo come hash per i 10 minuti in cui sono validi;
- gli **identificativi delle identità collegate** (Apple, solo su iPhone; Google; email e password) e i relativi token rilasciati dal provider.

Se accedi con **Sign in with Apple** e scegli "Nascondi la mia email", riceviamo un indirizzo di inoltro anonimo `@privaterelay.appleid.com` e non il tuo indirizzo reale.

### 3.2 Dati di sessione

Per tenerti connesso trattiamo un **token di sessione**, la sua scadenza, e — registrati dal server all'apertura della sessione — l'**indirizzo IP** e lo **user agent** del dispositivo. Sul tuo dispositivo il token è conservato così: su iPhone, nel **Portachiavi (Keychain)** di sistema; su Android, cifrato con una chiave custodita nell'**Android Keystore** ed escluso dai backup del dispositivo. L'app riceve inoltre un token di breve durata, tenuto solo in memoria, per accedere ai contenuti riservati.

### 3.3 Dati diagnostici e di utilizzo

Le versioni distribuite dell'app includono **Firebase Crashlytics** e **Firebase Analytics** di Google:

- su iPhone, le versioni dell'App Store e di TestFlight e le build di test distribuite con Firebase App Distribution;
- su Android, le versioni di Google Play e le build di test distribuite con Firebase App Distribution.

**Crashlytics** raccoglie le segnalazioni di crash (lo stack trace e lo stato dell'app al momento dell'errore), il modello del dispositivo, la versione del sistema, la versione dell'app e un identificativo dell'installazione.

**Analytics** raccoglie gli eventi di utilizzo automatici, per esempio le sessioni, la prima apertura e il tempo di utilizzo. L'app registra anche eventi propri, che descrivono come la usi: per esempio le schermate che apri e i comandi principali che tocchi. Questi eventi indicano solo la schermata, il comando o l'opzione scelta, mai dati personali, e l'app non collega Analytics al tuo account. Analytics registra anche se hai attivato *Novità dall'app* (§ 3.6), per inviare alcuni annunci a gruppi di utenti scelti in base a come usano l'app. Registra anche se i promemoria dei giochi (§ 3.8) sono attivi, o spenti perché non hai un account, e quale momento hai scelto, per capire come vengono usati. Analytics usa un identificativo dell'istanza dell'app generato dalla libreria; Google ricava dall'indirizzo IP una posizione approssimativa, a livello di paese o città.

Analytics è attivo dall'installazione. Puoi spegnerlo quando vuoi, su iPhone e su Android, in *Impostazioni → Privacy → Condividi statistiche d'uso*: da spento l'app non invia più nulla ad Analytics e l'identificativo salvato sul dispositivo viene azzerato, quindi se lo riaccendi riparte con uno nuovo, non collegato al precedente. Crashlytics non ha un interruttore: anche alle segnalazioni di crash puoi opporti scrivendoci.

Non raccogliamo l'identificativo pubblicitario: su Android è disattivato, su iPhone l'app non chiede il permesso di tracciamento. Non li usiamo per mostrarti pubblicità, nostra o di altri, e non li incrociamo con i dati del tuo account. Li usiamo anche per scegliere a chi inviare alcuni annunci di *Novità dall'app* (§ 3.6), cioè comunicazioni promozionali nostre sull'app, solo se hai lasciato attivo *Condividi statistiche d'uso* e attivato *Novità dall'app*: è l'uso che le schede sulla privacy dell'App Store chiamano «pubblicità o marketing dello sviluppatore». Le build di sviluppo interne non configurano Firebase e non inviano nulla.

### 3.4 Bacheca dei suggerimenti

In *Impostazioni → Suggerimenti e segnalazioni* puoi inviare suggerimenti e segnalazioni di bug e votare le richieste degli altri, con o senza account. Quando invii una richiesta, al servizio **FeedbackThread** arrivano: il tipo (suggerimento o segnalazione), il titolo e il testo che scrivi, la piattaforma, la versione dell'app e un identificativo. Se hai effettuato l'accesso, l'identificativo è quello del tuo account; altrimenti è un identificativo casuale, generato e conservato sul tuo dispositivo. Anche i tuoi voti sono registrati con lo stesso identificativo. Il tuo nome e la tua email non vengono inviati a FeedbackThread.

Le richieste sono moderate prima della pubblicazione: nessun altro le vede finché non le approviamo. Una richiesta approvata, con titolo e testo, diventa **pubblica** sulla bacheca dell'app, su iPhone e su Android, senza il tuo nome. Per questo non scrivere nel titolo o nel testo dati personali, tuoi o di altri.

**Risposte private.** Su una richiesta che hai inviato dall'app possiamo risponderti in privato, e tu puoi risponderci: la conversazione la leggiamo solo tu e noi, e non diventa mai pubblica. Per riconoscere il tuo dispositivo, FeedbackThread gli assegna un'identità anonima, un identificativo con la sua chiave di accesso conservati sul dispositivo, e conserva i messaggi della conversazione e il punto fino a cui li hai letti. Su iPhone, quando esci dall'account o lo elimini, l'app chiude quell'identità e ne crea una nuova: da quel dispositivo le conversazioni precedenti non sono più raggiungibili. Su Android l'identità è quella dell'installazione: resta la stessa se esci dall'account, entri con un altro o lo elimini, e le conversazioni restano raggiungibili da quel telefono finché non disinstalli l'app o ne cancelli i dati.

### 3.5 Iscrizione alla beta dal sito

Se ti iscrivi alla beta pubblica dalla pagina [Beta pubblica](/beta/) del sito, trattiamo l'**indirizzo email** che inserisci, la **piattaforma** che scegli (iPhone o Android), il **modello del telefono**, la lingua della pagina e il momento dell'iscrizione. Il modello ci serve a verificare che l'app si possa installare e a provarla su dispositivi diversi. Questi dati ci arrivano per email all'indirizzo support@rosanero.app, tramite **Resend**, e li usiamo solo per invitarti al test e per scriverti durante la beta: mai per newsletter o pubblicità. La beta è su invito: se la tua richiesta non viene accolta, la cancelliamo subito dopo averla valutata. Per invitarti inseriamo il tuo indirizzo email in **TestFlight** (Apple), per iPhone, che ti manda l'invito; per Android, nell'elenco dei tester del test chiuso di **Google Play** (Google), e il link per entrare nel test te lo mandiamo noi per email. Questi servizi ricevono il tuo indirizzo email. Per prevenire abusi il server usa anche l'**indirizzo IP** della richiesta, solo per il tempo necessario a limitare gli invii ripetuti.

### 3.6 Notifiche push

L'app può inviarti **notifiche push**, per esempio sulle partite. Scegli tu quali tipi ricevere. Per consegnarle usiamo il nostro servizio di notifiche, sul nostro server, e il servizio che porta le notifiche sul telefono: su iPhone **Apple Push Notification service** (APNs), di Apple; su Android **Firebase Cloud Messaging** (FCM), di Google. Le notifiche delle risposte private ai tuoi suggerimenti le invia invece FeedbackThread (vedi sotto).

A ogni apertura, anche se non hai ancora attivato le notifiche, l'app registra la sua installazione sul nostro server. Per ogni installazione conserviamo:

- un **identificativo dell'installazione**, casuale, creato dall'app e salvato sul dispositivo: se reinstalli l'app, ne crea uno nuovo;
- la **piattaforma** (iPhone o Android), il **token per le notifiche** che Apple (su iPhone) o Google (su Android, con FCM) assegna all'app su quel dispositivo, l'identificativo dell'app e, su iPhone, l'ambiente APNs a cui appartiene il token (di test o di produzione);
- la **squadra** di cui ricevi le notifiche;
- la **lingua** delle notifiche, tra quelle dell'app, ricavata da quella del dispositivo;
- la **versione dell'app** e lo **store da cui è stata installata** (App Store, TestFlight, Google Play o altro), per avvisarti quando ne esce una più recente;
- lo **stato del permesso** per le notifiche (per esempio concesso, negato o non ancora chiesto);
- le tue **preferenze**: quali tipi di notifiche vuoi ricevere, e per quali giochi e in quale momento vuoi i promemoria (§ 3.8);
- la **data e l'ora** dell'ultima registrazione, dell'ultimo cambio del permesso e dell'ultimo cambio delle scelte sui promemoria dei giochi;
- se hai effettuato l'accesso, il **collegamento al tuo account**. Quando esci dall'account o lo elimini, il collegamento viene rimosso e l'installazione resta anonima.

Per ogni notifica inviata registriamo anche l'esito della consegna (per esempio inviata, scaduta o rifiutata da Apple o da Google). Per prevenire abusi il server usa l'**indirizzo IP** della richiesta solo in memoria, per il tempo necessario a limitare le richieste ripetute.

Usiamo questi dati solo per le notifiche, e te le inviamo solo se hai concesso il permesso e hai lasciato attivo quel tipo. Fa eccezione il risultato del voto per il migliore in campo, che arriva a chi ha votato (§ 3.8). Apple, su iPhone, e Google, su Android, ricevono il token e il contenuto della notifica, non il tuo nome né la tua email. Su Android tutte le notifiche passano da Firebase Cloud Messaging; su iPhone solo alcuni annunci (vedi sotto).

Se hai attivato *Novità dall'app*, quando esce una nuova versione ti avvisiamo con una notifica e, se dopo 7 giorni l'app risulta ancora alla versione precedente, con un solo promemoria.

Le notifiche delle **risposte private** (§ 3.4) le invia **FeedbackThread**: su iPhone attraverso APNs, su Android attraverso Firebase Cloud Messaging. Se hai concesso il permesso e lasci attivo *Risposte ai tuoi suggerimenti* in *Impostazioni → Notifiche*, l'app comunica a FeedbackThread il token per le notifiche del telefono, collegato alla sua identità anonima; su Android lo fa solo dopo che hai aperto almeno una volta la bacheca dei suggerimenti. La notifica dice solo che è arrivata una risposta, mai il suo testo, che leggi nell'app. Se spegni quell'interruttore l'app chiede a FeedbackThread di cancellare il token; su iPhone lo chiede anche quando esci dall'account o lo elimini, mentre su Android il token resta collegato all'installazione (§ 3.4) e smette di funzionare se disinstalli l'app.

Su iPhone alcuni **annunci** di *Novità dall'app* possono invece arrivare da **Firebase Cloud Messaging** (FCM), il servizio di notifiche di Google, sempre attraverso APNs. Ci serve per scrivere a un gruppo di utenti scelto in base a come usano l'app (per esempio chi apre spesso le classifiche), con i dati di Analytics (§ 3.3). Solo mentre *Novità dall'app* è attivo, l'app registra l'iPhone presso FCM: Firebase riceve il token per le notifiche dell'iPhone e gli associa un proprio identificativo. Se spegni *Novità dall'app*, l'app chiede a Firebase di cancellare quella registrazione. Se spegni *Condividi statistiche d'uso*, non fai più parte dei gruppi a cui questi annunci sono destinati.

Anche su Android alcuni **annunci** possono arrivare dalla console di Firebase invece che dal nostro server, a un gruppo di utenti scelto allo stesso modo, con i dati di Analytics (§ 3.3). Firebase usa la registrazione presso FCM che l'app ha già per tutte le notifiche, senza altri dati. Come su iPhone, questi annunci arrivano solo se *Novità dall'app* è attivo nell'app: se lo spegni, o se spegni *Condividi statistiche d'uso*, non fai più parte dei gruppi a cui sono destinati. A differenza dell'iPhone, spegnendo *Novità dall'app* la registrazione presso FCM resta, perché serve alle altre notifiche. Il cambiamento non è immediato: per qualche giorno potresti ricevere ancora un annuncio.

Puoi spegnerle tutte nelle impostazioni del telefono (su iPhone *Impostazioni → Notifiche → Rosanero*, su Android *Impostazioni → App → Rosanero → Notifiche*), oppure per tipo nell'app, in *Impostazioni → Notifiche*. Da spente non ti inviamo nulla, ma l'app continua a registrare l'installazione con il nuovo stato, così le notifiche ripartono se le riattivi. Su Android le impostazioni del telefono elencano anche i singoli tipi: spegnerne uno lì nasconde le sue notifiche, ma per non riceverle affatto spegnilo nell'app.

### 3.7 I video della Community (YouTube)

Nella scheda *Community* trovi video pubblici di YouTube scelti tra i canali che seguiamo. Per questa sezione l'app usa i **servizi API di YouTube** (YouTube API Services), di Google. Per guardare i video non serve un account.

- **Cosa legge il nostro server.** Solo dati pubblici sui video dei canali che seguiamo: titolo, miniatura, durata, data di pubblicazione, nome e immagine del canale. Li conserviamo al massimo 30 giorni, poi li aggiorniamo da YouTube o li cancelliamo. Non ti chiediamo di accedere a YouTube, non accediamo al tuo account YouTube o Google e non riceviamo da YouTube alcun dato che ti riguardi.
- **Miniature e immagini dei canali.** L'app le scarica direttamente dai server di YouTube, che ricevono, come per qualsiasi immagine scaricata da internet, l'indirizzo IP e le informazioni tecniche della richiesta.
- **Il player è quello di YouTube.** I video si guardano solo nel player ufficiale di YouTube, che l'app apre al suo interno, in una vista web. Prima del primo video l'app ti chiede, una volta sola, di accettare i [Termini di servizio di YouTube](https://www.youtube.com/t/terms) e l'[Informativa sulla privacy di Google](https://policies.google.com/privacy): la tua scelta resta sul dispositivo e, finché non accetti, il player non viene caricato. Quando guardi un video, i dati li raccoglie e li tratta **Google, come titolare autonomo**, secondo la sua informativa: per esempio l'indirizzo IP, le informazioni sul dispositivo e su come usi il player.
- **Cookie e annunci di YouTube.** Il player può salvare e leggere **cookie e tecnologie simili** sul dispositivo, nello spazio che l'app riserva alle pagine web, dove restano finché non elimini l'app. Nel player YouTube può mostrare **contenuti e annunci pubblicitari** scelti da YouTube: non sono nostri. L'app non mostra pubblicità e non guadagna dai video. Per questo le schede sulla privacy dell'App Store indicano anche la «pubblicità di terzi» tra gli scopi di alcuni dati (dati pubblicitari, posizione approssimativa, identificativi, interazioni con l'app): sono quelli che YouTube può raccogliere nel player, non noi.
- **Cosa sappiamo noi.** Non riceviamo quali video guardi né per quanto tempo. Per farti riprendere un video da dove l'hai lasciato, anche dalla scheda *Continua a guardare*, l'app conserva **solo sul tuo dispositivo** il punto in cui hai interrotto ogni video (l'identificativo, il titolo, la miniatura e il canale del video, il secondo e le date) per **30 giorni al massimo**: non lascia mai il dispositivo, e puoi cancellarlo in *Impostazioni → Privacy → Cancella cronologia video*, oppure eliminando l'app. Un video guardato fino alla fine, o che non è più nella sezione, non viene più conservato. Con Analytics (§ 3.3), se non l'hai spento, l'app registra solo che hai aperto un video, con la sua categoria e il canale, e se l'hai aperto su YouTube, con il canale, o condiviso: mai il titolo, né quale video.
- **Fuori dall'app.** Se apri un video su YouTube passi all'app di YouTube o al browser, dove valgono le regole di YouTube.

### 3.8 Il voto dei tifosi e gli avvisi delle partite

Nella pagina di ogni partita del Palermo puoi votare il **pronostico**, il **migliore in campo** e il **peggiore in campo**, e giocare a *Indovina l'undici*. Per votare servono un account e il profilo da tifoso (§ 3.10): per ogni voto conserviamo l'**identificativo del tuo account**, la **partita**, il **tipo di voto**, la **tua scelta** (per *Indovina l'undici*, la formazione che hai scelto) e la **data**. Gli altri vedono solo i totali e le percentuali, mai chi ha votato cosa. I voti restano finché l'account esiste, per i numeri della stagione: se elimini l'account, i tuoi voti vengono cancellati e tolti dai totali.

Quando si chiude il voto per il migliore in campo, a chi ha votato inviamo una notifica con il risultato e il giocatore che aveva scelto, se ha concesso il permesso per le notifiche. Per non riceverla, spegni le notifiche di Rosanero nelle impostazioni del telefono.

Con *Avvisami* puoi chiedere di essere avvisato quando escono le formazioni o si apre il voto, per una partita o per tutte, anche da *Impostazioni → Notifiche*. Se chiedi l'avviso per il voto e non hai ancora votato, ti inviamo anche un promemoria prima che si chiuda; per non mandarlo a chi ha già votato usiamo il collegamento con l'account (§ 3.6). L'avviso è legato all'**installazione dell'app** (§ 3.6), non all'account. La scelta per una partita la cancelliamo circa due giorni dopo; quella per tutte resta finché la spegni.

Ci sono anche i **promemoria dei giochi** che non hai ancora fatto. Li regoli in *Impostazioni → Notifiche* o dalla tua pagina del tifoso: scegli per quali giochi li vuoi e, per quelli che chiudono prima della partita, in quale momento. Se accedi con un account sono già attivi, ma se usavi già l'app lo sono solo se avevi acceso gli avvisi del voto; puoi spegnerli quando vuoi. Anche queste scelte sono legate all'installazione dell'app, e usiamo il collegamento con l'account per non ricordarti un gioco che hai già fatto. Per ogni partita registriamo quali promemoria ti abbiamo inviato, quali no perché avevi già giocato, e se hai giocato dopo averli ricevuti: ci serve per non mandartene troppi e per capire se sono utili. Lo cancelliamo circa due giorni dopo la partita; restano solo conteggi complessivi, che non identificano nessuno.

Tra i promemoria dei giochi c'è anche quello del *Check-in* (§ 3.11), quando apre. Alla fine di ogni turno di cinque partite può arrivarti anche una notifica con il giocatore più votato dai tifosi e, se sei primo nella classifica del turno, con il tuo risultato (§ 3.10). È attiva dall'inizio, anche senza account, se hai concesso il permesso per le notifiche: la spegni con *Fine del turno*, in *Impostazioni → Notifiche*.

### 3.9 Stemmi e foto dei giocatori

Quando l'app mostra gli stemmi delle squadre o le foto dei giocatori, li scarica **direttamente dal server di immagini del nostro fornitore di dati sportivi**, API-Sports (`media.api-sports.io`). Come per qualsiasi immagine scaricata da internet, quel server riceve l'**indirizzo IP** e le informazioni tecniche della richiesta, per esempio il tipo di dispositivo e di sistema. Non gli inviamo altri dati che ti riguardino, e non serve un account. L'app conserva le immagini già scaricate sul dispositivo, per non scaricarle ogni volta.

### 3.10 Il profilo da tifoso

Con un account puoi entrare nel **gioco dei tifosi**: scegli un **nickname** e un **avatar**, accetti *Le regole della Curva* e confermi di avere almeno 14 anni. L'app te lo propone dopo l'accesso, dalla tua pagina del tifoso e prima di un voto (§ 3.8). Per ogni account conserviamo:

- il **nickname**, che scegli tu tra lettere, numeri, `_` e `.`. Un controllo automatico rifiuta quelli già presi, quelli riservati (per esempio i nomi dei club, delle leghe e dell'app) e quelli offensivi. Puoi cambiarlo una volta ogni 30 giorni: dopo un cambio teniamo da parte per 30 giorni il nickname precedente, perché nessun altro lo prenda;
- l'**avatar**: lo stile che scegli tra quelli che offriamo, il testo da cui è disegnato (il nickname che avevi quando l'hai scelto, che resta anche se poi cambi nickname) ed eventuali opzioni, come il colore di sfondo. Non carichi alcuna immagine: il disegno lo crea il nostro server, con la libreria open source DiceBear, senza servizi esterni;
- la **versione delle regole della Curva** che hai accettato e il momento in cui l'hai fatto;
- la **conferma di avere almeno 14 anni** e il momento in cui l'hai data (§ 11);
- la data di creazione del profilo e quella dell'ultimo cambio di nickname.

**Chi lo vede.** Il nickname e l'avatar sono **pubblici**: scegli un nickname che non dica chi sei, se non vuoi farti riconoscere. Li vede chiunque usi l'app, anche senza account, in questi punti:

- nella **classifica dei tifosi**, della stagione e del turno (cinque partite), con il tuo posto, i tuoi punti, le partite a cui hai giocato e i punti presi nelle ultime. Ci entra chi ha un nickname e almeno una partita conteggiata; chi arriva primo in un turno è indicato come Campione del turno;
- nella tua **tessera**, che si apre dalla classifica: aggiunge da quando sei nel gioco, quanti pronostici hai indovinato, quanti titolari indovini in media e a quali delle ultime partite hai fatto il check-in, da casa o allo stadio;
- sui **posti dello stadio**, se fai il check-in (§ 3.11).

Gli altri non vedono mai il tuo nome, la tua email né come hai votato. Queste pagine sono nell'app dalla versione 0.7.0, su iPhone e su Android, ma nella classifica c'è anche chi gioca da una versione precedente.

**Segnalare e bloccare.** Con un account puoi segnalare il nickname di un tifoso o bloccarlo. Di una **segnalazione** conserviamo chi l'ha inviata, il nickname segnalato, il motivo, il dettaglio che scrivi se vuoi, la data e la nostra decisione. La legge solo chi gestisce l'app, e il tifoso segnalato non viene a sapere chi l'ha segnalato. Se un nickname viola le regole della Curva possiamo sostituirlo con uno provvisorio o togliere il tifoso dalla classifica. Di un **blocco** conserviamo chi ha bloccato chi e quando: finché dura, nessuno dei due vede il nickname e l'avatar dell'altro. Puoi toglierlo quando vuoi, in *Tifosi bloccati*.

**Le tue partite.** La pagina del tifoso mostra anche i giochi delle partite in corso e quelli a cui hai partecipato nella stagione, con le tue scelte e il loro esito. Li ricaviamo dai voti che già conserviamo (§ 3.8), senza raccogliere altri dati.

**I tuoi punti.** Ogni gioco dà punti. Per ogni partita a cui giochi conserviamo, con l'identificativo del tuo account, i punti che hai preso in ciascun gioco, il massimo che potevi prendere, come li hai presi (per esempio quanti titolari hai indovinato) e la data. Li calcola il nostro server dai tuoi voti e da com'è andata la partita.

**La tessera da condividere.** Puoi condividere la tua tessera come immagine, con il nickname, l'avatar e i punti. L'app la crea sul telefono e la invia dove scegli tu: noi non la riceviamo, e dopo che l'hai condivisa non possiamo ritirarla.

Il profilo resta finché l'account esiste e viene cancellato con l'account (§ 9). Con Analytics (§ 3.3), se non l'hai spento, l'app registra solo che sei entrato nel gioco o hai rimandato, da quale schermata e con quale stile di avatar, quando cambi nickname o avatar, quando condividi la tessera e quando segnali o blocchi un tifoso, con il motivo che hai scelto per la segnalazione: mai il nickname, tuo o di altri, né i punti.

### 3.11 Il Check-in

Dalla versione 0.7.0 dell'app, su iPhone e su Android, per le partite ufficiali del Palermo puoi fare il **Check-in**: scegli un posto in uno stadio disegnato in 3D e dici se segui la partita da casa o allo stadio. È un gioco, e il posto è simbolico: non dice dove sei seduto davvero. Servono un account e il profilo da tifoso (§ 3.10).

**Cosa conserviamo.** Con l'identificativo del tuo account: la **partita**, il **posto** scelto, se l'hai fatto **da casa o allo stadio**, quando vuoi che si veda il tuo nickname, la **data e l'ora** e i **punti** che ti dà.

**La tua posizione resta sul telefono.** Solo se scegli *Allo stadio*, quando fai il check-in e a ogni cambio di posto, l'app chiede al telefono la **posizione precisa** per controllare che tu sia nella zona dello stadio. Il controllo lo fa l'app sul telefono: la posizione non viene salvata e non viene inviata, né a noi né ad altri. A noi arriva solo il risultato, cioè che eri nella zona dello stadio per quella partita. Se rifiuti il permesso puoi fare il check-in da casa, che non usa la posizione.

**Chi lo vede.** Lo stadio di ogni partita è **pubblico**: chiunque usi l'app, anche senza account, vede i posti occupati, il nickname e l'avatar di chi li occupa e se è da casa o allo stadio, **anche nelle partite passate**. Quindi, se fai il check-in allo stadio, gli altri possono sapere che eri lì. Puoi però scegliere di mostrare il nickname solo *Dopo la partita*: fino al fischio finale sul tuo posto si legge «Tifoso allo stadio», poi compare il nickname. La scelta si fa una volta sola per partita.

**Senza rete.** Se allo stadio manca la connessione, l'app tiene sul telefono il posto, la tua scelta e l'ora del check-in, e li invia da sola quando torna la rete, al massimo entro mezzogiorno del giorno dopo la partita.

**Il biglietto da condividere.** Dopo il check-in puoi condividere il tuo biglietto come immagine o come breve video. Non contiene il nickname, ma se eri allo stadio può dirlo. L'app lo crea sul telefono e lo invia dove scegli tu; se su iPhone lo salvi in Foto, l'app chiede solo il permesso di aggiungerlo, senza leggere le tue foto. Noi non lo riceviamo, e dopo che l'hai condiviso non possiamo ritirarlo.

Il check-in resta finché l'account esiste, perché tu abbia lo storico delle tue partite, e viene cancellato con l'account (§ 9). Se vuoi toglierne uno solo, scrivici a [support@rosanero.app](mailto:support@rosanero.app). Con Analytics (§ 3.3), se non l'hai spento, l'app registra che hai aperto lo stadio, fatto il check-in, cambiato posto o condiviso il biglietto, e se qualcosa l'ha impedito: mai se eri da casa o allo stadio, né il posto.

### 3.12 I dati che restano sul telefono

Per funzionare anche senza rete, l'app conserva sul telefono gli ultimi dati che ha letto: partite, risultati, classifiche, formazioni e le pagine della Community. Se hai un account, anche il tuo profilo da tifoso, i giochi a cui partecipi e le comunicazioni: questi li cancella quando esci dall'account. Non finiscono nei backup del telefono e non vengono inviati a nessuno; spariscono se elimini l'app.

<h2 id="sez-4">4. Perché trattiamo questi dati e su quale base giuridica</h2>

<div class="table-wrap">

| Finalità | Dati | Base giuridica (art. 6 GDPR) |
|---|---|---|
| Creare e gestire il tuo account, tenerti connesso | § 3.1, § 3.2 | Esecuzione del contratto — lett. b) |
| Verificare l'email e consentire il recupero della password | § 3.1 | Esecuzione del contratto — lett. b) |
| Sicurezza: prevenire abusi, accessi non autorizzati e limitare le richieste ripetute | § 3.2 | Legittimo interesse — lett. f) |
| Statistiche d'uso: capire quali schermate e funzioni si usano | § 3.3 (Analytics), § 3.7 | Legittimo interesse — lett. f) |
| Diagnosticare crash e malfunzionamenti | § 3.3 (Crashlytics) | Legittimo interesse — lett. f) |
| Gestire suggerimenti e segnalazioni, rispondere e pubblicare sulla bacheca quelli approvati | § 3.4 | Legittimo interesse — lett. f) |
| Invitarti alla beta e scriverti durante il test | § 3.5 | Consenso — lett. a) |
| Inviarti le notifiche push che hai attivato e i promemoria dei giochi | § 3.6, § 3.8 | Legittimo interesse — lett. f) |
| Raccogliere e mostrare il voto dei tifosi; inviarti gli avvisi *Avvisami* | § 3.8 | Esecuzione del contratto — lett. b) |
| Creare e gestire il tuo profilo da tifoso; contare i tuoi punti, mostrarti i giochi a cui partecipi e pubblicare la classifica dei tifosi | § 3.10 | Esecuzione del contratto — lett. b) |
| Gestire il Check-in e mostrare lo stadio di ogni partita | § 3.11 | Esecuzione del contratto — lett. b) |
| Ricevere le segnalazioni sui nickname, decidere e far rispettare i blocchi tra tifosi | § 3.10 | Legittimo interesse — lett. f) |
| Scegliere, in base all'uso dell'app, a chi inviare alcuni annunci | § 3.3, § 3.6 | Legittimo interesse — lett. f) |

</div>

Ai trattamenti basati sul legittimo interesse puoi opporti (§ 10): alle statistiche d'uso con l'interruttore *Condividi statistiche d'uso* o scrivendoci, alle segnalazioni di crash scrivendoci, alle notifiche spegnendole, alla scelta dei destinatari di alcuni annunci spegnendo *Condividi statistiche d'uso* o *Novità dall'app*.

Non trattiamo dati appartenenti alle categorie particolari dell'art. 9 GDPR e non prendiamo decisioni automatizzate che producano effetti giuridici nei tuoi confronti.

<h2 id="sez-5">5. Da dove arrivano i dati</h2>

Direttamente da te, oppure — quando scegli di accedere con Apple (su iPhone) o con Google — **dal provider**, che ci comunica un identificativo, l'indirizzo email associato e, se disponibili, il nome e (solo Google) il link all'immagine del profilo. Non riceviamo mai la tua password del provider.

<h2 id="sez-6">6. A chi comunichiamo i dati</h2>

Non vendiamo i tuoi dati e non li cediamo per finalità di marketing di terzi. Li trattano per nostro conto, come responsabili o titolari autonomi, i seguenti fornitori:

- **Apple** (su iPhone) e **Google**, come provider di identità, per l'accesso;
- **Resend**, per l'invio delle email di verifica e di recupero password e per inoltrarci le iscrizioni alla beta;
- **Apple (TestFlight)** e **Google (Google Play)**, quando ti invitiamo alla beta;
- **Google (Firebase)**, per diagnostica, analisi di utilizzo e l'invio di notifiche push con Firebase Cloud Messaging: su Android tutte, compresi alcuni annunci inviati dalla console di Firebase, su iPhone solo questi annunci;
- **Apple (Apple Push Notification service)**, per consegnare le notifiche push sull'iPhone;
- **FeedbackThread**, per la bacheca dei suggerimenti, le risposte private e le loro notifiche;
- **Google (YouTube)**, per i video della Community: il nostro server ne usa i servizi API per i dati pubblici dei video, mentre il player e le immagini arrivano direttamente da YouTube, che tratta come titolare autonomo i dati che raccoglie (§ 3.7);
- **API-Sports**, il nostro fornitore di dati sportivi, dal cui server l'app scarica stemmi e foto dei giocatori, che riceve l'indirizzo IP e le informazioni tecniche della richiesta (§ 3.9);
- il **fornitore di hosting** dell'infrastruttura su cui gira il servizio.

Gli altri utenti dell'app vedono le richieste che approviamo sulla bacheca (§ 3.4), il tuo nickname, il tuo avatar e i tuoi punti nella classifica dei tifosi (§ 3.10) e i posti dei tuoi check-in (§ 3.11).

Possiamo inoltre comunicare dati all'autorità giudiziaria o ad altre autorità competenti quando un obbligo di legge lo imponga.

<h2 id="sez-7">7. Trasferimenti fuori dallo Spazio economico europeo</h2>

Alcuni dei fornitori sopra elencati hanno sede negli Stati Uniti. Quando ciò comporta un trasferimento di dati fuori dal SEE, questo avviene sulla base delle **clausole contrattuali tipo** approvate dalla Commissione europea o di una **decisione di adeguatezza**, secondo quanto previsto dal capo V del GDPR.

<h2 id="sez-8">8. Per quanto tempo li conserviamo</h2>

- **Dati dell'account**: finché l'account esiste. Se lo elimini, i dati collegati vengono cancellati insieme a esso (vedi § 9). Restano solo nei backup notturni del database, conservati sullo stesso server: cancelliamo quelli più vecchi di 7 giorni, quindi entro 10 giorni non ne resta traccia. Fa eccezione l'identificativo dell'account, che teniamo un po' più a lungo (vedi *Voti e punti*).
- **Voti e punti** (§ 3.8, § 3.10): finché l'account esiste; se lo elimini, vengono cancellati con l'account. Teniamo solo l'identificativo dell'account eliminato, un codice senza nome né email, per non assegnargli di nuovo dei punti: lo cancelliamo al primo conteggio dei punti dopo 30 giorni.
- **Profilo da tifoso** (§ 3.10): finché l'account esiste; se lo elimini, viene cancellato con l'account e il tuo nickname torna subito disponibile. Dopo un cambio, il nickname precedente resta da parte per 30 giorni. Un nickname tolto perché violava le regole resta invece riservato, senza più alcun collegamento con l'account, perché nessuno lo riprenda.
- **Segnalazioni e blocchi** (§ 3.10): finché esistono sia l'account di chi li ha fatti sia quello di chi li ha ricevuti; se uno dei due viene eliminato, si cancellano subito. Un blocco finisce anche quando lo togli.
- **Check-in** (§ 3.11): finché l'account esiste; se lo elimini, vengono cancellati con l'account e i posti tornano liberi. La posizione non la conserviamo mai.
- **Avvisi *Avvisami*** (§ 3.8): per una partita, fino a circa due giorni dopo; per tutte le partite, finché li spegni o cancelliamo la registrazione dell'installazione (vedi *Notifiche push*).
- **Promemoria dei giochi** (§ 3.8): le tue scelte, finché cancelliamo la registrazione dell'installazione; quali promemoria ti abbiamo inviato per una partita, fino a circa due giorni dopo.
- **Sessioni**: fino alla scadenza o alla disconnessione.
- **Codici di verifica**: 10 minuti, il tempo della loro validità.
- **Dati diagnostici**: le segnalazioni di crash 90 giorni; gli eventi di utilizzo 2 mesi, dopo i quali restano solo report aggregati, che non identificano nessuno.
- **Notifiche push**: cancelliamo la registrazione di un'installazione dopo 90 giorni in cui l'app non si registra di nuovo, per esempio perché l'hai disinstallata, o prima, se Apple o Google ci segnalano che il token non è più valido; l'esito delle consegne, 30 giorni. Dai backup notturni del database spariscono entro 10 giorni, come i dati dell'account. La registrazione presso Firebase Cloud Messaging (§ 3.6) resta, su iPhone, finché non spegni *Novità dall'app*; su Android, finché l'app resta installata.
- **Bacheca dei suggerimenti**: le richieste approvate restano pubbliche finché la bacheca è attiva, anche dopo l'eliminazione dell'account, e le rimuoviamo se ce lo chiedi (vedi § 9); le altre richieste, per il tempo necessario a gestirle; le conversazioni private restano con la richiesta a cui si riferiscono; il token per le notifiche delle risposte, finché non spegni l'interruttore o, su iPhone, esci dall'account; su Android smette di funzionare se disinstalli l'app.
- **Video della Community**: i dati pubblici dei video e dei canali, sul nostro server, al massimo 30 giorni, poi li aggiorniamo o li cancelliamo; la tua scelta sul player di YouTube e i suoi cookie restano sul dispositivo finché non elimini l'app. I dati che raccoglie YouTube li conserva Google, secondo la sua informativa.
- **Email al supporto** (comprese le richieste di cancellazione): 12 mesi dall'ultimo messaggio.
- **Iscrizioni alla beta**: se la richiesta viene accolta, fino alla fine del programma di test, o prima se revochi il consenso o ci chiedi di cancellarle; se non viene accolta, la cancelliamo subito dopo averla valutata.

<h2 id="sez-9">9. Cancellare l'account</h2>

Puoi eliminare il tuo account **direttamente dall'app**, in *Impostazioni → Elimina account*. La cancellazione è immediata: rimuove il profilo, le identità collegate, le sessioni, i tuoi voti, i tuoi punti, il tuo profilo da tifoso con le segnalazioni e i blocchi (§ 3.10) e i tuoi check-in (§ 3.11), scollega dall'account le registrazioni per le notifiche push dei tuoi dispositivi, revoca l'autorizzazione concessa ad Apple se avevi effettuato l'accesso con Apple, e l'app ti disconnette, rimuovendo il token di sessione dal dispositivo. È un'operazione **irreversibile**.

Non vengono cancellati: le richieste approvate sulla bacheca, che rimuoviamo se ce lo chiedi, anche senza eliminare l'account; i dati di Firebase, che non sono collegati all'account; le registrazioni per le notifiche push, che restano anonime, così continui a ricevere le notifiche che hai attivato (§ 3.6); le email scambiate con il supporto; l'identificativo dell'account eliminato, per circa 30 giorni; un nickname che avevamo tolto perché violava le regole, senza collegamento con l'account; i backup del database, dove i dati restano al massimo 10 giorni. I tempi sono al § 8. Le istruzioni passo per passo, anche per chi non ha più l'app, sono nella pagina [Eliminazione account](/delete-account/).

<h2 id="sez-10">10. I tuoi diritti</h2>

Ai sensi degli artt. 15–22 del GDPR hai diritto di ottenere l'**accesso** ai tuoi dati, la loro **rettifica** o **cancellazione**, la **limitazione** del trattamento, la **portabilità**, e di **opporti** ai trattamenti fondati sul legittimo interesse. Puoi esercitarli scrivendo a [support@rosanero.app](mailto:support@rosanero.app); ti risponderemo entro un mese. Per opporti alle statistiche d'uso non serve scriverci: basta spegnere, in qualsiasi momento, *Impostazioni → Privacy → Condividi statistiche d'uso*. Per non ricevere più le notifiche push, spegnile nelle impostazioni del telefono o, per tipo, in *Impostazioni → Notifiche*. Se ti sei iscritto alla beta puoi anche **revocare il consenso** in qualsiasi momento, allo stesso indirizzo: la revoca non tocca il trattamento fatto prima.

Per i dati che raccoglie YouTube quando guardi un video (§ 3.7), rivolgiti a Google, come indicato nella sua [informativa](https://policies.google.com/privacy).

Hai inoltre diritto di proporre **reclamo al Garante per la protezione dei dati personali** ([www.garanteprivacy.it](https://www.garanteprivacy.it)) o all'autorità di controllo dello Stato in cui risiedi.

<h2 id="sez-11">11. Minori</h2>

L'app non è destinata a minori di 14 anni e non raccogliamo consapevolmente i loro dati. Per entrare nel gioco dei tifosi (§ 3.10) ti chiediamo di confermare di avere almeno 14 anni; non verifichiamo l'età in altro modo. Se ritieni che un minore ci abbia fornito dati personali, scrivici a [support@rosanero.app](mailto:support@rosanero.app) e provvederemo alla cancellazione.

<h2 id="sez-12">12. Modifiche a questa informativa</h2>

Possiamo aggiornare questa informativa; la data in cima indica sempre l'ultima versione. Se le modifiche saranno sostanziali te lo segnaleremo nell'app prima che diventino efficaci.
