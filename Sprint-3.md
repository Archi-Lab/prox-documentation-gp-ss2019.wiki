Zeitraum: 03.04.2019 bis 12.04.2019

# Issues
Im Folgenden werden alle Issues (Aufgaben) für Sprint 3 aufgelistet. Für jede Aufgabe wird zuerst die Aufgabenstellung kurz erläutert. Anschließend folgt die Umsetzung und am Ende wird das Ergebnis kurz zusammengefasst.   
Die Umsetzung von kleinen Aufgaben, deren Umsetzung keine große Beschreibung benötigt, wie z. B. bei Änderungen der Darstellung der Webseite werden direkt hier beschrieben. Komplexere Aufgaben verweisen immer auf die entsprechenden Wiki Seiten.   

## Prox Backlog

**1. Konzept für Dokumentationsstruktur**  
Aufgabe war die Entwicklung eines Konzeptes für die Dokumentation aller Projekte, die an Prox beteiligt sind und dabei die folgenden Fragen zu beantworten:

- Issue: [Lösung für Beschreibung des Projektziels und -kontexts (nur für das aktuelle Projekt)](https://github.com/archi-lab/prox-backlog/issues/10)
- Issue: [Lösung für übergreifende Architekturentscheidungen (alle Repos betreffend)](https://github.com/archi-lab/prox-backlog/issues/9)
- Issue: [Konzept für Service-spezifische Designentscheidungen](https://github.com/archi-lab/prox-backlog/issues/13)
- Issue: [Lösung: wie ergibt sich ein benotbares Artefakt für das GP daraus?](https://github.com/archi-lab/prox-backlog/issues/11)

- Ergebnis: [Prox Wiki Konzept](https://github.com/Archi-Lab/prox-documentation/wiki/Wiki-Konzept)

**2. Systematische Suche über alle Homepages der Informatik-Profs: Wer bietet Abschlussarbeiten an?**   
Um eine Übersicht zu schaffen, welche Informatik Professoren ihre angebotenen Projekte pflegen und damit erste Projekte für Prox zu ermitteln, sollten die Webseiten aller Informatik-Professoren nach angebotenen Projekten durchsucht werden.   
     
- Issue: [Systematische Suche über alle Homepages der Informatik-Profs: Wer bietet Abschlussarbeiten an?](https://github.com/archi-lab/prox-backlog/issues/5)

- Ergebnis: [Wer bietet Projekte an](https://github.com/Archi-Lab/prox-documentation-gp-ss2019/wiki/Angebotene-Projekte)

**3. Einpflegen PP, BA, MA Bente und Westenberger**   
Nachdem die Webseiten aller Informatik-Professoren durchsucht wurden, sollten die Projekte der Professoren Bente und Westenberger in Prox eingetragen werden.  

- Issue: [Einpflegen Daten Westenberger](https://github.com/archi-lab/prox-backlog/issues/4)
- Issue: [Einpflegen PP, BA, MA Bente](https://github.com/archi-lab/prox-backlog/issues/3)

- Ergebnis: Projekte wurden unter gpdevclient.archi-lab.io eingetragen.

## Projekt Service:

**4. Manuelle Möglichkeit des Datenexports / Datenwiederherstellung**   
Um z. B. bei Systemausfällen vor Datenverlust geschützt zu sein, sollten Möglichkeiten untersucht werden, ein manuelles Backup der Datenbanken durchzuführen.   
Dazu wurden verschiedene Methoden untersucht und auf die Anwendbarkeit für Prox hin bewertet.   

- Issue: [Manuelle Möglichkeit des Datenexports / Datenwiederherstellung](https://github.com/archi-lab/prox-project-service/issues/15)

- Ergebnis: [Manuelles Datenbank Backup](https://github.com/Archi-Lab/prox-documentation/wiki/Manuelles-Datenbank-Backup)   

**5. Import der Module aus Module-Service an neue HOPS-API anpassen**   

Der Service soll, bezogen auf die Änderungen im Modul-service, den Import der Daten vom Modul-service anpassen.

- Issue: [Import der Module aus Module-Service an neue HOPS-API anpassen](https://github.com/archi-lab/prox-project-service/issues/16)

- Ergebnis: [Angepasster Import](https://github.com/Archi-Lab/prox-project-service/wiki/Gefiltertes-Importieren-der-Moduldaten)

## Module Service

**6. Import von HOPS an das neue API anpassen**

Die alte HOPS API wurde abgeschaltet. Die neue API bietet einen direkten Zugriff auf die Tabellen des HOPS. Es sollen die Daten des HOPS analysiert werden, und nur die korrekten Daten importiert werden. Dies beinhaltet auch eine Filterung der Daten, und das Aussortieren alter Daten und nicht benötigter Daten. Es sollen alle Studiengänge importiert werden, sowie alle Module mit einer Beziehung zu einem Studiengang. Weiterhin sollen dabei die Attribute "Name" und "Akademischer Grad" für Studiengänge importiert werden, sowie "Name" und "Bezeichnung" für Module importiert werden. 
Zusätzlich soll auch die HOPS internen IDs und Zeitstempel mit importiert werden, um damit eine klare Verlinkung zwischen dern Service Daten und den HOPS Daten herzustellen. Diese Daten sind für die Öffentlichkeit nicht sichtbar.

- Issue: [Import von HOPS an das neue API anpassen](https://github.com/Archi-Lab/prox-project-service/wiki/Issues_Version_GP-SS_2019#issue-16)

## Web Client

**7. Produktreifes Branding als TH-Köln-Tool - Design**  

In diesen Aufgaben sollte der Style der Webseite angepasst werden. Dazu musste zuerst an allen Stellen der Titel 'Projekt und Themenbörse' durch Prox ersetzt werden. Anschließend wurde bei der Gruppe des GP-WS18/19 das Prox Icon angefragt und die Farben der Webseite entsprechend den Farben des Corporate Designs der TH Köln festgelegt.  
Zur einfacheren Verwendung wurden dazu die drei Farben der TH Köln im Web-Client global definiert:   

```
:root {
  --th-red: #c60c0f;
  --th-orange: #ea5b0c;
  --th-purple: #b62584;
}
```

- Issue: [ProX als Name auf der Webseite einbauen](https://github.com/archi-lab/prox-web-client/issues/16)
- Issue: [Beschaffen des ProX-Icon](https://github.com/archi-lab/prox-web-client/issues/17)
- Issue: [TH Köln Branding hinzufügen](https://github.com/archi-lab/prox-web-client/issues/15)

- Ergebnis: Visuelle Anpassung der Webseite: [Prox](https://prox.archi-lab.io) 

- Ergebnis: [Landing Page](https://github.com/Archi-Lab/prox-web-client/wiki/Startseite)

**8. Produktreifes Branding als TH-Köln-Tool - Legal Issues**  

Ziel dieser Aufgaben war es Prox rechtlich abzusichern. Dazu mussten ein Impressum, die Datenschutzerklärung und der Haftungsausschluss erstellt werden. Die Inhalte wurden aus den entsprechenden Seiten von [Archi-Lab](https://www.archi-lab.io/display/public/Impressum), [der Webseite von Professor Bente](https://blogs.gm.fh-koeln.de/bente/impressum/) und der [TH Köln](https://www.th-koeln.de/hochschule/impressum_8159.php) zusammengetragen und mit den gesetzlichen Anforderungen abgeglichen. Zusätzlich wurde noch eine Kontakt-Seite erstellt.   

- Issue: [Impressum](https://github.com/archi-lab/prox-web-client/issues/21)
- Issue: [Datenschutzerklärung](https://github.com/archi-lab/prox-web-client/issues/22) 

- Ergebnis: Die Seiten [Kontakt](https://prox.archi-lab.io/contact), [Impressum](https://prox.archi-lab.io/impressum), [Datenschutzerklärung](https://prox.archi-lab.io/data-protection) und [Haftungsausschluss](https://prox.archi-lab.io/liability-notice) wurden erstellt und sind über den Footer von jeder Seite aus erreichbar.


**9. Landing Page für Studierende**    
Die Startseite sollte neu gestalltet werden, um die primären Nutzergruppen Dozent und Student direkt anzusprechen.   

- Issue: [Direkte Ansprache für die Studierenden, wie ein "los geht's" Link](https://github.com/archi-lab/prox-web-client/issues/18)
- Issue: [Direkte Ansprache für die Dozenten, als "los geht's" Link](https://github.com/archi-lab/prox-web-client/issues/19) 

- Ergebnis: [Direkte Ansprache Dozent und Student](https://github.com/Archi-Lab/prox-web-client/wiki/Startseite)

**10. Many-Many auf One-Many Beziehung für Studiengang zu Modul umstellen**

- Issue: [Many-Many auf One-Many Beziehung für Studiengang zu Modul umstellen](https://github.com/archi-lab/prox-web-client/issues/20) 

- Ergebnis: [Verknüpfen von Projekten mit Modulen](https://github.com/Archi-Lab/prox-project-service/wiki/Gefiltertes-Importieren-der-Moduldaten#verkn%C3%BCpfung-projekt-mit-modulen)

## Service Discovery

**11. Zugriff via prox.archi-lab.io konfigurieren**

Es sollen die Routen für das Backend neu konfiguriert werden. Dabei soll definiert werden, welche URL Adressen zu welchen Service Endpoints weitergeleitet werden sollen. Des Weiteren soll die Cors konfiguration in allen Services angepasst werden.

- Issue: [Zugriff via prox.archi-lab.io konfigurieren](https://github.com/archi-lab/prox-service-discovery/issues/1) 

## Api Gateway

**12. Zugriff via prox.archi-lab.io konfigurieren**

Es sollen die Routen für das Backend neu konfiguriert werden. Dabei soll definiert werden, welche URL Adressen zu welchen Service Endpoints weitergeleitet werden sollen. Des Weiteren soll die Cors konfiguration in allen Services angepasst werden.

- Issue: [Zugriff via prox.archi-lab.io konfigurieren](https://github.com/archi-lab/prox-api-gateway/issues/1) 
