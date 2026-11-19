Per ognuna delle 30 classi e interfacce: di cosa si occupa, i metodi principali e, quando aiuta
a capire il confine, di cosa **non** si occupa. Il perché delle astrazioni (classi astratte,
interfacce, record) è in [Interfacce e Astrazioni](Interfacce-e-Astrazioni).

## `model.personaggi` — chi combatte

**`Statistiche`** (record) — I valori fissi che dicono quanto è forte un personaggio: salute
massima, attacco, difesa. Rifiuta valori impossibili (salute massima non positiva, attacco o
difesa negativi). Non contiene la salute attuale, che cambia durante uno scontro: per questo le
stesse statistiche si possono condividere fra tutti i giocatori della stessa classe.

**`ClassePersonaggio`** (enum) — Le quattro classi giocabili, ognuna con descrizione, statistiche
ed energia di partenza. `toString()` restituisce il nome leggibile ("Pilota") che compare
nell'interfaccia.

**`Personaggio`** (classe astratta) — Ciò che giocatore e nemici hanno in comune: nome,
statistiche e salute attuale. `subisciDanno` non scende mai sotto zero, `cura` non supera mai il
massimo, `isVivo` dice se il personaggio è ancora in piedi. `attacco()` si può ridefinire nelle
sottoclassi per aggiungere bonus. Non sa nulla di turni o di mosse: quelli sono del
combattimento.

**`Giocatore`** — Il personaggio guidato dall'utente. Aggiunge a `Personaggio` la classe,
l'inventario e l'energia. `spendiEnergia` rifiuta una spesa maggiore dell'energia disponibile.
Ridefinisce `attacco()` sommando il bonus dell'arma migliore. Ha due costruttori: uno per un
giocatore nuovo, in piena forma, e uno per un giocatore ripreso da un salvataggio, con salute ed
energia già consumate.

**`Nemico`** — Un avversario. Nasce in piena forma dalle sue statistiche e non aggiunge altro:
tutta la logica comune sta in `Personaggio`.

## `model.oggetti` — cosa si porta con sé

**`Oggetto`** (interfaccia) — Qualsiasi cosa stia nell'inventario. Chiede solo `nome()` e
`descrizione()`: ogni oggetto si descrive da sé, quindi l'inventario lo mostra senza sapere che
tipo è.

**`Consumabile`** (interfaccia) — Un oggetto che si usa una volta sola. Aggiunge `usaSu(bersaglio)`,
che applica l'effetto. È l'unico tipo di oggetto che il combattimento conosce.

**`Arma`** (record) — Un oggetto con un bonus d'attacco, che agisce finché sta nell'inventario.
Non si "usa": per questo non è un `Consumabile`.

**`OggettoCura`** (record) — Un consumabile che restituisce una quantità fissa di salute
(lo Stimolante, il Medikit).

**`Inventario`** — Custodisce gli oggetti del giocatore e li ritrova: `aggiungi`, `rimuovi`,
`contiene`, `oggetti()` (una copia non modificabile), `primoConsumabile()`, `bonusArmaMigliore()`.
Non decide cosa fa un oggetto, che lo decide l'oggetto, né quando si usa, che lo decide il
combattimento.

## `model.mondo` — dove si viaggia

**`Storia`** (record) — Un racconto legato a un luogo: titolo, testo e oggetto ricevuto come
ricompensa.

**`Luogo`** — Una tappa del viaggio, con id, nome e descrizione. Può essere tranquillo,
raccontare una storia o essere sorvegliato da un nemico. Ricorda se è **completato**: da quel
momento `storia()` e `nemico()` restituiscono vuoto, quindi l'evento non si ripete. L'id è
stabile e serve al salvataggio per ritrovare il luogo.

**`Galassia`** — La mappa: un grafo di luoghi collegati da rotte nei due sensi, con un luogo di
partenza e una destinazione finale. `collega` aggiunge una rotta e rifiuta un luogo collegato a
se stesso o due luoghi diversi con lo stesso id. `cerca(id)`, `vicini(luogo)`, `sonoCollegati(a, b)`
e `contiene(luogo)` rispondono alle domande sulla mappa. Non sa dove si trova il giocatore: lo
sa la partita.

## `gioco` — le regole

**`Partita`** — Una partita in corso: il giocatore, la galassia e il luogo corrente. Applica le
regole del viaggio: `viaggiaVerso` accetta solo luoghi collegati, `leggiStoria` dà la ricompensa
e completa il luogo, `iniziaCombattimento` apre lo scontro con il nemico del luogo, `stato()`
dice se la partita è in corso, vinta o persa. Non sa come viene mostrata né come viene salvata.

**`Combattimento`** — Uno scontro a turni fra il giocatore e il nemico di un luogo. Un metodo per
mossa (`attacca`, `colpoPotente`, `difenditi`, `usaOggetto`), ognuno dei quali applica il colpo del
giocatore, fa rispondere il nemico se è ancora in piedi e restituisce le righe del diario del
turno. Quando il nemico cade completa il luogo. Rifiuta le mosse a scontro finito, il colpo
potente senza energia e gli oggetti che il giocatore non possiede. Il costruttore è visibile solo
nel package: uno scontro si apre sempre da `Partita.iniziaCombattimento()`.

**`StatoPartita`** (enum) — `IN_CORSO`, `VITTORIA`, `SCONFITTA`. Un solo valore invece di due
booleani "vinta" e "persa", così una partita non può essere vinta e persa insieme.

**`FabbricaPartita`** — I contenuti di questa versione: `creaGalassia()` costruisce i cinque luoghi
con storie, nemici e rotte; `nuovaPartita(nome, classe)` crea il giocatore con lo Stimolante e lo
mette sulla Terra. Ha solo metodi statici e non si istanzia. Ogni chiamata a `creaGalassia()`
restituisce una galassia nuova, con tutti i nemici in piedi.

## `persistenza` — salvataggio e caricamento

**`RepositoryPartita`** (interfaccia) — Il contratto del salvataggio: `salva`, `carica`,
`esisteSalvataggio`. Non nomina né file né formati.

**`RepositoryPartitaJson`** — L'implementazione su file JSON, con Gson. Riceve il percorso del file
nel costruttore; `nellaCartellaUtente()` restituisce quella che usa il gioco. Crea le cartelle
mancanti e trasforma ogni errore tecnico in una `PersistenzaException`.

**`DatiPartita`** (record, con `DatiGiocatore` e `DatiOggetto` annidati) — Il formato del file:
solo tipi semplici (stringhe, numeri, liste). Contiene l'avanzamento, non i contenuti del gioco.

**`MapperPartita`** — Traduce una `Partita` in `DatiPartita` e ritorno. Al caricamento ricostruisce
la galassia da `FabbricaPartita` e ci riapplica l'avanzamento. È l'unico punto del programma che
conosce sia il dominio sia il formato del file. Visibile solo nel package, perché la usa solo il
repository.

**`PersistenzaException`** — Un salvataggio o un caricamento non riuscito. È un'eccezione
controllata: chi salva o carica deve decidere cosa fare, e il compilatore glielo ricorda.

## `view` — le schermate

**`Navigazione`** (interfaccia) — Le schermate fra cui ci si sposta: `mostraMenu`,
`mostraCreazionePersonaggio`, `mostraLuogoCorrente`, `mostraInventario`.

**`ComandiPartita`** (interfaccia) — Le richieste sulla partita nel suo insieme: `iniziaPartita`,
`caricaPartita`, `salvaPartita`.

**`SchermataMenu`** — Titolo e pulsanti *Nuova partita*, *Carica partita* (spento se non c'è un
salvataggio) ed *Esci*.

**`SchermataCreazione`** — Campo per il nome, scelta della classe con descrizione e statistiche,
pulsanti *Indietro* e *Inizia il viaggio*. L'elenco delle classi viene dall'enum.

**`SchermataEsplorazione`** — Il luogo corrente, un pulsante per ogni destinazione, il pannello con
lo stato del giocatore, i pulsanti *Inventario* e *Salva*. Un clic su una destinazione chiede il
viaggio alla partita; cosa si trova all'arrivo non lo decide questa schermata.

**`SchermataInventario`** — L'elenco degli oggetti, ognuno con la sua descrizione, e il pulsante
*Indietro*.

**`SchermataCombattimento`** — Barre della salute, diario, le quattro mosse e *Continua*. Ogni
pulsante chiede una mossa al combattimento e mostra le righe restituite; i pulsanti si accendono
e si spengono in base allo stato dello scontro.

## Radice

**`App`** — Il punto d'ingresso. Crea la finestra e la scena, carica il foglio di stile, sceglie
il repository, tiene la partita in corso e realizza `Navigazione` e `ComandiPartita`. Mostra i
messaggi (storie, salvataggi, errori, fine partita). È l'unico punto che controlla lo stato della
partita per decidere cosa mostrare ([Architettura](Architettura)).
