Questa pagina descrive il gioco dal punto di vista di chi gioca. Come è fatto il codice che lo
realizza è nelle pagine successive.

## Una partita, dall'inizio alla fine

1. Dal **menu principale** si sceglie *Nuova partita*, oppure *Carica partita* per riprendere un
   viaggio salvato. Il pulsante di caricamento è attivo solo se un salvataggio esiste.
2. Nella **creazione del personaggio** si scrive un nome e si sceglie una delle quattro classi.
   Sotto la scelta compaiono la descrizione e le statistiche della classe. Senza nome il viaggio
   non parte e la schermata lo segnala.
3. Si parte dalla **Terra**, dove si legge la prima storia e si riceve la Pistola Laser.
4. Nell'**esplorazione** si sceglie uno dei luoghi collegati a quello in cui ci si trova. Arrivati,
   può aprirsi una storia (un messaggio con il racconto e l'oggetto ricevuto) oppure uno scontro.
5. Lo **scontro** si gioca una mossa alla volta, finché uno dei due cade. A scontro finito il
   pulsante *Continua* riporta al gioco.
6. Dall'esplorazione si apre l'**inventario** o si **salva** la partita.
7. La partita finisce con la **vittoria**, quando cade la Sentinella del Vuoto, o con la
   **sconfitta**, quando cade il giocatore. Un messaggio chiude il viaggio e si torna al menu.

## Le classi

Ogni classe parte con statistiche diverse. Salute ed energia calano durante il viaggio e non
si ricaricano da sole: la salute risale solo con gli oggetti curativi, l'energia non risale.

| Classe | Descrizione | Salute | Energia | Attacco | Difesa |
|---|---|---|---|---|---|
| Pilota | Veloce ed evasivo, corazza leggera | 90 | 110 | 14 | 10 |
| Ingegnere | Equilibrato, si affida ai suoi congegni | 95 | 100 | 12 | 14 |
| Soldato | Resistente e forte, poca energia | 120 | 80 | 16 | 16 |
| Hacker | Molto danno e molta energia, ma fragile | 80 | 130 | 18 | 8 |

L'energia serve per il colpo potente: chi ne ha di più può usarlo più volte.

## La galassia

```
         Stazione Alfa
        /             \
  Terra                Relè Nexus --- Confine del Vuoto
        \             /
           Zeta-7
```

Le rotte si percorrono nei due sensi. Dalla Terra al Relè Nexus ci sono due strade, e su
ognuna c'è un nemico: almeno uno scontro prima della meta è obbligatorio.

| Luogo | Cosa ci si trova |
|---|---|
| Terra | La storia *Partenza*, che lascia la Pistola Laser (+8 all'attacco) |
| Stazione Alfa | Il Pirata Spaziale (salute 70, attacco 14, difesa 8) |
| Zeta-7 | Il Drone di Pattuglia (salute 40, attacco 10, difesa 6) |
| Relè Nexus | La storia *Recupero*, che lascia un Medikit (cura 30) |
| Il Confine del Vuoto | La Sentinella del Vuoto (salute 110, attacco 18, difesa 12) |

Ogni evento accade **una volta sola**: una storia letta o un nemico sconfitto non si ripresentano,
e il luogo resta tranquillo. Si può tornare indietro lungo le rotte, ma nei luoghi già completati
non succede più nulla.

## Il combattimento

Arrivati in un luogo sorvegliato, lo scontro comincia subito: non si può fuggire. A ogni turno il
giocatore sceglie una mossa e poi il nemico, se è ancora in piedi, risponde con un attacco.

| Mossa | Effetto |
|---|---|
| Attacca | Un colpo normale |
| Colpo potente | Un colpo a danno doppio; costa 30 di energia ed è spento se l'energia non basta |
| Difenditi | Nessun colpo, ma in questo turno il nemico fa metà danno |
| Usa oggetto | Usa il primo oggetto consumabile dell'inventario; il nemico risponde lo stesso |

Il danno non ha parti casuali: un colpo fa **attacco di chi colpisce − difesa di chi lo subisce**,
e sempre almeno 1. L'attacco del giocatore comprende il bonus dell'arma migliore che ha con sé.

Un esempio, quello della schermata qui sotto: un Pilota con la Pistola Laser ha attacco 14 + 8 = 22.
Contro il Pirata Spaziale (difesa 8) fa 14 danni, 28 con il colpo potente. Il Pirata (attacco 14)
contro la difesa 10 del Pilota fa 4 danni, 2 se il Pilota si difende.

![Uno scontro in corso](immagini/5-combattimento.png)

Il diario elenca ogni colpo, le barre mostrano la salute dei due combattenti e i pulsanti si
accendono e si spengono a seconda di cosa si può fare. Quando uno dei due cade, le mosse si
spengono e resta solo *Continua*. Se vince il giocatore, il luogo diventa tranquillo; se perde,
la partita finisce.

## Oggetti e inventario

| Oggetto | Tipo | Effetto | Come si ottiene |
|---|---|---|---|
| Stimolante | Consumabile | Restituisce 20 punti salute | Si ha fin dalla partenza |
| Pistola Laser | Arma | +8 all'attacco finché la si porta | Storia della Terra |
| Medikit | Consumabile | Restituisce 30 punti salute | Storia del Relè Nexus |

Un'arma agisce da sola finché sta nell'inventario; se le armi sono più d'una conta solo la
migliore. Un consumabile si usa in battaglia con *Usa oggetto* e poi sparisce. La cura non porta
mai la salute oltre il massimo della classe. La schermata dell'inventario elenca ogni oggetto
con la sua descrizione.

## Salvataggio e caricamento

- Si salva con il pulsante *Salva* dell'esplorazione, in qualsiasi momento fuori dagli scontri.
  C'è un solo salvataggio: quello nuovo sostituisce il precedente.
- Il salvataggio conserva il personaggio (nome, classe, salute, energia, inventario), il luogo
  in cui si trova e i luoghi già completati.
- Si carica dal menu principale. Se il file manca o è rovinato compare un messaggio d'errore e
  si resta nel menu.
- Dopo una sconfitta il salvataggio resta: si può riprendere dall'ultimo punto salvato.

Dove finisce il file e com'è fatto è descritto in [Persistenza dei Dati](Persistenza-dei-Dati).

## Cosa non c'è, per scelta

Esperienza e livelli, più salvataggi, salvataggio durante uno scontro, fuga, nemici con mosse
proprie, scelta dell'oggetto da usare. Avrebbero fatto crescere il gioco senza aggiungere nulla
di nuovo al progetto software. Per ognuna, la pagina [Miglioramenti Futuri](Miglioramenti-Futuri)
spiega dove andrebbe nel codice.
