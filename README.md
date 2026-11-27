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

- **Libreria da cartella locale**: legge i brani (MP3, AAC…) con la File System Access API
- **Aggiorna** per rileggere la cartella e trovare i file nuovi
- **Playlist** personalizzate
- **Riproduzione**: casuale, ripeti, precedente/successivo, muto
- **Modalità giradischi** a schermo intero
- **Scorciatoie da tastiera**: `Spazio` play/pausa, `Ctrl+←` / `Ctrl+→` brano precedente/successivo, `F` modalità giradischi, `Esc` per uscire
- **Memoria locale**: libreria e impostazioni salvate nel browser (IndexedDB e localStorage)

## Come si usa

1. Apri la [versione online](https://giuseppenugara.github.io/ngmusic/) con **Chrome** o **Edge**,
   oppure scarica `ngmusic.html` e aprilo dal computer
2. Non serve installare nulla
3. Scegli la cartella che contiene la tua musica

> La scelta della cartella usa la File System Access API, oggi disponibile nei browser
> basati su Chromium (Chrome, Edge, Brave, Opera). Safari e Firefox non la supportano.

## Tecnologie

- HTML, CSS e JavaScript puri, senza framework né dipendenze
- File System Access API (`showDirectoryPicker`)
- IndexedDB e localStorage per i dati locali
- Caratteri DM Sans e DM Mono incorporati nel file

## Privacy

Ngmusic funziona interamente nel browser: non invia dati e non carica nulla da internet.

## Crediti

- Caratteri [DM Sans](https://github.com/googlefonts/dm-fonts) e DM Mono,
  rilasciati con licenza SIL Open Font License 1.1

## Autore

**Giuseppe Nugara** · [nglab.it](https://www.nglab.it)
