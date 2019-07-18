Zeitraum: 20.03.2019 bis 29.03.2019

# Issues
Im Folgenden werden alle Issues (Aufgaben) für Sprint 2 aufgelistet. Für jede Aufgabe wird zuerst die Aufgabenstellung kurz erläutert. Anschließend folgt die Umsetzung und am Ende wird das Ergebnis kurz zusammengefasst.   
Die Umsetzung von kleinen Aufgaben, deren Umsetzung keine große Beschreibung benötigt, wie z. B. bei Änderungen der Darstellung der Webseite werden direkt hier beschrieben. Komplexere Aufgaben verweisen immer auf die entsprechenden Wiki Seiten.  

## Prox Backlog

**US-8: DB-Migrationsstrategie ausarbeiten**   
Um Datenbankänderungen zu Versionieren und in die Live Version von Prox einspielen zu können, sollte eine Datenbank Migrationsstrategie entwickelt werden. 

Ergebnis: [Datenbank Migration](https://github.com/Archi-Lab/prox-documentation/wiki/Datenbank-Migration)   

 

## Projekt Service

**US-9: Importieren von Modulen so anpassen, dass Studiengang mit importiert wird**

**US-9: im Project Service Verknüpfung Modul - Studiengang herstellen**

**US-8: Attribut zu Projekt hinzufügen, z.B. "Betreuer"**

**US-8: Betreuer-Attribut im Projekt in API / Client anbinden**

**US-8: Attribut "betreuer" auf "supervisor" umbenennen**   
Um die Datenbankmigration zu testen, sollte mit einem Update der Datenbank das Attribut "betreuer" auf "supervisor" umbenannt werden.

Ergebnis: Attribut wurde umbenannt.

## Module Service

**US-9: im Module Service Verknüpfung Modul - Studiengang herstellen**

## Web Client

**US-7: Edit-Icon, das auf die Bearbeiten-Sicht umschaltet**

**US-7: Mülltonnen-Icon statt "-"**

**US-7: Projekt-Hinzufügen-Komponenten kann Editieren & Speichern**

**US-9: Visualisierungskonzept für Modulauswahl mit eindeutigem Studiengang**

**US-9: Implementieren der Modulauswahl mit eindeutigem Studiengang**

**US-8: Betreuer-Attribut visualisieren (Textfeld)**


**US-1: Angular-Routen mit Keycloak absichern**   
Der Benutzer soll nur Seiten aufuren können, für die er auch die erforderliche Berechtigung hat. Dazu sollte Keycloak in den Web Client integriert werden.   
   
Ergebnis: Keycloak-Angular in das Frontend eingebaut und Routen können mittels AppAuthGuard gesichert werden [Keycloak im Web Client](https://github.com/Archi-Lab/prox-web-client/wiki/Keycloak).  

**US-1: Anmeldeseite für Webclient im Keycloak konfigurien**   
**US-1: Logout-Komponente eingebettet in Side-Nav**   
**US-1: Rolleninfo in Side-Nav**   
In diesen Aufgaben ging es darum, dem Benutzer die Möglichkeit zu geben, sich gezielt An- und Abmelden zu können und Informationen über den aktuellen Benutzer anzuzeigen.    
Die Anmelde-Seite musste nicht extra eingerichtet werden, da diese schon Standardmäßig von Keycloak bereitgestellt wird. Für die Anzeige des Login/Logout Buttons und des Benutzernamens wurde die eine _user_ Komponente im Web Client Projekt angelegt. Diese wird immer links im Menü angezeigt.   

Ergebnis: Login/Logout Button und Anzeige des Benutzernamens im linken Menü [Keycloak im Web Client](https://github.com/Archi-Lab/prox-web-client/wiki/Keycloak). 

