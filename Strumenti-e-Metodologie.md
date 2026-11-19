Gli strumenti usati per costruire il progetto e il metodo con cui l'ho scritto e verificato.

## Strumenti

| Strumento | Versione | A cosa serve |
|---|---|---|
| Java | 25 | Linguaggio del progetto. Usa record, `switch` con pattern, `instanceof` con pattern, `Optional`, stream e lambda |
| Gradle | 9.4.1, tramite wrapper | Compila, esegue i test e avvia il gioco. Il wrapper (`gradlew`, `gradlew.bat`) scarica la versione giusta di Gradle, quindi non va installato |
| Plugin `foojay-resolver-convention` | 1.0.0 | Se sul computer manca il JDK 25, Gradle lo scarica da solo |
| Plugin `org.openjfx.javafxplugin` | 0.1.0 | Scarica JavaFX e lo aggiunge a compilazione ed esecuzione |
| JavaFX | 25, modulo `javafx.controls` | Interfaccia grafica |
| Gson | 2.14.0 | Scrive e legge il salvataggio in JSON |
| JUnit | 6.1.0 (Jupiter) | Test automatici |
| IntelliJ IDEA | | Ambiente di sviluppo |
| Git e GitHub | | Versionamento del codice, repository pubblico e questa Wiki |
| Claude | | Assistente di Intelligenza Artificiale ([Uso dell'AI](Uso-dell'AI)) |

## Compilare ed eseguire

```bash
./gradlew build    # compila ed esegue i 52 test
./gradlew run      # avvia il gioco
./gradlew test     # solo i test
```

Basta un JDK 17 o successivo per avviare Gradle; il JDK 25 per compilare il progetto lo procura
la toolchain. `build.gradle.kts` fissa anche la codifica UTF-8 dei sorgenti, che contengono lettere
accentate, invece di affidarsi a quella predefinita del sistema, e avvia il gioco con l'opzione
`--enable-native-access=javafx.graphics`, senza la quale i JDK recenti stampano un avviso
([Problemi e Soluzioni](Problemi-e-Soluzioni#build)).

## Test

Il progetto ha **52 test JUnit**, tutti eseguiti da `./gradlew build`:

| Classe di test | Test | Cosa verifica |
|---|---|---|
| `StatisticheTest` | 2 | Valori impossibili rifiutati |
| `GiocatoreTest` | 8 | Statistiche della classe, nome vuoto e salute oltre il massimo rifiutati, danni e cure nei limiti, energia, arma migliore, giocatore ripreso da un salvataggio |
| `OggettiTest` | 3 | Effetto dell'oggetto curativo, valori non validi, descrizioni |
| `InventarioTest` | 4 | Aggiunta e rimozione, copia non modificabile, primo consumabile, bonus senza armi |
| `LuogoTest` | 4 | Storia letta e nemico sconfitto non si ripresentano, luogo tranquillo, id e nome obbligatori |
| `GalassiaTest` | 5 | Rotte nei due sensi, ricerca per id, luogo collegato a se stesso, id duplicati |
| `CombattimentoTest` | 11 | Le quattro mosse con i danni esatti, danno minimo, energia insufficiente, oggetto non posseduto, vittoria, sconfitta, mosse a scontro finito |
| `PartitaTest` | 6 | Partenza, viaggi solo su rotte esistenti, storie lette una volta, vittoria, sconfitta, partita ripresa da un luogo fuori dalla galassia rifiutata |
| `FabbricaPartitaTest` | 4 | Dotazione iniziale, ogni luogo raggiungibile dalla partenza, nemico sulla destinazione finale, galassia nuova a ogni chiamata |
| `RepositoryPartitaJsonTest` | 5 | Salvataggio e caricamento su file temporaneo, cartelle mancanti, file mancante, JSON non valido, luogo sconosciuto |

I test seguono lo stesso schema: preparare i dati, fare una sola azione, controllare il
risultato. Il nome di ogni test è una frase che dice cosa verifica (per esempio
`difendersiDimezzaIlColpoDelNemico`), quindi un test che fallisce spiega da solo cosa si è rotto.
Il danno non ha parti casuali, perciò i test usano gli oggetti veri e controllano valori esatti,
senza librerie per creare oggetti finti.

Non ci sono test automatici per le schermate: contengono solo la disposizione dei controlli e le
chiamate al gioco, mentre tutte le regole che usano sono già verificate nei test di `gioco`. Le
schermate le ho verificate giocando.

## Metodo

- **Prima il modello, poi le regole, poi salvataggio e interfaccia.** Ogni strato si appoggia solo
  su quelli sotto, e si può verificare con i test prima che esista il successivo.
- **Semplicità prima di tutto.** Un pattern entra solo se risolve un problema che il gioco ha
  davvero; quelli che non servivano li ho tolti ([Problemi e Soluzioni](Problemi-e-Soluzioni)).
- **Controlli nei costruttori.** Un oggetto non valido non può esistere: statistiche negative, luoghi
  senza id, giocatori con più salute del massimo vengono rifiutati quando si creano, con un messaggio
  che dice cosa non va.
- **Nomi in italiano.** Classi, metodi e testi sono in italiano, come la Wiki: il codice si legge
  con le stesse parole del gioco (`Partita.viaggiaVerso`, `Combattimento.colpoPotente`). Restano in
  inglese solo le parole di Java e i nomi dei pattern.
- **Javadoc su ogni tipo pubblico**, che spiega cosa fa la classe e perché è fatta così, non come
  sono scritte le singole righe.
- **Git e GitHub** per tenere traccia delle modifiche e pubblicare codice e documentazione.
