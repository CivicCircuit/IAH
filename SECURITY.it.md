# Regole per la sicurezza informatica

> **BOZZA di traduzione**  
> Questa traduzione è stata preparata con l’aiuto dell’IA.  
> Si attende la revisione da parte di persone madrelingua e di specialisti dei settori interessati.  
> [Fa fede il documento in inglese standard.](SECURITY.md)  
> Questa traduzione non è approvata per l’uso operativo in ambito umanitario.

[Pagina iniziale](README.it.md) · [Inglese semplice](SECURITY.simple.md)

**Versione:** 0.1  
**Stato:** prima bozza, procedure di segnalazione non ancora definite

## Ambito di applicazione
Queste regole riguardano i problemi di sicurezza informatica che interessano il codice, i repository, i siti web, gli strumenti e i prototipi tecnici di IAH. Non sostituiscono i servizi di emergenza né offrono un canale per segnalare pericoli urgenti per la vita delle persone.

## Divulgazione responsabile
Ti chiediamo di non pubblicare password, token di accesso, chiavi private, dati personali o istruzioni dettagliate che permetterebbero ad altri di sfruttare una vulnerabilità.

Prima che IAH inviti il pubblico a segnalare vulnerabilità o gestisca sistemi che trattano informazioni sensibili, è necessario attivare e collaudare un canale privato di segnalazione. Finché qui non sarà indicato un canale monitorato, IAH non può promettere di ricevere le segnalazioni in modo riservato, confermarne la ricezione, svolgere indagini o rispondere entro un determinato tempo.

Le discussioni pubbliche, le issue e i file del repository non sono canali privati di segnalazione. Non pubblicarvi dettagli sulle vulnerabilità o informazioni sensibili.

Non inventare un indirizzo di contatto e non dare per scontato quale sia. Una volta attivato un indirizzo o un canale di segnalazione adeguato, indicalo qui e spiega chi può accedere alle segnalazioni e come saranno gestite.

## Che cosa includere in una segnalazione
Quando sarà disponibile un canale sicuro per le segnalazioni, può essere utile includere:
- Una descrizione concisa del problema e del suo possibile impatto.
- Il repository, il componente o la versione interessati.
- I passaggi per riprodurre il problema senza accedere ai dati di altre persone, modificarli o esporli.
- Eventuali limiti noti o fattori noti che attenuano il rischio.

Non eseguire test su sistemi o dati senza autorizzazione. Evita azioni che potrebbero interrompere i servizi, distruggere dati, violare la privacy o mettere a rischio le persone.

## Principi per la risposta e la risoluzione dei problemi
Nei limiti delle proprie capacità, IAH dovrebbe valutare i problemi segnalati in base alla gravità e ai danni potenziali, limitare l’accesso alle segnalazioni, evitare di raccogliere informazioni non necessarie su chi effettua la segnalazione, documentare le decisioni e comunicare le misure correttive o altri esiti quando è sicuro farlo.

Se una vulnerabilità grave crea un rischio inaccettabile e non sono disponibili misure di mitigazione adeguate, IAH deve sospendere o limitare la funzionalità interessata o metterla offline. La divulgazione pubblica dovrebbe essere coordinata tenendo conto della sicurezza delle persone e non dovrebbe esporle a ulteriori danni.

## Limiti attuali
IAH è nelle prime fasi di sviluppo. Il lavoro attuale si concentra sulla documentazione e sulla ricerca. Al momento non ci sono un gruppo dedicato alla sicurezza informatica, un canale monitorato per segnalare vulnerabilità, un servizio di risposta agli incidenti o tempi di risposta garantiti. Il lavoro che richiede misure di tutela o modalità di risposta agli incidenti che IAH non può garantire non deve iniziare né proseguire. I sistemi che trattano informazioni sensibili, svolgono funzioni critiche per la sicurezza informatica o per la sicurezza delle persone o comportano altrimenti rischi elevati non devono essere messi in uso finché non siano in atto misure adeguate per la sicurezza informatica e la gestione degli incidenti.

Consulta il [Quadro di governance](GOVERNANCE.it.md) per i requisiti più generali di tutela e gestione dei rischi e la [pagina iniziale](README.it.md) per le modalità di partecipazione attuali.
