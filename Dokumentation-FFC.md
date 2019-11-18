## Get Started

Die Datei `ffc.js` ist der eigentliche Compiler und bietet einen Export der Funktion compile. Wenn man nur diese Datei einbinden möchte kann man das wie folgt:
```javascript
const ffc = require('./ffc.js');

ffc(automatonJSON, options);
```

Man hat auch die Möglichkeit durch die `index.js` den Compiler als CLI-Anwendung zu nutzen. Dafür kann folgende Syntax genutzt werden:
```
node index.js -fn myAutomatFromFLACI.json
``` 

Wie man sieht, benötigt man NODE JS für die Ausführung der Datei. `-fn` steht für filename und dort kann man den Namen einer Datei im gleich Ordner angeben. Sollte eine JSON sein und im Format einer AutomatenJSON von FLACI.

Weiter Flags für die Anwendung:
* `-a`, gib eine Zahl an, um eine Beispieljson zu übersetzen. Diese sind im Code der `index.js` enthalten. ( von 0 bis 4)
* `-sd`, wenn diese Flag angegeben wird tauscht der Compiler alle Dollars durch Und-Zeichen aus. Da manche LaTeX-Compiler Probleme mit dem Dollarzeichen haben, kann das sinnvoll sein.
* `-fy`, alle y-Werte werden invertiert.

## Die Optionen des Compilers

Die Optionen werden dem Compiler als Objekt übergeben, sind jedoch komplett optional.

Key | Value | Default | Beschreibung
--- | :---: | :---: | ---
width | number | 120 | Die maximale Breite des erzeugten Graphen
height | number | 180 | Die maximale Höhe des erzeugten Graphen
flipY | boolean | false | Wenn true, dann werden die y-Werte invertiert
swapDollar | boolean | false | Wenn true, werden die Dollars durch Und-Zeichen ersetzt
