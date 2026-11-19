Il programma è diviso in package per **responsabilità**: chi sono i personaggi e gli oggetti,
come è fatto il mondo, quali sono le regole, come si salva, come si mostra. Questa pagina
spiega la divisione, la direzione delle dipendenze e il percorso di un'azione dell'utente.

## I package

Tutto sta sotto `it.unicam.cs.mpgc.rpg122629.senzaritorno`.

| Package | Responsabilità | Tipi |
|---|---|---|
| `model.personaggi` | Chi combatte | `Personaggio`, `Giocatore`, `Nemico`, `Statistiche`, `ClassePersonaggio` |
| `model.oggetti` | Cosa si porta con sé | `Oggetto`, `Consumabile`, `Arma`, `OggettoCura`, `Inventario` |
| `model.mondo` | Dove si viaggia | `Luogo`, `Storia`, `Galassia` |
| `gioco` | Le regole della partita e i contenuti di questa versione | `Partita`, `Combattimento`, `StatoPartita`, `FabbricaPartita` |
| `persistenza` | Salvataggio e caricamento | `RepositoryPartita`, `RepositoryPartitaJson`, `DatiPartita`, `MapperPartita`, `PersistenzaException` |
| `view` | Le schermate JavaFX e le due interfacce con cui chiedono di cambiare schermata | `SchermataMenu`, `SchermataCreazione`, `SchermataEsplorazione`, `SchermataInventario`, `SchermataCombattimento`, `Navigazione`, `ComandiPartita` |
| (radice) | Punto d'ingresso: crea la finestra e collega i pezzi | `App` |

## Le dipendenze vanno in una direzione sola

```mermaid
flowchart TD
    App --> view
    App --> persistenza
    App --> gioco
    view --> gioco
    view --> model
    persistenza --> gioco
    persistenza --> model
    gioco --> model
```

- `model` non dipende da niente del progetto: usa solo la libreria standard di Java.
- `gioco` conosce il modello, ma non sa come la partita viene mostrata o salvata.
- `persistenza` e `view` conoscono il gioco, ma non si conoscono fra loro.
- Solo `view` e `App` importano JavaFX, solo `persistenza` importa Gson.

Questa direzione è quella che rende possibili le estensioni chieste dalla specifica. Per portare
il gioco su un'altra interfaccia (console, web, mobile) si scrivono nuove schermate, e modello,
regole e salvataggio restano intatti. Per salvare in un altro formato si scrive un'altra
implementazione di `RepositoryPartita`, e gioco e schermate non se ne accorgono.

## Dati e regole sono separati

Le **regole** stanno in `Partita` (viaggio, storie, vittoria e sconfitta) e in `Combattimento`
(le quattro mosse e il calcolo del danno). I **contenuti**, cioè quali luoghi esistono, chi li
sorveglia, quali storie raccontano e con cosa parte il giocatore, stanno tutti in
`FabbricaPartita`. Aggiungere un luogo o un nemico non tocca le regole, e cambiare una regola non
tocca i contenuti.

## `App`: chi collega i pezzi

`App` è il punto d'ingresso JavaFX e l'unica classe che conosce tutti i package. Crea la scena,
sceglie dove salvare (`RepositoryPartitaJson.nellaCartellaUtente()`), tiene la partita in corso
e decide quale schermata mostrare.

Le schermate non conoscono `App`: ricevono le interfacce `Navigazione` (cambiare schermata) e
`ComandiPartita` (iniziare, salvare, caricare una partita), che `App` realizza. Ognuna riceve solo
quelle che le servono: lo scontro e l'inventario ricevono solo `Navigazione`, perché non salvano.

`App.mostraLuogoCorrente()` è l'**unico punto** in cui si controlla se la partita è finita. Tutte
le schermate ci passano quando tornano al gioco (dopo un viaggio, uno scontro, l'inventario),
quindi nessuna deve ricordarsi di farlo:

1. se la partita è vinta o persa, mostra il messaggio finale e torna al menu;
2. se nel luogo c'è un nemico, apre lo scontro;
3. altrimenti legge l'eventuale storia, mostra l'esplorazione e poi il messaggio con la storia.

## Il percorso di un'azione

Cosa succede quando, dalla Terra, si sceglie di andare alla Stazione Alfa:

```mermaid
sequenceDiagram
    actor Utente
    participant E as SchermataEsplorazione
    participant P as Partita
    participant A as App (Navigazione)
    participant C as SchermataCombattimento
    Utente->>E: clic su "Stazione Alfa"
    E->>P: viaggiaVerso(alfa)
    Note over P: controlla che la rotta esista
    E->>A: mostraLuogoCorrente()
    A->>P: stato(), nemicoPresente()
    A->>P: iniziaCombattimento()
    A->>C: new SchermataCombattimento(combattimento, this)
```

Poi, a ogni clic su *Attacca*, la schermata chiama `Combattimento.attacca()`, che applica i colpi
e restituisce le righe del diario di quel turno. La schermata le aggiunge al diario e ridisegna
barre e pulsanti chiedendo al combattimento lo stato (`isFinito()`, `puoColpoPotente()`). Le
regole non sono mai copiate nell'interfaccia: la schermata non calcola danni e non decide quando
lo scontro è finito.

## Un solo thread

Il gioco gira tutto sul thread di JavaFX, senza thread aggiuntivi. Ogni azione nasce da un clic
e finisce in pochi millisecondi: un turno di combattimento sono due sottrazioni, un salvataggio
è un file di meno di un kilobyte. Un thread in più servirebbe solo per operazioni lunghe (un
salvataggio in rete, contenuti caricati da un server) e porterebbe con sé il problema di
riportare i risultati sul thread di JavaFX. Per questo gioco aggiungerebbe complessità senza
nessun vantaggio per chi gioca. Se servisse, il punto giusto è indicato in
[Miglioramenti Futuri](Miglioramenti-Futuri).

## Efficienza

- `Galassia` tiene i luoghi in una mappa per id e le rotte in una mappa di adiacenza: trovare un
  luogo, i suoi vicini o se due luoghi sono collegati costa tempo costante, senza scorrere liste.
- Il salvataggio contiene solo l'avanzamento, non i contenuti: il file resta piccolo e si scrive
  e si legge in un colpo.
- Le schermate si costruiscono solo quando si cambia schermata; durante uno scontro si
  aggiornano solo le etichette, le barre e i pulsanti.
- Dove una lista esce da una classe (`Inventario.oggetti()`, `Galassia.vicini()`) se ne restituisce
  una copia non modificabile. Su liste di pochi elementi il costo è trascurabile, e in cambio
  nessuno può alterare l'inventario o la mappa da fuori.

## Scelte che ho scartato

Un gioco di queste dimensioni non ha bisogno di tutti i pattern che si potrebbero usare.
Ho valutato e scartato:

- **un presenter fra schermate e partita (MVP)**: le schermate chiedono già tutto alla partita e
  al combattimento, e la logica di navigazione sta in un solo metodo di `App`. Un presenter
  sarebbe stato una classe in più che inoltra le chiamate;
- **un bus di eventi** per avvisare le schermate dei cambiamenti: ogni schermata si ridisegna da
  sola dopo l'azione che ha chiesto, quindi non c'è nessuno da avvisare;
- **una Strategy per le mosse**: con quattro mosse fisse, un metodo per mossa in `Combattimento`
  si legge meglio di quattro classi. Se le mosse diventassero molte, o se i nemici dovessero
  sceglierne una, un'interfaccia `Mossa` diventerebbe utile ([Miglioramenti Futuri](Miglioramenti-Futuri));
- **FXML**: per cinque schermate semplici il codice Java tiene tutto in un posto solo
  ([Interfaccia Grafica](Interfaccia-Grafica)).
