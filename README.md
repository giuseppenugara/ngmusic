<p align="center">
  <img src="ngmusic-icona.png" alt="Icona di Ngmusic" width="120">
</p>

<h1 align="center">Ngmusic</h1>

<p align="center">
  Lettore musicale per la tua libreria locale, in un solo file HTML.<br>
  Nessuna installazione, nessun server, nessun account: i brani restano sul tuo computer.
</p>

<p align="center">
  <a href="https://giuseppenugara.github.io/ngmusic/"><strong>▶ Prova Ngmusic online</strong></a>
</p>

---

## Cos'è

Ngmusic è una web app che riproduce la musica salvata in una cartella del computer.
Scegli la cartella una volta e l'app costruisce la libreria; alla riapertura la ritrova
già pronta.

## Funzionalità

- **Libreria da cartella locale**: album, artisti e brani con le copertine, letti da MP3, M4A/AAC, FLAC, OGG, Opus e WAV
  (titolo, artista, album, traccia e copertina dai tag di MP3, M4A e FLAC; per gli altri formati dai nomi di cartelle e file)
- **Copertine** dai tag dei brani oppure dalle immagini nella cartella dell'album (`cover`, `folder`, `front`… in JPG, PNG, WebP o GIF)
- **Il disco che gira**: quando un brano suona, il vinile esce per metà dalla copertina e gira; in pausa rientra
- **Aggiorna** per trovare i file nuovi; «Rileggi tutto» nelle impostazioni rilegge anche tag e copertine
- **Modalità giradischi** a schermo intero, con lo schermo che resta acceso
- **Playlist salvate come file**: ogni playlist è un file `.m3u8` nella sottocartella `Playlist` della musica,
  leggibile anche da altri lettori (VLC, foobar2000…); Ngmusic legge anche le playlist `.m3u` create altrove
- **Web radio**: aggiungi nome e indirizzo dello stream; le stazioni sono salvate in `radio.json` nella cartella
  della musica. Mentre suona una radio compare una radiolina con il display e l'onda in movimento
- **Riproduzione**: coda, casuale, ripeti (tutto o un brano), precedente/successivo, volume, muto;
  riparte dal punto in cui avevi lasciato
- **Ricerca** in brani, album e artisti
- **Aspetto**: palette «Passatore Notte» con effetto vetro smerigliato; lo sfondo prende il colore
  della copertina in riproduzione
- **Una finestra sola**: se Ngmusic è già aperta, una seconda finestra si chiude da sola
- **Tasti multimediali** e comandi nella schermata di blocco (Media Session)
- **Scorciatoie da tastiera**: `Spazio` play/pausa, `Ctrl+←` / `Ctrl+→` (anche `Cmd` su Mac) brano precedente/successivo,
  `F` modalità giradischi, `Esc` per uscire, `/` per cercare

## Come si usa

1. Apri la [versione online](https://giuseppenugara.github.io/ngmusic/) con **Chrome** o **Edge**,
   oppure scarica `ngmusic.html` e aprilo dal computer
2. Non serve installare nulla
3. Scegli la cartella che contiene la tua musica e consenti a Chrome sia la **lettura** sia la **modifica**:
   la modifica serve a salvare playlist e radio nella cartella
4. Alle aperture successive basta «Riapri»: la libreria è già pronta

Se la cartella non si apre, la schermata iniziale mostra il motivo e propone di ricaricare l'app
o di usare la scelta semplice della cartella.

> La scelta della cartella con il permesso di modifica usa la File System Access API, disponibile nei
> browser basati su Chromium (Chrome, Edge, Brave, Opera). Negli altri browser c'è una scelta semplice
> della cartella: va ripetuta a ogni apertura e playlist e radio restano nella memoria del browser
> (le playlist si possono esportare in `.m3u`).

## Dove sono i dati

| Cosa | Dove |
|---|---|
| Playlist | `Playlist/*.m3u8` nella cartella della musica |
| Web radio | `radio.json` nella cartella della musica |
| Dati letti dai brani e copertine ridotte | memoria del browser (IndexedDB), per aprirsi più in fretta |
| Volume, ordinamento, ultimo brano | memoria del browser (localStorage) |

## Tecnologie

- HTML, CSS e JavaScript puri, senza framework né dipendenze, in un solo file
- File System Access API (`showDirectoryPicker`) per leggere la musica e scrivere playlist e radio
- Lettura dei tag ID3, FLAC e MP4 senza librerie
- IndexedDB e localStorage per i dati locali, Media Session API per i tasti multimediali
- Caratteri DM Sans e DM Mono incorporati nel file

## Privacy

Ngmusic funziona interamente nel browser: non invia dati e non usa server. L'unico traffico
internet sono gli stream delle web radio che aggiungi tu.

## Crediti

- Caratteri [DM Sans](https://github.com/googlefonts/dm-fonts) e DM Mono,
  rilasciati con licenza SIL Open Font License 1.1

## Autore

**Giuseppe Nugara** · [nglab.it](https://www.nglab.it)
