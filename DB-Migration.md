- flyway

## Konfiguration:
### Dependency hinzufügen: 

```
<dependency>
   <groupId>org.flywaydb</groupId>
   <artifactId>flyway-core</artifactId>
</dependency>
```
### Properties bearbeiten
```
#Flyway
spring.flyway.locations=classpath:/migration
spring.flyway.url= jdbc:postgresql://localhost:9080/flyway
spring.flyway.schemas=flyway
spring.flyway.user=user
spring.flyway.password=password

```
Von Create auf Validate umstellen, damit keine automatischen Updates von Hibernate ausgeführt werden und sichergestellt ist, dass die Datenbank zum Model passt
```
spring.jpa.hibernate.ddl-auto=validate
```
### Unter resources den Ordner migration anlegen

## Anleitung:
### Skript erstellen
Die folgenden Codezeilen in properties aktivieren (Sind als Kommentar vorhanden)
```
pring.jpa.properties.javax.persistence.schema-generation.create-source=metadata
spring.jpa.properties.javax.persistence.schema-generation.scripts.action=update
spring.jpa. properties.javax.persistence.schema-generation.scripts.create-target=update.sql
``` 
Anschließend die Anwendung starten. Dadurch wird die Datei update.sql im root Verzeichnis des Projektes erzeugt. Diese kann als Ausgangsbasis für das Updateskript verwendet werden. Es ist empfehlenswert, mindestens die Datei zu öffnen und die Sinnhaftigkeit der Änderungen zu prüfen. Für komplexere Änderungen an der Datenbank ist es notwendig, die Skripte manuell zu schreiben.

### Veröffentlichen
2) Jedes neue Update Script in den migration Ordner legen (Filename beachten!):  
	`V{Major_Minor}__Name.sql`  
Wichtig: Version und Name werden durch ZWEI Unterstriche getrennt: __  
Bsp:  
```V0__init.sql```   
```V1__Dozent.sql```  
```V1_1__Rename.sql```   

Beim Start des Services führt Flyway alle noch nicht ausgeführten Skripte aus.
Der aktuelle Status wird in der Tabelle Schema_history gespeichert.


