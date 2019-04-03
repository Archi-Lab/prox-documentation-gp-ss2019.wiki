# Datenbank Backup

## 1. Docker Container Backup  


## 2. Postgres Backup  

`docker exec -t {container_name} pg_dumpall -c -U {postgres_user} > dump.sql`  
`docker exec -t flyway-demo_project-db_1 pg_dumpall -c -U user > dump.sql`  


`docker exec -it flyway-demo_project-db_1 psql -U user -d flyway -c "select * from flyway.project"`

# Datenbank wiederherstellen

`{type/cat} {dump_name} | docker exec -i {container_name} psql -U {postgres_user} -d {postgres_db}`  
`type dump.sql | docker exec -i flyway-demo_project-db_1 psql -U user -d flyway`  
`cat dump.sql | docker exec -i flyway-demo_project-db_1 psql -U user -d flyway`  