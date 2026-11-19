La specifica non chiede che tutte le funzionalità ci siano subito, ma che sia chiaro come
aggiungerle. Questa pagina, per ogni tipo di aggiunta, dice quali file si toccano e quali no.

## In sintesi

| Cosa si aggiunge | Cosa si tocca | Cosa resta com'è |
|---|---|---|
| Un luogo, un nemico, una storia | `FabbricaPartita` | Regole, schermate, salvataggio |
| Una classe di personaggio | `ClassePersonaggio` (una costante) | Tutto il resto, compresa la schermata di creazione |
| Un consumabile | Una classe nuova, più due righe in `MapperPartita` | Combattimento, inventario, schermate |
| Un modo di salvare | Una classe nuova, più una riga in `App` | Gioco e schermate |
| Un'interfaccia diversa (console, web, mobile) | Un package nuovo con le sue schermate | Modello, regole, salvataggio |
| Una mossa di combattimento | `Combattimento` e `SchermataCombattimento` | Modello, salvataggio |
| Un tipo nuovo di evento nei luoghi | `Luogo`, `Partita`, `App` e una schermata | Combattimento, salvataggio |

Le prime cinque righe sono i punti di estensione previsti. Le ultime due richiedono di modificare
più classi: le descrivo comunque, con il motivo.

## Un luogo, un nemico, una storia

Tutti i contenuti stanno in `FabbricaPartita.creaGalassia()`. Un luogo nuovo si crea e si collega:

```java
Luogo relitto = new Luogo("relitto", "Relitto Orione", "Una nave alla deriva.",
        new Nemico("Predone", new Statistiche(60, 15, 9)));
galassia.collega(zeta, relitto);
```

L'esplorazione mostra la nuova destinazione da sola, perché elenca i vicini del luogo corrente.
Lo scontro funziona già, perché lavora con qualsiasi nemico. Il salvataggio salva l'id del luogo
quando lo si completa. L'unica regola è scegliere un **id nuovo e stabile**: è quello che lega i
salvataggi ai contenuti. `FabbricaPartitaTest` controlla che ogni luogo della galassia si
raggiunga dalla partenza e che la destinazione finale abbia un nemico, quindi un errore nelle
rotte fa fallire la build.

Una storia funziona allo stesso modo, con il costruttore di `Luogo` che riceve una `Storia`
(titolo, testo e oggetto ricompensa).

## Una classe di personaggio

Una costante in più nell'enum:

```java
MEDICO("Resiste a lungo, ma colpisce piano.", new Statistiche(100, 10, 12), 90),
```

La schermata di creazione la elenca da sola (prende `ClassePersonaggio.values()`), e il salvataggio
la scrive e la rilegge per nome.

## Un consumabile

Una classe che realizza `Consumabile`, per esempio un oggetto che cura una parte della salute
massima invece di una quantità fissa:

```java
public record KitRiparazione(String nome, int percentuale) implements Consumabile {
    @Override
    public String descrizione() {
        return "Cura: ripristina il " + percentuale + "% della salute";
    }

    @Override
    public void usaSu(Personaggio bersaglio) {
        bersaglio.cura(bersaglio.saluteMassima() * percentuale / 100);
    }
}
```

`Combattimento` lo usa con *Usa oggetto* senza modifiche, perché chiama solo `usaSu`. L'inventario
lo mostra senza modifiche, perché chiama solo `nome()` e `descrizione()`. Per salvarlo servono due
righe in `MapperPartita`, una per senso:

```java
case KitRiparazione kit -> new DatiOggetto("KIT", kit.nome(), kit.percentuale());
case "KIT" -> new KitRiparazione(dati.nome(), dati.valore());
```

Il file deve dire che tipo di oggetto contiene, e questa traduzione sta volutamente in un posto
solo ([Principi SOLID](Principi-SOLID)). Lo stesso vale per un tipo nuovo di oggetto non
consumabile, per esempio un'armatura: in più, bisogna decidere chi ne legge l'effetto, come fa
`Inventario.bonusArmaMigliore` per le armi.

## Un modo di salvare

Una classe che realizza `RepositoryPartita`, per esempio su XML o su database. Se sta nel package
`persistenza` può riusare `DatiPartita` e `MapperPartita`, e deve occuparsi solo di scrivere e
leggere. Poi si cambia la riga che crea il repository in `App`:

```java
private final RepositoryPartita repository = RepositoryPartitaJson.nellaCartellaUtente();
```

Gioco e schermate non se ne accorgono, perché conoscono solo l'interfaccia.

## Un'interfaccia diversa

Modello, regole e salvataggio non importano JavaFX. Un'interfaccia nuova usa `Partita` e
`Combattimento` come fa la finestra. Una partita da console, per esempio, comincerebbe così:

```java
Partita partita = FabbricaPartita.nuovaPartita("Nova", ClassePersonaggio.HACKER);
partita.leggiStoria().ifPresent(storia -> System.out.println(storia.testo()));
partita.viaggiaVerso(partita.destinazioni().getFirst());
if (partita.nemicoPresente()) {
    Combattimento scontro = partita.iniziaCombattimento();
    while (!scontro.isFinito()) {
        scontro.attacca().forEach(System.out::println);
    }
}
```

Le mosse restituiscono il diario come righe di testo, quindi una console le stampa e una pagina
web le mette in un elenco. Le regole (rotte valide, energia, fine dello scontro) restano dove sono
e valgono per tutte le interfacce. Una versione web o mobile avrebbe in più un salvataggio
diverso, che è il caso precedente.

## Una mossa di combattimento

Una mossa è un metodo di `Combattimento` più un pulsante in `SchermataCombattimento`. Il metodo
riusa i pezzi privati che già ci sono: `danno` calcola il colpo, `colpisci` lo applica e lo
scrive nel diario, `concludiTurno` fa rispondere il nemico e controlla chi è caduto. Con quattro
mosse fisse un metodo per mossa si legge meglio di una classe per mossa. Se le mosse diventassero
molte, o se dovessero sceglierle anche i nemici, le trasformerei in un'interfaccia `Mossa`
([Miglioramenti Futuri](Miglioramenti-Futuri)).

## Un tipo nuovo di evento nei luoghi

Oggi un luogo è tranquillo, ha una storia o ha un nemico, e `App.mostraLuogoCorrente()` decide cosa
mostrare. Un terzo tipo (un mercante, un enigma) richiederebbe un campo nuovo in `Luogo`, un metodo
in `Partita`, un ramo in `App` e una schermata. È il punto meno aperto del progetto, ed è una
scelta: con due tipi di evento due campi sono più semplici di una gerarchia. Al terzo tipo
conviene introdurre un'interfaccia `Evento`, con una realizzazione per tipo, e fare in modo che
`Luogo` tenga un evento solo.
