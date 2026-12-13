# DartCam – Darts-Scorer mit Kamera & Online-Modus

Web-App (eine Datei: `index.html`), läuft im Handy-Browser – keine Installation nötig.

## Funktionen
- **Spielmodi**: X01 (301/501/701, Single/Double In, Single/Double Out, First to X Legs), **Cricket**, **Training** (Rund um die Uhr)
- **Eingabe**: Aufnahme-Summe (schnellste Eingabe), einzelne Darts (Single/Double/Triple), Antippen einer Scheibe oder **automatisch per Kamera**
- **Statistiken** (bleiben auf dem Gerät gespeichert): 3-Dart-Durchschnitt, First 9, Checkout-%, High Finish, 60+/100+/140+/180, MPR (Cricket), Trefferquote (Training), Verlaufskurve
- **Kamera-Erkennung**: eigener Tab „Kamera“ zum Einrichten und mit Testwürfen. Handy fest vor der Scheibe aufstellen → „Kalibrieren“ →
  4 Punkte auf den äußeren Doppelring bei 20, 6, 3 und 11 ziehen. Danach werden neue Darts per Bildvergleich erkannt.
  Darts ziehen (große Bewegung) wird ignoriert. Falsch erkannt? „Zurück“ und manuell eingeben.
- **Online gegen Freunde**: Spiel wählen → „Online mit Freunden“ → Code/Link teilen → Freunde treten über „Beitreten“ bei.
  Verbindung direkt zwischen den Geräten (WebRTC über PeerJS), kein eigener Server nötig.
- **Live-Kamerabild**: Im Online-Spiel auf „📹 Kamera“ tippen – ist ein Mitspieler am Wurf, siehst du sein Board live.

## Starten
Die Kamera funktioniert nur über **HTTPS** (oder localhost). Am einfachsten:
GitHub Pages aktivieren, dann im Handy `https://<user>.github.io/<repo>/darts/` öffnen
und über „Zum Home-Bildschirm“ wie eine App speichern.

Lokal testen: `python3 -m http.server -d darts 8000` → http://localhost:8000

## Tipps für gute Erkennung
- Handy mit Halter/Stativ, ca. 1–1,5 m vor der Scheibe, möglichst frontal, leicht seitlich versetzt
- Gleichmäßige Beleuchtung (Ring-Licht ideal), Scheibe sollte einen großen Teil des Bildes füllen
- Regler „Empfindlich ↔ Robust“ anpassen, falls Darts übersehen oder Fehlauslösungen entstehen
