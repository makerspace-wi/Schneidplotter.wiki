1. PC starten

2. Inkscape per Desktop-Icon starten

3. In Inkscape die zu schneidplottende Grafik erstellen oder hereinladen

4. Unter Men&uuml;punkt Pfad -> Objekt in Pfad umwandeln ...

5. Datei -> Speichern unter ... 
   Verzeichnis ausw&auml;hlen, z.B. maker / Dokumente
   Namen angeben mit Endung .hpgl
   HP Graphics Language Datei (*.hpgl) selektieren
   Speichern
   im folgenden Dialog alle Einstellungen &Uuml;bernehmen und OK dr&uuml;cken

6. Plotter einschalten

7. Zuerst ohne Messer einen Probelauf durchf&uuml;hren, dafür R&auml;ndelschraube l&ouml;sen und Messer herausnehmen

8. Folien einspannen

9. Am Plotter "ON LINE"-Taste dr&uuml;cken, im Display erscheinen Zahlen
   &Uuml;ber die Pfeiltasten den Schneidekopf an der rechten vordern Kante der Folie platzieren und die mittlere Taste zwischen den Pfeiltasten kurz dr&uuml;cken, im Display erscheint 0.0 und 0.0
   
10. "ON LINE"-Taste dr&uuml;cken und im Display erscheint: ON LINE

11. Am Computer das Desktop-Icon Terminal doppelklicken

12. Im Fenster zum Verzeichnis mit der hpgl-Datei wechseln:
   cd Dokumente

13. Mit dem Kommand ls die Dateien im Verzeichnis kontrollieren, die erstellte hpgl-Datei sollte sich dort befinden

14. Datei zum Plotterschicken:
  plottool.py dateiname.hpgl
  die Frage nach continue mit y beantworten


weitere Optionen:

plottool.py --mirror --width 100 logo.hpgl 

spiegelt den Ausdruck und Skaliert ihn auf 100mm Breite

