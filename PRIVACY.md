# Privacy

Auteur has no account of its own, no analytics, no crash reporting and no ads. It keeps its settings on the TV. Below is every service it talks to, and why.

## Always

| Service | What for | What it receives |
|---|---|---|
| The project's TMDB server (a Cloudflare Worker), or TMDB directly with your own key | Films, series, posters, where to watch | The titles and lists asked for, your language and country |
| image.tmdb.org | Posters and backdrops | The picture's address |
| ESPN (site.api.espn.com, a.espncdn.com) | Matches, results, standings, team crests | The competition and day |
| Open-Meteo | Weather | The city's coordinates |
| ipapi.co | Your approximate city, for the weather, when you didn't choose one | Your public IP address (as with any request) |
| Bing | The picture of the day, if you choose it as wallpaper | Your language |
| The project's remote configuration (GitHub) | TV rights rules and guide sources, fixed without an update | Nothing beyond the request |

## Only when you use the feature

| Service | When |
|---|---|
| iptv-epg.org, epgshare01.online | TV guide (Italy) |
| News feeds (one from your country, and the ones you add) | Headlines in the screensaver |
| Wikidata | Opening a title straight inside Netflix or Disney+ |
| Cinemeta (Stremio) | Only when TMDB is unreachable |
| Google Play pages | Looking for an app's cover picture |
| ipwho.is, speed.cloudflare.com | Settings → Connection: public IP and speed test |
| Nuvio Sync (api.nuvio.tv) | Only if Nuvio is on the TV and you link your Nuvio account: Continue watching and suggestions in For you; the access token stays on the TV |
| Trakt.tv, your Jellyfin / Emby / Plex server, plex.tv | Only if you link them; the access token stays on the TV |
| GitHub | Checking for updates |

## On the TV

- Settings, dock, rows, folders, the services and channels you chose: in the app's private storage.
- Tokens for Nuvio, Trakt, Jellyfin, Emby or Plex: in the app's private storage, **not** in backups.
- Backups: a file in Download, only when you make one.
- While you use the phone features (remote, typing, wallpaper, backup), the TV runs a small web page on your home network, reachable with a one-time code from the QR. It stops when you close it.
- The same while you set up the Home button, from an Android phone or a computer. On the phone, the page's button opens Auteur Attiva (below). On a computer, the page gives the one line to paste, which downloads Android's official tools from Google (dl.google.com) on your computer and grants Auteur the permissions below. Nothing else is sent anywhere.

## Permissions

- **Accessibility service**: to bring Auteur back when the system's home opens (Home button, standby), to show notices over other apps and to cover the system screensaver. It looks only at which app is in front; the one screen it reads is the system's App info page, when you ask Auteur to force-stop an app or clear its cache, to select the right button for you.
- **Secure settings** (granted once from an Android phone or a computer, on Fire TV and optionally elsewhere): to switch its own accessibility service on, and back on after a system update; to turn ADB debugging off again when you ask.
- **TV listings** (optional): to read other apps' "continue watching" (Watch Next).
- **Notifications access** (optional): to show other apps' notifications and what's playing.
- **Location** (optional): only to read the Wi-Fi network's name in Settings → Connection.
- **Pictures** (optional): your own wallpapers.
- **Bluetooth**: to list and connect headphones.
- **System settings**: to change when the screensaver starts (Settings → Screensaver → Starts after) and, on touch screens, the brightness.
- **Install packages**: to install its own updates, after you confirm.

## Auteur Attiva (the phone app)

- It connects only to your TV, at the address in the page's link, and only on your home network (private addresses). The TV asks you to allow it (*Allow USB debugging?*).
- On the TV it runs only the commands that give Auteur the permissions above, then it disconnects.
- It keeps its own key, the one the TV allows, in its private storage on the phone. No account, no analytics: nothing is sent anywhere else. You download it from this repository's releases on GitHub.
