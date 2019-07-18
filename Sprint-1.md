Zeitraum: 06.03.2019 bis 15.03.2019

# Issues
Im Folgenden werden alle Issues (Aufgaben) für Sprint 1 aufgelistet. Für jede Aufgabe wird zuerst die Aufgabenstellung kurz erläutert. Anschließend folgt die Umsetzung und am Ende wird das Ergebnis kurz zusammengefasst.   
Die Umsetzung von kleinen Aufgaben, deren Umsetzung keine große Beschreibung benötigt, wie z. B. bei Änderungen der Darstellung der Webseite werden direkt hier beschrieben. Komplexere Aufgaben verweisen immer auf die entsprechenden Wiki Seiten.   

## Prox Backlog
**US-1: Keycloak Realm konfigurieren**   
Um sicherzustellen, dass nur berechtigte Personen Projekte bearbeiten können, ist eine Benutzerverwaltung notwendig. Dazu sollte Keycloak konfiguriert werden, um für Prox diese Aufgabe zu übernehmen.   
   
Ergebnis: [Keycloak](https://github.com/Archi-Lab/prox-documentation/wiki/Keycloak)

**US-1: Rollen Dozent und Student in Keycloak definieren**   
In Keycloak sollten die beiden Rollen Dozent und Student angelegt werden. Es wurde aber nur die Rolle Dozent erstellt, welche für die Autorisierung erforderlich ist. Benutzer, die nicht angemeldet sind, haben keine Rolle und es bietet keinen Mehrwert, diesen automatisch die Rolle Student zuzuweisen. Implizit sind alle nicht angemeldeten Benutzer automatisch Studenten.  

Ergebnis: Rolle Dozent wurde angelegt. [Anleitung - Benutzer anlegen](https://github.com/Archi-Lab/prox-documentation/wiki/Keycloak#4-benutzer-anlegen)

## Projekt Service:

**US-1: REST-Endpoints des Projektservice mit Spring Security absichern**

Die REST Endpunkte sollen gesichert werden durch Spring Security und Keycloack.
Jeder darf alle Daten anfragen. Das Bearbeiten, Löschen, Erstellen ist nur denen erlaubt, welche die Rolle "Dozent" besitzen.

**US-2: Zeitstempel-Attribute "erstellt", "geändert am" sowie "Ersteller" im Backend**

**US-2: Attribute "verfügbar, laufend, abgeschlossen" in PP, BA, MA-Projekten (Backend)**

**US-2: Gefiltertes Importieren Moduldaten aus Module-MS**

**US-2: Verknüpfung Projekt <=> 1 .. n Module**

**Filtermöglichkeit nach Ersteller implementieren (Backend)**

## Module Service

**US-2: API um Filteroption für Namen des Moduls erweitern**

## Web Client

**US-2: Frontend: Beim Anlegen eines Projekts muss mindestens 1 Modul ausgewählt werden**

**US-2: Attribute "verfügbar, laufend, abgeschlossen" in PP, BA, MA-Projekten (Frontend)**

**US-1: Filterung nach "Ersteller" in der Projektansicht**

**US-3: Löschen von Projekten im Frontend**


