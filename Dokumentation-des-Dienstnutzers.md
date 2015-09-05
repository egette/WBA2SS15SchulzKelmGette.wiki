# Dokumentation des Dienstnutzers

Zum einen haben wir eine Anwendungslogik auf dem Dienstnutzer (dienstnutzer.js). Sie besteht darin, dass der Nutzer des Dienstes zu einem Fach ein Quiz starten kann. Dieses Quiz beinhaltet Fragen des Faches die in einer zufälligen Reihenfolge ausgegeben werden, ohne dass sich die gleiche Frage wiederholt bis alle Fragen des Faches vom Nutzer beantwortet wurden. Die Antworten zu den jeweiligen Fragen werden ebenfalls in einer zufälligen Reihenfolge präsentiert.
Dies funktioniert, da jede Frage eine ID zugewiesen bekommt, weil jedes Fach ein Array mit den dazugehörigen IDs der Fragen hat. 

`var externalRequest = http.request(options_fach_id, function(externalResponse) {
    console.log('Verbunden und sucht die QuestionIDs zum Fach');
    externalResponse.on('data', function(chunk) {
      var adata = JSON.parse(chunk);
      //Die leeren Stellen aus dem Array mit den IDs werden rausgefiltert 	
      adata.quizID = adata.quizID.filter(function(x) {
        return x !== null
      });
      if (adata.quizID.length == 0) {
        console.log('Keine Fragen vorhanden');
        fs.readFile('./keinefragen.ejs', {
          encoding: 'utf-8'
        }, function(err, filestring) {
          if (err) {
            throw err;
          } else {

            console.log('Connected to keinefragen');
			var html = ejs.render(filestring, {
                name: localStorage.getItem("name")
            });
            res.setHeader('content-type', 'text/html');
            res.writeHead(200);
            res.write(html);
            res.end();

            console.log('Request end');
          }
        });
        externalRequest.end();

      } else {`