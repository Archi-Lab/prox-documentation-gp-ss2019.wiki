## Konfiguration

1) Clients anlegen  
- "ptb-web-client"  
Access Type: public   
Nur Standard Flow  
Valid Redirect URIs:  
https://gpdevclient.archi-lab.io/*  
https://gpdev.archi-lab.io/*  
Web Origins:  
https://gpdev.archi-lab.io/
https://gpdevclient.archi-lab.io  

- "project-service"
Access Type: bearer-only

2) Rolen definieren  
- "Dozent"  
Composite Roles - account - view profile  
Damit der User seine Rechte erfragen kann

3) User anlegen  
...  
- Role Mappings: Dozent auswählen  

## Angular

### init
Verbindung einrichten => enviroments.ts
In der Klasse keycloak-init.ts wird die Verbindung zum Keycloak initialisiert.

### AppAuthGuard
Prüft bei jedem Seitenaufruf, ob der aktuelle Benutzer zur benötigten Gruppe gehört. Ansonsten wird der Benutzer zur Loginseite weitergeleitet.

### bearer.interceptor
Der Bearer Interceptor ist dafür zuständig, dass Access Token in jeden ausgehenden HTTP Header einzufügen.  
Dafür gibts es von keycloak-angular zwar eine Implementierung. Diese hat aber das Problem, dass der Nutzer immer zum Login weitergeleitet wird, wenn kein Token vorhanden ist. Das ist auch der Fall, wenn der Benutzer gerade erst die Startseite aufruft. Die einzige Möglichkeit dies zu verhindern ist es, bestimmte Routen expliziet in der keycloak init auszuschließen. Dadurch ergibt sich eine redundante Konfiguration. In app-routing werden alle Routen angegeben, die gesichert werden sollen und in keycloak-init alle Routen die nicht gesichert sind.  
Ein weiteres Problem der Standardimplementierung bestand darin, dass nur Routen stelbst ausgeschlossen werden konnten. In unserem Projekt ist es aber der Fall, dass ein get für alle Benutzer möglich ist und nur ein put/post die Rolle des Dozenten erfordert.
Wir haben uns deshalb für eine eigene Implementierung des Interceptors entschieden, der ein Token einsetzt, sollte eines vorhanden sein. Ansonsten wird die Anfrage ohne Token abgeschickt. Vor allem bei get Anfragen ist ein Access Token gar nicht notwendig. 

### KeyCloakUser
Die Klasse KeyCloakUser bündelt die für das Frontend wichtigen Benutzerinformationen (Name, ID, UserName) und Methoden (login, logout, hasRole) an einer Stelle und kann von allen Komponenten injected werden.


