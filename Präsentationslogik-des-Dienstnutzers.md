# Präsentationslogik des Dienstnutzers
Die Präsentationslogik des Dienstnutzers unseres Projekts Studiquiz basiert auf node-js in Kombination mit ejs. Die HTML Seiten wurden mittels CSS und Javascript gestaltet und für ein responsives Design wurde die bootstrap.css verwendet. Zum ersten kann sich ein User auf der Startseite einloggen oder registrieren. Sobald dies geschehen ist, erscheint sein Username und ein Link zum ausloggen, der Loginbereich wird ausgeblendet. Jetzt kann er die Bereiche Quiz, Neue Frage erstellen und Statistik nutzen, ist er nicht eingeloggt erscheint ein Text der ihn auffordert sich einzuloggen.
Wenn der Bereich Quiz gewählt wurde, muss der User erst ein Fach auswählen. Nachdem er eine Frage beantwortet hat wird mittels AJAX die Antwort an die Statistik gesendet. Geht er nun in den Statistikbereich wird ihm die Anzahl der richtig und falsch beantworteten Fragen fächerübergreifend in einem Säulendiagramm angezeigt. Dazu kann er zwischen den Buttons Gesamt und den anderen Fächern entscheiden und somit filtern welche Statistik er sehen möchte.

![layout](https://github.com/egette/WBA2SS15SchulzKelmGette/blob/master/Doku/Codeschnippsel/layout.jpg)


![...](https://github.com/egette/WBA2SS15SchulzKelmGette/blob/master/Doku/Codeschnippsel/quiz1.JPG)


![....](https://github.com/egette/WBA2SS15SchulzKelmGette/blob/master/Doku/Codeschnippsel/quiz2.jpg)

#Präsentationslogik des Quiz

Mittels ejs werden die Json-Daten der Fragen in die HTML Seite geladen und innerhalb eines "fieldsets" geschrieben. Jede Antwortmöglichkeit hat ein eigenen Radio-Button und einen value der von 0 bis 3 geht. 
Dieser value wird mit der Variable der richtigen Antwort verglichen und danach mit AJAX auf die Ressource "/statistic" weitergeleitet. Sobald dieser AJAX POST abgeschickt wurde, wird die Seite neugeladen und somit die Daten einer anderen Frage geladen. 

Als Alternative zu unserer Präsentationslogik könnten auch die Daten mittels AJAX injiziert werden, sodass die Seite bei der Beantwortung einer Frage nicht neugeladen werden müsste. Dies konnten wir aufgrund des Zeitmangels nicht realisieren. 

#Präsentationslogik der User
Über das Node Plugin "node-localstorage" wird beim erfolgreichen einloggen der Username und ein Token lokal beim User zwischengespeichert. Beim Dienstnutzer werden diese Variablen eingelesen und in die HTML Dateien geschrieben. 
Ein kurzer Javascript-Code in diesen HTML Seiten überprüft ob der User eingeloggt ist oder nicht und ändert gegebenenfalls Klassen in der HTML so, dass nur die Bereiche sichtbar sind, die von eingeloggten User sichtbar sein sollen.


![......](https://github.com/egette/WBA2SS15SchulzKelmGette/blob/master/Doku/Codeschnippsel/statistik.JPG)
#Präsentationslogik der Statistiken
Die Statistiken werden nach User in die ejs Datei injeziert und mit jQuery verarbeitet. Hierzu werden aus den richtig und falsch beantworteten Fragen ein Prozentwert errechnet welcher dann prozentual auf die maximale Höhe der Balken aufgeteilt wird um eine optisch ansprechende Darstellung zu gewährleisten.