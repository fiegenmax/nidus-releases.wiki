# Buch setzen

In **Buch setzen** machst du aus deinem Manuskript ein fertiges E-Book (EPUB) für
deine Leser. Du öffnest die Ansicht über **Import & Export** und die Zeile
**Buch setzen**. Links wählst du in drei Reitern, wie das Buch aussieht, rechts siehst
du eine Vorschau. Unten wählst du den Speicherort und klickst auf **E-Book
erstellen**.

## Wie es sich von „Dokument erstellen“ unterscheidet

[[Dokument erstellen]] ist für Leute, die an deinem Text arbeiten: Lektorat,
Testleser, Agentur. Es macht ein Arbeitsdokument in Word, PDF oder Markdown, mit
Seitenformat, Rändern und Normseite. **Buch setzen** ist für Leute, die dein Buch
lesen. Es kennt kein Papier, sondern Vorlage, Kapitelkopf, Ornamente und Vorspann.

## Vorlage

Im Reiter **Vorlage** wählst du, wie das ganze Buch aussieht. Unter **Mitgeliefert**
stehen fertige Vorlagen, jede mit einer Probe aus Kapitelkopf und erster Zeile. Ein
Klick setzt das Buch neu, die Vorschau zeigt es sofort. Änderst du danach etwas im
Feinschliff, trägt die Vorlage den Zusatz **angepasst**.

## Feinschliff

Im Reiter **Feinschliff** änderst du einzelne Werte der Vorlage:

- **Schrift**: die Schrift für **Fließtext** und **Kapiteltitel** und den **Satz**.
- **Kapitelkopf**: **Zählung**, **Titelstil**, **Titelgröße**, **Ausrichtung** und
  ein **Ornament** über dem Titel.
- **Im Text**: der **Kapitelanfang** (etwa mit **Initiale**) und der
  **Szenentrenner** zwischen zwei Szenen.

Amazon empfiehlt, den Fließtext bei der Schrift des Lesegeräts zu lassen. Deshalb
steht der Fließtext anfangs auf **Schrift des Lesegeräts** und der Satz auf
**Lesegerät**; das Gerät setzt dann meist Blocksatz. Wählst du eine eigene Schrift,
bettet Nidus sie ins Buch ein.

## Aufbau

Im Reiter **Aufbau** legst du fest, was ins Buch kommt. Unter **Vorspann** stehen
das **Cover** und die Seiten **Titelseite**, **Impressum**, **Widmung** und
**Inhalt**; du nimmst jede Seite auf
oder lässt sie weg und füllst ihren Text. Unter **Gestaltung** stellst du für die
Seite Position, Schriftgröße und Ornament ein. Unter **Manuskript** hakst du die
Kapitel an, die ins Buch sollen. Die **Sprache** des Buchs stellst du hier auch ein.

Was ein Kapitel ist, wie gezählt wird und wo Szenen wechseln, legen die
Formatvorlagen von [[Dokument erstellen]] fest. Kapitel und Zählung kommen von
dort, damit du nichts doppelt einstellst. Der Knopf **Formatvorlagen …** im
Feinschliff öffnet sie. Wendest du dort ein anderes Profil an, ändert das auch die
Abschnitte deines E-Books.

### Nachspann

Unter **Nachspann** stehen drei Seiten nach dem letzten Kapitel: **Dank**,
**Zur Person** und **Weitere Bücher**. Hak eine Seite an, damit sie ins Buch kommt.
Jede hat eine **Überschrift**, die anfangs der Buchsprache folgt, und eine eigene
**Gestaltung**.

Auf **Zur Person** nimmst du mit **Foto wählen …** ein JPEG- oder PNG-Bild. Nidus
legt es in den Ordner `assets` deines Projekts und übernimmt es unverändert. Mit
**Foto ersetzen …** tauschst du es aus, mit **Entfernen** steht die Seite wieder
ohne Foto da. Die **Bildbeschreibung** sagt Lesern mit Vorlese-Funktion, was das
Foto zeigt. Lässt du sie leer, gilt „Foto von“ mit deinem Autornamen. Fehlt die
Datei, etwa weil die Synchronisierung noch nicht fertig ist, zeigt Nidus einen
Hinweis, und die Seite erscheint ohne Foto.

Unter **Weitere Bücher** trägst du mit **Buch hinzufügen** deine anderen Titel ein.
Ein Verweis wird im Buch nur ein Link, wenn er mit `http://` oder `https://`
beginnt und eine gültige Webadresse ohne Leerzeichen ist. Sonst zeigt Nidus einen
Hinweis unter dem Feld und in der Buchprüfung.

## Cover

Die Zeile **Cover** steht im **Aufbau** unter **Vorspann** vor der Titelseite. Ohne
Bild zeigt sie eine Ablagefläche: Zieh ein PNG- oder JPG-Bild aus deinem
Dateimanager darauf oder nimm es mit **Bild wählen …**. Nidus legt es in den
Ordner `assets` deines Projekts und übernimmt es unverändert: Es wird weder
verkleinert noch umgerechnet. Danach siehst du das Cover groß. Mit **Ersetzen …**
oder einem Bild, das du darauf ziehst, tauschst du es aus; mit **Entfernen** hat
das Buch wieder kein Cover. Eine Datei in einem anderen Format nimmt Nidus nicht an.

Bereite das Bild deshalb in der Größe vor, die dein Shop empfiehlt:

- KDP: 1.600 × 2.560 Pixel (Breite × Höhe).
- Apple Books: mindestens 1.400 Pixel an der kürzeren Seite.

Unter dem Bild stehen Dateiname, Maße in Pixeln, Seitenverhältnis und Dateigröße,
darunter je eine Kachel für **KDP**, **Apple Books** und **Tolino**. Die Kachel sagt,
was der Shop aus deinem Buch übernimmt, oder nennt kurz, was am Bild nicht passt.
Darunter stehen die Hinweise ausführlich. Nidus weist dich darauf hin, wenn die
kürzere Seite unter 1.400 Pixeln liegt, die Höhe nicht etwa das 1,4- bis 1,7-Fache
der Breite ist, das Bild mehr als 4 Megapixel hat oder die Datei größer als 5 MB ist.
Dieselben Hinweise meldet **Prüfen**. Sie halten das E-Book nicht auf: Das Bild
kommt trotzdem unverändert hinein. Verkleinere es vorher, wenn dein Shop es verlangt.

Das Häkchen der Zeile **Cover** bestimmt, ob das Buch vor der Titelseite eine
eigene Cover-Seite bekommt. Ohne Häkchen steht das Bild nur als Titelbild im Buch,
das Shops und Lesegeräte in der Bibliothek zeigen. KDP stellt das Cover selbst vor
dein Buch; mit Cover-Seite sehen Leser es dort doppelt. Nimm für KDP deshalb das
Häkchen heraus.

Ein Klick auf die Zeile **Cover** zeigt das Cover in der Vorschau so, wie es im Buch
die Seite füllt, auch ohne Häkchen. Mit Häkchen blätterst du von der Titelseite
zurück auf das Cover. Ohne Bild zeigt die Vorschau dort, dass noch kein Cover gewählt
ist; fehlt die Datei, steht dort „Cover-Bild nicht gefunden“.

Der **Alternativtext** beschreibt das Bild für Leser, die es nicht sehen, etwa mit
einer Vorlese-Funktion. Lässt du das Feld leer, gilt der Vorschlag „Cover: Titel von
Autor“, der blass im Feld steht und deinen Buchdaten folgt. Einen eigenen Text
behält Nidus; leerst du das Feld, gilt wieder der Vorschlag.

Für die Rechte am Bild bist du selbst verantwortlich. Verwende nur ein Bild, das du
für dein Buch nutzen darfst, etwa ein eigenes oder eines mit passender Lizenz.

Fehlt die Bilddatei, etwa weil sie aus dem Ordner `assets` gelöscht wurde, steht im
**Aufbau** statt des Covers „Cover-Bild nicht gefunden“. Dort nimmst du mit
**Bild neu wählen …** oder durch Ziehen ein neues Bild, oder du entfernst das Cover.
Fehlt das Bild beim Erstellen, bietet die Meldung **Bild neu wählen** und
**Cover entfernen** an. Danach erstellt Nidus das E-Book gleich noch einmal.

## Eigene Vorlagen

Gefällt dir eine Gestaltung, speicherst du sie mit **+ Vorlage** als eigene Vorlage.
Sie steht dann unter **Eigene** und gilt in allen deinen Projekten. Über das Menü
einer eigenen Vorlage kannst du sie mit **Vorlage aktualisieren** auf den jetzigen
Stand bringen, **Umbenennen**, **Löschen** oder **Als Datei exportieren …**. Mit
**Aus Datei laden …** holst du eine Vorlage zurück, die du oder jemand anderes
exportiert hat.

## Prüfen

Der Knopf **Prüfen** links neben **E-Book erstellen** sieht dein Buch durch. Die
Liste **Prüfung** zeigt **Probleme**, die Lesern oder einem Shop auffallen, und
**Hinweise**, die gut zu wissen sind: etwa ein fehlender Titel, eine leere Widmung,
offene Stellen im Text oder Zeichen, die einer eingebetteten Schrift fehlen. Jede
Zeile führt mit **Zeigen**, **Zum Feinschliff** oder **Im Manuskript öffnen** an die
Stelle. Ohne Befund steht dort **Nichts gefunden.**

Dieselbe Prüfung läuft beim Erstellen mit; die Meldung nennt dann die Zahl der
Befunde. Nichts davon hält dich vom Erstellen ab. Vor dem Schreiben prüft Nidus
außerdem, ob die Datei richtig aufgebaut ist. Schlägt das fehl, liegt der Fehler in
Nidus: Die Datei wird nicht gespeichert, und die Meldung bittet um einen
Fehlerbericht.

## Auf dem Lesegerät ansehen

Die Vorschau in Nidus zeigt, wie du das Buch gestaltet hast. Lesegeräte setzen es
aber selbst, und Leser können Schrift, Größe und Ausrichtung ändern. Sieh dir dein Buch
deshalb vor dem Veröffentlichen auf echten Lesegeräten an. Am Fuß der Liste
**Prüfung** fasst **Auf dem Lesegerät ansehen …** das zusammen.

Womit du dein Buch ansiehst:

- Kindle Previewer, kostenlos von Amazon, wandelt die Datei wie KDP
- Apple Books
- Thorium Reader
- ein Kobo- oder Tolino-Gerät

Worauf du achtest:

- Titelseite und Inhalt
- ein Kapitelanfang
- ein Szenenwechsel
- einmal im Dunkelmodus
- einmal mit großer Schrift
- ein Kapitel mit einer Vorlese-Funktion anhören

EPUBCheck prüft E-Books gegen die Norm. Viele Shops prüfen Einreichungen damit.
Jede Vorlage von Nidus besteht diese Prüfung. Vor jeder neuen Version wird das
erneut geprüft. Deine fertige Datei kannst du zusätzlich selbst prüfen, mit
EPUBCheck als eigenem Programm.

## Was im Buch steht

Neben deinem Text schreibt Nidus ins Buch:

- Titel, Autor und Sprache aus deinem Projekt.
- Ein Inhaltsverzeichnis für das Lesegerät, auch wenn die Seite **Inhalt** nicht
  im Buch ist.
- Angaben zur Barrierefreiheit: Das Buch ist als Text lesbar, hat ein
  Inhaltsverzeichnis, eine feste Lesereihenfolge und eine Gliederung, und Leser
  können die Darstellung anpassen. Das sind Angaben über das Buch, kein Nachweis,
  dass es eine Norm oder ein Gesetz erfüllt.
- Für jede eingebettete Schrift ihre Lizenz als Textdatei. Nutzt ein Ornament die
  Umrisse aus der Schrift Noto, liegt auch deren Lizenz bei.

## Was du verwenden darfst

Alles, was Nidus in dein Buch schreibt (Ornamente, Gestaltung), darfst du frei
verwenden, auch für Bücher, die du verkaufst. Für die eingebetteten Schriften gilt
deren Lizenz, die dem E-Book beiliegt.

## Was es noch nicht gibt

- Ein eigenes Bild als Ornament und weitere Schriften.
- Ein Buch für den Druck. Ein PDF machst du mit [[Dokument erstellen]].
