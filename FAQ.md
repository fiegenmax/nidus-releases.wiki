# FAQ

## Wurde Nidus mit Claude Code entwickelt?

Ja. Nidus wird von einer einzelnen Person gebaut, und ein großer Teil der
Entwicklung läuft mit **Claude Code**, dem Kommandozeilen-Werkzeug von Anthropic,
in dem Claude beim Programmieren mitarbeitet.

**Warum.** Nidus ist als Solo-Projekt ziemlich umfangreich: ein Datenmodell mit
selbst gebauten Kategorien, mehrere Module, ein Editor und der Export.
Claude Code hilft dabei, dieses Pensum zu einer Person zu stemmen. Es schreibt
Code, baut Tests, findet Fehler und arbeitet Umbauten aus, statt dass alles von
Hand entsteht.

**Für deine Daten ändert das nichts.** Die App selbst enthält keine KI und
schickt nichts an einen Server. Nidus läuft lokal auf deinem Rechner, deine
Projektdateien bleiben in deinem eigenen Ordner.

---

## Mein System warnt vor einem unbekannten Herausgeber. Ist das gefährlich?

Nidus ist noch nicht signiert. Dein System weist deshalb beim ersten Start
darauf hin, dass der Herausgeber unbekannt ist. Das liegt nicht an einem
Problem mit der Datei, und automatische Updates laufen später ohne diese
Warnung. Wie du daran vorbeikommst, hängt vom System ab:

- **Windows** zeigt eine blaue SmartScreen-Warnung („Der Computer wurde durch
  Windows geschützt"). Klick auf **Weitere Informationen** und dann auf
  **Trotzdem ausführen**.
- **macOS** meldet, die App sei „beschädigt" oder nicht überprüfbar. Klick im
  Ordner **Programme** mit **Rechtsklick** auf **Nidus**, wähle **Öffnen** und
  bestätige. Falls das nicht hilft, im Terminal
  `xattr -dr com.apple.quarantine /Applications/Nidus.app` ausführen.
- **Linux** braucht keine solche Freigabe. Auf Ubuntu und Debian installierst du
  das **.deb-Paket**, auf anderen Distributionen machst du das **AppImage**
  ausführbar (`chmod +x`).

Der ganze Ablauf für alle drei Systeme steht unter [[Erste Schritte]].

## Der Download oder die Installation schlägt fehl. Kann das am Virenscanner liegen?

Ja. Weil Nidus noch nicht signiert ist, stufen manche Virenscanner den Download
oder die Installation vorsorglich als verdächtig ein und brechen sie ab. Leider oft sogar ohne klare Fehlermeldung. Bekannt ist das zum Beispiel von **G DATA** samt dessen
**WebProtection**, andere Scanner können sich ähnlich verhalten.

Wenn Herunterladen oder Installieren scheitert und du keinen anderen Grund
findest, hilft dieser Weg:

1. Alle Bereiche deines Virenscanners vorübergehend **deaktivieren** (bei G DATA
   auch die WebProtection).
2. Den PC einmal **neu starten**.
3. Nidus erneut herunterladen und installieren.
4. Danach den Virenscanner wieder **einschalten**.

Nidus läuft lokal und schickt nichts an einen Server. Der Alarm ist ein
Fehlalarm wegen der fehlenden Signatur, kein Hinweis auf Schadsoftware. Sobald
Nidus signiert ist, sollte das Problem verschwinden.

## Wie sichere ich mein Projekt?

Nidus kann automatisch Sicherungen anlegen. In den Einstellungen unter
**Sicherung** schaltest du die Sicherungen ein, wählst den Sicherungsordner und
legst fest, wie oft gesichert wird. Nidus behält eine einstellbare Anzahl an
Sicherungen; aus jeder kannst du das ganze Projekt **wiederherstellen**. Der aktuelle Stand wird
dabei vorher noch einmal gesichert.

Der Sicherungsordner sollte außerhalb deines Projektordners liegen, damit die
Sicherung nicht dasselbe Schicksal teilt wie das Original.

Gelöschte Kategorien, Einträge, Ordner und Szenen sind nicht sofort weg: Sie
landen im **Papierkorb** und lassen sich von dort wiederherstellen, bis du ihn
leerst.

## Was passiert bei Sync-Konflikten aus der Cloud?

Weil dein Projekt aus normalen Dateien besteht, kann deine Cloud dieselbe Datei
auf zwei Geräten unterschiedlich verändern. Erkennt Nidus so einen Konflikt,
behält es deine Version und legt die fremde als `.conflict-…`-Datei (mit Zeitstempel
im Namen) daneben. Über **Konflikte auflösen** entscheidest du je Fall, welche Version
bleibt.

Am einfachsten vermeidest du das, indem du ein Projekt nicht gleichzeitig auf
zwei Geräten offen hältst und die Cloud fertig synchronisieren lässt, bevor du
auf dem nächsten Gerät weiterarbeitest.

## Kann ich das Aussehen ändern?

Ja. In den Einstellungen unter **Darstellung** wählst du ein **Theme**. Neben den
Grundthemes gibt es die drei dunkelgrünen Varianten **Moorhexe**,
**Krähenfeder** und **Nebelmoor**, das dunkle Paletten-Trio **Rabenblüte**
(Schwarz mit Orchideen-Rosé), **Irrlicht** (Kohle mit Limonen-Neon) und
**Nachtbeere** (Pflaume mit Petrol) sowie drei helle: **Seekarte**
(Kartenpapier mit Tintenblau und Messing), **Nebelflieder** (Flieder mit
Immergrün-Violett) und **Herbarium** (Leinen mit Blattgrün). Dazu kommt das
Paar **Nachtfalter** (Mitternachtsblau mit Koralle) und **Tagfalter** (Rosa
mit Weinrot), das dieselbe Palette einmal dunkel und einmal hell auslegt. Sechs
weitere stammen aus Fotos und Farbkarten: dunkel **Aschenglut** (Kohle mit
Glutrot), **Nachtfeuer** (Dunkelbraun mit Feuerorange) und **Rosenmond**
(Pflaume mit Rosé), hell **Oberlicht** (grauer Marmor mit Terrakotta),
**Seerose** (Creme mit Petrol und Fuchsia) und **Sonnenstein** (Sandstein mit
Himmelsblau). Aus einem Herbstfoto kommt das Paar **Herbsthimmel** (Abendblau
mit Laubgelb) und **Goldlaub** (Laubgelb mit Himmelsblau), das die beiden
Farben einmal dunkel und einmal hell vertauscht. Im **Theme-Editor** baust du
dir außerdem ein eigenes Theme, wahlweise ausgehend von einer Vorlage.

## Wie aktualisiere ich Nidus?

Nidus sucht beim Start nach Updates und meldet sich, wenn eine neue Version da
ist; du kannst dann direkt aus dem Hinweis heraus aktualisieren. Von Hand suchst
du in den Einstellungen unter **Über** über **Jetzt nach Updates suchen**. Ob
beim Start automatisch geprüft wird, stellst du dort ebenfalls ein.
