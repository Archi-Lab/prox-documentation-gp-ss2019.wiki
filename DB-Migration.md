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
1) 