I problemi incontrati durante lo sviluppo e la soluzione scelta. Per ognuno indico dove si trova
nel codice.

## Progetto

### Troppa architettura per un gioco piccolo

**Problema.** La prima stesura usava molti pattern: un presenter fra schermate e partita, un bus di
eventi, una classe per ogni mossa, una gerarchia di incontri, registri e un builder. Per cinque
luoghi e quattro mosse c'era più codice di collegamento che codice di gioco, e seguire un clic
dall'interfaccia alle regole voleva dire attraversare molte classi.

**Soluzione.** L'ho semplificata, tenendo i pattern che risolvono un problema vero di questo
gioco: interfacce dove c'è una variazione reale (oggetti, salvataggio, navigazione), DTO e mapper
per il salvataggio, contenuti separati dalle regole. Le classi sono passate da 60 a 30 e il gioco
è rimasto uguale. Le alternative scartate e il motivo sono in [Architettura](Architettura#scelte-che-ho-scartato).

### Chi controlla se la partita è finita

**Problema.** Si può vincere o perdere solo alla fine di uno scontro, ma da uno scontro si esce in
modi diversi. Se ogni schermata avesse dovuto controllare lo stato della partita, prima o poi una
se ne sarebbe dimenticata.

**Soluzione.** Tutte le schermate, quando tornano al gioco, chiamano `Navigazione.mostraLuogoCorrente()`,
e quel metodo di `App` è l'unico che chiede `Partita.stato()`. Lo stato è un enum, quindi una partita
non può risultare vinta e persa insieme.

### Un evento deve accadere una volta sola

**Problema.** Tornando in un luogo già visitato, la storia non deve ridare la ricompensa e il nemico
sconfitto non deve ricomparire, nemmeno dopo aver salvato e ricaricato.

**Soluzione.** `Luogo` ricorda se è completato, e da quel momento `storia()` e `nemico()` restituiscono
vuoto. Il salvataggio conserva gli id dei luoghi completati e il caricamento li completa di nuovo.
Lo verificano `LuogoTest`, `PartitaTest` e `RepositoryPartitaJsonTest`.

## Regole

### Verificare il combattimento con i test

**Problema.** Con un danno casuale, un test sullo scontro non sa quanti danni aspettarsi. Si
sarebbe dovuto sostituire il generatore di numeri casuali con uno finto, solo per i test.

**Soluzione.** Il danno è deterministico: *attacco − difesa*, almeno 1. La varietà del gioco viene
dalle classi, dalle armi e dalle mosse, non dal caso. Ogni scontro è riproducibile e
`CombattimentoTest` controlla i valori esatti di ogni mossa, compresa la riga del diario.

### La ricompensa non compariva nelle statistiche

**Problema.** Arrivando in un luogo con una storia, il pannello del giocatore doveva già mostrare
l'attacco con la nuova arma. Se la schermata si costruisce prima di leggere la storia, il pannello
mostra i valori vecchi.

**Soluzione.** In `App.mostraLuogoCorrente()` la storia si legge prima di costruire l'esplorazione,
e il messaggio con il racconto si mostra dopo. Sulla Terra il pannello mostra subito l'attacco con
la Pistola Laser.

### L'ultimo colpo spariva

**Problema.** Passando subito alla schermata successiva quando uno dei due cade, il colpo decisivo
non si faceva in tempo a leggerlo.

**Soluzione.** A scontro finito le mosse si spengono e si accende *Continua*: si legge il diario e si
prosegue quando si vuole (`SchermataCombattimento.aggiornaStato()`).

## Salvataggio

### Il grafo dei luoghi ha dei cicli

**Problema.** Ogni luogo è collegato ai suoi vicini, e i vicini a lui. Scrivere la galassia così
com'è in JSON non funziona senza accorgimenti, e comunque ripeterebbe in ogni file i contenuti del
gioco.

**Soluzione.** Si salva solo l'avanzamento: lo stato del giocatore, l'id del luogo corrente e gli id
dei luoghi completati. Al caricamento la galassia si ricostruisce da `FabbricaPartita`
([Persistenza dei Dati](Persistenza-dei-Dati)).

### Oggetti di tipi diversi nello stesso elenco

**Problema.** L'inventario contiene `Oggetto`, che è un'interfaccia. Rileggendo il file, Gson non
saprebbe se creare un'`Arma` o un `OggettoCura`.

**Soluzione.** Ogni oggetto diventa un `DatiOggetto` con un campo `tipo` (`ARMA` o `CURA`), e
`MapperPartita` sceglie la classe da creare con uno `switch`. Un tipo che non si sa salvare produce
un errore esplicito invece di un file sbagliato.

### Un file rovinato o modificato a mano

**Problema.** Il file di salvataggio è testo: si può cancellare a metà, rovinare o modificare a mano.
Un dato sbagliato non deve bloccare il gioco, né produrre una partita impossibile.

**Soluzione.** Ogni errore tecnico (file mancante, JSON non valido, file vuoto, luogo sconosciuto)
diventa una `PersistenzaException`, che `App` mostra come messaggio d'errore. I dati letti passano
dai costruttori del dominio, quindi valgono gli stessi controlli del gioco: una salute oltre il
massimo viene rifiutata.

### Testare il salvataggio senza toccare quello vero

**Problema.** Un test che salva nella cartella dell'utente sovrascriverebbe la partita vera e
dipenderebbe dal computer su cui gira.

**Soluzione.** `RepositoryPartitaJson` riceve il percorso del file nel costruttore. Il gioco passa
quello nella cartella dell'utente, i test un file in una cartella temporanea creata da JUnit
(`@TempDir`).

## Build

### Due comandi su qualsiasi computer

**Problema.** Il progetto usa Java 25. Gradle, da solo, non scarica il JDK richiesto: su un computer
con una versione più vecchia `./gradlew build` si ferma perché non lo trova.

**Soluzione.** In `settings.gradle.kts` c'è il plugin `foojay-resolver-convention`: se il JDK 25 manca,
Gradle lo scarica da solo. Basta un JDK 17 o successivo per avviare Gradle, e il wrapper incluso
evita di installare Gradle.

### Un avviso di JavaFX a ogni avvio

**Problema.** Dal JDK 24 in poi, JavaFX stampa un avviso all'avvio perché carica librerie native, e
nelle versioni future l'avviso diventerà un errore.

**Soluzione.** In `build.gradle.kts` l'applicazione parte con `--enable-native-access=javafx.graphics`,
che autorizza esplicitamente JavaFX.
