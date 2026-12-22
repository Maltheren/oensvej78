# Projektgrundlag — Belægning, P-plads & Indkørsel
**Adresse:** Oensvej 78, 8700 Horsens (Matr.nr. 4b)  
**Status:** Låst udgangspunkt til fremtidige chats, visualiseringer og videre redigering  
**Dato:** 22. december 2026  

---

## 1. Formål & Brug i fremtidige chats
Denne fil er det faste reference-dokument for projektet på Oensvej 78. Når du starter en ny chat eller vil lave nye visualiseringer/ændringer, skal du vedhæfte denne fil sammen med `01_plantegning/oensvej78_plantegning_fotos.drawio` (eller `.drawio.xml`) samt de relevante fotos fra mapperne `04_fotos_runde1_jpg/` eller `05_fotos_runde2_heic_gps/`.

**Faste regler for fremtidige ændringer:**
1. **Ingen nye bygninger** må tilføjes (ingen carport, skure el.lign.).
2. **Eksisterende BBR-bygninger og matrikelskel er LÅST** i position, størrelse og vinkel.
3. **Det gamle tørrestativ ved gavlen fjernes** helt.

---

## 2. Låste BBR-bygninger, koordinatsystem & skel
Plantegningen er orienteret med hovedhuset vandret (forfacade mod gårdsplads nederst, baghave/terrasse øverst, NV-gavl og adgangsvej til højre).

* **Målestok i draw.io / SVG:** `1 meter = 30 px` | Gitter: `15 px = 0,50 m`
* **Origo `(0,0 m)`:** Øverste venstre (SV-SØ) hjørne af Bygning 1 (Hus)
* **Akseretning:** `+X` går langs huset fra SØ mod NV (kompasretning `313,2°`), `+Y` går vinkelret ud fra forfacaden mod gårdspladsen (`43,2°`)
* **Sand nordpil:** Peger `46,8°` med uret fra `+X` (skråt ned mod højre)

| Element | BBR-nr. | Mål (B × L) | Placering / Center `(X, Y)` | Vinkel | Status |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Hovedhus (røde mursten, sort tag, solceller på SV-tagflade)** | Bygn. 1 | `17,0 m × 8,0 m` | `X = 0,0–17,0 m`, `Y = 0,0–8,0 m` | `0,0°` | **LÅST** |
| **Gråt skur (tilbygget i SØ-enden)** | Del af Bygn. 1 | `2,8 m × 3,4 m` | `X = -2,8–0,0 m`, `Y = 4,6–8,0 m` | `0,0°` | **LÅST** |
| **Værksted (røde mursten, mørkt tag)** | Bygn. 3 | `ca. 6,1 m × 13,1 m` | Center `(0,43 m, 22,11 m)` | `-21,6°` | **LÅST** |
| **Udhus / Garage (sort træbygning)** | Bygn. 4 | `ca. 8,5 m × 5,3 m` | Center `(15,03 m, 26,30 m)` | `-14,3°` | **LÅST** |
| **Eksisterende terrasse (bagside/SV)** | — | `16,0 m × 2,7 m` | `X = 0,5–16,5 m`, `Y = -2,7–0,0 m` | `0,0°` | **LÅST** |
| **Betonplads mellem Bygn. 3 & 4** | — | `4,0 m × 3,6 m` | `X = 6,8 m`, `Y = 25,0 m` | `-14,3°` | **LÅST** |
| **Matrikelskel mod Oensvej 76** | BBR-skel | Blå stiplet linje | `X ≈ 28,6–31,0 m` (knæk ud for Bygn. 4) | — | **LÅST** |

**Døre på forfacaden (`Y = 8,0 m`):**
* **Bagindgang:** ca. `X = 1,6–2,7 m`
* **Hoveddør:** ca. `X = 8,0–9,1 m`

---

## 3. Vedtagne designkrav (belægning, p-plads & indkørsel)

### P-plads med græsarmering
* **Placering:** Direkte op ad husets NV-gavl (`X = 17,0–22,5 m`), flugtende med bagvæggen (`Y = 0,0 m`).
* **Bredde & dybde:** `5,5 m` dyb × `12,0 m` bred — dækker hele husets bredde (`8,0 m`) og fortsætter **ca. 4,0 m bredere end huset** forbi flisegangen (`Y = 0,0–12,0 m`).
* **Kapacitet:** Plads til **3 biler** side om side med front mod gavlen.
* **Rydning:** Det gamle tørrestativ ved gavlen fjernes.

### Adgangsvej med løse sten
* **Placering:** Starter direkte ved yderkanten af græsarmeringen (`X = 22,5 m`) og buer ned langs hækken/matrikelskellet forbi de 4 thuja-træer og Bygn. 4 (Udhus) ud mod Oensvej.
* **Belægning:** Løse sten / knust grus.

### Brede fliser med græs imellem & granitbed
* **Flisetype:** Brede betonfliser (`110 cm` brede, `60 cm` dybe) lagt med **`30 cm` græsmellemrum** mellem hver flise.
* **Fliserække langs huset:** Løber hele vejen langs husmuren fra det grå skur (`X = 0,0 m`) og **stopper skarpt ved husets NV-gavl (`X = 17,0 m`)** — fortsætter ikke forbi gavlen.
* **Flisegang fra hoveddør til trappe:** Løber vinkelret ned fra hoveddøren (`X ≈ 8,5 m`) mod trappen i gårdspladsen, i samme brede fliser med `30 cm` græs imellem.
* **Flisegang fra bagdør til værksted:** Løber fra bagindgangen (`X ≈ 2,15 m`) ned mod Bygn. 3 (Værksted) i samme brede fliser med `30 cm` græs imellem.
* **Granitsten med blomster:** Ca. **30 granitsten** langs husmuren (`Y = 8,0–8,6 m`) mellem husvæggen og fliserækken (afbrudt ved bagindgang og hoveddør) med blomsterbed.

---

## 4. Lagstruktur i draw.io (`01_plantegning/oensvej78_plantegning_fotos.drawio`)
Åbn i [app.diagrams.net](https://app.diagrams.net) og tryk `Ctrl+Shift+L` (Windows) eller `Cmd+Shift+L` (Mac) for at se og styre lagene:

1. `1. Terræn, Skel & Nabo` — Baggrund, SV-terrasse, betondæk, nabo (nr. 76) og BBR-matrikelskel
2. `2. Ny belægning, P-plads & Adgangsvej` — Græsarmering, adgangsvej i løse sten, flisegange og granitbed
3. `3. BBR Eksisterende bygninger [LÅST]` — Hus (Bygn. 1 + gråt skur), Værksted (Bygn. 3), Udhus (Bygn. 4) — **låst**
4. `4. Træer & Hæk` — Hæk mod nr. 76, 4 thuja-træer, stynede træer og havetræer
5. `5. Biler (eksempel)` — 3 flytbare biler på p-pladsen
6. `6. Mål, tekster & Signaturforklaring` — Målsætning, titelblok, nordpil, målestok og farveforklaring
7. `7. Fotopositioner & kameraretninger (IMG_9149–9173)` — Alle 25 fotopunkter med pile og hover-tooltips

---

## 5. Fotokatalog — 25 GPS- & kompas-taggede fotos (`05_fotos_runde2_heic_gps/`)
Alle 25 billeder er optaget med iPhone 15 den 22. december 2026 og indtegnet på plantegningens lag 7.

| Nr. | Filnavn | Zone | Kompasretning | Linse | GPS-nøjagtighed | Plantegning `(X, Y)` | Retning / motiv |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **49** | `IMG_9149.HEIC` | SØ-hjørne / have mod hus | 175.4° (S) | 13 mm | ±3.5 m | (-3.9 m, 12.9 m) | Ud mod SØ-haven / bag gråt skur |
| **50** | `IMG_9150.HEIC` | SØ-hjørne / have mod hus | 285.8° (VNV) | 13 mm | ±4.7 m | (-1.6 m, 13.3 m) | Skråt ind mod bagindgang & husfacade |
| **51** | `IMG_9151.HEIC` | SØ-hjørne / have mod hus | 312.6° (NV) | 13 mm | ±4.7 m | (-1.4 m, 13.1 m) | Langs husets forside mod gavlen |
| **52** | `IMG_9152.HEIC` | Gårdsplads mod facade | 254.9° (VSV) | 13 mm | ±4.7 m | (1.7 m, 16.6 m) | Fra værkstedet skråt mod hoveddør |
| **53** | `IMG_9153.HEIC` | Gårdsplads mod facade | 232.0° (SV) | 13 mm | ±4.7 m | (1.7 m, 16.6 m) | Fra værkstedet mod bagindgang |
| **54** | `IMG_9154.HEIC` | Gårdsplads mod facade | 221.2° (SV) | 13 mm | ±19.0 m | (7.6 m, 16.1 m) | Fra trappe-gang direkte mod hoveddør |
| **55** | `IMG_9155.HEIC` | Gårdsplads mod facade | 213.2° (SSV) | 13 mm | ±11.5 m | (7.9 m, 15.3 m) | Fra trappe-gang mod hoveddør/bagindgang |
| **56** | `IMG_9156.HEIC` | Gårdsplads mod facade | 278.6° (V) | 13 mm | ±8.9 m | (7.2 m, 11.3 m) | Skråt mod forfacade & NV-gavl |
| **57** | `IMG_9157.HEIC` | Gårdsplads mod facade | 256.0° (VSV) | 13 mm | ±9.3 m | (14.7 m, 12.4 m) | Mod gavlhjørnet / granitbedet |
| **58** | `IMG_9158.HEIC` | Gavl, P-plads & indkørsel | 158.0° (SSØ) | 13 mm | ±7.3 m | (27.1 m, 1.1 m) | Fra indkørslen skråt mod gavl & terrasse |
| **59** | `IMG_9159.HEIC` | Gavl, P-plads & indkørsel | 136.9° (SØ) | 13 mm | ±6.5 m | (27.9 m, 1.6 m) | Direkte mod NV-gavlen & p-plads |
| **60** | `IMG_9160.HEIC` | Gavl, P-plads & indkørsel | 131.1° (SØ) | 13 mm | ±6.1 m | (28.2 m, 1.4 m) | Direkte mod NV-gavlen & p-plads |
| **61** | `IMG_9161.HEIC` | Gavl, P-plads & indkørsel | 119.2° (ØSØ) | 13 mm | ±5.7 m | (27.5 m, 3.7 m) | Skråt ind over p-pladsen mod gavlhjørne |
| **62** | `IMG_9162.HEIC` | Gavl, P-plads & indkørsel | 56.9° (ØNØ) | 13 mm | ±5.4 m | (26.8 m, 5.2 m) | Ned ad adgangsvejen langs hækken |
| **63** | `IMG_9163.HEIC` | Gavl, P-plads & indkørsel | 65.1° (ØNØ) | 13 mm | ±4.5 m | (25.0 m, -0.7 m) | På tværs af p-plads/indkørsel mod NØ |
| **64** | `IMG_9164.HEIC` | Gavl, P-plads & indkørsel | 49.4° (NØ) | 13 mm | ±4.0 m | (23.6 m, 4.4 m) | Lige ned ad adgangsvejen mod Oensvej |
| **65** | `IMG_9165.HEIC` | Gavl, P-plads & indkørsel | 131.7° (SØ) | 13 mm | ±3.8 m | (22.3 m, 5.6 m) | Fra yderkant af p-plads direkte mod gavlen |
| **66** | `IMG_9166.HEIC` | Langs husmur & retur | 127.6° (SØ) | 13 mm | ±3.6 m | (18.6 m, 7.4 m) | Ved gavlhjørnet langs fliserækken |
| **67** | `IMG_9167.HEIC` | Langs husmur & retur | 102.4° (ØSØ) | 13 mm | ±3.2 m | (12.1 m, 8.9 m) | Langs husmuren mod bagindgang/værksted |
| **68** | `IMG_9168.HEIC` | Langs husmur & retur | 121.5° (ØSØ) | 13 mm | ±3.4 m | (4.8 m, 9.3 m) | Ved bagindgang langs muren mod gråt skur |
| **69** | `IMG_9169.HEIC` | Langs husmur & retur | 52.2° (NØ) | 13 mm | ±4.1 m | (6.8 m, 11.7 m) | Fra gårdsplads mod udhus/trappe |
| **70** | `IMG_9170.HEIC` | Langs husmur & retur | 93.0° (Ø) | 13 mm | ±4.5 m | (6.7 m, 11.8 m) | Fra gårdsplads mod værkstedets facade |
| **71** | `IMG_9171.HEIC` | Langs husmur & retur | 352.0° (N) | 13 mm | ±5.8 m | (6.9 m, 12.0 m) | Fra gårdsplads mod thuja-træer & udhus |
| **72** | `IMG_9172.HEIC` | Gårdsplads mod facade | 221.4° (SV) | 26 mm | ±12.1 m | (10.9 m, 21.9 m) | Fra pladsen ved udhus/trappe mod hoveddør |
| **73** | `IMG_9173.HEIC` | Gårdsplads mod facade | 223.7° (SV) | 26 mm | ±3.5 m | (3.4 m, 17.1 m) | Fra værkstedets forside mod forfacaden |

---

## 6. Indhold i denne zip-pakke
* `oensvej78_projektgrundlag.md` — Denne referencefil
* `01_plantegning/` — `.drawio`, `.drawio.xml`, `.svg` og højopløselig `.png`
* `02_kort_og_skitser/` — BBR-kort, Google Maps luftfoto, 4 skråfotos og din oprindelige skitse
* `03_visualiseringer/` — 4-vinkel AI-visualisering af projektet
* `04_fotos_runde1_jpg/` — De 8 første grundfotos (`IMG_8787.jpg`–`IMG_8794.jpg`)
* `05_fotos_runde2_heic_gps/` — Alle 25 originale `.HEIC`-fotos med fuld EXIF + `fotokatalog_exif.csv`
