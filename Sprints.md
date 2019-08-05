#  Sprints

Hier befindet sich die Beschreibung zum Ablauf des Projektes. (Rohdaten)



## Sprint 1

Zeitraum: Von 06.03.2019 bis 15.03.2019

##### Aufgaben

projekt service:



US-1: REST-Endpoints des Projektservice mit Spring Security absichern

US-2: Zeitstempel-Attribute "erstellt", "geändert am" sowie "Ersteller" im Backend

US-2: Attribute "verfügbar, laufend, abgeschlossen" in PP, BA, MA-Projekten (Backend)

US-2: Gefiltertes Importieren Moduldaten aus Module-MS

US-2: Verknüpfung Projekt <=> 1 .. n Module

Filtermöglichkeit nach Ersteller implementieren (Backend)

US-1: Keycloak Realm konfigurieren

US-1: Rollen Dozent und Student in Keycloak definieren

module service



US-2: API um Filteroption für Namen des Moduls erweitern

web client



US-2: Frontend: Beim Anlegen eines Projekts muss mindestens 1 Modul ausgewählt werden

US-2: Attribute "verfügbar, laufend, abgeschlossen" in PP, BA, MA-Projekten (Frontend)

US-1: Filterung nach "Ersteller" in der Projektansicht

US-3: Löschen von Projekten im Frontend

US-1: Anmeldeseite für Webclient im Keycloak konfigurien

US-1: Angular-Routen mit Keycloak absichern

US-1: Logout-Komponente eingebettet in Side-Nav

US-1: Rolleninfo in Side-Nav



## Sprint 2

Zeitraum: Von 20.03.2019 bis 29.03.2019

##### Aufgaben

projekt service:



US-9: Importieren von Modulen so anpassen, dass Studiengang mit importiert wird

US-9: im Project Service Verknüpfung Modul - Studiengang herstellen

US-8: DB-Migrationsstrategie ausarbeiten

US-1: Keycloak Realm konfigurieren

US-8: Attribut "betreuer" auf "supervisor" umbenennen

US-1: Rollen Dozent und Student in Keycloak definieren

US-8: Attribut zu Projekt hinzufügen, z.B. "Betreuer"

US-8: Betreuer-Attribut im Projekt in API / Client anbinden

module service



US-9: im Module Service Verknüpfung Modul - Studiengang herstellen





web client



US-7: Edit-Icon, das auf die Bearbeiten-Sicht umschaltet

US-7: Mülltonnen-Icon statt "-"

US-7: Projekt-Hinzufügen-Komponenten kann Editieren & Speichern

US-9: Visualisierungskonzept für Modulauswahl mit eindeutigem Studiengang

US-9: Implementieren der Modulauswahl mit eindeutigem Studiengang

US-8: Betreuer-Attribut visualisieren (Textfeld)

US-1: Anmeldeseite für Webclient im Keycloak konfigurien

US-1: Angular-Routen mit Keycloak absichern

US-1: Logout-Komponente eingebettet in Side-Nav

US-1: Rolleninfo in Side-Nav



## Sprint 3

Zeitraum: Von 03.04.2019 bis 12.04.2019

##### Aufgaben



prox backlog



Einpflegen Daten Westenberger

Lösung für übergreifende Architekturentscheidungen (alle Repos betreffend)

Lösung für Beschreibung des Projektziels und -kontexts (nur für das aktuelle Projekt)

Konzept für Service-spezifische Designentscheidungen

Lösung: wie ergibt sich ein benotbares Artefakt für das GP daraus?

Systematische Suche über alle Homepages der Informatik-Profs: Wer bietet Abschlussarbeiten an?

projekt service:

Manuelle Möglichkeit des Datenexports / Datenwiederherstellung

Import der Module aus Module-Service an neue HOPS-API anpassen

module service

Import von HOPS an das neue API anpassen



web client

ProX als Name auf der Webseite einbauen

Beschaffen des ProX-Icon

TH Köln Branding hinzufügen

Impressum

Datenschutzerklärung

Direkte Ansprache für die Studierenden, wie ein "los geht's" Link

Direkte Ansprache für die Dozenten, als "los geht's" Link

Many-Many auf One-Many Beziehung für Studiengang zu Modul umstellen

service discovery

Zugriff via prox.archi-lab.io konfigurieren

api gateway

Zugriff via prox.archi-lab.io konfigurieren

