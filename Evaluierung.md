# Evaluierung
## Datensatz
Der Datensatz fuer das Testen der Kennzeichen-Erkennung besteht aus 43 Bildern auf
denen zum Grossteil Autos in verschiedener Groesse, Marke und Position vorhanden sind.
Des Weiteren ist der Datensatz auch so aufgebaut, dass sich auf den Bildern nicht nur
einzelne Fahrzeuge befinden, sondern auch mehrere Fahrzeuge auf einem Bild. Die Lichtqualitaet wurde als gut angesetzt.
Auf diesen 43 Bildern befinden sich insgesamt58 Kennzeichen.
Die Groesse der Bilder in Pixel betraegt bei allen Blder 2560 x 1920px, beziehungsweise
1920 x 2560px sofern es sich um ein Hochformatbild handelt. Alle Bilder des Testdatensatzes
wurden durch Gruppenmitglieder erzeugt und bereitgestellt.
## Sind alle gefundenen Objekte Schilder oder wurden falsche Objekte detektiert?
Am Ende des Algorithmus werden gefundenen
Merkmale die nicht Kennzeichen entsprechen nicht
als solches identifiziert. Daher ist gewaehrleistet
dass es sich bei allen gefundenen UEbereinstimmung
auch um Kennzeichen handelt. Es werden jedoch
alle Merkmale die gefunden wurden zur
ueberpruefung ueberreicht. Da der Algorithmus auf
rechteckige Merkmale basiert, kommt es natuerlich
vor, dass rechteckige Objekte zur ueberpruefung bereitgestellt werden - in Abb14 nden
sich solche Objekte vor - in diesem Bild wird zum Beispiel eine Fensterfront erkannt.
Die anderen ueberpruefungen sorgen jedoch dafuer, dass derartige Objekte nicht als Kennzeichen
erkannt werden. Die Bildnummer aus dem zugehoerigen Datensatz ist Nummer 2.
## Wurden alle vollstaendig sichtbaren Schilder detektiert?
Der Algorithmus erkennt einen Grossteil des Inputs und kann eine Vielzahl von Kennzeichen
 
nden. Im Testdatensatz wurden diverse Kennzeichen jedoch nicht erkannt. Es
handelt sich hierbei um die Bilder 1,3,6,9,15,16,18,32. Einige von diesen Bildern enthalten
mehrere Kennzeichen. Die Erkennung von mehreren Kennzeichen in einem Bild ist
auf alle Faelle gewaehrleistet, jedoch nicht in allen Faellen moeglich gewesen. Im naechsten
Abschnitt wird darauf eingegangen warum die Erkennung bei diesen Kennzeichen fehlschlug.
## Woran scheitern nicht gefundene Objekte?
Ein Grundstein des Algorithmus ist die Verwendung
des Canny-Filters. In einigen Faellen kann es
vorkommen, dass der Canny-Filter Loecher im Bereich
der Kennzeichen laesst. Beim Fuellen dieser
Flaechen werden diese Flaechen im weiteren Verlauf
natuerlich inkorrekt gefuellt und entsprechen nicht
mehr dem eigentlichen Kennzeichen. Dadurch verliert
die Flaeche saemtliche Rechtecksform und wird
auch im weiteren Verlauf des Algorithmus aus der
Betrachtnahme ausgeschlossen.
Dieses Problem wurde insofern versucht zu behoben, dass die gelassenen Luecken geschlossen
werden. Dadurch koennen sich aber auch Flaechen, die nicht zusammengehoeren
verbinden und so falsche Flaechen bilden.
Ein weiteres Problem kann durch die Buchstabenpruefung auftreten. Erscheint die Schrift
im transformierten Bild etwas schraeg, kann es sein, dass die Buchstaben teilweise nicht
mehr erkannt werden, so dass das Objekt nicht als Kennzeichen erkannt wird.avel
Auch bei der Rechteckserkennung, welche jedoch eher kaum Probleme generierte, traten
Interessante Faelle auch. Zum Beispiel wurde hier ein Logo der Marke Audi als Rechteck
erkannt. Wenn man sich jenes Logo und die erzeugte Funktion genauer ansieht liegt es
grundsaetzlich nahe, dass es zu dieser Erkennung kommen kann.
## Wurden alle Kennzeichen korrekt transformiert?
Alle Bilder aus dem Testdatensatz konnten korrekt transformiert werden und in sinngemaess  ausgerichtet in der Endanzeige angezeigt werden.
## Sind alle Bilder vollstaendig oder fehlt ein Teil?
In unserem Testdatensatz wurde nur ein Kennzeichen
nicht vollstaendig erkannt. Uu diesem Problem
fuehrte war ein Blaustich innerhalb des Kennzeichens,
wodurch der Algorithmus dachte, der blaue
Abschnitt seie bereits vorhanden.
## Wie viele Prozent der Testbilder
fuehrten zu einem korrekten Ergebnis?
Von allen 58 gegebenen Kennzeichen wurden wurden
50 Kennzeichen korrekt erkannt. Daher wurden
86.20 Prozent des Testdatensatzes korrekt erkannt.
8 Kennzeichen konnten aufgrund von oben genannten
Problemen nicht erkannt werden.
## Wie verhaelt sich die Laufzeit des Algorithmus, woran liegen Probleme?
Der Algorithmus hat eine langsame Laufzeit die auf den vielen vorgenommenen Operationen
beruht. Ein Bild braucht durchschnittlich 90 Sekunden (auf einem i5 Quadcore
mit 3.5 GHz) Dadurch, dass unser Canny-Filter eine grosse Menge an Kanten erzeugt,
kann es sehr lange dauern, alle Flaechen in dem Bild zu aenden, insbesondere, wenn viele
solche Flaechen entstehen (z.B. bei Gras). Grund dafuer ist vor allem die imfill-Methode
von Matlab. Die selbstimplementierten Teile haben eine relativ stabile Laufzeit.
