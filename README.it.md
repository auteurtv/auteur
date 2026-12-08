<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="logo/auteur-white.png"><img src="logo/auteur-black.png" alt="Auteur" width="120"></picture></p>

# Auteur

*by Nello*

**Italiano** · [English](README.md)

Una home per Fire TV e Google TV / Android TV. Mette davanti quello che guardi: film e serie dei servizi a cui sei abbonato, la guida TV, lo sport in diretta e le app che usi, con un aspetto di vetro, tranquillo. Al primo avvio guarda cosa c'è sul dispositivo (app, servizi, paese, lingua) e si prepara da sola.

## Cosa fa

- **Esplora**: Continua a guardare, Per te, le tue app e righe tue.
- **Film e Serie TV**: una riga "Popolari su …" per ogni servizio che hai; OK apre il titolo direttamente nell'app del servizio.
- **TV** (in Italia): la guida dei canali che guardi, aperti in RaiPlay, Mediaset Infinity o NOW.
- **Sport**: le partite di oggi dei tuoi campionati (Serie A, Premier League, LaLiga, Bundesliga, Ligue 1, coppe europee, NBA) e dove si vedono.
- **Continua a guardare** da Jellyfin, Emby, Plex, Trakt o Nuvio, e dalle app che lo segnalano alla TV.
- **Tasto Home**: da qualsiasi app riporta ad Auteur (premuto due volte, alla home di sistema).
- Salvaschermo, meteo, notifiche, PIN e modalità bambini, il telefono come telecomando, backup.

Sport e TV sono facoltativi: se non li scegli nella configurazione iniziale non compaiono da nessuna parte. Ogni altra funzione si spegne da Impostazioni → Avanzate → Funzioni.

## Dispositivi

- **Fire TV** con Fire OS 7 o successivo: Fire TV Stick 4K Max, 4K, Lite, HD (2024), Cube, televisori con Fire TV integrato. Le Stick più nuove con **Vega OS** non installano app fuori dall'Appstore: lì Auteur non funziona.
- **Google TV e Android TV** 9 o successivo (Chromecast con Google TV, Google TV Streamer, televisori e box).

## Installazione su Fire TV

1. **Opzioni sviluppatore.** Impostazioni → La mia Fire TV → Informazioni: premi 7 volte sul nome della Fire TV. Torna indietro: compare *Opzioni sviluppatore*.
2. **Downloader.** Dall'Appstore installa *Downloader* (gratis). Poi Impostazioni → La mia Fire TV → Opzioni sviluppatore → *Installa app sconosciute* → Downloader: **ON**.
3. **Auteur.** Apri Downloader, scrivi il codice **`8172707`** e premi Vai: Auteur si scarica. Premi *Installa*, poi *Apri*. Al posto del codice va bene anche l'indirizzo `auteurtv.github.io/auteur`.
4. **Configurazione.** Auteur ti guida: permessi (rispondi *Consenti*), i servizi che hai e, solo se ti interessano, sport (campionati, squadra) e TV.
5. **Tasto Home (una volta sola).** Su Fire TV il servizio che riporta ad Auteur si attiva con un telefono Android (o un computer) sulla stessa rete Wi-Fi. Auteur ti fa accendere *Debug ADB* e mostra un QR: inquadralo con la fotocamera del telefono e tocca **Attiva con questo telefono**. La prima volta il telefono scarica [Auteur Attiva](https://github.com/auteurtv/auteur/releases/download/attiva/AuteurAttiva.apk), un'app gratuita che fa tutto da sola. Quando la TV chiede *Consentire debug USB?*, scegli *Consenti*. Fatto: alla fine Auteur ti propone di spegnere di nuovo il debug.
   - Senza telefono Android: apri nel browser del computer l'indirizzo che mostra Auteur e incolla la riga che ti dà (Terminale su Mac, PowerShell su Windows).

Senza il passo 5 Auteur funziona lo stesso: si apre come una normale app da *Le tue app*.

## Installazione su Google TV e Android TV

1. Dal Play Store installa *Downloader* e consenti a Downloader di installare app sconosciute (Impostazioni → Sistema → … → *Installa app sconosciute*).
2. In Downloader scrivi il codice **`8172707`** (oppure l'indirizzo `auteurtv.github.io/auteur`), installa e apri Auteur.
3. Segui la configurazione. Il tasto Home:
   - sui box Android TV basta scegliere Auteur come **home predefinita** (lo chiede Auteur);
   - su Google TV attiva il **servizio di Auteur** in Accessibilità. Su Android 13 e successivi prima apri Info app di Auteur → ⋮ → *Consenti impostazioni con restrizioni*. Oppure usa la pagina col telefono Android o col computer, come su Fire TV.

## Aggiornamenti

Auteur controlla da sola se c'è una versione nuova: un avviso, un OK, e si installa. Dopo l'aggiornamento ti dice cosa è cambiato.

## Privacy

Niente account, niente statistiche, niente pubblicità. Con cosa parla l'app e cosa conserva è in [PRIVACY.md](PRIVACY.md).

## Lingue

Italiano e inglese (le altre lingue usano l'inglese).

## Dati

Dati e immagini di film e serie da [TMDB](https://www.themoviedb.org). Questo prodotto usa l'API di TMDB ma non è approvato né certificato da TMDB. Disponibilità in streaming da JustWatch, tramite TMDB. Partite e risultati da ESPN.
