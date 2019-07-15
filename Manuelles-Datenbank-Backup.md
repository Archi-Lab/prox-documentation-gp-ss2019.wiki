Um ein manuelles Backup der Postgres Datenbank zu erstellen gibt es mehrere Möglichkeiten, welche im Folgenden vorgestellt werden. Nach Betrachtung der Vor- und Nachteile wird abschließend eine Empfehlung gegeben.   
   
# 1. Docker Volume Backup  
Docker verwendet Volumes zur Persistierung von Daten außerhalb der eigentlichen Container. Durch die Speicherung auf dem Host-System bleiben die Daten auch nach Neustart des Containers vorhanden. Um ein Datenbankback zu erstellen, müssen diese Volumes gesichert und wiederhergestellt werden.     
   
## Backup
Bevor das Backup erstellt werden kann, sollte der entsprechende Container gestoppt werden (docker stop). Damit wird verhindert, dass während des Backup-Vorgangs Daten in die Datenbank geschrieben werden und es nicht zu einem inkonsistenten Backup kommt.   
 
Anschließend kann mittels des folgenden Befehls ein Backup erstellt werden.  
```
docker run -it --rm -v {volume_name}:/volume -v /tmp:/backup alpine \
    tar -cjf /backup/{volume_name}.tar.bz2 -C /volume ./
```
Dabei wird ein neuer Container erstellt, welcher das Volume des ursprünglichen Containers mounted (-v) und anschließend das Backup erstellt und als tar sichert.   
Nachdem das Backup erstellt wurde, sollte dieses an einem geeigneten Ort abgelegt werden.     

**Project-Service:**  
```
docker run -it --rm -v project-db-data:/volume -v /tmp:/backup alpine \
    tar -cjf /backup/project-db-data.tar.bz2 -C /volume ./
```
 
**Module-Service:**  
```
docker run -it --rm -v module-db-data:/volume -v /tmp:/backup alpine \
    tar -cjf /backup/module-db-data.tar.bz2 -C /volume ./
```
  
## Restore
Um das zuvor erstellte Backup wiederherzustellen. Kann folgender Befehl ausgeührt werden:
```
docker run -it --rm -v {volume_name}:/volume -v /tmp:/backup alpine \
    sh -c "rm -rf /volume/* /volume/..?* /volume/.[!.]* ; tar -C /volume/ -xjf /backup/{volume_name}.tar.bz2" 
```
Identisch zum Erstellen wird auch hier ein neuer Container gestartet, welcher des ursprüngliche Volume aus dem Backup wiederherstellt.

**Project-Service:**  
```
docker run -it --rm -v project-db-data:/volume -v /tmp:/backup alpine \
    sh -c "rm -rf /volume/* /volume/..?* /volume/.[!.]* ; tar -C /volume/ -xjf /backup/project-db-data.tar.bz2" 
```
 
**Module-Service:**  
```
docker run -it --rm -v module-db-data:/volume -v /tmp:/backup alpine \
    sh -c "rm -rf /volume/* /volume/..?* /volume/.[!.]* ; tar -C /volume/ -xjf /backup/module-db-data.tar.bz2" 
```

## Bewertung
Der Vorteil dieser Methode besteht darin, dass das Vorgehen unabhängig vom Inhalt des Volumes ist, also für alle Datenbanken angewendet werden kann. Zusätzlich kann dieses Vorgehen auch automatisiert werden, um in regelmäßigen Abständen Backups zu erstellen.   
Der größte Nachteil dieser Methode besteht darin, dass der Docker Container für die Zeit des Backups gestoppt werden muss, was die Funktionalität des Services beeinträchtigen kann. Wenn für das Backup ein geeigneter Zeitpunkt gewählt wird, sollte dies aber für Prox kein großes Problem darstellen.

Source: [Docker](https://docs.docker.com/storage/volumes/#backup-restore-or-migrate-data-volumes)
# 2. Postgres Backup / Restore  

## Backup
1) SSH Verbindung herstellen und folgenden Command ausführen:   
`docker exec -t {container_name} pg_dumpall -c -U {postgres_user} > dump.sql`  
   
**Project-Service:**  
`docker exec -t ptb_project-db_1 pg_dumpall -c -U project-service > project_dump.sql`  
**Module-Service:**   
`docker exec -t ptb_module-db_1 pg_dumpall -c -U module-service > module_dump.sql`  

2) Die Datei dump.sql auf ein sicheres Laufwerk kopieren, z.B. mit WinSCP

## Restore
0) Der Microservice stoppen, der die Datenbank verwendet.
1) dump.sql Datei wieder in den Container kopieren, z.B. mittels WinSCP
2) SSH Verbindung herstellen und folgenden Command ausführen:
`{type/cat} {dump_name} | docker exec -i {container_name} psql -U {postgres_user} -d {postgres_db}`  
   
**Project-Service:**  
`cat project_dump.sql | docker exec -i ptb_project-db_1 psql -U project-service -d postgres`  
**Module-Service:**   
`cat module_dump.sql | docker exec -i ptb_module-db_1 psql -U module-service -d postgres`  

Anmerkung:
Sollte es Fehler beim Wiederherstellen der Datenbank geben, ist der Grund dafür, dass noch Verbindungen zur Datenbank offen sind. Um diese zu Beenden, kann folgender Code an den Beginn von dump.sql kopiert werden.
```
SELECT pg_terminate_backend(pg_stat_activity.pid)
FROM pg_stat_activity
WHERE pg_stat_activity.datname = 'project-db' -- ← Name der Datenbank
  AND pid <> pg_backend_pid();
```

# Manuelles Backup mit pgAdmin
Voraussetzung: Direkter Datenbankzugriff und pgAdmin  
## Backup
Rechtsklick auf die Datenbank -> Backup
## Restore
1) neue Datenbank anlegen
2) Rechtsklick auf die Datenbank -> Restore


# Empfehlung