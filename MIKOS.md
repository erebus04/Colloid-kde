# MikOS-Fassung

Dieser Branch (`mikos`) ist eine geänderte Fassung von [vinceliuice/Colloid-kde](https://github.com/vinceliuice/Colloid-kde) für
[MikOS](https://github.com/erebus04/mikos). Daraus wird das Paket `mikos-theme-kde` gebaut.

*This branch is a modified version of [vinceliuice/Colloid-kde](https://github.com/vinceliuice/Colloid-kde), changed for the MikOS project.
Changes are listed below with their dates; the license is unchanged.*

## Lizenz

GPL-3.0, wie das Original. Urheber des Originals und alle bisherigen Hinweise bleiben unverändert
erhalten; siehe `LICENSE` und `AUTHORS`.

## Änderungen gegenüber dem Original

Stand des Originals, auf dem dieser Branch aufsetzt: Commit `b768904d`.

- 08.12.2026 – Akzentfarbe der Nord-Variante von Nord-Blau auf Eisblau (`#6cb4ee`) umgestellt: Farbschema `ColloidDarkNord`, Kvantum-Theme `ColloidNordDark`.
- 08.12.2026 – Leiste, Startmenü und Tooltips im Plasma-Stil `Colloid-dark` dunkler und deckender, in der Farbe des Fensterhintergrunds.
- 10.12.2026 – Akzentfarbe der hellen Nord-Variante auf das dunklere MikOS-Blau (`#3f6fb5`, Hover `#2f5a96`) umgestellt: Farbschema `ColloidLightNord`, Kvantum-Theme `ColloidNord`. Eisblau wäre auf hellem Grund zu blass; weiße Schrift auf `#3f6fb5` erreicht ein Kontrastverhältnis von 5:1.

Jede Änderung ist ein eigener Commit mit „MikOS:“ am Anfang:
`git log --oneline b768904d..mikos`

