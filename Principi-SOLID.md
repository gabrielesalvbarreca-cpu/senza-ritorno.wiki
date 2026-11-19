Per ogni principio: cosa chiede, dove si vede nel codice e dove il progetto lo applica solo in
parte, con il motivo.

## S — Singola responsabilità

*Ogni classe ha un solo motivo per cambiare.*

| Se cambia... | cambia solo... |
|---|---|
| una regola del viaggio (per esempio, viaggiare costa energia) | `Partita` |
| una regola del combattimento (per esempio, il calcolo del danno) | `Combattimento` |
| un luogo, un nemico, una storia, la dotazione iniziale | `FabbricaPartita` |
| il formato del file di salvataggio | `DatiPartita` e `MapperPartita` |
| dove o come si scrive il file | `RepositoryPartitaJson` |
| l'aspetto di una schermata | quella schermata, o `tema.css` |
| l'ordine in cui si passa da una schermata all'altra | `App` |

Le classi del modello controllano da sole i propri dati: `Personaggio` non lascia la salute fuori
dai limiti, `Giocatore` non spende energia che non ha, `Galassia` non accetta due luoghi con lo
stesso id. Chi le usa non deve ripetere quei controlli.

**Limite.** `App` fa due cose: crea la finestra e decide quale schermata mostrare. Separarle
avrebbe dato una classe di poche righe che serve solo a inoltrare le chiamate; con cinque
schermate ho preferito tenerle insieme.

## O — Aperto/chiuso

*Si aggiunge comportamento scrivendo codice nuovo, non modificando quello esistente.*

- Un **consumabile nuovo** è una classe che realizza `Consumabile`: `Combattimento` lo usa senza
  modifiche, perché chiama solo `usaSu`.
- Un **oggetto nuovo** compare nell'inventario senza modifiche, perché si descrive da sé con
  `descrizione()`.
- Una **classe di personaggio nuova** è una costante in più dell'enum: la schermata di creazione la
  elenca da sola con `values()`.
- Un **modo nuovo di salvare** è una classe che realizza `RepositoryPartita`.

**Limite.** Per salvare un tipo di oggetto nuovo bisogna aggiungere un caso nei due `switch` di
`MapperPartita`. È una scelta: il file deve dire che tipo di oggetto contiene, e tenere quella
traduzione in un posto solo è meglio che spargerla nelle classi del modello, che così non
sanno nulla del formato del file. Se ci si dimentica il caso, il primo salvataggio lo segnala con
un errore esplicito invece di scrivere un file sbagliato. Anche un **tipo nuovo di evento** nei
luoghi (per esempio un mercante) richiede di modificare `Luogo`, `Partita` e `App` e di scrivere
una schermata: vedi
[Estendibilità](Estendibilità).

## L — Sostituzione di Liskov

*Un sottotipo si può usare dove si aspetta il tipo base, senza sorprese.*

- `Combattimento` calcola danni e colpi su `Personaggio`: funziona allo stesso modo con `Giocatore`
  e `Nemico`. `Giocatore` ridefinisce `attacco()`, ma mantiene il contratto: restituisce ancora
  la potenza dei colpi, più alta grazie all'arma, e non lancia eccezioni nuove.
- `OggettoCura` si usa dovunque serva un `Consumabile` e fa esattamente quello che `usaSu`
  promette.
- `Arma` non è un `Consumabile`. Se lo fosse, dovrebbe realizzare `usaSu` con un'eccezione o senza
  effetto, e chi usa un consumabile avrebbe dovuto controllare di che tipo è. Tenerla fuori evita
  proprio la violazione di questo principio.

## I — Segregazione delle interfacce

*Nessuno deve dipendere da metodi che non usa.*

- Le richieste delle schermate sono divise in `Navigazione` e `ComandiPartita`. Lo scontro e
  l'inventario ricevono solo `Navigazione`: non possono salvare, perché non ricevono il metodo per
  farlo ([Interfacce e Astrazioni](Interfacce-e-Astrazioni)).
- `Oggetto` chiede due metodi; chi ha bisogno anche di `usaSu` dipende da `Consumabile`.
- `RepositoryPartita` ha tre metodi, e `App` li usa tutti.

## D — Inversione delle dipendenze

*Il codice di alto livello dipende da astrazioni, non dai dettagli.*

- Le schermate dipendono da `Navigazione` e `ComandiPartita`, non da `App`.
- `App` usa il salvataggio attraverso `RepositoryPartita`. L'unica riga che nomina la
  realizzazione JSON è quella che la crea.
- `RepositoryPartitaJson` riceve il percorso del file dal costruttore invece di scriverlo nel
  codice: il gioco gli passa la cartella dell'utente, i test un file temporaneo.
- Modello e regole non dipendono da JavaFX né da Gson: sono i dettagli a dipendere da loro.

**Limite.** `App` crea da sé il repository JSON invece di riceverlo da fuori. JavaFX crea `App`
con un costruttore senza parametri, e `App` è il punto in cui si collegano i pezzi: lì una
dipendenza concreta è al suo posto. `Partita` e `Combattimento`, invece, usano direttamente le
classi del modello: sono stabili e non hanno alternative, quindi un'astrazione in mezzo non
porterebbe nulla ([Interfacce e Astrazioni](Interfacce-e-Astrazioni#perché-non-ci-sono-altre-interfacce)).
