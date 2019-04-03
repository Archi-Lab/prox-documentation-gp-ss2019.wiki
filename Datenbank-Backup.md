# Datenbank Backup


## 1. Docker Volume Backup  

Nachteil: Der Docker Container muss gestoppt werden, um ein Backup durchführen zu können.


## 2. Postgres Backup / Restore  

### Backup
`docker exec -t {container_name} pg_dumpall -c -U {postgres_user} > dump.sql`  
`docker exec -t flyway-demo_project-db_1 pg_dumpall -c -U user > dump.sql`  

`docker exec -it flyway-demo_project-db_1 psql -U user -d flyway -c "select * from flyway.project"`

### Restore

`{type/cat} {dump_name} | docker exec -i {container_name} psql -U {postgres_user} -d {postgres_db}`  
`type dump.sql | docker exec -i flyway-demo_project-db_1 psql -U user -d flyway`  
`cat dump.sql | docker exec -i flyway-demo_project-db_1 psql -U user -d flyway`  

## Manuelles Backup mit pgAdmin
Voraussetzung: Direkter Datenbankzugriff und pgAdmin  
### Backup
Rechtsklick auf die Datenbank -> Backup
### Restore
1) neue Datenbank anlegen
2) Rechtsklick auf die Datenbank -> Restore