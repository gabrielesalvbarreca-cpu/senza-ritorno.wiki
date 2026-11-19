La specifica chiede un'applicazione Java che realizzi un gioco di ruolo scelto dallo studente.
Le caratteristiche del gioco sono una scelta dello studente e fanno parte della valutazione.
Questa pagina riassume le richieste e indica, per ognuna, dove il progetto la soddisfa.

## Le scelte lasciate a me

| Scelta | Cosa ho deciso | Perché |
|---|---|---|
| Ambientazione | Fantascienza: un viaggio dalla Terra al Confine del Vuoto | Si presta a tappe brevi e indipendenti (pianeti, stazioni) e a nemici diversi senza grafica |
| Mappa | Un grafo di cinque luoghi, con due strade verso la meta | Un grafo dà una scelta vera al giocatore e si estende aggiungendo nodi e rotte |
| Eventi | Ogni luogo è tranquillo, racconta una storia oppure è sorvegliato da un nemico, e l'evento accade una volta sola | Tre casi bastano per un gioco completo e restano semplici da spiegare e da testare |
| Combattimento | A turni, quattro mosse, danno senza parti casuali | Ogni scontro è riproducibile, quindi le regole si verificano con test esatti |
| Dimensione | Poche regole, ma complete dall'inizio alla fine | La specifica valuta il progetto software, non la quantità di contenuti |

## Requisiti del programma

| Richiesta della specifica | Come la soddisfa Senza Ritorno | Dove approfondire |
|---|---|---|
| Un gioco di ruolo in Java | Gioco di ruolo a turni con creazione del personaggio, esplorazione, storie, combattimento e inventario | [Funzionalità](Funzionalità) |
| Progettato per future estensioni, anche su altri dispositivi (desktop, mobile, web) | Modello, regole e salvataggio non importano JavaFX: un'altra interfaccia li riusa così come sono | [Architettura](Architettura) |
| Facile integrare nuove funzionalità | Punti di estensione dichiarati: `FabbricaPartita`, l'enum `ClassePersonaggio`, l'interfaccia `Consumabile`, l'interfaccia `RepositoryPartita` | [Estendibilità](Estendibilità) |
| Un'interfaccia grafica | Cinque schermate JavaFX con foglio di stile | [Interfaccia Grafica](Interfaccia-Grafica) |
| La gestione della persistenza | Salvataggio e caricamento su un file JSON nella cartella dell'utente | [Persistenza dei Dati](Persistenza-dei-Dati) |

## Requisiti di consegna

| Richiesta della specifica | Stato |
|---|---|
| Tutte le classi nel package `it.unicam.cs.mpgc.rpg<matricola>` | Tutte le classi stanno sotto `it.unicam.cs.mpgc.rpg122629.senzaritorno` |
| Repository GitHub pubblico con il codice sorgente | `gabrielesalvbarreca-cpu/senza-ritorno` |
| Gradle per compilare ed eseguire, due soli comandi su qualsiasi computer | `./gradlew build` e `./gradlew run`, con il wrapper incluso; se il JDK 25 manca lo scarica Gradle ([Strumenti e Metodologie](Strumenti-e-Metodologie)) |
| README minimale con descrizione, istruzioni e dichiarazione sull'uso dell'AI | Il README del repository |
| Wiki con la descrizione di funzionalità, responsabilità, classi e interfacce, dati e persistenza, meccanismi di estensione | Rispettivamente [Funzionalità](Funzionalità), [Architettura](Architettura), [Responsabilità delle Classi](Responsabilità-delle-Classi) e [Interfacce e Astrazioni](Interfacce-e-Astrazioni), [Persistenza dei Dati](Persistenza-dei-Dati), [Estendibilità](Estendibilità) |
| Dichiarazione dettagliata sull'uso di strumenti di AI e del loro scopo | [Uso dell'AI](Uso-dell'AI) |

## Criteri di valutazione

| Criterio | Dove si vede |
|---|---|
| Definizione delle responsabilità delle classi | [Responsabilità delle Classi](Responsabilità-delle-Classi): per ogni classe, di cosa si occupa e di cosa no |
| Metodi coerenti con le responsabilità | Ogni regola sta nella classe che possiede i dati che controlla: `Partita.viaggiaVerso` rifiuta un luogo non collegato, `Giocatore.spendiEnergia` rifiuta una spesa scoperta, `Galassia.collega` rifiuta due luoghi con lo stesso id |
| Principi SOLID rispettati | [Principi SOLID](Principi-SOLID), con i limiti dichiarati |
| Estendibilità del progetto | [Estendibilità](Estendibilità), una ricetta per ogni tipo di aggiunta |
| Pulizia e stile del codice | Nomi in italiano che dicono cosa fa un metodo, Javadoc su ogni tipo pubblico, controlli sui dati nei costruttori ([Strumenti e Metodologie](Strumenti-e-Metodologie)) |
| Efficienza | [Architettura](Architettura#efficienza) |
| Uso degli strumenti e delle metodologie del corso, Git e GitHub compresi | [Strumenti e Metodologie](Strumenti-e-Metodologie) |
| Relazione | La specifica chiede di metterla nella Wiki: è questa Wiki |
