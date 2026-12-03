<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="logo/auteur-white.png"><img src="logo/auteur-black.png" alt="Auteur" width="120"></picture></p>

# Auteur

*by Nello*

[Italiano](README.it.md) · **English**

A home screen for Fire TV and Google TV / Android TV. It puts what you watch first: films and series from the services you subscribe to, the TV guide, live sport and the apps you use, in a calm, glassy look. On first start it looks at what's on the device (apps, services, country, language) and sets itself up.

## What it does

- **Explore**: Continue watching, For you, your apps and your own rows.
- **Films and Series**: a "Popular on …" row for each service you have; OK opens the title straight in the service's app.
- **TV** (in Italy): the guide of the channels you watch, opened in RaiPlay, Mediaset Infinity or NOW.
- **Sport**: today's matches of your leagues (Serie A, Premier League, LaLiga, Bundesliga, Ligue 1, European cups, NBA) and where to watch them.
- **Continue watching** from Jellyfin, Emby, Plex or Trakt, and from the apps that report it to the TV.
- **Home button**: from any app it brings you back to Auteur (pressed twice, to the system's home).
- Screensaver, weather, notifications, PIN and kids mode, the phone as a remote, backup.

Sport and TV are optional: if you don't choose them in the setup they appear nowhere. Every other feature can be switched off in Settings → Advanced → Features.

## Devices

- **Fire TV** with Fire OS 7 or later: Fire TV Stick 4K Max, 4K, Lite, HD (2024), Cube, TVs with Fire TV built in. The newest Sticks with **Vega OS** don't install apps from outside the Appstore: Auteur can't run there.
- **Google TV and Android TV** 9 or later (Chromecast with Google TV, Google TV Streamer, TVs and boxes).

## Installing on Fire TV

1. **Developer options.** Settings → My Fire TV → About: press the Fire TV's name 7 times. Go back: *Developer Options* appears.
2. **Downloader.** Install *Downloader* (free) from the Appstore. Then Settings → My Fire TV → Developer Options → *Install unknown apps* → Downloader: **ON**.
3. **Auteur.** Open Downloader, type the code **`8172707`** and press Go: Auteur downloads. Press *Install*, then *Open*. The address `auteurtv.github.io/auteur` works too, instead of the code.
4. **Setup.** Auteur guides you: permissions (answer *Allow*), the services you have and, only if you want them, sport (leagues, team) and TV.
5. **Home button (just once).** On Fire TV the service that brings you back to Auteur is switched on from a computer or an Android phone on the same Wi-Fi. Auteur shows an address: open it in the computer's browser and paste the line it gives you (Terminal on a Mac, PowerShell on Windows). On the TV accept *Allow USB debugging?* with *Always allow*. Done: at the end Auteur offers to turn debugging off again.

Without step 5 Auteur still works: it opens like a normal app from *Your Apps*.

## Installing on Google TV and Android TV

1. Install *Downloader* from the Play Store and let it install unknown apps (Settings → System → … → *Install unknown apps*).
2. In Downloader type the code **`8172707`** (or the address `auteurtv.github.io/auteur`), install and open Auteur.
3. Follow the setup. The Home button:
   - on Android TV boxes, choose Auteur as the **default home** (Auteur asks);
   - on Google TV switch on **Auteur's service** in Accessibility. On Android 13 and later first open Auteur's App info → ⋮ → *Allow restricted settings*. Or use the page from a computer, as on Fire TV.

## Updates

Auteur checks for a new version by itself: a notice, one OK, and it installs. After the update it tells you what changed.

## Privacy

No account, no analytics, no ads. What the app talks to and what it keeps is in [PRIVACY.md](PRIVACY.md).

## Languages

Italian and English (other languages use English).

## Data

Film and series data and images from [TMDB](https://www.themoviedb.org). This product uses the TMDB API but is not endorsed or certified by TMDB. Streaming availability from JustWatch, through TMDB. Matches and results from ESPN.
