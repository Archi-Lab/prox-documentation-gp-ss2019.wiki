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
1) Skript erstellen 
2) Jedes neue Update Script in den migration Ordner legen (Filename beachten!):  
	`V{Major_Minor}__Name.sql`  
Wichtig: Version und Name werden durch ZWEI Unterstriche getrennt: __  
	Bsp: 	V0__init.sql  
		V1__Dozent.sql  
		V1_1__Rename.sql  

Beim Start des Services führt Flyway alle noch nicht ausgeführten Skripte aus.
Der aktuelle Status wird in der Tabelle Schema_history gespeichert.


