# FAQ

## Wurde Nidus mit Claude Code entwickelt?

Ja. Nidus wird von einer einzelnen Person gebaut, und ein großer Teil der
Entwicklung läuft mit **Claude Code**, dem Kommandozeilen-Werkzeug von Anthropic,
in dem Claude beim Programmieren mitarbeitet.

**Warum.** Nidus ist als Solo-Projekt ziemlich umfangreich: ein Datenmodell mit
selbst gebauten Kategorien, mehrere Module, ein Editor, Export und Kompilieren.
Claude Code hilft dabei, dieses Pensum zu einer Person zu stemmen. Es schreibt
Code, baut Tests, findet Fehler und arbeitet Umbauten aus, statt dass alles von
Hand entsteht.

**Für deine Daten ändert das nichts.** Die App selbst enthält keine KI und
schickt nichts an einen Server. Nidus läuft lokal auf deinem Rechner, deine
Projektdateien bleiben in deinem eigenen Ordner.

---

## Windows warnt vor „Unbekannter Herausgeber" — was tun?

Beim ersten Start zeigt Windows eine blaue SmartScreen-Warnung
(„Der Computer wurde durch Windows geschützt", „Unbekannter Herausgeber"). Das
liegt daran, dass Nidus noch nicht signiert ist, nicht an einem Problem mit der
Datei. Klick auf **Weitere Informationen** und dann auf **Trotzdem ausführen**.
Der ganze Ablauf steht unter [[Erste Schritte]].

## Wie sichere ich mein Projekt?

Nidus kann automatisch Sicherungen anlegen. In den Einstellungen unter
**Sicherung** aktivierst du Backups, wählst den Backup-Ordner und legst fest, wie
oft gesichert wird. Nidus behält eine einstellbare Anzahl an Ständen; aus
jedem kannst du das ganze Projekt **wiederherstellen**. Der aktuelle Stand wird
dabei vorher noch einmal gesichert.

Der Backup-Ordner sollte außerhalb deines Projektordners liegen, damit die
Sicherung nicht dasselbe Schicksal teilt wie das Original.

Gelöschte Kategorien, Einträge, Ordner und Szenen sind nicht sofort weg: Sie
landen im **Papierkorb** und lassen sich von dort wiederherstellen, bis du ihn
leerst.

## Was passiert bei Sync-Konflikten aus der Cloud?

Weil dein Projekt aus normalen Dateien besteht, kann deine Cloud dieselbe Datei
auf zwei Geräten unterschiedlich verändern. Erkennt Nidus so einen Konflikt,
behält es deine Version und legt die fremde als `.conflict` daneben. Über **Konflikte auflösen** entscheidest du je Fall, welche Version
bleibt.

Am einfachsten vermeidest du das, indem du ein Projekt nicht gleichzeitig auf
zwei Geräten offen hältst und die Cloud fertig synchronisieren lässt, bevor du
auf dem nächsten Gerät weiterarbeitest.

## Wie aktualisiere ich Nidus?

Nidus sucht beim Start nach Updates und meldet sich, wenn eine neue Version da
ist; du kannst dann direkt aus dem Hinweis heraus aktualisieren. Von Hand suchst
du in den Einstellungen unter **Über** über **Jetzt nach Updates suchen**. Ob
beim Start automatisch geprüft wird, stellst du dort ebenfalls ein.
