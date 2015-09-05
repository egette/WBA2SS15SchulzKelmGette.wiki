#Dokumentation des Prozesses



#Beschreibung der Vorgehensweise

Für die Vorgehensweise haben wir uns zunächst an die Vorgaben gehalten, welche im Workshop gemacht wurden. Dazu gehörten die Erstellung einer Ressourcentabelle und eine Auflistung von möglichen Usecases.
Gerade die Ressourcentabelle war eine große Hilfe im weiteren Verlauf der Erstellungen des Service, jedoch wurden einige Ressourcen abgeändert da sie in der praktischen Umsetzung leider nicht so verwendet werden konnten, wie die ursprüngliche Intention war. Hierzu wurde beispielsweise die Unterressource „/statistics“, die in der Ressourcentabelle als Unterressource der User angegeben war, zu einer eigenständigen Ressource da dies den zugriff auf die Ressource vereinfachte.

Beim tatsächlichen Beginn der Programmierung des Service mussten wir uns als erstes mit Node.js vertraut machen da, auch wenn bei einigen Mitgliedern des Teams bereits Vorkenntnisse in Javascript vorhanden waren, diese Sprache serverseitig zu verwenden für alle Neuland war. Zudem war auch eine intensive Beschäftigung mit Redis von Nöten da auch dies eine unbekannte Datenbank darstellte.

Als erstes wurden einfache Versuche mit simplen HTTP Verben auf den Server vorgenommen. Nach dem diese Versuche erfolgreich waren, wurde Redis eingebunden und POST und GET auf User als erstes implementiert. Darauf folgten das updaten und löschen der User über PUT und DELETE nach ID sowie das auslesen aller Nutzer über eine GET anfrage auf die jeweilige Ressource ohne ID. Nach der erfolgreichen Implementation der Nutzer folgte das gleiche für Fragen.

Nachdem die grundlegenden Funktionen des Dienstgebers funktionsfähig waren stand der Dienstnutzer an nächster Stelle. Als dieser nach einigem testen lauffähig war, begann die Implementation der ersten Anfrage vom Dienstnutzer auf den Dienstgeber. Dies war das hinzufügen einer neuen Frage, welches die ersten Probleme aufwarf.
Die Daten die an den Dienstgeber gesendet wurden waren nicht im richtigen Format, so dass der Dienstgeber die ihm zugesendeten Daten nicht verarbeiten konnte. Jedoch konnte dieser Fehler relativ schnell beseitigt werden und der nächste Schritt wurde implementiert, das Erstellen eines Quiz, welches wieder problemlos verlief.
Der nächste Schritt war die Implementation der Nutzeroberfläche wobei hier Bootstrap zur Hilfe gezogen wurde um eine schnellere Implementation zu ermöglichen.
Das Erstellen der Statistiken war der nächste Schritt welcher wieder einige Probleme aufwarf, da der asynchrone Ajax POST, welcher bei der Beantwortung einer Frage abgeschickt wurde nicht komplettiert werden konnte, da das Quiz als Form geschrieben war, welche beim abschicken die Seite neu lud. Nach dem erkennen dieses Problems war das beheben jedoch einfach und die Statistiken mussten nur noch nach Fächern aufgeteilt werden.
Der letzte Schritt war eine Implementation von Nutzern, welche sich mittels eines Tokens authentifizieren. Leider konnte diese Funktion aus Zeitmangel nicht komplett fertig gestellt werden und der Nutzer erhält kein Feedback bei einem fehlerhaften Nutzernamen oder Passwort.


#Fazit

Im großen und ganzen haben wir nahezu alle Ziele, die wir uns gesetzt haben, auch erreichen können. Die Funktionen wie ein Feedback beim Login oder ein Admin Bereich hätten wir bei etwas mehr Zeit durchaus realisieren können. 
Durch dieses Projekt haben wir viel über Middlewares, Datenbanken und den generellen Aufbau von Serverstrukturen gelernt. Das Praktische Anwenden des gelernten Wissens aus der Vorlesung und dem Workshop war eine gute Basis für das Projekt und hat uns sehr geholfen.
Für zukünftige Projekte haben wir einige Dinge mitgenommen, wie beispielsweise, dass eine gute Planung, gerade die der Ressouren und der Datenbankstruktur von Anfang an von fundamentaler Wichtigkeit sind, um einen strukturierten und stabilen Service zu gewährleisten.

![Arbeitsmatrix](https://raw.githubusercontent.com/egette/WBA2SS15SchulzKelmGette/master/Doku/Codeschnippsel/Arbeitsmatrix.png)