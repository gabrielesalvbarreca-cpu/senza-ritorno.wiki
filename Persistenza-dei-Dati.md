Questa pagina descrive come sono organizzati i dati di una partita in memoria, cosa finisce nel
file di salvataggio e come il programma lo scrive, lo rilegge e reagisce agli errori.

## I dati in memoria

Una `Partita` tiene insieme tre cose:

- il **giocatore**: nome, classe, salute, energia e inventario;
- la **galassia**: i cinque luoghi, le rotte fra loro e, per ogni luogo, se è già completato;
- il **luogo corrente**, cioè dove si trova il giocatore.

Fra questi dati alcuni sono **contenuti**, uguali in ogni partita: quali luoghi esistono, come
sono collegati, chi li sorveglia, quali storie raccontano. Altri sono **avanzamento**, cioè
cambiano mentre si gioca: lo stato del giocatore, dove si trova e quali luoghi ha completato.
Solo l'avanzamento finisce nel file.

## Dove e in che formato

La partita si salva in un unico file JSON leggibile:

```
<cartella utente>/.senza-ritorno/salvataggio.json
```

La cartella utente si ricava da `System.getProperty("user.home")`, quindi il percorso funziona su
qualsiasi sistema senza percorsi assoluti scritti nel codice. Se la cartella `.senza-ritorno` non
esiste, il primo salvataggio la crea.

Ecco il file di un Hacker che ha letto la storia della Terra, ha sconfitto il Pirata alla Stazione
Alfa con un colpo potente e due attacchi, ed è arrivato al Relè Nexus, dove ha trovato il Medikit:

```json
{
  "giocatore": {
    "nome": "Nova",
    "classe": "HACKER",
    "salute": 68,
    "energia": 100,
    "inventario": [
      { "tipo": "CURA", "nome": "Stimolante", "valore": 20 },
      { "tipo": "ARMA", "nome": "Pistola Laser", "valore": 8 },
      { "tipo": "CURA", "nome": "Medikit", "valore": 30 }
    ]
  },
  "idLuogoCorrente": "nexus",
  "idLuoghiCompletati": [ "terra", "alfa", "nexus" ]
}
```

(Gson va a capo dopo ogni campo; qui gli oggetti e la lista finale stanno su una riga per
leggerli meglio.)

## Le classi coinvolte

```mermaid
flowchart LR
    App -- "salva / carica" --> R["RepositoryPartita<br/>(interfaccia)"]
    R -. realizzata da .-> J[RepositoryPartitaJson]
    J -- "Partita ⇄ DatiPartita" --> M[MapperPartita]
    J -- "DatiPartita ⇄ testo JSON" --> G[Gson]
    M -- ricostruisce la galassia --> F[FabbricaPartita]
```

| Classe | Compito |
|---|---|
| `RepositoryPartita` | Il contratto: `salva`, `carica`, `esisteSalvataggio` |
| `RepositoryPartitaJson` | Legge e scrive il file, in UTF-8, con Gson |
| `DatiPartita`, `DatiGiocatore`, `DatiOggetto` | Il formato del file (DTO): record con soli tipi semplici |
| `MapperPartita` | La traduzione fra dominio e formato del file, in tutti e due i sensi |
| `PersistenzaException` | Un salvataggio o un caricamento non riuscito |

**Salvare.** `MapperPartita.versoDati` legge dalla partita nome, classe, salute, energia,
inventario, id del luogo corrente e id dei luoghi completati, e li mette in un `DatiPartita`. Ogni
oggetto diventa un `DatiOggetto` con un tipo (`ARMA` o `CURA`), un nome e un valore. Gson lo
trasforma in testo e il repository lo scrive, sostituendo il file precedente.

**Caricare.** Il repository legge il file e Gson lo trasforma in `DatiPartita`. Poi
`MapperPartita.versoPartita` chiede a `FabbricaPartita` una galassia nuova, completa i luoghi
elencati, ricrea il giocatore con la sua salute e la sua energia, gli rimette gli oggetti
nell'inventario e lo posa nel luogo corrente.

## Perché si salva solo l'avanzamento

- **Il grafo ha dei cicli.** Ogni luogo conosce i suoi vicini, e i vicini conoscono lui. Scrivere il
  grafo così com'è in JSON non funziona senza accorgimenti, mentre una lista di id non ha
  cicli.
- **I contenuti stanno già nel codice.** Ripeterli in ogni salvataggio renderebbe il file lungo e,
  peggio, un salvataggio vecchio si porterebbe dietro i contenuti di una versione vecchia.
  Rileggendo la galassia da `FabbricaPartita`, un salvataggio riprende sempre i contenuti attuali.
- **Il file resta piccolo e leggibile**: si apre con un editor di testo e si capisce a colpo
  d'occhio.

## Perché un DTO e non le classi del dominio

Gson potrebbe scrivere direttamente un `Giocatore`, ma:

1. l'inventario contiene `Oggetto`, che è un'interfaccia: rileggendo, Gson non saprebbe quale classe
   creare. Il campo `tipo` di `DatiOggetto` scioglie il dubbio in modo esplicito;
2. Gson ricrea gli oggetti senza passare dai costruttori, quindi salterebbe i controlli del dominio.
   Con il DTO, invece, il mapper ricrea tutto con i costruttori veri: un file modificato a mano
   con salute 500 viene rifiutato dagli stessi controlli che valgono durante il gioco;
3. il dominio resta libero da annotazioni e scelte legate a Gson. Cambiare formato tocca solo il
   package `persistenza`.

## Gli errori

Ogni errore tecnico diventa una `PersistenzaException` con un messaggio chiaro e la causa
originale allegata. `App` la mostra in una finestra d'errore e il gioco continua.

| Situazione | Messaggio | Cosa vede l'utente |
|---|---|---|
| Il file non esiste o non si legge | *Impossibile leggere il salvataggio* | Errore, resta nel menu (di norma il pulsante *Carica* è già spento) |
| Il file non è JSON valido | *Il salvataggio non è un JSON valido* | Errore, resta nel menu |
| Il file è vuoto | *Il salvataggio è vuoto* | Errore, resta nel menu |
| Il file nomina un luogo, una classe o un tipo di oggetto che non esiste, o un valore fuori dai limiti | *Il salvataggio è corrotto* | Errore, resta nel menu |
| Il file non si può scrivere | *Impossibile scrivere il salvataggio* | Errore, la partita continua |

## Test

`RepositoryPartitaJsonTest` lavora su una cartella temporanea (`@TempDir`), quindi non tocca mai il
salvataggio vero. Verifica che:

- salvare e ricaricare restituisca lo stesso avanzamento: giocatore, inventario, luogo corrente,
  luoghi completati;
- salvare crei le cartelle mancanti;
- caricare senza salvataggio, da un file che non è JSON e da un file con un luogo sconosciuto
  produca una `PersistenzaException`.

## Limiti

- C'è un solo salvataggio. Più slot vorrebbero dire più file nella stessa cartella e una
  schermata per sceglierli.
- Gli id dei luoghi sono il legame fra file e contenuti: se in una versione futura un id cambiasse,
  i salvataggi vecchi risulterebbero corrotti. Per questo gli id sono stabili e separati dai nomi
  mostrati, che invece si possono cambiare liberamente.
- Il file non dichiara una versione del formato. Finché il formato non cambia non serve;
  aggiungerla sarebbe il primo passo prima di cambiarlo.
