# Facecam Avatar

Webcam an – statt deinem Gesicht sieht man eine Comic-Figur, die deinen Kopf, Blinzeln,
Mund (Reden), Lächeln, Augenbrauen und Blickrichtung nachmacht. Wie eine Facecam, nur ohne Gesicht.

## Starten
1. `index.html` in **Chrome oder Edge** öffnen (Doppelklick reicht).
2. „Kamera starten“ klicken und den Zugriff erlauben.
3. Figur, Farbe und Hintergrund rechts einstellen.

Die Gesichtserkennung (Google MediaPipe) läuft komplett lokal im Browser – es wird kein Bild hochgeladen.
Beim ersten Start braucht es Internet, um die Erkennung zu laden.

## In OBS / Streamlabs einbauen
- **Variante A (einfach):** Button „OBS-Modus“ drücken → in OBS *Fensteraufnahme* auf das Browserfenster
  → Rechtsklick → *Filter* → *Chroma Key* (Grün).
- **Variante B (durchsichtig):** Mit einem kleinen lokalen Server starten
  (`python -m http.server` in diesem Ordner), dann in OBS eine *Browser-Quelle* mit
  `http://localhost:8000/?obs&bg=transparent` anlegen, Größe 1280×720.
  Wichtig: Die Kamera kann immer nur von einem Programm gleichzeitig benutzt werden.

## URL-Parameter
| Parameter | Bedeutung |
|---|---|
| `?obs` | Nur die Figur zeigen, Kamera startet automatisch |
| `bg=transparent` / `bg=color` / `bg=camera` | Hintergrund |
| `figur=blob` / `smiley` / `cat` / `ghost` / `robot` | Figur |
