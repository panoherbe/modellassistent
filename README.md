# Modellassistent

**Aus einem Satz in Alltagssprache wird ein geprüfter Eintrag im SysML-v2-Systemmodell. Der Assistent schlägt vor und
belegt jede Ergänzung wörtlich aus dem Lastenheft; ins Modell kommt nur, was ein Mensch bestätigt. Das läuft heute,
lokal, mit einem offenen Sprachmodell und erfundenen Beispieldaten.**

![Rundgang, 67 Sekunden: Wunsch wählen, Vorschläge prüfen, übernehmen, Rückfrage bei einem ungenauen Wunsch](medien/rundgang.gif)

Rundgang ohne Ton, mit Untertiteln, 67 s · [als Video herunterladen (MP4, 1,3 MB)](medien/rundgang.mp4) ·
aufgezeichnete Antworten aus dem Messlauf vom 11.11.2026 · das Video zeigt den Stand von damals, als der Code noch offen
war; heute ist dieses Repository eine Demo-Version

### ▶ Selbst ausprobieren, ohne Installation: [panoherbe.com/projekte/modellassistent](https://panoherbe.com/projekte/modellassistent)

Sie wählen einen Wunsch, entscheiden jede Ergänzung und sehen das Ergebnis im Modell, den SysML-v2-Text und das
Protokoll. Die Seite spielt die Antworten ab, die das Sprachmodell im Messlauf wirklich gegeben hat; auf ihr läuft
keine KI, und nichts wird gesendet. Die Vorführung läuft auf panoherbe.com, ohne Installation.

<details><summary>Untertitel des Rundgangs als Text</summary>

| Zeit | Untertitel |
|---|---|
| 0:00 | Titel: „Ein Satz. Ein geprüfter Eintrag im Modell.“ |
| 0:05 | Ein Wunsch in Alltagssprache genügt. (Hier: ein zweiter Scanner für die Rückwärtsfahrt) |
| 0:10 | Der Assistent sucht im Lastenheft und prüft, ob der Wunsch eindeutig ist. |
| 0:13 | Vorschlag 1: ein neues Bauteil im Fahrzeug. (mit wörtlichem Beleg aus dem Lastenheft) |
| 0:17 | Der Beleg steht wörtlich so im Lastenheft. Das prüft das Programm, nicht das Sprachmodell. |
| 0:22 | Sie entscheiden: übernehmen oder verwerfen. |
| 0:23 | Vorschlag 2: die passende Anforderung, verknüpft mit dem neuen Bauteil. |
| 0:28 | Erst jetzt kommt es ins Modell. Die OMG-Pilotimplementierung prüft das ganze Modell: gültig. |
| 0:34 | So hängt es zusammen: Anforderung, erfüllt durch das neue Bauteil. |
| 0:38 | Der SysML-v2-Text entsteht aus Vorlagen, nie frei vom Sprachmodell. |
| 0:42 | Jeder Schritt steht im Protokoll; spätere Änderungen fallen auf. |
| 0:47 | Und wenn der Wunsch ungenau ist? |
| 0:50 | Der Assistent rät nicht. Er fragt nach, und das Modell bleibt unverändert. |
| 0:55 | Karte „Was der Messlauf zeigt“: Rückfrage 7 von 7, belegt 22 von 22, gültig 16 von 16, Daten bleiben im Haus |
| 1:02 | Karte „Selbst ausprobieren“: panoherbe.com/projekte/modellassistent |

</details>

> **Demo-Version.** Dieses Repository zeigt Bilder, Messwerte und Prüfprotokolle des Prototyps. Der Quellcode ist nicht Teil der Demo-Version. Fassungen bis einschließlich Commit `3944f2b` stehen unter AGPL-3.0-only und bleiben unter dieser Lizenz; ab dem Commit „Demo-Version“ (14.12.2026) gilt: alle Rechte vorbehalten.
> **Vorführung und Einsicht im Termin für Verwaltungen, Vergabestellen und Partner auf Anfrage:** [kontakt@panoherbe.com](mailto:kontakt@panoherbe.com).

## So arbeitet man damit

| Schritt | Was Sie tun | Was der Assistent tut |
|---|---|---|
| 1 Beschreiben | den Wunsch hinschreiben, wie man ihn einer Kollegin sagt | sucht im Lastenheft und im Modell; fehlt eine Angabe, fragt er nach, statt zu raten |
| 2 Prüfen | jede Ergänzung übernehmen, ändern oder verwerfen | zeigt sie mit Beleg; „wörtlich gefunden“ heißt: das Zitat steht so im Lastenheft, geprüft vom Programm |
| 3 Übernehmen | einmal „Ins Modell übernehmen“ | schreibt SysML v2 aus Vorlagen, lässt das ganze Modell von der OMG-Pilotimplementierung prüfen, hält jeden Schritt im Protokoll fest |

| Vorschlag prüfen | Im Modell |
|---|---|
| ![Vorschlag mit wörtlichem Beleg aus dem Lastenheft](medien/vorfuehrung/vorschlag.png) | ![Übernommen und geprüft, mit Bild der Verknüpfungen](medien/vorfuehrung/ergebnis.png) |

## Was gemessen ist

Messlauf vom 11.11.2026: 24 selbst geschriebene Aufgaben zu erfundenen Beispieldaten, je ein Durchgang, Temperatur 0.

| Was | Ergebnis |
|---|---|
| Fehlt eine Angabe oder widerspricht der Wunsch dem Lastenheft, fragt der Assistent nach | 7 von 7 |
| Ein klarer Wunsch wird zu einem Vorschlag | 16 von 17 (einmal fragte er unnötig nach) |
| Die Ergänzung steht auf der richtigen Ebene (Anforderung, Funktion, Baustein, Bauteil) | 16 von 17 |
| Jede Ergänzung hat einen Beleg; das Zitat steht wörtlich im Lastenheft | 22 von 22 |
| Ergänzungen ohne Prüffehler | 22 von 22 |
| Das ganze Modell ist danach gültig (OMG-Pilotimplementierung) | 16 von 16 |
| Die erwartete Verknüpfung zu einem vorhandenen Element ist gesetzt | 7 von 11 |
| Ein zweiter Lauf mit denselben Einstellungen bringt dasselbe Ergebnis | 24 von 24 |
| Dauer je Wunsch (Median, Grafikkarte RTX 3060 mit 12 GB) | 50 s |

Alle acht Läufe, auch die schlechteren, und die Wahl der Modelle: [`nachweis/PROTOKOLL.md`](nachweis/PROTOKOLL.md).

## Welche KI läuft da?

| | Was es ist | Wofür |
|---|---|---|
| **Qwen3.8** (27 Mrd. Parameter) | offenes Sprachmodell der neuesten Generation, Apache 2.0, läuft lokal auf einer Grafikkarte, ohne Cloud | versteht den Wunsch, fragt bei Unklarem nach und formuliert den Vorschlag in einer festen Struktur |
| **EmbeddingGemma 2** | kleines offenes Suchmodell von Google, Apache 2.0; kein Chatmodell | findet zu einem Wunsch die passenden Absätze im Lastenheft, damit das Sprachmodell nur mit echten Quellen arbeitet |
| **OMG-Pilotimplementierung** | die Referenzsoftware zu SysML v2 der OMG (jupyter-sysml-kernel 0.63.1) | prüft das ganze Modell nach jeder Übernahme; ist es ungültig, entsteht kein neuer Stand |

Beide Modelle sind austauschbar (eine Einstellung). Was ins Modell geht, entscheidet nie das Sprachmodell: Kennungen
vergibt das Programm, der SysML-Text entsteht aus Vorlagen, die Belege prüft das Programm Wort für Wort.

## Was der Prototyp noch nicht ist

Modell und Lastenheft sind erfunden (ein autonomes Flurförderfahrzeug). Der Assistent legt neue Elemente an, ändert aber
keine vorhandenen; Anmeldung und Rollen fehlen; die Messaufgaben sind selbst geschrieben und dienten auch zum Verbessern
der Anweisungen. Ein Vorschlag dauert mit dem großen Modell auf einer Grafikkarte mit 12 GB rund 50 Sekunden.

## Lizenz

© 2026 Panagiotis Herbe, alle Rechte vorbehalten ([`LICENSE`](LICENSE)). Diese Demo-Version ist nicht unter einer offenen Lizenz veröffentlicht; Nutzung und Betrieb nur mit Vertrag. Fassungen bis einschließlich Commit `3944f2b` stehen unter AGPL-3.0-only und bleiben unter dieser Lizenz. Fremde Bestandteile behalten ihre eigene Lizenz: Sprachmodell Qwen3.8 und Suchmodell EmbeddingGemma 2 (Apache 2.0), OMG SysML v2 Pilot Implementation (EPL-2.0).

Panagiotis Herbe · [panoherbe.com](https://panoherbe.com) · [kontakt@panoherbe.com](mailto:kontakt@panoherbe.com)
