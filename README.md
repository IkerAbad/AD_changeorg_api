# AD_changeorg_api

**Español** | [English](#english)

API REST en Spring Boot 2.7 (Java 17, JPA/Hibernate, MySQL) para una plataforma de peticiones estilo Change.org: usuarios, categorías y peticiones con firmas y archivos adjuntos. Es la base de servidor que el profesor entregó en la asignatura de Acceso a Datos (diciembre de 2022); el cliente que se conecta a una API de este tipo está en [backend_ionic_changeorg](https://github.com/IkerAbad/backend_ionic_changeorg) e [ionic_changeorg](https://github.com/IkerAbad/ionic_changeorg).

El código es del profesor, no mío. Lo conservo como referencia de estudio y no le pongo licencia.

## Endpoints

| Recurso | Rutas |
|---|---|
| Usuarios | `GET /users`, `GET /users/{id}`, `GET /users/firmas/{usuario_id}`, `POST /users/add`, `PUT /users/update`, `DELETE /user/delete/{id}` |
| Categorías | `GET /categorias`, `GET /categorias/{id}`, `POST /categorias/add`, `PUT /categorias/update`, `DELETE /categorias/delete/{id}` |
| Peticiones | `GET /peticiones`, `GET /peticiones/{id}`, `POST /peticiones/{user_id}/{categoria_id}`, `PUT /peticiones/{id}`, `PUT /peticiones/{peticion_id}/{user_id}`, `PUT peticiones/edit/{id}`, `DELETE /peticiones/delete/{id}`, `GET peticion/{id}/uploads` |

## Cómo ejecutarlo

Necesita Java 17+ y una base MySQL. La conexión se configura con variables de entorno (valores por defecto entre paréntesis):

```
DB_URL   (jdbc:mysql://127.0.0.1:3306/AD_changeorg)
DB_USER  (user)
DB_PASS  (user)
```

```
./mvnw spring-boot:run
```

Con Java 21, Lombok 1.18.28 no compila: añade `-Dlombok.version=1.18.30`. Verificado: `mvn -DskipTests -Dlombok.version=1.18.30 compile` termina sin errores. No he arrancado el servidor contra una base MySQL real ni he probado los endpoints.

Los archivos subidos se guardan en `./peticiones/uploads`.

---

## English

Spring Boot 2.7 REST API (Java 17, JPA/Hibernate, MySQL) for a Change.org-style petition platform: users, categories and petitions with signatures and attached files. It is the server base my teacher handed out in the Data Access course (December 2022); matching clients are [backend_ionic_changeorg](https://github.com/IkerAbad/backend_ionic_changeorg) and [ionic_changeorg](https://github.com/IkerAbad/ionic_changeorg).

The code is my teacher's, not mine. I keep it as a study reference and it carries no license.

### Running it

Needs Java 17+ and a MySQL database, configured through `DB_URL`, `DB_USER` and `DB_PASS`. Start it with `./mvnw spring-boot:run`. On Java 21 pass `-Dlombok.version=1.18.30`. Checked: it compiles cleanly; I have not run the server against a real MySQL instance or exercised the endpoints.
