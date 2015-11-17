# UML Diagramme etc.

UML Diagramme befinden sich im Organisations Repository.
Die Diagramme sind beschrieben in PlanetUML.

Syntax und Semantik z.B. für Klassen sind auf der [PlanUML](http://plantuml.com/classes.html) beschrieben

Diagramme sind sind genau wie der Quelltext in *englisch* zu halten.

## Online Editoren
http://www.codeuml.com/

http://www.planttext.com/

## Einbinden der Diagramme in GitHub
Das Einbinden der Grafik von den UML Zeichnungen erfolgt über ein Service und Trick von PlanetUML.

Auf http://plantuml.com/plantuml/form Adresse zur Datei in folgender Art eingeben

    !includeurl https://raw.githubusercontent.com/linux-china/plantuml-gist/master/src/main/uml/plantuml_gist.puml

Erzeugte Grafik-URL kopieren und z.B. in Markdown einbinden

    ![PlantUML model](http://plantuml.com:80/plantuml/svg/4343...)

Quelle und genauer beschrieben unter [auf Stackoverflow](https://stackoverflow.com/questions/32203610/how-to-integrate-uml-diagrams-into-gitlab-or-github)

Hinweis: Das caching von GitHub ist zurzeit sehr agressiv, deshalb muss man die URL Adresse immer leicht abändern um ein Update zu erzwingen. Ein einfaches abändern des GET-Parameters reicht dabei aus.
 
    http://plantuml.com/84....83H?v=42