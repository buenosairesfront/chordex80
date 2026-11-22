[English](README.md) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch** · [日本語](README.ja.md) · [中文](README.zh.md) · [हिन्दी](README.hi.md)

# Chordex 80

Ein Akkordinstrument mit 80er-Polysynth für
[monome norns](https://monome.org/docs/norns/). Eine Taste spielt einen Akkord
(die tiefste gehaltene Taste bestimmt den Grundton) über eine polyphone Engine
mit drei Modellen, inspiriert von klassischen Geräten des Jahrzehnts, während
das Display einen Outrun-Sonnenuntergang zeichnet.

![Chordex 80](docs/sheet.png)

**Die Szene ist der Synthesizer:**

- **die Sonne:** Ihre Größe ist der Filter (E1), der Halo die Resonanz, die
  Streifen die Verzerrung, das Zittern der Wobble, die Geister an den Seiten
  der Chorus (Fatness), und ihr Leuchten ist die Hüllkurve, die mit deinem
  Spiel atmet
- **Sterne** sind Shimmer, **Funken** sind Knistern (mehr als zwei Tasten
  gehalten)
- **das Gitter** bewegt sich im Arpeggio-Tempo; jeder Ton ist ein Licht auf
  der Straße

## Funktionen

- **3 Modelle**: D-50, CS80 und OMNI (inspiriert von Roland D-50, Yamaha CS-80
  und ARP Omni), mit wählbarem Attack für den D-50 (Luft, Pluck, keiner)
- **10 Akkorde**: maj, min, dim, aug, 7, maj7, min7, m7b5, sus2, sus4
- **Arpeggiator**: up, down, up-down, up x2, down x2, random und *arpa*
  (Harfe); das Gate reicht von ganz kurz bis echtem Legato (eine Stimme, die
  nie abreißt)
- **Akkordmodus** an/aus (aus = Einzeltöne) und **Halten**
- eingehende MIDI-Clock bestimmt nur das Arpeggio-Tempo und löst nie Töne aus;
  im Takt wiederholte Töne lösen den Akkord nicht erneut aus
- alles wird beim Beenden gespeichert und beim Laden identisch wiederhergestellt

<!-- u-ma:family -->
## Die Chordex-Familie

Gleiche Bedienung, andere Engines. Probier die anderen aus:

| | |
|---|---|
| <a href="https://github.com/buenosairesfront/chordexfm/blob/main/README.de.md"><img src="https://raw.githubusercontent.com/buenosairesfront/chordexfm/main/docs/3_metal.png" width="200" alt="Chordex FM"></a> | **[Chordex FM](https://github.com/buenosairesfront/chordexfm/blob/main/README.de.md)**<br>FM mit 4 Operatoren, als Blume gezeichnet<br>`;install https://github.com/buenosairesfront/chordexfm`<br>[▶ Video](https://www.youtube.com/watch?v=BWhcO29VITY) |
| <a href="https://github.com/buenosairesfront/chordexstg/blob/main/README.de.md"><img src="https://raw.githubusercontent.com/buenosairesfront/chordexstg/main/docs/2_tutti.png" width="200" alt="ChordexSTG"></a> | **[ChordexSTG](https://github.com/buenosairesfront/chordexstg/blob/main/README.de.md)**<br>Orchesterstreicher mit echter Bewegung einer gestrichenen Saite<br>`;install https://github.com/buenosairesfront/chordexstg`<br>[▶ Video](https://www.youtube.com/watch?v=raXaA_75UN4) |
| <a href="https://github.com/buenosairesfront/chordexwt/blob/main/README.de.md"><img src="https://raw.githubusercontent.com/buenosairesfront/chordexwt/main/docs/2_vocal.png" width="200" alt="Chordex WT"></a> | **[Chordex WT](https://github.com/buenosairesfront/chordexwt/blob/main/README.de.md)**<br>Wavetable: 8 Bänke mit je 8 Wellen, als 3D-Tabelle gezeichnet<br>`;install https://github.com/buenosairesfront/chordexwt`<br>[▶ Video](https://www.youtube.com/watch?v=5qZaGcb9niU) |
| <a href="https://github.com/buenosairesfront/chordexchip/blob/main/README.de.md"><img src="https://raw.githubusercontent.com/buenosairesfront/chordexchip/main/docs/1_nes.png" width="200" alt="Chordex CHIP"></a> | **[Chordex CHIP](https://github.com/buenosairesfront/chordexchip/blob/main/README.de.md)**<br>Chiptune: 8 Konsolenchips × 8 Presets, als Tracker gezeichnet<br>`;install https://github.com/buenosairesfront/chordexchip`<br>[▶ Video](https://www.youtube.com/watch?v=WlHZPWEgV_k) |
| <a href="https://github.com/buenosairesfront/chordexabnt/blob/main/README.de.md"><img src="https://raw.githubusercontent.com/buenosairesfront/chordexabnt/main/docs/1_warm_pad.png" width="200" alt="Chordex ABNT"></a> | **[Chordex ABNT](https://github.com/buenosairesfront/chordexabnt/blob/main/README.de.md)**<br>Pads, Ambient, Leads und Texturen: 4 Familien × 8 Presets, mit BEWEGUNG statt Arpeggiator<br>`;install https://github.com/buenosairesfront/chordexabnt`<br>[▶ Video](https://www.youtube.com/watch?v=Bey5HbIgDBo) |
| <a href="https://github.com/buenosairesfront/chordexfilo/blob/main/README.de.md"><img src="https://raw.githubusercontent.com/buenosairesfront/chordexfilo/main/docs/1_modem.png" width="200" alt="Chordex Filo"></a> | **[Chordex Filo](https://github.com/buenosairesfront/chordexfilo/blob/main/README.de.md)**<br>kaputter Lo-Fi-Mono: eine Stimme und eine Grain-Wolke, mit STÖRUNG auf K2 statt Arpeggiator<br>`;install https://github.com/buenosairesfront/chordexfilo`<br>[▶ Video](https://www.youtube.com/watch?v=ByxeWkyR-qA) |

**Mehr von U-MA:** alle Instrumente und Werkzeuge an einem Ort → [U-MA-Übersicht](https://github.com/buenosairesfront/U-ma/blob/main/README.de.md)
<!-- /u-ma:family -->

## Voraussetzungen

- norns (shield, Standard oder fates)
- ein MIDI-Keyboard oder -Controller

## Installation

In maiden:

```
;install https://github.com/buenosairesfront/chordex80
```

Danach **norns neu starten** (SYSTEM > RESTART), damit die neue Engine
`Chordex80` kompiliert wird, und **chordex80** über SELECT laden.

## Bedienung

| Bedienelement | Funktion |
|---|---|
| E1 | Filter |
| E2 | Parameter wählen |
| E3 | Parameter einstellen |
| K3 + E1 | Modell: D-50 / CS80 / OMNI |
| K3 + E2 | Resonanz |
| K3 + E3 | Akkordtyp |
| K3 halten (ohne zu drehen) | Akkordmodus an/aus |
| K2 (antippen) | Arpeggiator an/aus |
| K2 + E1 | Arpeggio-Gate (Maximum = Legato) |
| K2 + E2 | Arpeggio-Muster |
| K2 + E3 | Arpeggio-Geschwindigkeit |
| K1 halten | Halten an/aus (gefüllter Punkt links der Fader = gehalten) |

**Fader:** Attack, Decay, Verzerrung, Shimmer, Wobble, Fatness.

**Menü PARAMETERS:** MIDI-Kanal (Standard 1; 0 = alle), MIDI-Clock-Teiler,
D-50-Attack, Hall, Lautstärke und alles oben Genannte.

## arc und crow

Beide sind optional: ohne angeschlossenes arc oder crow ändert sich nichts.

**arc** (4 Ringe, als Drehregler dargestellt): 1 Filter · 2 Resonanz · 3 Arpeggio-Tempo · 4 Hall

**crow**: IN1 = Tonhöhe (V/Okt., 0 V = C4), IN2 = Gate (spielt und lässt los) · OUT1 = Grundton des Akkords (V/Okt.) · OUT2 = Hüllkurve (0–8 V, mit Attack und Release des Klangs) · OUT3 = tempo-synchroner LFO (1 Takt) · OUT4 = ein Puls bei jedem Akkord oder Arpeggio-Schritt. Abschaltbar unter PARAMETERS > ARC / CROW.

**Tempo:** beim ersten Start ist das interne Tempo 50 BPM. Eingehende MIDI-Clock (an jedem MIDI-Port) bestimmt das Tempo, sobald sie anliegt.

## Galerie

| | |
|---|---|
| ![D-50](docs/1_d50.png) D-50 · Cmaj7 | ![CS80](docs/2_cs80.png) CS80 · Am, offener Filter |
| ![OMNI](docs/3_omni.png) OMNI · Dsus2, geschlossener Filter | ![Arpeggio](docs/4_arp.png) Arpeggio · Em7 |

## Credits

Erstellt von [Buenos Aires Front](https://github.com/buenosairesfront) / U-MA.
Die Modellnamen verweisen auf die Instrumente, die sie inspiriert haben; dieses
Projekt steht in keiner Verbindung zu Roland, Yamaha oder ARP. MIT-Lizenz.
