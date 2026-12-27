# loewentarnsBossraeume

Bossraum-Bilder für Löwentarns Malbuch. Der Installer lädt sie selbst aus dem Release `bossbilder`, von Hand muss
niemand etwas herunterladen.

Neue Bilder: `python skripte/malbuch_paket.py` im Malbuch, die neuen Zips aus `dist/bilder` hier nach `bilder/` legen
und pushen. Alte Zips liegen lassen, ältere Installer brauchen sie noch.

Der Zweig `upcoming-game-version` ist das main für den aktuellen PTR: ein Push dort füllt das Release `bossbilder-ptr`
(Vorabversion) mit allen Zips, alten und neuen. `main` füllt nur `bossbilder`.

Die Bilder sind aus Spieldaten von World of Warcraft gerendert (© Blizzard Entertainment). Inoffizielles Fanprojekt.
