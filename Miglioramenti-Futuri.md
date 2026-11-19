Funzionalità lasciate fuori dalla prima versione. Per ognuna indico dove andrebbe nel codice e cosa
cambierebbe, così è chiaro che si possono aggiungere senza riscrivere il progetto.

## Gioco

| Miglioramento | Dove andrebbe | Cosa cambierebbe |
|---|---|---|
| **Esperienza e livelli** | `Giocatore`, più una regola in `Combattimento` | Il giocatore guadagna esperienza sconfiggendo un nemico e sale di livello. Le statistiche cresciute non sarebbero più quelle della classe: `Giocatore` terrebbe le proprie. Il salvataggio aggiungerebbe esperienza e livello a `DatiGiocatore` |
| **Nemici con mosse proprie** | Un'interfaccia `Mossa` in `gioco` | Oggi il nemico attacca sempre. Con un'interfaccia `Mossa` (Strategy) giocatore e nemici sceglierebbero fra le stesse mosse, e ogni nemico avrebbe il suo modo di scegliere. I metodi di `Combattimento` diventerebbero realizzazioni di `Mossa` |
| **Scelta dell'oggetto da usare** | `SchermataCombattimento` | Oggi *Usa oggetto* usa il primo consumabile. `Combattimento.usaOggetto` riceve già l'oggetto: cambierebbe solo la schermata, con un elenco da cui scegliere |
| **Fuga dallo scontro** | `Combattimento`, `Partita` | Una mossa che chiude lo scontro senza vincitore e riporta il giocatore al luogo precedente, che `Partita` dovrebbe ricordare |
| **Ricarica dell'energia** | Un consumabile nuovo, o una regola in `Partita` | Un oggetto che ricarica l'energia agisce sul `Giocatore` e non su un `Personaggio` qualsiasi: `Consumabile` andrebbe esteso, o l'energia ricaricata a ogni viaggio |
| **Eventi diversi nei luoghi** | Un'interfaccia `Evento` in `model.mondo` | Mercanti, enigmi, trappole. `Luogo` terrebbe un `Evento` invece di una storia o un nemico, e `App` sceglierebbe la schermata in base all'evento ([Estendibilità](Estendibilità)) |
| **Contenuti da file** | `FabbricaPartita` | Leggere luoghi, nemici e storie da un file JSON nelle risorse invece che dal codice, così i contenuti si cambiano senza ricompilare. Le regole resterebbero intatte |

## Salvataggio

| Miglioramento | Dove andrebbe | Cosa cambierebbe |
|---|---|---|
| **Più slot di salvataggio** | `RepositoryPartita`, `SchermataMenu` | Un metodo per elencare i salvataggi e un nome per ognuno; la realizzazione JSON userebbe un file per slot nella stessa cartella |
| **Salvataggio durante uno scontro** | `DatiPartita`, `MapperPartita` | Il file dovrebbe conservare anche la salute del nemico in corso. Oggi si salva solo fuori dagli scontri, quindi non serve |
| **Versione del formato** | `DatiPartita` | Un campo con il numero di versione, per riconoscere e convertire i salvataggi vecchi quando il formato cambia ([Persistenza dei Dati](Persistenza-dei-Dati#limiti)) |
| **Salvataggio in background** | `App` | Se il salvataggio diventasse lento (in rete, su database), andrebbe eseguito su un thread separato, con un `Task` di JavaFX o un `ExecutorService`, riportando l'esito sul thread dell'interfaccia con `Platform.runLater`. Oggi scrive un file di meno di un kilobyte e non serve ([Architettura](Architettura#un-solo-thread)) |

## Interfaccia

| Miglioramento | Dove andrebbe | Cosa cambierebbe |
|---|---|---|
| **Una mappa disegnata** | `SchermataEsplorazione` | Disegnare la galassia invece di elencare le destinazioni. `Galassia` offre già tutto quello che serve (luoghi, vicini, luoghi completati) |
| **Comandi da tastiera** | Le schermate | Scorciatoie per le mosse e per i viaggi |
| **Altre interfacce** | Un package nuovo | Console, web o mobile, riusando modello, regole e salvataggio ([Estendibilità](Estendibilità#uninterfaccia-diversa)) |
