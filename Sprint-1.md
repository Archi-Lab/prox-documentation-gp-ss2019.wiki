Zeitraum: 06.03.2019 bis 15.03.2019

# Issues
Im Folgenden werden alle Issues (Aufgaben) für Sprint 1 aufgelistet. Für jede Aufgabe wird zuerst die Aufgabenstellung kurz erläutert. Anschließend folgt die Umsetzung und am Ende wird das Ergebnis kurz zusammengefasst.   
Die Umsetzung von kleinen Aufgaben, deren Umsetzung keine große Beschreibung benötigt, wie z. B. bei Änderungen der Darstellung der Webseite werden direkt hier beschrieben. Komplexere Aufgaben verweisen immer auf die entsprechenden Wiki Seiten.   

## Prox Backlog
**US-1: Keycloak Realm konfigurieren**   
Um sicherzustellen, dass nur berechtigte Personen Projekte bearbeiten können, ist eine Benutzerverwaltung notwendig. Dazu sollte Keycloak konfiguriert werden, um für Prox diese Aufgabe zu übernehmen.   

- Issue: [Keycloak Realm konfigurieren](https://github.com/archi-lab/prox-project-service/issues/1)

- Ergebnis: [Keycloak](https://github.com/Archi-Lab/prox-documentation/wiki/Keycloak)

**US-1: Rollen Dozent und Student in Keycloak definieren**   
In Keycloak sollten die beiden Rollen Dozent und Student angelegt werden. Es wurde aber nur die Rolle Dozent erstellt, welche für die Autorisierung erforderlich ist. Benutzer, die nicht angemeldet sind, haben keine Rolle und es bietet keinen Mehrwert, diesen automatisch die Rolle Student zuzuweisen. Implizit sind alle nicht angemeldeten Benutzer automatisch Studenten.  

- Issue: [Rollen Dozent und Student in Keycloak definieren](https://github.com/archi-lab/prox-project-service/issues/2)

- Ergebnis: Rolle Dozent wurde angelegt. [Anleitung - Benutzer anlegen](https://github.com/Archi-Lab/prox-documentation/wiki/Keycloak#4-benutzer-anlegen)

## Projekt Service:

**US-1: REST-Endpoints des Projektservice mit Spring Security absichern**

Die REST Endpunkte sollen gesichert werden durch Spring Security und Keycloack.
Jeder darf alle Daten anfragen. Das Bearbeiten, Löschen, Erstellen ist nur denen erlaubt, welche die Rolle "Dozent" besitzen im project-service. Im modul-service darf nur gelesen werden, und niemand darf Bearbeitungen durchführen.  Nur die Ressourcen Endpunkte sind aufrufbar, alle anderen Endpunkte sind für alle blockiert.

- Issue: [REST-Endpoints des Projektservice mit Spring Security absichern](https://github.com/archi-lab/prox-project-service/issues/3)

- Ergebnis:  [Gesicherte Routen](https://github.com/Archi-Lab/prox-project-service/wiki/Berechtigungen)

**US-2: Zeitstempel-Attribute "erstellt", "geändert am" sowie "Ersteller" im Backend**

Im project-service sollen für Projekte die Zeitstempel-Attribute "erstellt" und "geändert am", sowie  das String-Attribut "Ersteller" für den Namen des Erstellers hinzugefügt werden.
Das Attribut "erstellt" soll bei der Erstellung eines Projektes automatisch gefüllt werden.
Das Attribut "geändert am" soll bei der Bearbeitung eines Projektes automatisch gefüllt werden.
Das Attribut "Ersteller" ist Teil des Datensatzes, welches vom Front End an den Service gesendet wird.

- Issue: [Zeitstempel-Attribute "erstellt", "geändert am" sowie "Ersteller" im Backend](https://github.com/archi-lab/prox-project-service/issues/6)

- Ergebnis:  [Sonstige Aufgaben](https://github.com/Archi-Lab/prox-project-service/wiki/Issues_Version_GP-SS_2019#issue-6)

**US-2: Attribute "verfügbar, laufend, abgeschlossen" in PP, BA, MA-Projekten (Backend)**

Ein Projekt soll die Status  "verfügbar, laufend, abgeschlossen" haben können. Hierzu soll ein Projekt ein Status Attribut haben. Dieses Attribut soll die aufgelisteten Werte einnehmen können. Hierzu soll ein enum verwendet werden. Der Wert wird nicht vom diesem Service gesetzt, sondern ist Teil des Erstellens / Updates eines Projektes.

- Issue: [Attribute "verfügbar, laufend, abgeschlossen" in PP, BA, MA-Projekten (Backend)](https://github.com/archi-lab/prox-project-service/issues/4)

- Ergebnis: [Umbenannte Attribute](https://github.com/Archi-Lab/prox-project-service/wiki/Issues_Version_GP-SS_2019#issue-4)

**US-2: Gefiltertes Importieren Moduldaten aus Module-MS**

Der project-service soll Moduldaten vom modul-service importieren und bei sich abspeichern. Dabei sollen nur die benötigten Module für BA MA PP Module importiert werden. Hierfür wird vom modul-service eine Filterfunktion angeboten, die genutzt werden soll.

- Issue: [Gefiltertes Importieren Moduldaten aus Module-MS](https://github.com/archi-lab/prox-project-service/issues/5)

- Ergebnis: [Import der Moduldaten](https://github.com/Archi-Lab/prox-project-service/wiki/Gefiltertes-Importieren-der-Moduldaten)

**US-2: Verknüpfung Projekt <=> 1 .. n Module**

Es soll eine 1..n Beziehung zwischen Projekten und Modulen erstellt werden. Diese Verbindung soll nur in der Projekt-Klasse existieren. Sie soll aufzeigen, auf welche Module sich ein Projekt bezieht.

- Issue: [Verknüpfung Projekt <=> 1 .. n Module](https://github.com/archi-lab/prox-project-service/issues/7)

- Ergebnis: [Verknüpfen von Projekten mit Modulen](https://github.com/Archi-Lab/prox-project-service/wiki/Gefiltertes-Importieren-der-Moduldaten)

**Filtermöglichkeit nach Ersteller implementieren (Backend)**

Der project-service soll eine Funktion anbieten, mit der es möglich ist, alle Projekte bezogen auf den Namen des Erstellers zu filtern. Dabei sollen alle Projekte zurück gegeben werden, in denen der gesuchte String im Ersteller Namen "enthalten" ist.

- Issue: [Filtermöglichkeit nach Ersteller implementieren (Backend)](https://github.com/archi-lab/prox-project-service/issues/8)

- Ergebnis:  [Filterfunktionen](https://github.com/Archi-Lab/prox-project-service/wiki/Ressourcen#Project) 

## Module Service

**US-2: API um Filteroption für Namen des Moduls erweitern**

Der Service soll eine Funktion anbieten, mit der alle Module bezogen auf deren Namen gefiltert wernde können. Der gesuchte Name soll im Modulnamen enthalten sein, und die Suche soll Case insensitive sein.

- Issue: [API um Filteroption für Namen des Moduls erweitern](https://github.com/archi-lab/prox-module-service/issues/1)

- Ergebnis:  [Filterfunktionen](https://github.com/Archi-Lab/prox-module-service/wiki/Ressourcen) 

## Web Client

**US-2: Frontend: Beim Anlegen eines Projekts muss mindestens 1 Modul ausgewählt werden**

Im Frontend soll es nun möglich sein, einem Projekt Module zuzuordnen. Das Frontend soll dabei sicherstellen, dass der Nutzer mindestens ein Modul auswählt.

- Issue: [Frontend: Beim Anlegen eines Projekts muss mindestens 1 Modul ausgewählt werden](https://github.com/archi-lab/prox-web-client/issues/6)

- Ergebnis: [Verknüpfung Projekte und Module](https://github.com/Archi-Lab/prox-web-client/wiki/Verkn%C3%BCpfung-von-Projekten-und-Modulen)

**US-2: Attribute "verfügbar, laufend, abgeschlossen" in PP, BA, MA-Projekten (Frontend)**

Die Zustände, welche ein Projekt annehmen kann, mussten umbenannt werden.

- Issue: [Attribute "verfügbar, laufend, abgeschlossen" in PP, BA, MA-Projekten (Frontend)](https://github.com/archi-lab/prox-web-client/issues/5)

- Ergebnis: [Umbenannte Projektstatus](https://github.com/Archi-Lab/prox-web-client/wiki/Sonstige-Aufgaben)

**US-1: Filterung nach "Ersteller" in der Projektansicht**

In der Projektansicht sollte ein zusätzlicher Filter implementiert werden, welcher die Projekte nach Ersteller filtert. Später wurde dieser Filter abgeändert, sodass dieser den Betreuer filtert und nicht den Ersteller.

- Issue: [Filterung nach "Ersteller" in der Projektansicht](https://github.com/archi-lab/prox-web-client/issues/8)

- Ergebnis: [Filterung nach Ersteller](https://github.com/Archi-Lab/prox-web-client/wiki/Betreuer-und-Ersteller)

**US-3: Löschen von Projekten im Frontend**

Projekte sollen nun aus der Projektübersicht heraus löschbar sein.

- Issue: [Löschen von Projekten im Frontend](https://github.com/archi-lab/prox-web-client/issues/7)

- Ergebnis: [Verwalten von Projekten](https://github.com/Archi-Lab/prox-web-client/wiki/Verwalten-von-Projekten)

