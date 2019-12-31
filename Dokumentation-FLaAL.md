Willkommen in der Dokumentation von FLaAL!

# Grundlagen
Um FLaAL zu benutzen, musst du die `FLaAL.sty` Datei aus dem `src/FLaAL` Ordner herunterladen. Dann kopierst du die Datei einfach in den gleichen Ordner wo auch deine `.tex` Datei liegt. In der `.tex` brauchst du dann die Zeile `\usepackage{FLaAL}` und schon kannst du alle Befehle von FLaAL nutzen.

# Befehle
# Umgebungen
## transitiongraph
Mit dieser Umgebung kann ein Übergangsgraph für Formale Sprachen erstellt werden.
### Argumente
Diese Umgebung nimmt ein optionales Argument. Folgende Argumente können genutzt werden:
- fa
- pa
- tm

Damit legt man fest um was für eine Art Automat es sich handelt. Gibt man kein Argument an, dann wird standardmäßig `fa` gewählt. `fa` steht für _finite automata_, `pa` steht für _pushdown automata_ und `tm` für _Turing machine_.

### Befehle in der Umgebung
**\state**

_Syntax:_ `\state[<TYP>]{<NAME>}{<X-POS>}{<Y-POS>}`

Argument | Beschreibung | Optional | Werte | Default
--- | --- | --- | --- | ---
TYP | Legt fest, von welchem Typ der Zustand ist. `n=normale Zustand`, `s=Startzustand`, `f=Finalzustand`, `sf=Start- und Finalzustand` | ja | s, f, sf, n | n
NAME | Der Name des Zustands, welcher in dem Zustand zu sehen ist und mit dem bei den Übergängen referenziert wird. | nein | Buchstaben a-zA-Z und Zahlen |
X-POS | Die X-Postition des Zustands. Der Sichtbereich auf einem A4-Blatt beträgt etwa 0-150. | nein | Reelle Zahlen |
Y-POS | Die Y-Position des Zustands. Der Sichtbereich auf einem A4-Blatt beträgt etwa 0-200. | nein | Reelle Zahlen |

**\transition**

_Syntax:_`\transition[<STYLE>]{<START>}{<ZIEL>}{<LABELS>}`

Argument | Beschreibung | Optional | Werte | Default
--- | --- | --- | --- | ---
STYLE | Für eine genauere Beschreibung von STYLE, bitte [hier](#style) nachlesen. | ja |
START | Der Zustand von dem der Übergang ausgeht. | nein | Ein Name eines Zustands, welchen man mit `\state` definiert hat.
ZIEL | Der Zustand zu dem der Übergang führt. | nein | Ein Name eines Zustands, welchen man mit `\state` definiert hat.
LABELS | Für eine genaue Beschreibung wie Labels angegeben werde, bitte [hier](#labels) nachlesen. |

### Style

Für den Style gibt es zwei Attribute, welche mit Komma getrennt werden. Zum einen gibt es das `line=` und zum anderen das `label=` Attribut. Beide stylen die Positionierung der Übergänge (line) oder des Labels (label).

Folgende Werte sind für `label=` möglich:
- top
- bot
- left
- right

Folgende Werte sind für `line=` möglich (selftransition, die Positionierung am Zustand):
- top
- bot
- left
- right

Folgende Werte sind für `line=` möglich (normaler Übergang, die Krümmung):
- left
- right
- straight

_Beispiele:_
* `\transition[line=left]{q1}{q2}{a;b}`
* `\transition[line=left,label=top]{q1}{q3}{c;d}`
* `\transition[label=bot]{q2}{q3}{a;b}`
* `\transition[label=left,line=left]{q4}{q4}{a;b;c;d}`

### Labels
Je nach Typ des Automaten, müssen die Labels etwas unterschiedlich angegeben werden. Was jedoch für alle gilt:

**Labels werden immer mit einem Semikolon getrennt.**

_Beispiel:_ `\transition{q1}{q2}{a;b;c;d}`

Typ | Beschreibung | Beispiel
--- | ------------ | --------
Finite Automata | Jedes Symbol aus dem Alphabet kann mit einem Semikolon getrennt angegeben werden. Um ein epsilon einzufügen kann man $\varepsilon$ als Zeichen angeben. Alternativ kann das erste Zeichen weggelassen werden und es wird automatisch ein Epsilon eingefügt. (`{;a;b}`) | `\transition{q1}{q2}{$\varepsilon$;a;b;c;d}`
Pushdown Automata | Alle Übergänge werden mit einem Semikolon getrennt. Der Top of Stack, das Eingabezeichen und das Kellerwort werden per Komma getrennt. Wenn das Kellerwort leer sein soll, kann das einfach frei gelassen werden. Zusätzlich kann auch das Eingabezeichen freigelassen werden, damit ein Epsilon eingefügt wird. | `\transition{q1}{q2}{\$,,\$;\$,,;\$,c,\$}`
Turing Machine | Alle Übergänge werden mit einem Semikolon getrennt. Das zu lesende Zeichen, das zu schreibende Zeichen und die Richtung werden durch ein Komma getrennt. | `\transition{q1}{q2}{0,1,R;1,0,L}`

# LaTeX Compiler

Dies ist eine Tabelle mit LaTeX Compilern, welche aufzeigt ob dieser Compiler für FLaAL genutzt werden kann:

Compiler | Kann genutzt werden | Probleme
-------- | ------------------- | --------
TeXLive | Ja | 
MikTeX | ? |
LuaLaTeX | Ja |
XeLaTeX | Ja |
LaTeX | Nein | Kein mehrfach auftreten von Dollarzeichen in den Labels von `\transition` möglich.
pdfLaTeX | Nein | Kein mehrfach auftreten von Dollarzeichen in den Labels von `\transition` möglich.

# Layout

Um die Graphen von FLaAL in ein bestimmtes Layout zu bringen, z.B. sie in zwei Spalten anzuordnen, können die herkömmlichen Befehle von LaTeX genutzt werden. Auch Funktionen wie `scalebox` können auf die Graphen angewandt werden.