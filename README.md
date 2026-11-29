# Apple Music Barcodes/ISRCs

Improved fork of [ToadKing/apple-music-barcode-isrc](https://github.com/ToadKing/apple-music-barcode-isrc).

Allows reading barcodes, ISRCs, and other metadata from Apple Music release pages. Click the small green-outlined button in the upper-left corner of Apple Music to open the metadata panel.

## Fork changes

- Dark themed metadata panel
- Selectable/copyable text
- Column alignment: Track and ISRC centered; Title, Artist, and Composer left-aligned
- Composer column hidden by default with a Show Composer / Hide Composer button
- One-click **Copy ISRCs** button that copies all ISRCs, one per line
- One-click **Copy Tracklist** button that copies MusicBrainz Track Parser format: `No. Title - Artist`
- Improved styling and error handling
- More robust Apple Music token detection
- Works on Wayback Machine snapshots of Apple Music album pages (reads barcode/ISRCs of removed albums from the archived page)
- On removed releases (Apple returns 404) automatically reads barcode/ISRCs from the newest 2019-2022 Wayback Machine snapshot, if one exists

## Installing

Install [the userscript](https://raw.githubusercontent.com/karpuzikov/apple-music-barcode-isrc/master/apple-music-barcode-isrc.user.js) with Tampermonkey, Violentmonkey, or another compatible userscript manager.

## Upstream

Original project: [ToadKing/apple-music-barcode-isrc](https://github.com/ToadKing/apple-music-barcode-isrc)
