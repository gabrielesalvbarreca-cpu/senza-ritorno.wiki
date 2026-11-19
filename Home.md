# Senza Ritorno — gioco di ruolo narrativo di fantascienza

Progetto d'esame di **Metodologie di Programmazione**, A.A. 2025/26, Università di Camerino.
Autore: **Gabriele Barreca**, matricola **122629**. Package radice: `it.unicam.cs.mpgc.rpg122629.senzaritorno`.

## Il progetto

- **Tipo di gioco.** Un gioco di ruolo per un giocatore, con esplorazione e combattimento a turni.
- **Ambientazione.** Fantascienza. Si parte dalla Terra con un nome, una classe e uno stimolante
  in tasca, e si attraversa una piccola galassia di pianeti e stazioni spaziali. Alcune tappe
  raccontano un pezzo di storia e lasciano un oggetto, altre sono sorvegliate da un nemico. Si
  vince sconfiggendo la Sentinella al Confine del Vuoto, si perde cadendo in battaglia.
- **Obiettivo.** Il gioco è il contesto, non il fine. L'obiettivo è un programma diviso per
  responsabilità, in cui le regole non dipendono né dall'interfaccia né dal salvataggio, che si
  può estendere senza riscrivere quello che c'è e che è verificato da test automatici.

![Schermata di esplorazione](immagini/3-esplorazione.png)

## Indice della Wiki

| Pagina | Di cosa parla |
|---|---|
| [Requisiti e Traccia](Requisiti-e-Traccia) | Cosa chiede la specifica e dove il progetto lo soddisfa |
| [Funzionalità](Funzionalità) | Cosa può fare chi gioca: classi, galassia, combattimento, salvataggio |
| [Architettura](Architettura) | Come è diviso il programma e in che direzione vanno le dipendenze |
| [Responsabilità delle Classi](Responsabilità-delle-Classi) | Di cosa si occupa ciascuna delle 30 classi e interfacce |
| [Interfacce e Astrazioni](Interfacce-e-Astrazioni) | Classi astratte, interfacce, record, enum e il perché di ognuno |
| [Principi SOLID](Principi-SOLID) | I cinque principi, con esempi dal codice e limiti dichiarati |
| [Persistenza dei Dati](Persistenza-dei-Dati) | Come sono organizzati i dati e come si salva e si carica una partita |
| [Interfaccia Grafica](Interfaccia-Grafica) | Le schermate JavaFX, la navigazione e lo stile |
| [Estendibilità](Estendibilità) | Come si aggiungono luoghi, classi, oggetti, salvataggi e interfacce |
| [Problemi e Soluzioni](Problemi-e-Soluzioni) | I problemi incontrati e come li ho risolti |
| [Uso dell'AI](Uso-dell'AI) | Dichiarazione dettagliata sull'uso di strumenti di Intelligenza Artificiale |
| [Miglioramenti Futuri](Miglioramenti-Futuri) | Cosa si potrebbe aggiungere e dove andrebbe nel codice |
| [Strumenti e Metodologie](Strumenti-e-Metodologie) | Strumenti usati e metodo di lavoro |

## Avvio rapido

```bash
git clone https://github.com/gabrielesalvbarreca-cpu/senza-ritorno.git
cd senza-ritorno
./gradlew build
./gradlew run
```

Su Windows i comandi sono `.\gradlew.bat build` e `.\gradlew.bat run`. Basta un JDK 17 o
successivo per avviare Gradle: il JDK 25 richiesto dal progetto, se manca, lo scarica Gradle
(vedi [Strumenti e Metodologie](Strumenti-e-Metodologie)).

## In breve

| | |
|---|---|
| Linguaggio | Java 25 |
| Build | Gradle 9.4.1, con il wrapper incluso nel repository |
| Interfaccia | JavaFX 25, schermate costruite da codice, foglio di stile CSS |
| Persistenza | Un file JSON scritto con Gson, dietro l'interfaccia `RepositoryPartita` |
| Codice | 30 classi e interfacce, circa 1.700 righe |
| Test | 52 test JUnit 6 (Jupiter), eseguiti da `./gradlew build` |

Per l'uso del programma basta il [README](https://github.com/gabrielesalvbarreca-cpu/senza-ritorno#readme);
questa Wiki descrive le scelte di progetto e il perché.
