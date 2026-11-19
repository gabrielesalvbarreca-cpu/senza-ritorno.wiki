Il progetto ha una classe astratta e cinque interfacce. Ognuna esiste perché c'è un punto in cui
il codice deve lavorare con "qualcosa di questo tipo" senza sapere quale. Dove questo punto non
c'è, ho usato una classe concreta.

## I tipi del modello

```mermaid
classDiagram
    class Personaggio {
        <<abstract>>
        +nome() String
        +salute() int
        +attacco() int
        +difesa() int
        +subisciDanno(int)
        +cura(int)
        +isVivo() boolean
    }
    class Giocatore {
        +energia() int
        +spendiEnergia(int)
        +inventario() Inventario
        +attacco() int
    }
    class Nemico
    class Oggetto {
        <<interface>>
        +nome() String
        +descrizione() String
    }
    class Consumabile {
        <<interface>>
        +usaSu(Personaggio)
    }
    class Arma {
        <<record>>
        bonusAttacco
    }
    class OggettoCura {
        <<record>>
        puntiCura
    }
    Personaggio <|-- Giocatore
    Personaggio <|-- Nemico
    Oggetto <|-- Consumabile
    Oggetto <|.. Arma
    Consumabile <|.. OggettoCura
    Giocatore *-- Inventario
    Inventario o-- Oggetto
```

## `Personaggio`: una classe astratta

Giocatore e nemici hanno in comune **stato** (nome, statistiche, salute) e **comportamento**
(subire danni senza scendere sotto zero, curarsi senza superare il massimo). Un'interfaccia
avrebbe costretto a ripetere campi e controlli in entrambe le classi; una classe astratta li
scrive una volta. È astratta perché un "personaggio generico" non esiste: si crea sempre un
`Giocatore` o un `Nemico`.

Il combattimento lavora con `Personaggio`: il calcolo del danno e il colpo sono gli stessi
chiunque colpisca. `Giocatore` ridefinisce `attacco()` per sommare l'arma, e il combattimento
non deve sapere che esiste un'arma.

## `Oggetto` e `Consumabile`: due interfacce, due livelli

Gli oggetti non hanno stato in comune, solo un nome e una descrizione: per questo `Oggetto` è
un'interfaccia e non una classe astratta.

`Consumabile` è un secondo livello perché non tutti gli oggetti si possono usare. Un'arma agisce
finché la si porta e non ha nulla da "usare". Se `usaSu` stesse in `Oggetto`, `Arma` dovrebbe
realizzarlo lanciando un'eccezione o non facendo niente, e chi usa un `Oggetto` non potrebbe
fidarsi del metodo. Con due livelli ogni tipo promette solo quello che sa fare.

Chi usa cosa:

- `Inventario` e `SchermataInventario` conoscono solo `Oggetto`;
- `Combattimento` conosce solo `Consumabile`;
- a parte `FabbricaPartita`, che li crea, gli unici punti che conoscono i tipi concreti sono
  `Inventario.bonusArmaMigliore`, che riconosce le armi, e `MapperPartita`, che deve scriverli nel
  file.

`Oggetto` non è `sealed`, cioè non elenca i tipi ammessi: è un punto di estensione dichiarato, e
un tipo nuovo si aggiunge senza toccare l'interfaccia ([Estendibilità](Estendibilità)).

## `RepositoryPartita`: il salvataggio senza formato

`App` salva e carica attraverso questa interfaccia. Il campo è dichiarato con il tipo
dell'interfaccia e l'unica riga che nomina `RepositoryPartitaJson` è quella che lo crea. I test
del salvataggio passano a `RepositoryPartitaJson` un file temporaneo invece di quello nella
cartella dell'utente. Dettagli in [Persistenza dei Dati](Persistenza-dei-Dati).

## `Navigazione` e `ComandiPartita`: le schermate senza `App`

Le schermate devono poter dire "mostra l'inventario" o "salva" senza conoscere `App`, altrimenti
`view` dipenderebbe dal punto d'ingresso e ogni schermata potrebbe fare tutto. Le richieste sono
divise in due interfacce piccole, perché non tutte le schermate fanno le stesse cose:

| Schermata | Riceve |
|---|---|
| `SchermataMenu` | `Navigazione`, `ComandiPartita` (carica) |
| `SchermataCreazione` | `Navigazione`, `ComandiPartita` (inizia) |
| `SchermataEsplorazione` | `Navigazione`, `ComandiPartita` (salva) |
| `SchermataInventario` | solo `Navigazione` |
| `SchermataCombattimento` | solo `Navigazione` |

## Gli altri strumenti del linguaggio

| Strumento | Dove | Perché |
|---|---|---|
| `record` | `Statistiche`, `Arma`, `OggettoCura`, `Storia`, i DTO della persistenza | Valori immutabili: i controlli stanno nel costruttore compatto, `equals` e `hashCode` vengono gratis e i test confrontano oggetti interi |
| `enum` | `ClassePersonaggio`, `StatoPartita` | Insiemi chiusi e noti. `values()` riempie la scelta della classe; lo `switch` di `App.mostraLuogoCorrente` ha un caso per ogni stato della partita |
| `Optional` | `Luogo.storia()`, `Luogo.nemico()`, `Galassia.cerca()`, `Inventario.primoConsumabile()`, `Partita.leggiStoria()` | "Può non esserci" è scritto nel tipo invece che in un `null` da ricordarsi di controllare |
| Eccezione controllata | `PersistenzaException` | Un file mancante o rovinato non è un errore di programmazione: chi salva o carica deve gestirlo, e il compilatore lo obbliga |
| Eccezioni non controllate | `IllegalArgumentException`, `IllegalStateException` nel modello | Segnalano un uso sbagliato del codice (un viaggio verso un luogo non collegato, una mossa a scontro finito), che non deve succedere se l'interfaccia è scritta bene |
| `final` | Quasi tutte le classi concrete | Non sono pensate per essere estese: le estensioni passano dalle interfacce e da `Personaggio` |
| Visibilità di package | Costruttore di `Combattimento`, `MapperPartita` | Uno scontro si apre solo dalla partita; il mapper lo usa solo il repository |
| `switch` con pattern e `instanceof` con pattern | `MapperPartita`, `Inventario.bonusArmaMigliore` | Riconoscere il tipo concreto e usarlo nella stessa riga, senza cast |
| Stream e lambda | `Inventario`, `MapperPartita`, i gestori dei pulsanti | Filtrare e trasformare le liste in modo dichiarativo; collegare un pulsante alla sua azione in una riga |
| `List.copyOf` | `Inventario.oggetti()`, `Galassia.vicini()`, `Galassia.luoghi()` | Da fuori si legge, non si modifica |

## Perché non ci sono altre interfacce

`Partita`, `Combattimento`, `Galassia` e `Luogo` hanno una sola realizzazione, e non ne prevedo
una seconda. Un'interfaccia davanti a ognuna avrebbe ripetuto la classe senza rendere più facile
nessuna estensione. Anche i test non ne hanno bisogno: il danno non ha parti casuali, quindi si
verificano gli oggetti veri, senza sostituti finti. Le interfacce del progetto stanno dove c'è
una variazione vera o probabile: i tipi di oggetto, il modo di salvare, chi realizza la
navigazione.
