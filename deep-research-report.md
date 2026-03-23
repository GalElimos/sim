# Dispensa didattica di Marketing  
Sistema informativo di marketing, ricerche qualitative e quantitative, focus group e progettazione del questionario

## Executive summary

Questa dispensa integra tre pilastri che, insieme, formano l’ossatura informativa di un corso universitario triennale di marketing: (i) il **Sistema Informativo di Marketing (SIM)** come infrastruttura organizzativa e tecnologica per alimentare le decisioni; (ii) le **ricerche qualitative**, con approfondimento operativo sui **focus group**; (iii) le **ricerche quantitative**, con attenzione alle **regole di costruzione del questionario**, alla **definizione delle variabili** e ai **set di risposta** (scelte di scala, etichette, ordine delle opzioni, gestione del “non so”).  

Dal punto di vista manageriale, la ricerca di marketing esiste perché riduce l’incertezza decisionale trasformando dati (interni ed esterni) in informazioni utilizzabili. Una definizione ampiamente adottata di **marketing research** la descrive come la funzione che collega consumatori, clienti e pubblico al marketer tramite informazioni usate per identificare opportunità e problemi, valutare azioni e monitorare performance. citeturn2search0

Il SIM viene presentato come un **sistema integrato** con quattro componenti classiche: **internal reporting / internal records**, **marketing intelligence**, **marketing research** e **marketing models / model bank** (o sistemi di supporto decisionale). citeturn7search6 In ottica didattica, la dispensa propone il SIM come “ponte” tra:  
- domande manageriali (scelte su targeting, pricing, comunicazione, canali),  
- metodi di raccolta (qualitativi/quantitativi),  
- e strumenti di analisi (statistiche descrittive, modelli, interpretazione qualitativa). citeturn7search6turn16search2  

Sul fronte **qualitativo**, il focus group viene trattato come tecnica che produce dati tramite **interazione di gruppo** su temi scelti dal ricercatore; la forza è la comparazione sociale e l’emersione di linguaggi, motivazioni e dinamiche di consenso/dissenso. citeturn9view1 La dispensa fornisce: criteri di quando usare/non usare i focus group; linee guida su reclutamento, composizione (tipicamente 5–10 partecipanti, spesso 6–8 preferiti), ruolo di moderatore e assistente, “questioning route” (apertura → introduzione → transizione → domande chiave → chiusura), note-taking e primi passi di analisi. citeturn10view0turn10view2  

Sul fronte **quantitativo**, l’attenzione è sulla qualità della misura e sul controllo degli errori lungo tutto il processo. Si usa come cornice la logica del **Total Survey Error (TSE)**: la qualità di una stima dipende non solo dall’errore di campionamento, ma anche da coverage, nonresponse, measurement e processing; la cornice è utile già in fase di progettazione per bilanciare costi ed errori. citeturn12view1  

La progettazione del questionario viene affrontata come “attività scientifica complessa”: richiede un **quadro concettuale**, la scrittura e sequenza delle domande, elementi visuali e implementazione tecnica (CAPI/CATI/CAWI), con test sistematico prima della raccolta. citeturn9view2 La dispensa include esempi di questionari (con sezioni e branching), matrici variabili (codebook), tabelle comparative e flowchart in Mermaid, oltre a indicazioni su validità e attendibilità (inclusa una lettura critica di α di Cronbach: utile ma spesso interpretato erroneamente come prova di unidimensionalità). citeturn22view1turn17view5  

**Materiale di partenza (slides caricate dall’utente):** [dispensa sim + questionari.pdf](sandbox:/mnt/data/dispensa%20sim%20%2B%20questionari.pdf)

## Indice

Stima complessiva: **~35–45 pagine equivalenti** (impaginazione A4, 11–12 pt, interlinea 1.3–1.5), includendo esempi, tabelle e diagrammi.

1. Sistema informativo di marketing  
   1.1 Razionale decisionale e riduzione dell’incertezza  
   1.2 Definizioni operative: SIM, ricerche di marketing, intelligence  
   1.3 Architettura del SIM: internal records, intelligence, research, modelli  
   1.4 Qualità del dato, governance, etica e privacy  
   1.5 Esempi applicativi e mini-caso didattico  
2. Metodo della ricerca di marketing  
   2.1 Dal problema decisionale al problema di ricerca  
   2.2 Processo in fasi e deliverable (brief, proposal, report)  
   2.3 Tipi di ricerca: esplorativa, descrittiva, causale; cross-sectional vs longitudinal  
   2.4 Dati secondari e primari; logica mixed-methods  
   2.5 Qualità: Total Survey Error e rischi tipici  
   2.6 Standard e codici professionali  
3. Ricerche qualitative con focus group  
   3.1 Obiettivi, output e criteri di qualità  
   3.2 Progettazione: segmentazione, campionamento teorico, numero gruppi  
   3.3 Reclutamento e screener  
   3.4 Moderazione: ruoli, dinamiche, question route, stimoli  
   3.5 Conduzione: setting, timing, registrazioni, online focus group  
   3.6 Analisi e reporting: dal transcript ai temi (evidence-based)  
   3.7 Esempi e caso didattico (moderator guide)  
4. Ricerche quantitative: survey e misurazione  
   4.1 Variabili e costrutti: definizione e operazionalizzazione  
   4.2 Scale di misura e implicazioni statistiche  
   4.3 Disegni di campionamento e modalità di somministrazione  
   4.4 Bias e controlli (acquiescenza, desiderabilità sociale, recall)  
5. Progettazione del questionario  
   5.1 Dalla “information needed” alla matrice delle variabili  
   5.2 Tipi di domande e casi d’uso  
   5.3 Wording: regole pratiche ed errori frequenti  
   5.4 Ordine, funnel, filtri e branching  
   5.5 Set di risposta: costruzione, etichette, ordine, “non so”  
   5.6 Attendibilità e validità: prove e criteri (α, fattori, MTMM)  
   5.7 Pretest e pilot: protocolli operativi (incl. cognitive interviewing)  
6. Appendici operative e strumenti  
   6.1 Tabelle comparative e checklist  
   6.2 Template focus group (screener, guide, report)  
   6.3 Template questionario + codebook + esempi compilati  
   6.4 Casi studio: reale (New Coke) e didattici  
7. Bibliografia essenziale e letture consigliate  

## Sistema informativo di marketing

### Razionale e definizione operativa

In un’impresa orientata al mercato, le decisioni di marketing non sono “di routine”: cambiano competitor, prezzi, preferenze, canali e vincoli normativi. Per questo serve un flusso informativo continuo e utilizzabile. Una formulazione classica descrive il **marketing information system** come sistema con quattro componenti principali: **internal reporting**, **marketing research**, **marketing intelligence** e **marketing models**; gli internal reports includono ordini, inventari e fatture, mentre la marketing research comprende studi ad hoc o continuativi. citeturn7search6  

Un SIM “ben disegnato” non è solo un data warehouse: è un insieme coordinato di **persone, procedure e strumenti** che trasformano dati grezzi in insight, distribuendoli a chi decide (product manager, trade marketing, pricing, sales, comunicazione). La sua qualità si misura in termini di **tempestività**, **accuratezza**, **pertinenza** e **capacità di attivare decisioni** (non solo di “produrre report”). citeturn7search6turn12view1  

### Componenti del SIM e flussi informativi

La tassonomia più didatticamente utile è la scomposizione in quattro “sottosistemi” (con etichette diverse in letteratura, ma logica comune): citeturn7search6  

1) **Internal records / internal reporting**  
Dati che nascono come sottoprodotto della gestione aziendale: vendite per SKU/canale, scontrini, resi, giacenze, CRM, reclami, conversioni e funnel digitali, marginalità, costi promo. Sono essenziali per decisioni di breve periodo (es. retail execution, pricing tattico). citeturn7search6  

2) **Marketing intelligence**  
Processi “always-on” per monitorare ambiente esterno: mosse competitor, tendenze di categoria, prezzi e promo, distributori, normative, segnali social. È diversa dalla ricerca: meno strutturata, più rapida, più orientata al “segnale”. citeturn7search6turn11view2  

3) **Marketing research**  
Studi progettati per rispondere a domande specifiche (concept test, brand tracking, customer satisfaction, market segmentation). Il suo valore è la tracciabilità del disegno e la possibilità di stimare errori e limiti. citeturn2search0turn12view1  

4) **Marketing models / decision support**  
Insieme di modelli (statistici o manageriali) che trasformano dati in previsioni/scenari: elasticità al prezzo, marketing mix modeling, churn models, modelli di scelta, simulazioni. La letteratura su sistemi di supporto decisionale di marketing evidenzia la centralità di banche dati e banche modelli come componenti chiave di sistemi informativi orientati alla decisione. citeturn7search9turn7search19  

```mermaid
flowchart LR
A[Ambiente esterno: competitor, trend, norme] --> B[Marketing Intelligence]
C[Ambiente interno: vendite, CRM, margini, assistenza] --> D[Internal Records]
B --> E[Data & Insight Hub del SIM]
D --> E
F[Ricerche di marketing: qual/quant] --> E
E --> G[Modelli e strumenti: forecasting, segmentazione, pricing]
G --> H[Decisioni di marketing: STP, mix, budget, canali]
H --> I[Azioni sul mercato]
I --> A
I --> C
```

Il diagramma sintetizza il principio: **il SIM è un ciclo** (dati → insight → decisioni → azioni → nuovi dati), non un processo lineare “una volta all’anno”. citeturn7search6turn16search2  

### Vantaggi, limiti e rischi del SIM

**Vantaggi principali**  
Un SIM efficace consente: diagnosi prestazioni (KPI), identificazione rapida anomalie (es. calo conversioni), sperimentazione controllata (es. test A/B), e migliore coordinamento tra funzioni (marketing–sales–customer care). Il valore emerge soprattutto quando i dati sono tradotti in “domande decisionali” e non in dashboard generiche. citeturn12view1turn16search2  

**Limiti e rischi tipici**  
- **Data overload**: molte metriche, pochi insight; rischio di “reporting theatre”. La cornice del TSE ricorda che più dati non significa automaticamente più qualità: errori e bias possono crescere. citeturn12view1  
- **Bias da disponibilità**: si decide su ciò che è misurabile internamente, ignorando driver non tracciati (brand meaning, motivazioni). Questo è un motivo classico di integrazione tra dati interni e qualitativo. citeturn9view1  
- **Frammentazione**: unità e definizioni incoerenti (es. “cliente attivo” diverso tra CRM e BI). La progettazione del questionario in statistiche ufficiali insiste sulla necessità di definizioni e concetti chiari per garantire validità e affidabilità della misura: è un principio estendibile anche alle metriche interne aziendali. citeturn9view2  

### Mini-caso didattico: “Dashboard che non risponde alla domanda”

Scenario (didattico): una catena di ristorazione vede calare la frequentazione. Il SIM mostra vendite in calo e scontrino medio stabile, ma non spiega il “perché”. Un approccio corretto è:  
1) internal records per individuare **dove** e **quando** cala;  
2) intelligence per verificare promo competitor;  
3) focus group per far emergere percezioni di valore, esperienza e barriere;  
4) survey per quantificare driver e segmentare.  
Questa sequenza rispecchia l’idea che il processo di ricerca parte dalla definizione del problema e procede verso disegni più strutturati. citeturn16search2turn9view1  

## Metodo della ricerca di marketing

### Dal problema decisionale al problema di ricerca

La ricerca di marketing deve partire dal **problema decisionale** (“cosa dobbiamo decidere?”) e tradurlo in **problema di ricerca** (“quali informazioni servono e come ottenerle?”). Un modello in 6 fasi molto diffuso nella didattica del marketing research prevede: problem definition; development of an approach; research design; data collection; data preparation & analysis; report/presentation. citeturn16search2turn16search17  

Questa traduzione è cruciale perché molte ricerche falliscono non per “cattiva statistica”, ma per “domanda sbagliata”: si misura ciò che è comodo invece di ciò che serve per decidere. La progettazione del questionario, nella prospettiva dei manuali metodologici, richiede esplicitamente un **conceptual framework** prima della scrittura delle domande. citeturn9view2  

### Processo e deliverable tipici

Un progetto completo produce deliverable diversi:  
- **Brief / research question**: obiettivi, decisioni attese, ipotesi, vincoli.  
- **Research proposal**: disegno, campione, strumenti, calendario, costi (funziona come “contratto”). citeturn16search14  
- **Strumenti**: guide qualitative, questionario (con versioning e pretest). citeturn11view0turn9view2  
- **Report**: risultati, limiti, raccomandazioni utilizzabili (con caveat). citeturn11view2  

### Tipi di ricerca: esplorativa, descrittiva, causale

Una classificazione standard distingue: citeturn16search5turn16search15  
- **Esplorativa**: quando si conosce poco del fenomeno; obiettivo = generare ipotesi, chiarire linguaggi, scoprire driver. Tipiche tecniche: focus group, interviste, analisi desk. citeturn9view1turn16search8  
- **Descrittiva**: descrivere caratteristiche di popolazioni o mercati (quote, awareness, soddisfazione, profili). Tipiche tecniche: survey, panel, osservazioni strutturate. citeturn16search8  
- **Causale**: stimare relazioni causa-effetto (es. impatto di un prezzo o di un messaggio) tramite esperimenti o quasi-esperimenti. citeturn16search5  

Spesso un progetto reale combina più tipi: esplorativo → descrittivo → (eventuale) causale, in funzione del problema e della maturità informativa. citeturn16search5turn16search2  

### Dati secondari, dati primari e logica mixed-methods

Il metodo **mixed** (qualitativo + quantitativo) non è “doppio lavoro”, ma un modo per integrare:  
- esplorazione e linguaggio (qual),  
- stima e generalizzazione (quant).  

La letteratura sui disegni mixed-methods sottolinea che la qualità dipende anche da **come** si integrano dati e tempi (sequenziale o parallelo). citeturn5search7turn5search11  

```mermaid
flowchart TD
A[Problema decisionale] --> B[Problema di ricerca]
B --> C[Scelta: dati secondari?]
C -->|sì| D[Desk research + insight preliminari]
C -->|no / insufficiente| E[Disegno primario]
D --> E
E --> F{Esplorare o misurare?}
F -->|Esplorare| G[Qualitativo: focus group / interviste]
F -->|Misurare| H[Quantitativo: survey / esperimenti]
G --> I[Ipotesi + linguaggio + variabili]
I --> H
H --> L[Analisi + reporting]
L --> M[Decisione e azione]
```

La sequenza “qual → quant” è particolarmente utile per costruire un questionario che usi parole comprensibili e variabili realmente rilevanti per i rispondenti. citeturn9view2turn9view1  

### Qualità della ricerca: Total Survey Error

La cornice **Total Survey Error** definisce la qualità della stima come funzione di molte componenti. È utile soprattutto *prima* della raccolta per bilanciare costi e rischi, e per ricordare che “campione grande” non elimina bias di copertura, nonresponse e measurement. citeturn12view1  

Una lettura pratica per studenti: ogni scelta di design (frame, modalità CAWI/CATI, lunghezza questionario, wording) sposta il trade-off tra errori e costi.

### Standard e codici professionali (etica e qualità)

Per un corso di marketing è importante distinguere: **ricerca** vs attività “non ricerca” (vendita, propaganda). Gli standard professionali insistono su trasparenza, tutela dei partecipanti e divieto di usare la ricerca come “copertura” per finalità commerciali dirette. citeturn1search4turn1search8turn2search2  

Riferimenti chiave:  
- entity["organization","AAPOR","survey research assoc, us"]: codice etico e best practices per survey (principi, responsabilità, trasparenza). citeturn1search4turn1search8  
- entity["organization","ESOMAR","market research assoc, nl"] e entity["organization","International Chamber of Commerce","business org, paris"]: ICC/ESOMAR Code e note applicative (autodisciplina internazionale). citeturn1search9turn1search1  
- entity["organization","ASSIRM","market research assoc, italy"]: codice etico e “codice delle ricerche” per il contesto italiano. citeturn2search2turn2search10  
- entity["organization","ISO","international standards org"]: la norma ISO 20252:2019 stabilisce termini/definizioni e requisiti di servizio per chi conduce ricerche di mercato/opinione/sociali. citeturn2search1turn2search17  

## Ricerche qualitative con focus group

### Che cosa produce il qualitativo

Le ricerche qualitative non mirano a stimare percentuali nel mercato, ma a costruire:  
- comprensione del significato (brand meaning),  
- mappe di driver e barriere,  
- linguaggio e categorie mentali del consumatore,  
- ipotesi verificabili quantitativamente.  

Questo è particolarmente utile quando il problema è “poco definito” o quando bisogna capire il *perché* dietro comportamenti osservati nel SIM. citeturn9view1turn16search8  

### Focus group: definizione, quando usarli e quando evitarli

Secondo entity["people","David L. Morgan","qualitative methodologist"], la specificità dei focus group è che i dati emergono dall’interazione: i partecipanti confrontano esperienze e motivazioni, producendo insight che un’intervista individuale può far emergere con più fatica (o diversamente). citeturn9view1  

**Quando sono indicati (tipicamente)**  
- esplorare reazioni a concept, packaging, comunicazione;  
- capire linguaggio e frame interpretativi (come le persone parlano di un attributo);  
- mappare driver di scelta e barriere;  
- generare item e variabili per un successivo questionario. citeturn9view2turn9view1  

**Quando sono rischiosi o sconsigliati**  
- temi fortemente sensibili con rischio elevato di desiderabilità sociale;  
- fenomeni dove la dinamica di gruppo può generare conformismo/polarizzazione;  
- bisogni di stima quantitativa (quote, prevalenze, market size). citeturn9view1turn12view1  

La letteratura segnala che l’influenza del moderatore è una criticità percepita; inoltre il gruppo può spingere verso conformità o polarizzazione. Questi non sono “difetti assoluti”, ma condizioni da gestire nel disegno e nell’interpretazione. citeturn9view1  

image_group{"layout":"carousel","aspect_ratio":"16:9","query":["focus group room moderator participants discussion","one-way mirror focus group facility","qualitative research focus group note taking assistant moderator"],"num_per_query":1}

### Progettazione: segmentazione, numerosità, logica di campionamento

Nei focus group non si “campiona per rappresentatività statistica”, ma per **pertinenza** rispetto agli obiettivi (campionamento teorico/di criteri). Il disegno più comune prevede gruppi relativamente omogenei per facilitare la conversazione (ad es. “giovani heavy user” separati da “non user”). citeturn10view0turn9view1  

Indicazioni operative ricorrenti:  
- **Dimensione gruppo**: tipicamente 5–10 persone, spesso 6–8 preferite. citeturn10view0  
- **Ripetizione**: “repeated groups” (più gruppi per segmento) per saturare temi e confrontare pattern. citeturn10view0  
- **Numero di gruppi**: dipende dall’eterogeneità attesa. In didattica si usa spesso: minimo 2 gruppi per segmento critico per verificare se un insight è “casuale” o ricorrente.

### Reclutamento e screener: linee guida operative

**Obiettivo dello screener**: selezionare persone “giuste” e garantire che i gruppi siano comparabili.  

Struttura tipica:  
1) filtri di eleggibilità (età, area, uso categoria, ruolo decisionale);  
2) quota/segmento (es. heavy vs light users);  
3) esclusioni (lavoro in marketing/ricerca, competitor, influencer “professionali”);  
4) disponibilità, consenso informato, privacy.

Prassi: la ricerca professionale separa reclutamento e moderazione; chi modera non dovrebbe “spingere” in recruiting. (Principio coerente con codici etici: evitare conflitti di interesse e tutelare partecipanti). citeturn1search9turn2search10  

### Moderazione: ruoli, competenze, gestione delle dinamiche

Nel framework di entity["people","Richard A. Krueger","focus group methodologist"], un focus group efficace dipende da un moderatore capace di esercitare “mild unobtrusive control”, creare ambiente permissivo e seguire domande pre-determinate; è utile anche un assistant moderator per logistica e note-taking. citeturn10view2  

Competenze operative (con esempi di “cosa fare”):  
- **Introduzione standard**: benvenuto, overview, regole, prima domanda. citeturn10view2  
- **Uso di pause e probe**: attese, richieste di esempi, chiarimenti (“mi fai un esempio?”). citeturn10view2  
- **Gestione partecipanti dominanti/timidi**: tecniche di turn-taking, richiamo gentile, domande a giro (“round robin”). citeturn10view2  
- **Reazioni del moderatore**: evitare rinforzi valutativi (“ottimo!”) che distorcono; controllare non-verbale. citeturn10view2  

### Question route e guide: dal generale allo specifico

Krueger propone una sequenza in “tipi di domande” che è estremamente didattica: Opening → Introductory → Transition → Key → Ending. citeturn10view2  
Questa logica è coerente con la regola “funnel” anche nei questionari: partire da facile e generale, poi andare al specifico e al sensibile. citeturn11view0  

Esempi di domande generiche per consumer goods (riutilizzabili e adattabili) includono: uso del prodotto, esperienze positive/negative, influenze sulla scelta, driver di acquisto, cambi di marca. citeturn10view0  

### Setting e conduzione: logistica essenziale

Elementi standard: ambiente confortevole, seduta in cerchio, registrazione audio/video. citeturn10view0  

Procedure consigliate:  
- test attrezzatura e consenso registrazione;  
- gestione tempi (di solito 60–120 minuti, variabile per scopo);  
- debrief immediato con assistant (note su intensità, consenso, non detti). Indicazioni su intensità e frequenza dei temi sono riportate come criteri utili nell’analisi. citeturn10view2  

### Analisi e reporting: dal transcript ai temi

La qualità dell’analisi qualitativa dipende da procedure verificabili: trascrizione, codifica, ricerca di pattern e contro-esempi, tracciabilità delle citazioni usate nel report. Krueger raccomanda stile narrativo o per temi, con uso selettivo di citazioni e condivisione per verifica interna prima della finalizzazione. citeturn10view2  

Approccio operativo (per studenti):  
1) **Trascrivi** (o sintetizza con note + timecode).  
2) **Codifica iniziale** (liste driver/barriere/linguaggio).  
3) **Aggrega in temi** (2–6 temi principali).  
4) **Valuta robustezza**: frequenza, intensità, specificità, coerenza interna e differenze tra gruppi. citeturn10view2  
5) **Produci implicazioni**: cosa cambia nel marketing mix? quali variabili portare in survey? citeturn9view2  

```mermaid
flowchart TD
A[Obiettivi + segmenti] --> B[Recruiting + screener]
B --> C[Moderator guide + stimoli]
C --> D[Conduzione focus group]
D --> E[Debrief immediato]
E --> F[Trascrizione / note strutturate]
F --> G[Codifica e temi]
G --> H[Insight + implicazioni]
H --> I[Input per survey / decisioni]
```

La connessione “output qualitativo → variabili quantitative” è una delle funzioni più importanti dei focus group nella ricerca di marketing applicata. citeturn9view2turn9view1  

## Ricerche quantitative: survey e misurazione

### Perché il quantitativo è diverso

La ricerca quantitativa mira a **misurare**: prevalenze, differenze tra segmenti, associazioni tra variabili e (in certi casi) effetti causali. A differenza del qualitativo, richiede:  
- procedure standardizzate,  
- attenzione alle scale di misura e all’errore di misurazione,  
- campionamento e modalità coerenti con l’inferenza desiderata. citeturn12view1turn11view0  

### Variabili e costrutti: definizioni di base (marketing)

- **Variabile**: proprietà osservabile/misurabile (es. frequenza d’acquisto, rating soddisfazione).  
- **Costrutto latente**: concetto non osservabile direttamente (es. brand trust, perceived value), misurato tramite più item. La progettazione di strumenti richiede distinguere concetti, definizioni e modalità di misura. citeturn9view2turn17view5  

Classificazioni operative utili in marketing:  
- **Dipendenti (outcome)**: es. intenzione d’acquisto, NPS, scelta marca. citeturn8search11  
- **Indipendenti (driver)**: es. percezione prezzo, qualità, value for money.  
- **Moderatrici**: es. involvement, expertise, budget.  
- **Mediatrici**: es. atteggiamento che media tra percezioni e intenzione (logica di entity["people","Icek Ajzen","social psychologist"]). citeturn8search12turn8search4  

### Scale di misura (Stevens) e implicazioni statistiche

entity["people","Stanley Smith Stevens","psychologist harvard"] propone una classificazione delle scale (nominale, ordinale, intervalli, rapporti) collegata alle trasformazioni ammissibili e alle statistiche appropriate. Nel suo articolo sono presentate definizioni e una tabella che associa scale a operazioni empiriche e statistiche ammissibili. citeturn20view0turn20view1  

Esempio di lettura rapida:  
- **Nominale**: categorie senza ordine (marca usata).  
- **Ordinale**: ordine ma non distanza nota (ranking preferenze).  
- **Intervalli**: differenze interpretabili, zero arbitrario (molti rating trattati come intervalli per praticità, ma con caveat). citeturn20view1  
- **Rapporti**: zero assoluto e rapporti interpretabili (spesa €, quantità). citeturn20view1  

### Errori e bias: Total Survey Error come checklist

Il TSE ricorda che una stima può essere distorta da:  
- **errori di non osservazione** (coverage, nonresponse),  
- **errori di osservazione** (measurement: domande, memoria, desiderabilità sociale),  
- **processing error** (codifica, imputazioni, pulizia). citeturn12view1  

Per studenti: quando si valuta una survey, non basta chiedere “quanti rispondenti?”; serve chiedere anche “chi è rimasto fuori?”, “come erano formulate le domande?”, “qual era la modalità (orale/visiva)?” citeturn11view0turn12view1  

### Modalità di somministrazione e implicazioni pratiche

Il design deve considerare: CAWI (online), CATI (telefono), CAPI (face-to-face). Nelle statistiche ufficiali si sottolinea che la modalità impatta la complessità di skip pattern e il burden del rispondente; inoltre l’integrazione tecnologica è parte della progettazione. citeturn9view2  

## Progettazione del questionario

### Principio guida: dal quadro concettuale alla matrice delle variabili

Il questionario non è un elenco di domande: è una **operazionalizzazione** di concetti. Un riferimento metodologico istituzionale (handbook) afferma che il processo include: sviluppo di un quadro concettuale, scrittura/sequence, visual design e implementazione tecnica; inoltre richiede equivalenza nelle traduzioni e armonizzazione di variabili socio-demografiche in contesti comparativi. citeturn9view2  

Una pratica consigliata: costruire prima una **matrice delle variabili** (anche detta “data plan” o “codebook preliminare”), poi scrivere le domande.

**Matrice variabili minima (template concettuale)**  
- Costrutto/variabile  
- Definizione operativa  
- Tipo scala (Stevens)  
- Item (domanda)  
- Set di risposta (categorie/scala)  
- Codifica (numerica)  
- Note (skip, filtri, missing)  

Questo è coerente con l’indicazione che una lista di variabili e valori deve permettere: implementazione del questionario, comprensione da parte dei rispondenti e analisi da parte degli utenti/ricercatori. citeturn9view2  

### Tipi di domande: panoramica applicata al marketing

entity["people","Jon A. Krosnick","survey methodologist"] e entity["people","Stanley Presser","survey methodologist"] evidenziano che una distinzione iniziale cruciale è **open vs closed**, rilevante per categorie nominali, quantità numeriche e conoscenza fattuale; dedicano inoltre attenzione a rating scales e bias (acquiescenza, ordine opzioni, “don’t know”), oltre a question order e testing. citeturn11view0  

Di seguito una tassonomia operativa (con criteri d’uso):

**Domande aperte**  
- Pro: scoprire linguaggio, categorie emergenti; utili in fasi esplorative.  
- Contro: costi di codifica, maggiore burden, più missing. citeturn11view0turn12view1  

**Domande chiuse dicotomiche** (Sì/No)  
- Pro: semplici, rapide, analisi immediata.  
- Contro: perdono sfumature; rischio di forzare. citeturn11view0  

**Domande chiuse multiple**  
- Pro: misurano intensità o frequenza; supportano segmentazioni.  
- Contro: attenzione a esaustività e mutua esclusione. citeturn11view0  

**Domande filtro + branching**  
- Funzione: evitare domande non applicabili; ridurre burden; migliorare qualità. citeturn11view0turn9view2  

**Domande di ranking / preferenza**  
- Pro: forzano trade-off (utile in posizionamento).  
- Contro: aumentano carico cognitivo; limitare la lunghezza della lista (soprattutto in CAWI). citeturn11view0turn12view1  

**Constant-sum (allocazione 100 punti)**  
- Pro: misura importanza relativa; utile in priorità attributi.  
- Contro: più complessa; richiede interfaccia chiara e pretest. citeturn9view2turn11view0  

**Scale semantiche differenziali**  
entity["people","Charles E. Osgood","psycholinguist"], con entity["people","George J. Suci","researcher"] e entity["people","Percy H. Tannenbaum","communication scholar"], sviluppa la misurazione del significato e l’uso di dimensioni valutative; nel testo è esplicitata una codifica tipica su intervalli da -3 a +3 su una dimensione valutativa. citeturn23view0  
- Pro: misura immagine/posizionamento su attributi bipolari (moderno–tradizionale).  
- Contro: scelta aggettivi critica; rischio incomprensione (pretest fondamentale). citeturn23view0turn9view2  

### Wording: regole pratiche (e perché funzionano)

La “conventional wisdom” sintetizzata da Krosnick & Presser include regole ad altissimo rendimento didattico: usare parole semplici, evitare ambiguità, essere specifici e concreti, rendere opzioni esaustive e mutuamente esclusive, evitare domande orientate, evitare double-barreled, evitare negazioni. citeturn11view0  

Interpretazione “marketing”:  
- “Quanto spesso acquisti online?” è ambiguo (cosa è “spesso”?); meglio categorie numeriche o una finestra temporale. citeturn11view0  
- Evitare parole valutative (“non credi anche tu che…”) perché inducono bias. citeturn11view0  

### Ordine delle domande: funnel, raggruppamento e sensibilità

Krosnick & Presser riportano raccomandazioni consolidate: all’inizio domande facili e non minacciose; domande sullo stesso tema raggruppate; dal generale allo specifico; domande sensibili verso la fine; includere filtri. citeturn11view0  

Queste regole riducono errori perché:  
- diminuiscono ansia e abbandono (nonresponse/partial completion); citeturn12view1  
- riducono “context effects” (una domanda può influenzare la successiva). citeturn11view0  

### Set di risposta: progettazione rigorosa

Krosnick & Presser evidenziano che la qualità dipende anche da: numero punti della scala, etichettatura verbale/numerica, ordine delle opzioni (diverso per presentazione visiva/orale), gestione di acquiescenza e “don’t know”. citeturn11view0  

Regole operative (con motivazione):

1) **Esaustività e mutua esclusione**  
Senza queste proprietà, si generano missing e misclassificazioni. citeturn11view0turn12view1  

2) **Etichette coerenti e simmetriche (scale bilanciate)**  
Riduce acquiescenza e interpretazioni non uniformi. La letteratura sui response biases discute l’uso di scale bilanciate per rilevare o mitigare acquiescenza. citeturn14search17turn11view0  

3) **Numero di punti: criterio pragmatico**  
La scelta dipende da: modo di somministrazione, competenza rispondente, varianza attesa. La rassegna di Krosnick & Presser include esplicitamente la discussione su numero punti e labeling. citeturn11view0  

4) **Ordine delle opzioni**  
Gli effetti di primacy/recency variano se le opzioni sono lette (orale) o viste (visivo). Krosnick & Presser trattano specificamente l’ordine delle opzioni e la dipendenza dal canale di presentazione. citeturn11view0  

5) **Gestione del “non so”**  
Decidere se offrire esplicitamente “non so” dipende dal rischio di non-attitudes e dal trade-off tra dati forzati e missing informativo; il tema è discusso nel capitolo come scelta progettuale critica. citeturn11view0  

### Scale Likert: origine e uso corretto in marketing

entity["people","Rensis Likert","social psychologist"] introduce una tecnica per misurare atteggiamenti nel 1932, nel contesto della misurazione quantitativa di aspetti sociali e delle difficoltà statistiche nel trattare fenomeni qualitativi come variabili numeriche. citeturn21view0  

Uso corretto in marketing (linee guida):  
- Preferire item **specifici** (non solo agree/disagree generico).  
- Alternare item positivi/negativi con cautela: le negazioni aumentano errori di comprensione. citeturn11view0  
- Evitare lunghezze eccessive che aumentano satisficing; la teoria del satisficing descrive come, quando lo sforzo cognitivo richiesto è alto, alcuni rispondenti forniscono risposte “abbastanza buone” riducendo qualità. citeturn14search2turn12view1  

### Attendibilità e validità: cosa significano davvero (e come testarle)

**Validità**  
entity["people","Samuel Messick","psychometrician"] critica la visione frammentata (content/criterion/construct come “tipi separati”) e propone un concetto unificato in cui la validità riguarda le inferenze dai punteggi e include anche implicazioni e conseguenze d’uso. citeturn17view5  

In marketing didattico, traduzione operativa:  
- **content**: gli item coprono davvero il dominio del costrutto?  
- **construct**: la scala si comporta come previsto (relazioni con altri costrutti)? citeturn17view5  
- **criteriale**: predice un outcome rilevante (es. conversione, retention) quando appropriato?

**Attendibilità (reliability)**  
Per α di Cronbach: un rischio didattico comune è interpretarlo come “prova di unidimensionalità”. Un articolo open access sottolinea che α è spesso usato impropriamente e che internal consistency non equivale a omogeneità/unidimensionalità; inoltre valori molto alti possono indicare item ridondanti e copertura troppo stretta del costrutto, con potenziale danno alla validità. citeturn22view1  

**Convergent e discriminant validity (MTMM)**  
entity["people","Donald T. Campbell","social scientist"] e entity["people","Donald W. Fiske","psychologist"] propongono la multitrait–multimethod matrix per valutare convergenza e discriminazione tra misure e metodi. citeturn4search9turn4search21  

### Pretest e pilot: protocolli operativi

Nelle statistiche ufficiali si richiede che i questionari siano testati in modo sistematico e *prima* della raccolta dati; questa logica è trasferibile al marketing research (anche non ufficiale). citeturn9view2  

Approccio a più livelli consigliato:

1) **Expert review** (docenti/ricercatori + stakeholder business)  
- controlla copertura costrutti, chiarezza, coerenza con obiettivi. citeturn9view2turn11view0  

2) **Cognitive interviewing**  
entity["people","Gordon B. Willis","survey methodologist"] descrive il cognitive interviewing come strumento sistematico per migliorare questionari tramite probing e analisi del processo di risposta. citeturn13search4turn13search8  

3) **Pilot test** (piccolo campione)  
- verifica tempi, dropout, distribuzioni, problemi di routing. citeturn9view2turn12view1  

4) **Revisione e versioning**  
- documentare cambiamenti e motivazioni per tracciabilità. citeturn9view2  

```mermaid
flowchart TD
A[Definisci obiettivi e decisioni] --> B[Quadro concettuale e variabili]
B --> C[Bozza domande + set di risposta]
C --> D[Ordine: funnel + filtri]
D --> E[Layout + modalità (CAWI/CATI/CAPI)]
E --> F[Pretest: expert review]
F --> G[Pretest: cognitive interviewing]
G --> H[Pilot test]
H --> I[Analisi qualità: missing, varianza, tempi]
I --> J[Revisione e finalizzazione]
```

Il flow richiama l’idea che il questionario è una tecnologia di misura: va “ingegnerizzato” e validato prima dell’uso su larga scala. citeturn9view2turn11view0  

### Esempio completo: questionario (estratto) e matrice variabili

**Caso didattico**: brand di snack salutare in lancio (mercato italiano). Obiettivo: stimare potenziale, segmenti e driver.

#### Estratto di questionario (sezioni chiave)

**Sezione A — Screening e uso categoria**  
A1. Negli ultimi 30 giorni, hai acquistato snack confezionati?  
- 1 Sì  
- 0 No → fine intervista (grazie e chiusura)

A2. Con che frequenza acquisti snack confezionati (qualsiasi tipo)?  
- 1 Meno di 1 volta/settimana  
- 2 1–2 volte/settimana  
- 3 3–4 volte/settimana  
- 4 5+ volte/settimana  

**Sezione B — Awareness e reperibilità (nominale + ordinale)**  
B1. Quali di queste marche conosci almeno “di nome”? (multi-risposta)  
- [lista marche]  

B2. Dove acquisti più spesso snack? (una risposta)  
- 1 Supermercato  
- 2 Discount  
- 3 Bar/edicola  
- 4 Online  
- 5 Altro (specificare)  

**Sezione C — Percezioni attributi (rating)**  
C1. Quanto sei d’accordo con le seguenti affermazioni sugli snack “salutari”? (scala 1–5)  
1 = Per niente d’accordo … 5 = Pienamente d’accordo  
- C1a “Gli snack salutari sono più buoni di quanto si pensi.”  
- C1b “Gli snack salutari costano troppo.”  
- C1c “Preferisco snack con ingredienti riconoscibili.”  

**Nota di design**: wording semplice, item singoli, scala bilanciata, evitare negazioni doppie; regole coerenti con raccomandazioni di conventional wisdom. citeturn11view0  

**Sezione D — Intenzione d’acquisto (probabilità/scala)**  
D1. Qual è la probabilità che tu acquisti uno snack [concept] nelle prossime 2 settimane?  
- 1 Nessuna  
- 2 Bassa  
- 3 Media  
- 4 Alta  
- 5 Certo  

**Sezione E — Demografiche**  
E1. Età (anni) __  
E2. Genere (preferisco non rispondere incluso, se rilevante per etica e comfort rispondente). citeturn11view0turn2search10  

#### Matrice variabili (codebook sintetico)

| Variabile | Costrutto | Domanda | Scala (Stevens) | Set di risposta / codifica | Note |
|---|---|---|---|---|---|
| buy_30d | uso categoria | A1 | nominale | 1=sì, 0=no | filtro (branching) |
| freq_buy | frequenza | A2 | ordinale | 1–4 | finestra 30 gg |
| channel_main | canale | B2 | nominale | 1–5 | categorie esaustive citeturn11view0 |
| att_taste | atteggiamento | C1a | ordinale→(quasi intervalli) | 1–5 | attenzione a satisficing citeturn14search2 |
| att_price | sensibilità prezzo | C1b | ordinale→(quasi intervalli) | 1–5 | item unico |
| ingr_pref | preferenze ingredienti | C1c | ordinale→(quasi intervalli) | 1–5 | driver potenziale |
| pi_2w | intenzione | D1 | ordinale | 1–5 | outcome |
| age | età | E1 | rapporti | numero | controllo qualità range |
| gender | genere | E2 | nominale | categorie | includere opzione non risp. citeturn1search4turn2search10 |

Nota didattica: la tabella usa “ordinale→quasi intervalli” per ricordare che molte scale di rating sono trattate come intervalli nella pratica, ma il livello di misura teorico va sempre discusso e difeso. citeturn20view1turn12view1  

### Tabella comparativa: qualitativo vs quantitativo

| Dimensione | Qualitativo (focus group) | Quantitativo (survey) |
|---|---|---|
| Obiettivo | comprensione, generazione ipotesi, linguaggio | stima, confronto segmenti, test relazioni |
| Campione | piccoli gruppi mirati (criteri) citeturn10view0 | campioni più grandi (inferenza) citeturn12view1 |
| Dato | testo, narrazioni, interazioni citeturn9view1 | numeri/variabili, scale citeturn20view1 |
| Punti di forza | insight profondi e dinamiche | generalizzabilità (se design adeguato) |
| Limiti | conformismo/polarizzazione possibili citeturn9view1 | errori TSE: coverage/nonresponse/measurement citeturn12view1 |
| Output tipici | driver, archetipi, mappe percettive qualitative | segmentazione, KPI, modelli esplicativi |

### Tabella: errori comuni nella costruzione del questionario

| Errore | Esempio | Conseguenza | Prevenzione |
|---|---|---|---|
| Ambiguità | “Spesso” senza definizione | measurement error | categorie numeriche citeturn11view0 |
| Leading question | “Non credi che…” | bias | neutralità citeturn11view0 |
| Double-barreled | “Prezzo e qualità” insieme | confusione | 1 concetto per item citeturn11view0 |
| Negazioni | “Non sei in disaccordo…” | errori comprensione | evitare negazioni citeturn11view0 |
| Scale sbilanciate | solo opzioni positive | acquiescenza/spinta | scale bilanciate citeturn14search17 |
| Questionario troppo lungo | 20 minuti CAWI | dropout/satisficing | ridurre burden citeturn12view1turn14search2 |
| Mancato pretest | nessun pilot | errori invisibili | test sistematico citeturn9view2turn13search4 |

## Appendici operative e strumenti

### Checklist operativa per progettare e condurre focus group

**Prima (design)**  
- definire obiettivi decisionali e domande chiave; citeturn16search2  
- segmentare e definire criteri di inclusione/esclusione; citeturn10view0  
- preparare screener, incentivo, logistica, consenso; citeturn2search10turn1search9  
- scrivere moderator guide con “question route”. citeturn10view2  

**Durante (conduzione)**  
- introduzione standard e regole; citeturn10view2  
- controllare dominanti e coinvolgere timidi; citeturn10view2  
- usare probe e pause; citeturn10view2  
- registrare + note strutturate su intensità/consenso. citeturn10view2  

**Dopo (analisi)**  
- debrief immediato;  
- codifica e temi con tracciabilità; citeturn10view2  
- riportare limiti: dinamiche di gruppo, contesto, eventuali bias. citeturn9view1  

### Checklist operativa per progettare un questionario

- sviluppare quadro concettuale e variabili; citeturn9view2  
- scegliere tipi di domande coerenti (open/closed, rating/ranking); citeturn11view0  
- scrivere wording semplice, specifico, neutrale; citeturn11view0  
- progettare set di risposta (esaustivi, bilanciati) e ordine; citeturn11view0  
- strutturare ordine (funnel, raggruppamento, sensibili in coda); citeturn11view0  
- pretest (expert + cognitive interviewing) e pilot; citeturn9view2turn13search4  
- controllare qualità con logica TSE (coverage/nonresponse/measurement). citeturn12view1  

### Caso reale sintetico: New Coke come lezione su limiti della ricerca

Un caso spesso discusso in chiave “errore di ricerca/decisione” è la riformulazione di Coca-Cola (“New Coke”): l’interpretazione enfatizza come test di gusto e survey possano catturare preferenze sensoriali ma non necessariamente dimensioni identitarie/simboliche del brand, e come insight qualitativi possano essere sottovalutati nel processo decisionale. citeturn6search10turn6search1  

Riferimenti aziendali: entity["company","The Coca-Cola Company","beverage company, atlanta"] e entity["company","PepsiCo","beverage company, purchase ny"]. citeturn6search10turn6search1  

### Letture fondamentali (manuali e fonti guida)

| Area | Testo (consigliato) | Perché è utile |
|---|---|---|
| Marketing research (manuale) | entity["book","Marketing Research: An Applied Orientation","malhotra 7th ed 2019"] | Processo completo, design qual/quant, questionari |
| Marketing research (fondamenti) | entity["book","Marketing Research: Methodological Foundations","iacobucci & churchill 13e"] | Approccio per fasi, metodi e campionamento |
| Marketing research (manageriale) | entity["book","Marketing Research","aaker kumar day 11e"] | Decision making e tecniche in ottica marketing |
| Focus group (pratico) | entity["book","Focus Groups: A Practical Guide for Applied Research","krueger & casey 5e"] | Protocolli operativi per focus group |
| Focus group (teorico) | entity["book","Focus Groups as Qualitative Research","morgan 3e"] | Razionali, punti di forza/limiti del metodo |
| Questionari (evidence-based) | entity["book","Handbook of Survey Research","marsden & wright 2e"] | Capitoli su design, scale, bias |
| Questionari (ufficial statistics) | entity["book","Handbook of Recommended Practices for Questionnaire Development and Testing","istat 2006"] | Quadro concettuale, test e comparabilità citeturn9view2 |
| Survey quality | entity["book","Survey Methodology","groves et al 2009"] | Total survey error e qualità |
| Mixed methods | entity["book","Designing and Conducting Mixed Methods Research","creswell & plano clark 3e"] | Integrazione qual+quant, disegni misti |
| Scale development | entity["book","Scale Development: Theory and Applications","devellis 4e 2017"] | Costruzione e validazione di scale multi-item |

Le aree “questionnaire development” e “testing” sono coerenti con l’idea che la validità/attendibilità dipendano da quadro concettuale + test sistematici prima del field. citeturn9view2turn22view1  

## Bibliografia essenziale e letture consigliate

American Marketing Association. (n.d.). Definition of Marketing Research. citeturn2search0  

entity["organization","Food and Agriculture Organization of the United Nations","un agency, rome"]. (n.d.). Marketing information systems and research (chapter on MIS components). citeturn7search6  

Ajzen, I. (1991). The theory of planned behavior. citeturn8search12turn8search4  

Campbell, D. T., & Fiske, D. W. (1959). Convergent and discriminant validation by the multitrait–multimethod matrix. citeturn4search9turn4search21  

Creswell, J. W. (2009). Research design: Qualitative, quantitative, and mixed methods approaches (3rd ed.). citeturn5search3  

Creswell, J. W., & Plano Clark, V. L. (2017). Designing and conducting mixed methods research. citeturn5search7  

Groves, R. M. (2010). Total survey error: Past, present, and future. Public Opinion Quarterly. citeturn12view1  

ISTAT. (2006). Handbook of recommended practices for questionnaire development and testing. citeturn9view2  

Krueger, R. A. (2002). Designing and conducting focus group interviews (working paper/guide). citeturn10view0turn10view2  

Krosnick, J. A., & Presser, S. (2010). Question and questionnaire design. In Handbook of Survey Research (2nd ed.). citeturn11view0  

Likert, R. (1932). A technique for the measurement of attitudes. Archives of Psychology. citeturn21view0  

Messick, S. (1995). Validity of psychological assessment: Validation of inferences from persons’ responses and performances as scientific inquiry into score meaning. citeturn17view5  

Morgan, D. L. (1997/2013). Focus groups as qualitative research / planning and design considerations. citeturn9view1turn6search7  

Osgood, C. E., Suci, G. J., & Tannenbaum, P. H. (1957). The measurement of meaning. citeturn23view0  

Panayides, P. (2013). Coefficient alpha: Interpret with caution. Europe’s Journal of Psychology. citeturn22view1  

ASSIRM. (2017). Codice etico e documenti associativi su qualità e deontologia nelle ricerche. citeturn2search10turn2search2  

AAPOR. (2020). Code of Professional Ethics and Practices. citeturn1search4  

ESOMAR. (n.d.). Notes on how to apply the ICC/ESOMAR International Code. citeturn1search1  

ISO. (2019). ISO 20252: Market, opinion and social research—Vocabulary and service requirements (overview). citeturn2search1