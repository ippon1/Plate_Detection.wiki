# Gewahlte Problemstellung
## Ziel
Ziel ist es, auf einem Foto von Autos die Nummerntafeln zu lokalisieren, die perspektivische
Verzerrung herauszurechnen und alle so gefundenen Nummerntafeln neben dem
Originalbild anzuzeigen.
## Eingabe
Ein Foto in einem von MATLAB unterstuetzten Format, welches die unten beschriebenen
Bedingungen erfuellt.
## Ausgabe
Das Ergebnisbild besteht aus dem Originalbild, in welchem die Ecken der Schilder marikert
wurden. Daneben befindet sich ein weisser Bereich, in welchem die entzerrten Nummerntafeln
zu sehen sind, sofern welche gefunden wurden.
## Voraussetzungen
* Die zu erkennenden Nummernschilder muessen vollstaendig sichtbar sein und duerfen
nicht teilweise verdeckt sein.
* Die Nummernschilder sollten auf dem Bild klar sichtbar, erkennbar und nicht zu
klein sein.
* Es werden nur Eurokennzeichen mit dem blauen EU-Bereich auf der linken Seite
erkannt.
* Das Nummernschild sollte nicht stark gedreht sein oder gar auf dem Kopf stehen.
* Damit die Entzerrung funktioniert, sollte das Bild nicht zu nah an der Linse bzw.
so stark verzerrt sein, dass die Raender bereits rund erscheinen (keine Fischaugenobjektive
z.B.)
* Die Schilder sollten moeglichst gleichmaessig beleuchtet und bei Tageslicht aufgenommen
worden sein.
* Das Eingabefoto sollte eine Ausung von mindestens 1200 Pixel in der Breite
haben.

## Methodik
Abbildung 1
Unsere Methodik wurde durch [1] inspiriert. Um
das Bild in einen algorithmisch interpretierbaren
Zustand zu versetzen, verkleinern wir das Bild
auf eine Maximalbreite von 1200 Pixel und erzeugen
aus dem Graustufenbild ein Kantenbild mittels
Canny edge detection um in weiterer Folge jede
einzelne umschlossene Region des Bildes als Flaeche
zu markieren (Abbildung 1). Da im Kennzeichen
viele Zahlen und Buchstaben vorkommen, entsteht
durch das vorherige Fuellen eine Flaeche mit vielen
Loechern (aufgrund der Beschriftung), was ebenso
als Entscheidungskriterium zur Erkennung der
richtigen Flaeche herangezogen wird.
Bisher stehen uns eine Reihe loechriger Flaechen zur Verfuegung. Wir ltern nun weiter
indem wir pruefen, ob die Bilder viereckig sind und speichern die Position der Ecken.
An dieser Stelle werden die gefundenen viereckigen Objekte auf die urspruengliche Groesse
hochskaliert. Hier sollte jetzt eine UEberpruefung der Farb-/Kontrastverhaeltnisse gefundener
Gebilde stattfinden, die Eurozeichenueberpruefung ist jedoch im Bezug zur farblichen
Analyse hinreichend genug und macht vorher genanntes obsolet. Nun folgt eine geometrische
Transformation um die Verzerrung zu korrigieren und die Flaechen gerade zu richten.
Die linke Seite des Schilds wird auf das Vorhandensein blauer Farbe geprueft. Sollte das
gesuchte Blaue nicht vorhanden sein, so fehlt die Europa-Kennung und es werden etwa
8% der Breite des Bildes zur Linken hinzugefuegt, sofern in den 8% auch Blaues auftritt.
Falls nicht, so kommt es als Kennzeichen nicht in Frage und wird verworfen.
Zu guter Letzt werden alle verbliebenen Flaechen noch auf das Vorhandensein von
Zahlen und Buchstaben geprueft. Dies geschieht mittels durch eine von MATLAB bereitgestellte
Optical Character Recognition-Programmierbibliothek. Durch Adjustierung der
Parameter laesst sich das richtige Objekt ermitteln welches das Kennzeichen sein muss.
Dieses wird zum Schluss im Output neben dem Originalbild angezeigt.
## Evaluierungsfragen
* Sind alle gefundenen Objekte Schilder oder wurden falsche Objekte detektiert?
* Wurden alle vollstaendig sichtbaren Schilder detektiert?
* Woran scheitern nicht gefundene Objekte?
* Wie viele Prozent der Testbilder fuehrten zu einem korrekten Ergebnis?
* Sind die Schilder korrekt transformiert?
* Sind die Schilder vollstaendig oder fehlt ein Teil?
* Wie verhaelt sich die Laufzeit des Algorithmus, worin liegen Probleme?

[1] M.A. Massoud, M. Sabee, M. Gergais, and R. Bakhit. Automated new license plate
recognition in egypt. Alexandria Engineering Journal, 52:319{326, 2013.