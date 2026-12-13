# DartCam – Darts-Scorer mit Kamera & Online-Modus

Web-App (eine Datei: `index.html`), läuft im Handy-Browser – keine Installation nötig.

## Funktionen
- **X01** (301 / 501 / 701), Double Out oder Single Out, Bust-Erkennung, Legs, 3-Dart-Average, Checkout-Vorschläge
- **Eingabe**: Zahlentasten (Single/Double/Triple), Antippen einer Dartscheibe oder **automatisch per Kamera**
- **Kamera-Erkennung**: Handy fest vor der Scheibe aufstellen → „Kalibrieren“ → die 4 Punkte auf den äußeren
  Doppelring bei 20, 6, 3 und 11 ziehen → „Fertig“. Danach erkennt die App neue Darts per Bildvergleich,
  schätzt die Spitze und trägt die Punkte ein. Darts ziehen (große Bewegung) wird automatisch ignoriert.
  Falsch erkannt? „Zurück“ und manuell eingeben.
- **Online gegen Freunde**: „Online-Spiel erstellen“ → Raum-Code/Link teilen → Freunde treten bei.
  Verbindung direkt zwischen den Geräten (WebRTC über PeerJS), kein eigener Server nötig.
  Jeder wirft auf seine eigene Scheibe, die Punkte werden live synchronisiert.

## Starten
Die Kamera funktioniert nur über **HTTPS** (oder localhost). Am einfachsten:
GitHub Pages aktivieren, dann im Handy `https://<user>.github.io/<repo>/darts/` öffnen
und über „Zum Home-Bildschirm“ wie eine App speichern.

Lokal testen: `python3 -m http.server -d darts 8000` → http://localhost:8000

## Tipps für gute Erkennung
- Handy mit Halter/Stativ, ca. 1–1,5 m vor der Scheibe, möglichst frontal, leicht seitlich versetzt
- Gleichmäßige Beleuchtung (Ring-Licht ideal), Scheibe sollte einen großen Teil des Bildes füllen
- Regler „Empfindlich ↔ Robust“ anpassen, falls Darts übersehen oder Fehlauslösungen entstehen
