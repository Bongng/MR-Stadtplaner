# AR/VR Stadtplaner

Ein interaktiver, webbasierter 3D-Stadtplaner auf Basis von **A-Frame** und **WebXR**. Mit dieser Anwendung kannst du sowohl im Browser (Desktop/Mobile) als auch immersiv in Virtual Reality (VR) und Augmented Reality (AR) per Klick kleine Städte mit Häusern und Bäumen erschaffen.

---

## Funktionen

* **Multi-Plattform-Unterstützung (Web, VR & AR):** 
  * Funktioniert direkt im Desktop-Browser per Maus/Fadenkreuz.
  * Unterstützt VR-Headsets (z. B. Meta Quest) inklusive Laser-Controllern für beide Hände.
  * **AR Hit-Test:** Platziere das Stadt-Spielfeld im AR-Modus auf echten Oberflächen (z. B. deinem Schreibtisch oder Boden). Himmel und Boden werden im AR-Modus automatisch ausgeblendet (`hide-on-enter-ar`).
* **Interaktives 3D-Menü:** Eine schwebende Benutzeroberfläche im Raum ermöglicht das einfache Hinzufügen von Objekten.
* **Prozedurales Bauen:** Per Klick auf **„+ Haus“** oder **„+ Baum“** werden 3D-Modelle (bestehend aus A-Frame-Grundformen) an zufälligen Positionen auf der Bauplatte generiert.

---

## Verwendete Technologien

* **HTML5 & Vanilla JavaScript** (DOM-Manipulation zur Laufzeit)
* **[A-Frame (v1.6.0)](https://aframe.io/)** – Web-Framework für den Aufbau von 3D/AR/VR-Erlebnissen
* **WebXR Device API** – Für `hit-test` und `local-floor` Tracking

---

## Installation & Start

Da das Projekt aus einer einzigen HTML-Datei besteht und A-Frame über ein CDN lädt, ist kein Build-Prozess erforderlich.

### 1. Lokal im Browser testen
Speichere den Code als `index.html` und öffne die Datei per Doppelklick in einem modernen Browser (Chrome, Firefox, Edge, Safari).

### 2. Auf VR-/AR-Geräten testen (Wichtig!)
WebXR-Funktionen (insbesondere AR und VR-Controller) erfordern aus Sicherheitsgründen eine **HTTPS-Verbindung** (ausgenommen `localhost`).

1. Starte einen lokalen Entwicklungsserver (z. B. mit VS Code *Live Server*, Python `python -m http.server` oder Node `npx serve`).
2. Für den Zugriff über ein externes Headset (z. B. Meta Quest) kannst du ein Tunneling-Tool wie **ngrok** verwenden:
   ```bash
   ngrok http 8080
   ```
3. Öffne die generierte `https://...`-URL im Browser deines Headsets und klicke unten rechts auf das **VR-** oder **AR-Brillen-Symbol**.

---

## Steuerung

* **Desktop:** 
  * **Umschauen:** Linke Maustaste gedrückt halten und ziehen.
  * **Bewegen:** `W`, `A`, `S`, `D` oder Pfeiltasten.
  * **Bauen:** Mit dem weißen Fadenkreuz in der Bildschirmmitte auf die Buttons im Menü („Stadtbau“) zielen und klicken.
* **VR / AR Headset:** 
  * Ziele mit dem Laserpointer des linken oder rechten Controllers auf die Buttons im schwebenden Menü und drücke den Trigger (Abzug).
  * Im **AR-Modus** kannst du durch Tippen auf eine erkannte Fläche im Raum die gesamte Stadtplatte dorthin verschieben.