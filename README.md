# SafeRoute-api
Sistema de rutas y alertas en tiempo real


Un sistema backend reactivo que permita:
Registro y autenticación de usuarios (JWT)
Reporte de incidentes en tiempo real
Rutas seguras calculadas por zonas
Sistema de alertas en vivo (WebFlux + SSE o WebSockets)
Persistencia reactiva
Dockerización completa
Preparado para escalar con microservicios


Stack Tecnológico
🔹 Backend

Java 21
Spring Boot 3
Spring WebFlux (programación reactiva)
Spring Security + JWT
Spring Data R2DBC (reactivo)
PostgreSQL
Redis (para cache reactiva)
MapStruct (mappers)
Lombok

🔹 Persistencia

PostgreSQL con R2DBC

Flyway o Liquibase para migraciones

🔹 Contenedores

registro login
reportar incidentes
listar incidentes cercanos 
streaming de alertas en tiempo real
dahsboard basico de zonas

Docker
Docker Compose
Opcional: Kubernetes básico

mvp basico de la web 

