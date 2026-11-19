Come richiesto dalla specifica, descrivo qui se e come ho utilizzato strumenti di Intelligenza
Artificiale nel progetto, per quali attività e con quale scopo.

**Strumento utilizzato:** Claude (Anthropic).

## Ambito di utilizzo

Ho usato l'assistente come supporto nella valutazione delle scelte progettuali, per confrontare
soluzioni alternative prima di adottarle. Le questioni affrontate hanno riguardato soprattutto
l'organizzazione dei package, la suddivisione delle responsabilità tra le classi e l'applicazione
dei principi SOLID senza aggiungere livelli di astrazione superflui.

Tra le scelte discusse in questo modo:

- salvare solo lo stato di avanzamento, anziché l'intera galassia;
- usare un DTO con un mapper dedicato, separato dal modello di dominio;
- calcolare il danno senza componenti casuali, così da rendere testabili i combattimenti;
- dividere le responsabilità in due interfacce, `Navigazione` e `ComandiPartita`, invece di
  un'unica interfaccia comune a tutte le schermate.

## Il mio contributo

Le decisioni sul progetto sono mie: genere, ambientazione, regole di gioco, cosa includere e cosa
escludere, dove semplificare. Ho scritto personalmente il codice e le relative modifiche, compilato
il progetto, scritto ed eseguito i test e giocato le partite per verificare che tutto funzionasse.

Ho valutato con spirito critico ogni proposta ricevuta e, quando non mi convinceva, l'ho scartata o
ho chiesto un'alternativa. Nel progetto non c'è nulla che non abbia letto e compreso, e so spiegare
come funziona ogni classe e perché è stata progettata così.

## Considerazioni finali

Oltre a essere un requisito della specifica, questa dichiarazione riflette una mia convinzione: gli
strumenti di AI, se usati in modo trasparente e consapevole, possono essere un aiuto concreto nello
sviluppo, a patto di comprendere, verificare e valutare criticamente ogni soluzione prima di
adottarla. Per questo ho usato l'assistente come interlocutore tecnico, mentre la progettazione e
lo sviluppo sono opera mia.
