1. In der Iteration Planing dürfen alle Gruppenmitglieder zur jederzeit Aufgaben in den Blacklog schreiben. Diese dürfen aber dann nur gemeinsam durch die Projektleiter in die To-Do List geschoben werden. 

2. Wenn Aufgaben vom Backlog in die To-Do Liste verschoben werden, muss vorher die Aufgaben Definition im OpenUP gelesen werden und umgesetzt werden.

[Wiki-Artikel: Iteration Planning](https://github.com/Schmiddl99/experimenteverwaltung-i2/wiki/Iteration-Planning) 

### Git Konventionen zur Erstellung eines neuen Features

1. Anlegen eines Feature-Branches mit folgendem Namensschema: `<issue_id>_<vorname>_<kurze Beschreibung>`

    Beispiel: `git checkout -b 13_richard_add-ruby-introduction`

    Die Beschreibung sollte in Englisch sein und mit Bindestrichen getrennt werden.
2. Arbeiten an Feature/Problem
3. Hinzufügen der geänderten Dateien zum Staging-Bereich:
    `git add path/to/file` oder `git add .` 
4. Erstellen eines neuen Commits mit folgendem Nachrichtenaufbau
    ```
    <Beschreibung des Problems/Features in maximal 50 Zeichen>

    <ggf. detailliertere Beschreibung>

    refs #<issue_id>
    ```
    Die Beschreibung sollte dabei auf Englisch sein. Fachbegriffe die schlecht übersetzt werden können, dürfen auf Deutsch verwendet werden.
    Es können mehrere Commits während der Entwicklung entstehen.

    Beispiel: `git commit`
    ```
    add ruby introduction

    introduce basic ruby language concepts

    refs #13
    ```
    (falls mit `git commit` bei euch kein Editor geöffnet wird, müsst ihr die Umgebungsvariable `EDITOR` definieren. (z.B. `EDITOR=vim git commit`))
5. Zum Speichern des Arbeitsstandes im Github, solltet ihr regelmäßig pushen mittels `git push origin <Branchname>`
6. Sobald ihr die Arbeit an dem Feature/Problem abgeschlossen habt, erstellt ihr einen Pull Request. Der Link zum automatischen Erstellen wird nach dem Pushen immer direkt in der Konsole angezeigt. Alternativ geht ihr [hier](https://github.com/Schmiddl99/experimenteverwaltung-i2/compare) hin, wählt auf in der rechten Selectbox euren Feature-Branch aus und klickt auf "Create Pull Request".
7. Ihr könnt dann eine Beschreibung für den PR anlegen. Diese sollte closes mit anschließender Issue-ID enthalten um dieses mit dem Pull Request zu verlinken (z.B. `closes #13`). 
8. Fügt euch selbst zu den Assignees hinzu.
9. Fragt dann ein Review eurer Änderungen an, indem ihr Reviewers hinzufügt. Ein Pull Request sollte eigentlich immer von mindestens einer Person reviewed werden.
10. Falls dem Reviewer Fehler aufgefallen sind, behebt diese und erstellt dafür einen neuen Commit in dem Branch und pusht diesen. 
11. Sobald der Reviewprozess abgeschlossen ist, wird der PR durch einen Reviewer gemerged.

### Git Konventionen als Reviewer

1. Code-Änderungen ansehen und prüfen.
2. Bei kleinen Fehlern, Typos oder Missverständlichkeiten, die direkt bestimmte Stellen im Code betreffen, sollte ein Kommentar zu der Änderung hinzugefügt werden. (indem man in Github bei der Änderung auf das blaue Plus klickt)
3. Bei generellen Fehlern oder Missverständlichkeiten kann auch die Kommentarfunktion von Pull Requests verwendet werden.
3.1 Jeder Reviewer ist dazu verpflichtet die Kommentare zu lesen
3.2 Durch das Emoji "Daumen hoch" wird dem Kommentar still zugestimmt
3.3 Ablehnung oder Kritik des Kommentars muss schriftlich mit einem Kommentar erfolgen und ist nicht durch ein Emoji möglich
4. Bei größeren Missverständlichkeiten oder Uneinigkeiten sollte das persönliche Gespräch mit dem Einzelnen gesucht werden. Wichtig ist, dass die Erkenntnisse für andere Teammitglieder an dem Pull Request kommentiert werden müssen.
5. Review abschließen und Branch mergen.
6. Feature-Branch direkt löschen.


   