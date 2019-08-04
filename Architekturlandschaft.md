# Architekturlandschaft

Die Architekturlandschaft, durch welche sich das Projekt Prox abbilden lässt und mit welcher während des Projekts gearbeitet wurden, lässt sich durch folgende Grafik zusammenfassen:

![Architekturlandschaft](images/Architektur_Prox.png)

## Services

### Web Client

Technilogien / Frameworks
- Typescript
- Angular
- HTML / CSS
- Angular4-hal
- Angular Material

Verantwortlichkeiten
- Monolithisches Frontend für
	- Project-Service
	- Module-Service
- Schnelleinstieg
- Studiengänge / Module einsehen
- Projekte verwalten / einsehen

### Module Service

Technilogien / Frameworks
- Java
- Spring Boot
	- Data JPA
	- Data REST
	- Security
- Keycloak

Verantwortlichkeiten
- Studiengänge / Module von Hops importieren
- API für Studiengänge / Module bereitstellen

### Projekt Service

Technilogien / Frameworks
- Java
- Spring Boot
	- Data JPA
	- Data REST
	- Security
- Keycloak

Verantwortlichkeiten
- Studiengänge / Module von Module-Service importieren
- Projekte verwalten
- API für Projekte bereitstellen





