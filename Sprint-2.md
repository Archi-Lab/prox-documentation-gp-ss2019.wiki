Zeitraum: 20.03.2019 bis 29.03.2019

# Issues
Im Folgenden werden alle Issues (Aufgaben) für Sprint 2 aufgelistet. Für jede Aufgabe wird zuerst die Aufgabenstellung kurz erläutert. Anschließend folgt die Umsetzung und am Ende wird das Ergebnis kurz zusammengefasst.   
Die Umsetzung von kleinen Aufgaben, deren Umsetzung keine große Beschreibung benötigt, wie z. B. bei Änderungen der Darstellung der Webseite werden direkt hier beschrieben. Komplexere Aufgaben verweisen immer auf die entsprechenden Wiki Seiten.  

## Prox Backlog

**US-8: DB-Migrationsstrategie ausarbeiten**   

Um Datenbankänderungen zu Versionieren und in die Live Version von Prox einspielen zu können, sollte eine Datenbank Migrationsstrategie entwickelt werden. 

- Issue: [DB-Migrationsstrategie ausarbeiten](https://github.com/archi-lab/prox-project-service/issues/9)

- Ergebnis: [Datenbank Migration](https://github.com/Archi-Lab/prox-documentation/wiki/Datenbank-Migration)   



## Projekt Service

**US-9: Importieren von Modulen so anpassen, dass Studiengang mit importiert wird**

Die Importfunktion für das Importieren der Moduldaten soll um den Import von Studiengängen erweitert werden. Dabei sollen alle Studiengänge importiert werden, und diesen die zugehörigen Moduldaten hinzugefügt werden, und dies abgespeichert werden.

- Issue: [Importieren von Modulen so anpassen, dass Studiengang mit importiert wird](https://github.com/archi-lab/prox-project-service/issues/14)

- Ergebnis: [Import Studiengänge mitsamt Modulen](https://github.com/Archi-Lab/prox-project-service/wiki/Gefiltertes-Importieren-der-Moduldaten)  

**US-9: Im Project Service Verknüpfung Modul - Studiengang herstellen**

In der StudyCourse Klasse soll eine 1..n Beziehung zu den Modulen erstellt werden.

- Issue: [Im Project Service Verknüpfung Modul - Studiengang herstellen](https://github.com/archi-lab/prox-project-service/issues/13)

- Ergebnis: [Studiengänge im Projekt-Service](https://github.com/Archi-Lab/prox-project-service/wiki/Gefiltertes-Importieren-der-Moduldaten)  

**US-8: Attribut zu Projekt hinzufügen, z.B. "Betreuer"**

In der Projekt Klasse soll das String-Attribut "Betreuer" hinzugefügt werden. Es wird nicht von diesem Service gesetzt.

- Issue: [Attribut zu Projekt hinzufügen, z.B. "Betreuer"](https://github.com/archi-lab/prox-project-service/issues/10)

- Ergebnis:  [Sonstige Aufgaben](https://github.com/Archi-Lab/prox-project-service/wiki/Issues_Version_GP-SS_2019#issue-10)

**US-8: Betreuer-Attribut im Projekt in API / Client anbinden**

Die Projekt Daten können ausgelesen werden, und in diesen ist das entsprechende Attribut vorhanden. Dieser Taks ist teil von "US-8: Betreuer-Attribut visualisieren (Textfeld)" vom Web-Client.

- Issue: [Betreuer-Attribut im Projekt in API / Client anbinden](https://github.com/archi-lab/prox-project-service/issues/12)


**US-8: Attribut "betreuer" auf "supervisor" umbenennen**  

Um die Datenbankmigration zu testen, sollte mit einem Update der Datenbank das Attribut "betreuer" auf "supervisor" umbenannt werden.

- Issue: [Attribut "betreuer" auf "supervisor" umbenennen](https://github.com/archi-lab/prox-project-service/issues/11)

- Ergebnis:  [Sonstige Aufgaben](https://github.com/Archi-Lab/prox-project-service/wiki/Issues_Version_GP-SS_2019#issue-11)

## Module Service

**US-9: im Module Service Verknüpfung Modul - Studiengang herstellen**

Im Service soll in der Klasse StudyCourse eine 1..n Beziehung zu Modulen erstellt werden. Diese soll nicht in der Modulklasse existieren.

- Issue: [im Module Service Verknüpfung Modul - Studiengang herstellen](https://github.com/archi-lab/prox-module-service/issues/2)

- Ergebnis:  [Ressourcen](https://github.com/Archi-Lab/prox-module-service/wiki/Ressourcen)

## Web Client
**US-7: Mülltonnen-Icon statt "-"**

Es sollte das Icon geändert werden, welches dafür genutzt wird, ein Projekt zu löschen.

- Issue: [Mülltonnen-Icon statt "-"](https://github.com/archi-lab/prox-web-client/issues/12)

- Ergebnis: Icon geändert.

**US-7: Edit-Icon, das auf die Bearbeiten-Sicht umschaltet**
**US-7: Projekt-Hinzufügen-Komponenten kann Editieren & Speichern**

Projekt-Hinzufügen-Komponenten soll ab sofort auch editieren können. Ein Edit-Icon in der Projektübersicht soll einen Editiermodus einleiten.

- Issue: [Edit-Icon, das auf die Bearbeiten-Sicht umschaltet](https://github.com/archi-lab/prox-web-client/issues/9)
- Issue: [Projekt-Hinzufügen-Komponenten kann Editieren & Speichern](https://github.com/archi-lab/prox-web-client/issues/10)

- Ergebnis: [Verwalten von Projekten](https://github.com/Archi-Lab/prox-web-client/wiki/Verwalten-von-Projekten)  

**US-9: Visualisierungskonzept für Modulauswahl mit eindeutigem Studiengang**
**US-9: Implementieren der Modulauswahl mit eindeutigem Studiengang**

Zuerst sollte ein neues Visualisierungskonzept für die Modulauswahl erarbeitet werden. Anschließend musste dieses implementiert werden.

- Issue: [Visualisierungskonzept für Modulauswahl mit eindeutigem Studiengang](https://github.com/archi-lab/prox-web-client/issues/13)
- Issue: [Implementieren der Modulauswahl mit eindeutigem Studiengang](https://github.com/archi-lab/prox-web-client/issues/14)

- Ergebnis: [Visualisierungskonzept für Modulauswahl](https://github.com/Archi-Lab/prox-web-client/wiki/Verkn%C3%BCpfung-von-Projekten-und-Modulen)  

**US-8: Betreuer-Attribut visualisieren (Textfeld)**

Das Betreuer Attribut sollte in der Projekt-Detailansicht visualisiert werden.

- Issue: [Betreuer-Attribut visualisieren (Textfeld)](https://github.com/archi-lab/prox-web-client/issues/11)

- Ergebnis: [Betreuer-Attribut visualisieren](https://github.com/Archi-Lab/prox-web-client/wiki/Betreuer-und-Ersteller)  


**US-1: Angular-Routen mit Keycloak absichern**   

Der Benutzer soll nur Seiten aufuren können, für die er auch die erforderliche Berechtigung hat. Dazu sollte Keycloak in den Web Client integriert werden.   

- Issue: [Angular-Routen mit Keycloak absichern](https://github.com/archi-lab/prox-web-client/issues/2)

- Ergebnis: Keycloak-Angular in das Frontend eingebaut und Routen können mittels AppAuthGuard gesichert werden [Keycloak im Web Client](https://github.com/Archi-Lab/prox-web-client/wiki/Keycloak).  

**US-1: Anmeldeseite für Webclient im Keycloak konfigurien**   
**US-1: Logout-Komponente eingebettet in Side-Nav**   
**US-1: Rolleninfo in Side-Nav**   

In diesen Aufgaben ging es darum, dem Benutzer die Möglichkeit zu geben, sich gezielt An- und Abmelden zu können und Informationen über den aktuellen Benutzer anzuzeigen.    
Die Anmelde-Seite musste nicht extra eingerichtet werden, da diese schon Standardmäßig von Keycloak bereitgestellt wird. Für die Anzeige des Login/Logout Buttons und des Benutzernamens wurde die eine _user_ Komponente im Web Client Projekt angelegt. Diese wird immer links im Menü angezeigt.   

- Issue: [Anmeldeseite für Webclient im Keycloak konfigurien](https://github.com/archi-lab/prox-web-client/issues/1)
- Issue: [Logout-Komponente eingebettet in Side-Nav](https://github.com/archi-lab/prox-web-client/issues/4)
- Issue: [Rolleninfo in Side-Nav](https://github.com/archi-lab/prox-web-client/issues/3)

- Ergebnis: Login/Logout Button und Anzeige des Benutzernamens im linken Menü [Keycloak im Web Client](https://github.com/Archi-Lab/prox-web-client/wiki/Keycloak). 

