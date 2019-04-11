# Datenbank Backup


## 1. Docker Volume Backup  

Nachteil: Der Docker Container muss gestoppt werden, um ein Backup durchführen zu können.


## 2. Postgres Backup / Restore  

### Backup
1) SSH Verbindung herstellen und folgenden Command ausführen:
`docker exec -t {container_name} pg_dumpall -c -U {postgres_user} > dump.sql`  
`docker exec -t ptb_project-db_1 pg_dumpall -c -U project-service > dump.sql`  
Nur Daten sichern, Schema wird beim Start von Flyway erzeugt:  
`docker exec -t ptb_project-db_1 pg_dump --data-only  -U project-service -d project-db > dump.sql`  
Dadurch wird die Datei dump.sql erstellt
2) Die Datei dump.sql auf ein sicheres Laufwerk kopieren, z.B. mit WinSCP

`docker exec -it flyway-demo_project-db_1 psql -U user -d flyway -c "select * from flyway.project"`

### Restore
0) Der Microservice stoppen, der die Datenbank verwendet.
1) dump.sql Datei wieder in den Container kopieren, z.B. mittels WinSCP
2) SSH Verbindung herstellen und folgenden Command ausführen:
`{type/cat} {dump_name} | docker exec -i {container_name} psql -U {postgres_user} -d {postgres_db}`  
`type dump.sql | docker exec -i ptb_project-db_1 psql -U user -d flyway`  
`cat dump.sql | docker exec -i ptb_project-db_1 psql -U user -d flyway`  

Anmerkung:
Sollte es Fehler beim Wiederherstellen der Datenbank geben, ist der Grund dafür, dass noch Verbindungen zur Datenbank offen sind. Um diese zu Beenden, kann folgender Code an den Beginn von dump.sql kopiert werden.
```SELECT pg_terminate_backend(pg_stat_activity.pid)
FROM pg_stat_activity
WHERE pg_stat_activity.datname = 'project-db' -- ← Name der Datenbank
  AND pid <> pg_backend_pid();```

## Manuelles Backup mit pgAdmin
Voraussetzung: Direkter Datenbankzugriff und pgAdmin  
### Backup
Rechtsklick auf die Datenbank -> Backup
### Restore
1) neue Datenbank anlegen
2) Rechtsklick auf die Datenbank -> Restore