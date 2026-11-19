L'interfaccia è scritta in JavaFX: cinque schermate costruite da codice, un foglio di stile e
qualche finestra di messaggio. Tutto sta nel package `view` e in `App`; il resto del programma
non importa JavaFX.

## Le schermate

| Schermata | Cosa mostra | Da qui si va a |
|---|---|---|
| `SchermataMenu` | Titolo, *Nuova partita*, *Carica partita*, *Esci* | Creazione, oppure il luogo del salvataggio |
| `SchermataCreazione` | Nome, scelta della classe con descrizione e statistiche | Menu, oppure la Terra |
| `SchermataEsplorazione` | Luogo corrente, destinazioni, stato del giocatore, *Inventario*, *Salva* | Il luogo scelto, l'inventario |
| `SchermataInventario` | Gli oggetti con la loro descrizione | Di nuovo il luogo corrente |
| `SchermataCombattimento` | Salute dei due combattenti, diario, quattro mosse, *Continua* | Il luogo corrente, o la fine della partita |

| | |
|---|---|
| ![Menu](immagini/1-menu.png) | ![Creazione del personaggio](immagini/2-creazione.png) |
| ![Esplorazione](immagini/3-esplorazione.png) | ![Inventario](immagini/4-inventario.png) |

## La navigazione

```mermaid
flowchart TD
    M[Menu] -- Nuova partita --> C[Creazione]
    C -- Indietro --> M
    C -- Inizia il viaggio --> L{{mostraLuogoCorrente}}
    M -- Carica partita --> L
    L -- nemico presente --> S[Combattimento]
    L -- nessun nemico --> E[Esplorazione]
    L -- vittoria o sconfitta --> F[messaggio finale] --> M
    E -- destinazione --> L
    E -- Inventario --> I[Inventario]
    I -- Indietro --> L
    S -- Continua --> L
```

Il passaggio da una schermata all'altra non lo decidono le schermate. Chiedono a `Navigazione`
"mostra il luogo corrente" o "mostra l'inventario", e `App`, che realizza l'interfaccia, sceglie
cosa mostrare. Il caso più importante è `mostraLuogoCorrente()`: dopo un viaggio, uno scontro o
l'inventario si torna sempre lì, e lì si decide se aprire uno scontro, mostrare una storia o
chiudere la partita ([Architettura](Architettura)).

## Com'è fatta una schermata

Ogni schermata è una classe semplice che, nel costruttore, crea i controlli, li collega alle
azioni e li dispone in un contenitore. Lo restituisce con `radice()`, e `App` lo mette nella
scena.

- **Riceve solo quello che le serve.** L'inventario riceve il `Giocatore`, lo scontro il
  `Combattimento`, l'esplorazione la `Partita`; nessuna riceve `App`.
- **Si costruisce di nuovo a ogni passaggio.** Non c'è stato da tenere allineato fra una schermata
  e la partita: tornando all'esplorazione, la schermata si ridisegna con i valori attuali.
- **Non estende un contenitore JavaFX.** Contiene un `VBox` o un `BorderPane` invece di esserlo.
  Così chi la usa vede solo `radice()`, e non i cento metodi pubblici di un nodo JavaFX.
- **Non contiene regole.** La schermata di combattimento non calcola danni: chiede la mossa al
  `Combattimento`, mostra le righe che riceve e chiede a lui se lo scontro è finito o se il colpo
  potente si può usare.

## La schermata di combattimento

È l'unica che si aggiorna mentre è aperta. Dopo ogni mossa `aggiornaStato()`:

- ricalcola barre e numeri della salute dei due combattenti e l'energia;
- spegne *Colpo potente* se l'energia non basta e *Usa oggetto* se non ci sono consumabili;
- a scontro finito spegne tutte le mosse e accende *Continua*.

*Continua* esiste perché, passando subito alla schermata successiva, l'ultimo colpo dello scontro
non si farebbe in tempo a leggerlo.

![Combattimento](immagini/5-combattimento.png)

## I messaggi

Le storie, la conferma del salvataggio, gli errori e la fine della partita si mostrano in finestre
di messaggio (`Alert`) aperte da `App`. Le schermate non le aprono da sole: chiedono a `App` di
salvare o caricare, e `App` mostra l'esito. Se il salvataggio cambiasse tecnologia, nessuna
schermata dovrebbe cambiare.

## Lo stile

L'aspetto sta in un unico foglio di stile, `tema.css`, caricato una volta sola sulla scena da `App`:
colori scuri, testo chiaro, un carattere a spaziatura fissa per i titoli e il diario. Le schermate
assegnano classi di stile (`titolo`, `sottotitolo`, `pannello`, `diario`, `barra-salute`,
`barra-salute-nemico`, `pulsante-menu`) invece di impostare colori nel codice: cambiare tema vuol
dire cambiare il CSS, non le classi Java.

## Perché senza FXML

Le slide del corso presentano FXML come una possibilità, non come un obbligo. Per queste cinque
schermate ho scelto il codice Java perché:

- ogni schermata ha pochi controlli, quindi il codice resta corto e si legge dall'alto in basso;
- disposizione e comportamento stanno nello stesso file, senza un file FXML e un controller da
  tenere allineati;
- il compilatore controlla nomi e tipi, mentre un errore in un file FXML si scopre solo all'avvio;
- le schermate ricevono le loro dipendenze nel costruttore, senza i meccanismi con cui FXML crea i
  controller.

Con schermate più ricche, o con un grafico che lavora sull'aspetto, FXML con Scene Builder
diventerebbe la scelta migliore.

## Altre interfacce

La finestra JavaFX è una delle interfacce possibili, non l'unica. Il gioco non dipende da
`view`: `Partita` e `Combattimento` hanno metodi che si possono chiamare da qualunque interfaccia,
e le mosse restituiscono il diario come semplici righe di testo. Una versione da console o web
scriverebbe le proprie schermate e riuserebbe tutto il resto ([Estendibilità](Estendibilità)).
