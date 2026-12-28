# Geschichtsvideos mit 3D-Karten: automatisierte Videoproduktion

Python-Projekt, das aus Text und Geodaten fertige Geschichtsvideos in 4K erzeugt: animierte 3D-Karten, Schlachtpläne, Sprachausgabe, Schnitt und Vorschaubilder.

Eigenes Projekt von Mehmet Emir Zeyrek für einen eigenen YouTube-Kanal. Dieses Repository zeigt das Projekt; der Quellcode ist nicht öffentlich.

![3D-Karte des Osmanischen Reichs im Jahr 1683](bilder/karte.jpg)

## Ablauf

```mermaid
flowchart LR
  T[Text] --> S[Sprachausgabe EN und TR]
  G[Geodaten] --> K[3D-Karten und Szenen]
  S --> V[Schnitt und Ton]
  K --> V
  V --> E[4K-Video]
  M[Textdatei mit 30 Sprachen] --> P[Vorschaubilder, Titel, Beschreibungen]
```

- **Karten:** Gelände aus Höhendaten, Grenzen und Routen je Jahr, langsame Kamerafahrt
- **Schlachtpläne:** Truppen bewegen sich auf der Karte, passend zum gesprochenen Text
- **Sprache:** mehrere Aufnahmen je Absatz, automatischer Vergleich mit dem Text, Auswahl der besten
- **Sprachen:** Vorschaubilder und Texte für 30 Sprachen, auch von rechts nach links
- **Prüfung:** Messung von Flackern, Lautstärke und Laufzeit vor der Veröffentlichung

| Schlachtplan | 3D-Szene | Infografik |
|---|---|---|
| ![Schlacht bei Mohács, 1526](bilder/schlacht.jpg) | ![Belagerung von Konstantinopel, 1453](bilder/3d-szene.jpg) | ![Verluste in der Schlacht von Ridaniya](bilder/infografik.jpg) |

## Bauwerke und Schlachten in 3D

| | |
|---|---|
| ![Topkapı-Palast, Istanbul 1557](bilder/topkapi.jpg) | ![Süleymaniye-Moschee, Istanbul 1557](bilder/sueleymaniye.jpg) |
| ![Hagia Sophia](bilder/hagia-sophia.jpg) | ![Selimiye-Moschee, Edirne](bilder/selimiye.jpg) |
| ![Osmanische Militärkapelle, 3D-Figuren](bilder/mehter.jpg) | ![Janitscharen vor den Mauern Konstantinopels, 1453](bilder/janitscharen.jpg) |
| ![Belagerung von Konstantinopel, 1453](bilder/belagerung.jpg) | ![Schlacht bei Cannae](bilder/cannae.jpg) |
| ![Festung Rumeli Hisarı, 1452](bilder/rumeli-hisari.jpg) | ![Osmanische Schiffe auf dem Landweg, 1453](bilder/schiffe.jpg) |
| ![Das Goldene Horn mit der Sperrkette, 1453](bilder/goldenes-horn.jpg) | |

## Technik

Python (NumPy, SciPy, Pillow), Blender, FFmpeg, Google Cloud Text-to-Speech, Whisper zur Tonprüfung.

Grenzen und Truppenaufstellungen sind vereinfacht und näherungsweise dargestellt.

## Entwicklung

Entwickelt mit Unterstützung von KI.
