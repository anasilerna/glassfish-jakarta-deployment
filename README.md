# GlassFish Jakarta Deployment

Configuracion de dominio GlassFish usada para desplegar aplicaciones Jakarta EE de entrenamiento.

## Incluye

- `config/domain.xml`: dominio GlassFish con listener HTTP en `8085`, admin en `4848`, pool PostgreSQL y despliegues de `training-app` y `training-app-web`.

## Tecnologias

- Eclipse GlassFish 6.2.5
- Jakarta EE
- PostgreSQL JDBC
- WAR deployments

## Puntos configurados

- Puerto HTTP: `8085`
- Puerto HTTPS: `8181`
- Consola admin: `4848`
- Recurso JDBC: `jdbc/pgxapool`
- Aplicaciones desplegadas:
  - `training-app`
  - `training-app-web`

## Seguridad

El archivo `domain.xml` incluido esta sanitizado. Los usuarios y passwords reales se sustituyeron por `CHANGE_ME`.

## Uso orientativo

Configura el pool JDBC en GlassFish:

```bash
asadmin create-jdbc-connection-pool \
  --datasourceclassname org.postgresql.ds.PGSimpleDataSource \
  --restype javax.sql.DataSource \
  --property serverName=localhost:portNumber=5432:databaseName=testdb:user=CHANGE_ME:password=CHANGE_ME \
  PostgresPool

asadmin create-jdbc-resource --connectionpoolid PostgresPool jdbc/pgxapool
```

Despliega una aplicacion WAR:

```bash
asadmin deploy target/training-app.war
```
