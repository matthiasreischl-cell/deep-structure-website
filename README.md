# Deep Structure CT — Website

Website von Deep Structure Creative Technologies (kurz Deep Structure CT) auf [deepstructure.world](https://deepstructure.world/) (GitHub Pages).
Reines HTML, CSS und JavaScript als ES-Module, ohne Build-Schritt.

Der gemeinsame Auftritt lautet „DEEP STRUCTURE CT / Creative Technologies / Musik · Games · Software · Web“.
Die Musik erscheint weiterhin unter dem Künstlernamen Deep Structure; Produktnamen bleiben eigenständig.

## Ablauf

1. **Startseite:** Das Deep-Structure-Logo schwebt in 3D über dunklem Wasser. Die Ringe drehen sich
   waagrecht um das Dreieck (wie eine Armillarsphäre). Beim Klick taucht das Logo ein, und die Wellen
   laufen hinter „The World you step into.“ aus.
2. **Welt:** Nach dem Eintreten (Adresse `#inside`) stehen vier Objekte im Wald:
   - **Musik:** Bassbox mit Signalring, öffnet das Deep Structure Radio (Live-Stream über Asura Hosting).
   - **Vinyl:** Platte mit Deep-Space-Label; elasticStage-Link zur veröffentlichten Vinyl.
   - **Apps & Spiele:** Kartenstapel; öffnet Teaser-Video, Clash of the Universe, Monsterjäger,
     Mastering Studio (`/studio/`) und den Private AI Trading Bot. „Demo spielen“ bei Monsterjäger
     öffnet die Browser-Demo (`https://game.deepstructure.world/`, eigener Server) in einem eigenen Fenster über der Welt.
     Monsterjäger ist als Serie aus vier Spielen angelegt: `series` in `data/world-data.js` zeigt die Teile mit ihrem Schwerpunkt (Teil I „Der Ursprung“ spielbar, II bis IV in Planung).
   - **Comics:** Heftstapel; öffnet die Comic-Ausgaben (Einträge in `comics` in `data/world-data.js`, Seite `/comics/`).
   - **Videos:** Röhrenfernseher, auf dem die Vorschaubilder durchlaufen; öffnet die Video-Bibliothek mit
     großem Player oben und allen Videos darunter (Musikvideos, Trailer & Teaser). Inhalte in `videos`
     in `data/world-data.js`, dazu die Seite `/videos/` für Suchmaschinen.
   - **Webshop:** Vitrine mit wechselnden Produkten. Solange `shop.open` in `data/world-data.js`
     auf `false` steht, zeigt sie „Im Aufbau“ und verweist auf die Vinyl.
3. **Hintergrundmusik:** Lautsprecher-Knopf unten rechts. Vier Klavierstücke im Loop, leise.
   Pausiert, solange Radio oder ein Video läuft.

Neu laden beginnt immer wieder bei der Startseite. Direkt in die Welt geht es nur bei der Rückkehr
von Impressum oder Datenschutz innerhalb von 30 Minuten.

## Wichtige Dateien

- `index.html`: Startseite, Übergang und Welt-Grundgerüst; Meta- und Vorschau-Angaben (Open Graph)
- `landing-3d.js` / `landing-3d.css`: 3D-Startseite (Three.js, WebGL2). Ohne WebGL2 übernehmen
  `symbol-v2.js` und der Wasser-Shader in `app.js`.
- `app.js`: Wasser-Shader und Eintritt; setzt `#inside` und löst `deepstructure:entered` aus
- `world.js`: Objekte, Navigation, Fenster (Radio, Vinyl, Apps & Spiele, Webshop), Radio-Steuerung
- `data/world-data.js`: Inhalte und Links (Vinyl, Shop, Kanäle, Radio, Projekte)
- `music.js` / `music.css`: Hintergrundmusik, Medientasten, Anzeige „On Air · Stop“ für das Radio
- `fonts.css`: selbst gehostete Schriften (Cormorant Garamond, Inter; OFL-Lizenzen in `assets/fonts/`)
  und Farb-/Bewegungs-Tokens
- `polish.css`: Schrift, Farben, Fenster und Knöpfe der Welt (wird nach den Grund-Stylesheets geladen)
- `speaker.css`, `projects.css`, `shop.css`: Bassbox, Kartenstapel und Projekt-Ansicht, Vitrine
- `styles.css`, `world.css`, `radio.css`, `story-world.css`: Grundlayout von Startseite und Welt
- `studio/`: Deep Structure Mastering Studio (eigene Web-App)
- `spiele/monsterjaeger/`: nur noch eine Weiterleitung. Monsterjäger läuft auf eigenem Server unter
  `https://game.deepstructure.world/`. Neue Fassung: im Spielordner `python3 tools/build_web.py <Ziel>`
  ausführen und den Ordner auf den Server laden (siehe Upload-Anleitung des Servers). In `data/world-data.js`
  steht beim Projekt der Eintrag `play`, der den Knopf „Demo spielen“ erzeugt.
- `impressum.html`, `datenschutz.html`, `legal.css`: Rechtliches
- `manifest.webmanifest`, `favicon.ico`, `assets/icons/`: App-Symbol für Startbildschirm und Browser
- `robots.txt`, `sitemap.xml`: für Suchmaschinen

Three.js liegt lokal unter `assets/vendor/three/`; es werden keine Skripte von fremden Servern geladen.

## Neues Video eintragen

1. MP4 (H.264) nach `assets/videos/` legen, am besten unter 50 MB (GitHub erlaubt höchstens 100 MB pro Datei).
   Große Dateien vorher verkleinern, zum Beispiel auf 720p:
   `ffmpeg -i quelle.mp4 -vf scale=1280:-2 -c:v libx264 -crf 26 -c:a aac -b:a 128k -movflags +faststart ziel.mp4`
2. Vorschaubild (16:9, WebP) daneben legen.
3. In `data/world-data.js` bei `videos` oben einen Eintrag ergänzen (`src` und `poster`).
   Videos, die nur auf YouTube oder TikTok liegen, bekommen statt `src` eine `url` und öffnen dort.
4. In `videos/index.html` einen Eintrag ergänzen (für Google).

## Lokale Vorschau

```bash
python3 -m http.server 8080
```

Dann `http://localhost:8080` öffnen.

## Shop freischalten

Sobald der Shopify-Shop ohne Passwort erreichbar ist:

1. In `data/world-data.js` `open: true` setzen.
2. In `impressum.html` den auskommentierten Link zum Kontaktformular wieder einblenden.
