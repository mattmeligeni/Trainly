[English](README.md) | **Italiano**

<p align="center"><img src="Trainly/Assets.xcassets/AppIcon.appiconset/Unknown-2.png" width="110" alt="Trainly"></p>

# Trainly

<p align="center">
  <img src="https://img.shields.io/badge/iOS-17.6%2B-black?logo=apple" alt="iOS 17.6+">
  <img src="https://img.shields.io/badge/Swift-5-F05138?logo=swift&logoColor=white" alt="Swift 5">
  <img src="https://img.shields.io/badge/UI-SwiftUI%20%2B%20Combine-0A84FF" alt="SwiftUI">
  <img src="https://img.shields.io/badge/dipendenze-nessuna-success" alt="No dependencies">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licenza-PolyForm%20Strict%201.0.0-lightgrey" alt="License"></a>
</p>

<p align="center">
  <img src="Screens/IMG_1584.jpeg" width="13.5%" alt="Schermata di Trainly">
  <img src="Screens/IMG_1591.jpeg" width="13.5%" alt="Schermata di Trainly">
  <img src="Screens/IMG_1594.jpeg" width="13.5%" alt="Schermata di Trainly">
  <img src="Screens/IMG_1596.jpeg" width="13.5%" alt="Schermata di Trainly">
  <img src="Screens/IMG_1587.jpeg" width="13.5%" alt="Schermata di Trainly">
  <img src="Screens/IMG_1593.jpeg" width="13.5%" alt="Schermata di Trainly">
  <img src="Screens/IMG_1595.jpeg" width="13.5%" alt="Schermata di Trainly">
</p>

Trainly è un'app iOS nativa per viaggiare in treno in Italia. Riunisce Trenitalia, Italo e
Trenord in un'unica interfaccia: tracciamento dei treni in tempo reale, tabelloni di
partenze e arrivi, ricerca di orari e prezzi, mappe dei posti, avvisi di circolazione e
scioperi.

L'app non ha un backend né un account: legge le informazioni di viaggio pubbliche
direttamente dal dispositivo.

## In evidenza

- **Un modello, tre vettori.** I dati di ogni vettore confluiscono in un unico modello di
  viaggio, quindi tracciamento, preferiti e ricerca funzionano allo stesso modo ovunque.
- **Mappe dei posti.** Per le Frecce, gli Intercity e Italo: composizione completa del
  treno con posti liberi e occupati, fra due fermate qualsiasi del viaggio.
- **Ricerca biglietti.** Trenitalia e Italo affiancati, con filtri per numero di cambi e
  ordinamento per prezzo, durata o partenza; una ricerca dedicata Trenord per i regionali.
- **Pensata per la piattaforma.** Si adatta a iPhone Duo (layout a due colonne lontani
  dalla piega, barre sul lato), supporta Dynamic Type, VoiceOver e modalità scura.
- **Nessuna dipendenza.** Solo framework Apple, concorrenza Swift e cache locale.

## Requisiti

- iOS 17.6+, compilata con l'SDK di iOS 27
- Xcode con Swift 5, ciclo di vita SwiftUI
- Nessuna dipendenza di terze parti (SwiftUI, Foundation, Combine)

## Architettura

- **`MainTabView`**: cinque tab (Tabellone, Cerca, Utilità, Preferiti, Impostazioni)
  coordinate da **`AppRouter`**, che gestisce anche la navigazione fra tab (ad esempio
  da un avviso al treno a cui si riferisce).
- **Models**: tipi `Codable` tolleranti per ogni vettore e un modello normalizzato
  `TrainJourney`/`TrainStop`, mostrato da un'unica vista treno qualunque sia la fonte.
- **NetworkRequests**: un servizio async per ogni fonte dati, con errori tipizzati, così
  l'interfaccia distingue "offline" da "non trovato".
- **Views**: schermate SwiftUI; gli helper di layout per iPhone Duo sono in
  `DuoAdaptive.swift`.

### Il modello di viaggio normalizzato

`TrainJourney` si costruisce da ogni vettore con `init(trenitalia:)`, `init?(italo:)` e
`init?(trenord:)`. Ogni `TrainStop` ha orari programmati, previsti ed effettivi, il
binario (programmato o confermato) e gli indicatori di fermata effettuata, straordinaria
o soppressa. Gli orari previsti seguono un'unica regola per tutti i vettori
(*programmato + ritardo attuale*) e tutti gli orari sono in ora italiana, qualunque sia il
fuso del dispositivo.

## Funzionalità

### Tracciamento treni
- Ricerca per numero e vettore, con un controllo silenzioso sugli altri vettori quando il
  numero non viene trovato.
- Le corse con lo stesso numero in giorni diversi o da origini diverse sono distinte;
  preferiti e recenti riaprono esattamente la stessa corsa.
- Pagina di dettaglio con posizione, ritardo, binari, fermate soppresse e straordinarie,
  collegamento all'avviso di circolazione, aggiornamento automatico e ora dell'ultimo
  aggiornamento.

### Tabellone
- Partenze e arrivi di circa 2.400 stazioni, con ricerca che tollera accenti e
  abbreviazioni, stazioni recenti e preferite e aggiornamento ogni minuto.

### Ricerca biglietti e mappe dei posti
- Solo consultazione: l'acquisto avviene sui canali ufficiali dei vettori.
- Risultati ed errori separati per vettore: se uno non risponde, gli altri restano visibili.
- Mappe dei posti disegnate in modo nativo, carrozza per carrozza, con zoom e VoiceOver
  su ogni posto.

### Avvisi e scioperi
- Avvisi di circolazione Trenitalia con ricerca, avvisi in evidenza in cima e link che
  aprono il treno nell'app.
- Scioperi ferroviari dal Ministero dei Trasporti, divisi in oggi, prossimi 7 giorni e
  più avanti.

### Preferiti e impostazioni
- Treni preferiti raggruppati per vettore; vettore predefinito e tema dell'app;
  segnalazioni inviate tramite il menu di condivisione.

## Struttura del progetto

```
Trainly/
  TrainlyApp.swift          Entry point dell'app
  MainTabView.swift         Tab bar e navigation stack di Utilità
  Models/                   Modelli Codable, viaggio normalizzato, store
  NetworkRequests/          Un servizio per fonte dati
  Views/                    Schermate SwiftUI e helper condivisi
  Assets.xcassets/          Icona dell'app e loghi dei vettori
```

## Disclaimer

Trainly è un progetto indipendente e non è affiliato a Trenitalia, Italo, Trenord, RFI o
al Ministero dei Trasporti. Le informazioni sono mostrate come fornite dalle fonti
pubbliche e possono essere imprecise o non disponibili. La ricerca biglietti è solo
consultazione.

## Licenza

Codice consultabile con la [PolyForm Strict License 1.0.0](LICENSE): si può leggere ed eseguire per scopi non
commerciali; non si può modificare, ridistribuire né pubblicare senza permesso scritto. Il nome "Trainly" e la sua
icona sono riservati. Nomi e loghi dei vettori appartengono ai rispettivi titolari.

---

<sub>© 2026 [Mattia Meligeni](https://mattiameligeni.com)</sub>
