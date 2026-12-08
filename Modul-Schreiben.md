# Modul Schreiben

Im Schreiben-Modul entsteht dein Manuskript direkt neben dem Weltwissen, ohne
das Werkzeug zu wechseln.

## Das Manuskript aufbauen

Die Seitenleiste links zeigt dein Manuskript als Baum aus **Ordnern** und
**Szenen**. Ordner bilden die Gliederung (etwa Teile und Kapitel), Szenen tragen
den Text. Die Knöpfe oben rechts neben **Manuskript** legen eine neue Szene oder
einen neuen Ordner an und klappen alle Ordner ein oder aus. Per Ziehen ordnest
du den Baum um.

Hast du schon woanders geschrieben, kannst du **importieren**: ein Word-, RTF-,
ODT-, Markdown- oder Text-Dokument oder ein ganzes Scrivener-Projekt. Beim Import
eines Dokuments entscheidest du, ob alles zu einer einzigen Szene wird oder ob
Nidus es an den Überschriften in Ordner und Szenen aufteilt. Den Import startest
du aus jedem Modul über **Import & Export** und die Zeile **Manuskript
importieren** oder über die Befehlsleiste.

## Der Editor

Eine Szene öffnest du mit einem Klick; geschrieben wird im Editor in der Mitte.
Über die Formatierungsleiste setzt du Schriftart und -größe sowie Fett, Kursiv,
Unterstrichen und Durchgestrichen, Textfarbe und Markierung. Als Absatzformate
gibt es Absatz, Überschriften, Zitat, Ausrichtung, Aufzählungen und
nummerierte Listen, dazu einen Szenenwechsel als Trenner im Text. Passt die
Leiste nicht in eine Reihe, liegen die selteneren Formate hinter dem Knopf **⋯**
(Weitere Formatierung).

Welche Schrift und welche Abstände neue Szenen bekommen, legst du als
**Editor-Standard** in den Einstellungen fest. Jede Szene behält ihr eigenes
Format; auf Wunsch ziehst du den aktuellen Standard nachträglich auf alle
bestehenden Szenen.

Unten oder rechts vom Text liegt das Metadaten-Panel mit den Reitern
**Synopsis**, **Metadaten** und **Notizen**. Es zeigt Felder zur Szene, die du
im Kategorie-Editor gestaltest. Neben dem Text kannst du außerdem **Randnotizen**
anheften: Text markieren und anheften oder in die Randspalte doppelklicken.

## Die Manuskript-Übersicht

Neben dem Editor gibt es eine tabellarische Übersicht über das ganze Manuskript.
Du erreichst sie über den Baum links: Ganz oben steht die Zeile **Manuskript** —
ein Klick darauf zeigt das ganze Buch als Tabelle. Die Übersicht zeigt eine Zeile
je Ordner und Szene — mit Status, Wortzahl, einem Notiz-Hinweis und „Zuletzt
geändert". Ordner-Zeilen fassen ihren Teilbaum zusammen (Wortsumme und wie viele
Szenen fertig sind); die Summenzeile unten zählt den sichtbaren Ausschnitt.

Was rechts steht, bestimmt also allein deine Auswahl im Baum: **Manuskript** das
ganze Buch, ein **Ordner** dessen Ausschnitt, eine **Szene** den Editor.

- **Eingrenzen:** Ein Klick auf einen Ordner im Baum links zeigt nur dessen
  Inhalt; über die Leiste darüber kommst du zurück zum ganzen Manuskript.
- **Status direkt setzen:** Den Szenen-Status änderst du direkt in der Zeile —
  ohne die Szene zu öffnen.
- **Zur Szene springen:** Ein Klick auf eine Szenen-Zeile öffnet sie im Editor.

## Fokus-Modus

Der **Fokus-Modus** blendet alles außer dem Text aus. Du stellst die Textbreite,
den Hintergrund und die Schrift ein, kannst das Schreibmaschinen-Scrollen
aktivieren (die aktuelle Zeile bleibt mittig) und die aktuelle Zeile oder den
aktuellen Absatz hervorheben lassen.

## Rechtschreibung und Grammatik

Die Prüfung stellst du pro Projekt ein: **Aus**, nur **Rechtschreibung** oder
**LanguageTool** für Rechtschreibung und Grammatik zusammen. LanguageTool läuft
lokal auf deinem Rechner; dafür lädst du einmalig das Sprachpaket herunter (es
braucht Java). Markierte Stellen kannst du **ignorieren** oder das Wort **zum
Wörterbuch hinzufügen**, damit es nicht erneut anschlägt. Dein persönliches
Wörterbuch pflegst du in den Einstellungen.

## Synonyme

Zu einem Wort im Text schlägst du Synonyme nach, ohne Internet und ohne
Download. Klick mit der rechten Maustaste auf das Wort und wähle **Synonyme …**,
oder setz die Schreibmarke ins Wort und drück **Strg+Umschalt+Y** (auf dem Mac
**Cmd+Umschalt+Y**). Das Kürzel wirkt auch im Fokus-Modus und auf ein markiertes
Wort. In einer gesperrten Szene gibt es keine Synonyme.

Unter dem Wort öffnet sich ein Fenster mit der Grundform (zu „kroch“ etwa
„kriechen“) und den Bedeutungen. Wähle links eine Bedeutung und klick rechts auf
ein Wort, oder wähle es mit den Pfeiltasten und drück **Enter**. Das Wort im Text
wird ersetzt, am Satzanfang großgeschrieben. Eingesetzt wird die Grundform; die
Beugung passt du selbst an. **Strg+Z** nimmt das Ersetzen zurück, **Esc** schließt
das Fenster, und du schreibst weiter, wo du warst.

Findet Nidus nichts, etwa bei zusammengesetzten Wörtern wie „Kartentisch“, gib
im Fenster ein Teilwort oder ein verwandtes Wort ein und klick auf
**Nachschlagen**. Das gewählte Synonym ersetzt dann trotzdem das ganze Wort im
Text. Hast du mehrere Wörter markiert, öffnest du das Fenster nur mit dem Kürzel.
Gib darin ein Wort ein und klick auf **Nachschlagen**; das gewählte Synonym
ersetzt die ganze Markierung. Zu Artikeln wie „ein“ oder „die“ und zu
Pronomen wie „sie“ oder „seine“ schlägt Nidus im Text nichts nach. Willst du so
ein Wort doch nachschlagen, gib es im Fenster ein und klick auf
**Nachschlagen**. Derbe Ausdrücke sind zunächst ausgeblendet, mit **Anzeigen**
holst du sie dazu.

Die Synonyme stammen aus OpenThesaurus und gibt es nur auf Deutsch, auch bei
englischer Oberfläche.

## Eigene Synonyme

Für Begriffe deiner Welt, Namen und zusammengesetzte Wörter, die OpenThesaurus
nicht kennt, legst du eigene Synonymgruppen an. Sie gehören zum Projekt und
liegen im Projektordner unter `modules/writing/synonyms.json`. Im
Synonym-Fenster stehen sie unter **Eigene** vor den Bedeutungen aus
OpenThesaurus. Eine Gruppe erscheint bei jedem Wort, dessen Grundform zu ihr
gehört: Die Gruppe „parieren; abwehren; blocken (ugs.)“ siehst du bei
„parierte“ ebenso wie bei „abwehrte“.

**Format.** Eine Gruppe pro Zeile, die Begriffe durch Semikolon getrennt.
Stilangaben wie „ugs.“ oder „geh.“ stehen in Klammern hinter dem Begriff. Leere
Zeilen und Zeilen, die mit `#` beginnen, überspringt Nidus; Markdown-Listen mit
`-`, `*` oder `1.` gehen auch. Eine Gruppe braucht mindestens zwei Begriffe.
Doppelte Begriffe und Gruppen mit denselben Begriffen führt Nidus zusammen, ohne
auf Groß- und Kleinschreibung zu achten.

```text
# Kampf
parieren; abwehren; blocken (ugs.)
Hieb; Streich; Schlag
Drachenhort; Hort; Schatzkammer
```

**Im Synonym-Fenster.** Hinter den Wörtern jeder Bedeutung steht das Feld
**Eigenes Synonym hinzufügen**. Ist links eine eigene Gruppe gewählt, kommen
deine Begriffe dorthin. Ist eine Bedeutung aus OpenThesaurus gewählt, legt
Nidus eine neue eigene Gruppe aus der Grundform und deinen Begriffen an und
wählt sie gleich aus; die Zeile unter dem Feld sagt dir, was passiert. Mehrere
Begriffe trennst du mit `;`, **Enter** trägt sie ein. Findet Nidus zu einem Wort
nichts, steht neben der Suche **Eigene Gruppe**: Das Wort steht schon drin (bei
gebeugten Wörtern die Grundform, wenn sie eindeutig ist), du ergänzt weitere
Begriffe und klickst auf **Eigene Gruppe anlegen**. Bearbeiten und Löschen gehen
nur in den Einstellungen.

**In den Einstellungen.** Unter **Schreiben** auf der Seite **Synonyme** siehst
du alle eigenen Gruppen als Karten. Du durchsuchst sie, legst mit **+ Gruppe**
eine neue an, bearbeitest oder löschst eine. **Importieren …** liest eine
`.txt`- oder `.md`-Datei im Format oben; vor dem Übernehmen zeigt Nidus je
Zeile, ob sie neu ist, schon vorhanden oder übersprungen wird. **Exportieren …**
schreibt alle Gruppen als Textdatei im selben Format, etwa als Sicherung oder
für ein anderes Projekt.

**Listen mit einem Chat-Assistenten schreiben.** Nidus fragt selbst keine KI an.
Eine Liste im Format oben kannst du dir aber von einem Chat-Assistenten
schreiben lassen und dann importieren, zum Beispiel so:

```text
Erstelle Synonymgruppen für meinen Roman. Schreib je Zeile eine Bedeutung, die
Begriffe durch Semikolon getrennt, Stilangaben wie ugs. oder geh. in Klammern
hinter dem Begriff. Keine Überschriften, keine Nummerierung, keine Erklärungen.
Themen: Schwertkampf, Reisen zu Pferd, Wetter auf See.
Beispielzeile: parieren; abwehren; blocken (ugs.)
```

Prüf die Liste vor dem Übernehmen in der Vorschau des Imports.

## Suchen, Ersetzen, Vorlesen

Innerhalb einer Szene suchst und ersetzt du Text, wahlweise mit Beachtung der
Groß-/Kleinschreibung oder nur für ganze Wörter. Über **Vorlesen** lässt du dir
die Szene vorlesen; die Sprachausgabe (deutsche Stimme, offline) lädst du einmal
herunter.

## Wortziele und Statistik

Nidus zählt deine Wörter je Szene und insgesamt. Ein Schreibziel und deine
Fortschritte — Wörter pro Tag, Tempo bis zur Frist — siehst du im Dashboard
und in der Statistik.
