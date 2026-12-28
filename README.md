# History videos with 3D maps: automated video production

Python project that turns text and geodata into finished history videos in 4K: animated 3D maps, battle plans, speech output, editing and thumbnails.

Personal project by Mehmet Emir Zeyrek for his own YouTube channel. This repository presents the project; the source code is not public.

![3D map of the Ottoman Empire in 1683](bilder/karte.jpg)

## How it works

```mermaid
flowchart LR
  T[Text] --> S[Speech output EN and TR]
  G[Geodata] --> K[3D maps and scenes]
  S --> V[Editing and sound]
  K --> V
  V --> E[4K video]
  M[Text file with 30 languages] --> P[Thumbnails, titles, descriptions]
```

- **Maps:** terrain from elevation data, borders and routes for each year, slow camera moves
- **Battle plans:** troops move on the map in time with the narration
- **Voice:** several takes per paragraph, automatic comparison with the text, the best one is chosen
- **Languages:** thumbnails and texts for 30 languages, including right-to-left scripts
- **Checks:** flicker, loudness and running time are measured before publishing

| Battle plan | 3D scene | Infographic |
|---|---|---|
| ![Battle of Mohács, 1526](bilder/schlacht.jpg) | ![Siege of Constantinople, 1453](bilder/3d-szene.jpg) | ![Losses in the Battle of Ridaniya](bilder/infografik.jpg) |

## Buildings and battles in 3D

| | |
|---|---|
| ![Topkapı Palace, Istanbul 1557](bilder/topkapi.jpg) | ![Süleymaniye Mosque, Istanbul 1557](bilder/sueleymaniye.jpg) |
| ![Hagia Sophia](bilder/hagia-sophia.jpg) | ![Selimiye Mosque, Edirne](bilder/selimiye.jpg) |
| ![Ottoman military band, 3D figures](bilder/mehter.jpg) | ![Janissaries at the walls of Constantinople, 1453](bilder/janitscharen.jpg) |
| ![Siege of Constantinople, 1453](bilder/belagerung.jpg) | ![Battle of Cannae](bilder/cannae.jpg) |
| ![Rumeli Hisarı fortress, 1452](bilder/rumeli-hisari.jpg) | ![Ottoman ships hauled overland, 1453](bilder/schiffe.jpg) |
| ![The Golden Horn with its chain, 1453](bilder/goldenes-horn.jpg) | |

## Technologies

Python (NumPy, SciPy, Pillow), Blender, FFmpeg, Google Cloud Text-to-Speech, Whisper for checking the audio.

Borders and troop positions are simplified and approximate.

## Development

Developed with AI assistance.
