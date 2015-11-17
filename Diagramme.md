UML Diagramme etc.

UML Diagramme befinden sich im Organisations Repository.
Die Diagramme sind beschrieben in PlanetUML.

Syntax und Semantik z.B. für Klassen sind auf der PlanUML beschrieben: http://plantuml.com/classes.html

Einbinden der Diagramme in GitHub
Das Einbinden der Grafik von den UML Zeichnungen erfolgt über ein Service und Trick von PlanetUML.

Auf http://plantuml.com/plantuml/form Adresse zur Datei in folgender Art eingeben

    !includeurl https://raw.githubusercontent.com/linux-china/plantuml-gist/master/src/main/uml/plantuml_gist.puml

Erzeugte Grafik-URL kopieren und z.B. in Markdown einbinden
    \![PlantUML model](http://plantuml.com:80/plantuml/svg/3SNB4K8n2030LhI0XBlTy0YQpF394D2nUztBtfUHrE0AkStCVHu0WP_-MZdhgiD1RicMdLpXMJCK3TC3o2iEDwHSxvNVjWNDE43nv3zt731SSLbJ7onzbyeF)
Genauer Beschrieben unter: 
https://stackoverflow.com/questions/32203610/how-to-integrate-uml-diagrams-into-gitlab-or-github