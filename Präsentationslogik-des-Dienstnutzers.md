# Präsentationslogik des Dienstnutzers
Die Präsentationslogik des Dienstnutzers unseres Projekts Studiquiz basiert auf node-js in Kombination mit ejs. Die HTML Seiten wurden mittels CSS und Javascript gestaltet und für ein responsives Design wurde die bootstrap.css verwendet. Zum ersten kann sich ein User auf der Startseite einloggen oder registrieren. Sobald dies geschehen ist, erscheint sein Username und ein Link zum ausloggen, der Loginbereich wird ausgeblendet. Jetzt kann er die Bereiche Quiz, Neue Frage erstellen und Statistik nutzen, ist er nicht eingeloggt erscheint ein Text der ihn auffordert sich einzuloggen.
Wenn der Bereich Quiz gewählt wurde, muss der User erst ein Fach auswählen. Nachdem er eine Frage beantwortet hat wird mittels AJAX die Antwort an die Statistik gesendet. Geht er nun in den Statistikbereich wird ihm die Anzahl der richtig und falsch beantworteten Fragen fächerübergreifend in einem Säulendiagramm angezeigt. Dazu kann er zwischen den Buttons Gesamt und den anderen Fächern entscheiden und somit filtern welche Statistik er sehen möchte.

![layout](https://github.com/egette/WBA2SS15SchulzKelmGette/blob/master/Doku/Codeschnippsel/layout.jpg)


![eingeloggt](https://github.com/egette/WBA2SS15SchulzKelmGette/blob/master/Doku/Codeschnippsel/eingeloggt.JPG)

![...](https://github.com/egette/WBA2SS15SchulzKelmGette/blob/master/Doku/Codeschnippsel/quiz1.JPG)

![..](https://github.com/egette/WBA2SS15SchulzKelmGette/blob/master/Doku/Codeschnippsel/quiz1.JPG)

![....](https://github.com/egette/WBA2SS15SchulzKelmGette/blob/master/Doku/Codeschnippsel/quiz2.jpg)

![......](https://github.com/egette/WBA2SS15SchulzKelmGette/blob/master/Doku/Codeschnippsel/statistik.JPG)