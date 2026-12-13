# Informe de la práctica UD1

Equipo: Daniel Espinosa y África Galindo.

Este informe recoge las dos partes de la práctica: la del endpoint y las
pruebas (Daniel) y la de la traza HTTP y seguridad/error (África).

## Mi parte: endpoint y TDD (Daniel)

Yo me encargué de añadir el endpoint `GET /api/info`. La plantilla ya traía
`/`, `/api/hello` y `/health`, así que no toqué esos métodos.

Primero comprobé la línea base con JDK 25. Los tests de la plantilla pasaron:
3 tests, sin fallos.

Después escribí el test nuevo antes de implementar nada. En
`HelloControllerTest` añadí `servesApiInfo`, que pide la ruta `/api/info` y
comprueba el estado 200, que el `Content-Type` sea JSON y los dos campos del
contrato: `application` = `hello-server` y `purpose` =
`observe-server-execution`.

Al ejecutar solo ese test salió lo que esperaba, un rojo porque la ruta aún
no existía:

```text
$ ./mvnw -Dtest=HelloControllerTest#servesApiInfo test
[ERROR] HelloControllerTest.servesApiInfo:45 Status expected:<200> but was:<404>
[ERROR] Tests run: 1, Failures: 1, Errors: 0, Skipped: 0
```

No fue un error de compilación, fue el 404 de que la ruta no estaba. Entonces
añadí el método mínimo en `HelloController`, devolviendo un `Map` como ya
hacían `/api/hello` y `/health`. Con eso volví a ejecutar `./mvnw test` y
pasaron los 4 tests.

```text
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

Miré el resultado y no apliqué ningún refactor porque el método quedó ya con
lo mínimo. Cambiar más cosas habría sido complicarlo sin necesidad.

Por último lo probé desde fuera, con curl, arrancando la aplicación en el
puerto 18080. La respuesta fue esta:

```text
$ curl -i http://localhost:18080/api/info
HTTP/1.1 200
Content-Type: application/json
Content-Length: 67

{"application":"hello-server","purpose":"observe-server-execution"}
```

Es decir, el endpoint ya no solo pasa el test de MockMvc, también responde
bien cuando se le pide de verdad.

## Mi parte: traza HTTP y seguridad/error (África)

### Cómo arranqué la aplicación

Con el JDK 25 configurado en `JAVA_HOME`, desde la raíz del repositorio:

```bash
./mvnw -DskipTests package
java -jar target/ud1-practica-cooperativa-0.0.1-SNAPSHOT.jar --server.port=18080
```

La aplicación quedó escuchando en el puerto 18080. Para las peticiones usé
`curl` desde otra terminal, que hace de cliente HTTP.

### Traza de `GET /api/info`

**Petición** (lo que envía el cliente, tal y como se ve con `curl -v`):

```text
GET /api/info HTTP/1.1
Host: localhost:18080
User-Agent: curl/8.24.0
Accept: */*
```

Es decir: método `GET`, ruta `/api/info`, versión HTTP/1.1, y el destino
`localhost:18080` en la cabecera `Host`. No envío cookies ni cabeceras de
autorización (no las usa esta aplicación).

**Respuesta** (lo que devuelve el servidor, con `curl -i`):

```text
HTTP/1.1 200 
Content-Type: application/json
Content-Length: 67
Date: Sun, 13 Dec 2026 19:55:42 GMT

{"purpose":"observe-server-execution","application":"hello-server"}
```

Diferencia entre petición y respuesta:

- La **petición** la forma el cliente: método, ruta y cabeceras que él manda.
  No lleva cuerpo porque un `GET` no lo necesita.
- La **respuesta** la forma el servidor: estado `200 OK`, cabeceras
  (`Content-Type: application/json` indica el tipo del cuerpo,
  `Content-Length: 67` su tamaño en bytes, `Date` la hora del servidor) y el
  cuerpo JSON con los dos campos del contrato: `application` =
  `hello-server` y `purpose` = `observe-server-execution`.
- El orden de las claves del JSON no es relevante: el contrato se cumple
  mientras estén los dos campos con sus valores.

### Ruta inexistente: `GET /api/no-existe`

**Petición:**

```text
GET /api/no-existe HTTP/1.1
Host: localhost:18080
User-Agent: curl/8.24.0
Accept: */*
```

**Respuesta** (anotada tal cual salió, sin asumirla):

```text
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Sun, 13 Dec 2026 19:54:57 GMT

{"timestamp":"2026-12-13T19:54:57.243Z","status":404,"error":"Not Found","path":"/api/no-existe"}
```

Estado real: `404 Not Found`. El cuerpo es JSON con el instante del error,
el código, el mensaje y la ruta pedida. Como no hay cuerpo que calcular de
avanzo, el servidor usa `Transfer-Encoding: chunked` en lugar de
`Content-Length`.

### Medida de seguridad justificada

Lo que observo en la traza: la respuesta de error es un JSON controlado
(`timestamp`, `status`, `error`, `path`) y **no incluye traza de pila ni
clases internas** de Java/Spring. Un 404 cualquiera no filtra cómo está
construido el servidor.

Medida que justifico: **mantener el detalle de error al mínimo** (no
habilitar `server.error.include-stacktrace=always` ni mostrar mensajes de
excepción en la respuesta). Si un error devolviera la traza completa, un
atacante podría leer rutas internas, nombres de clases y versiones sin
acceder a nada más. El cuerpo de error solo debe decir qué pasó (404, la
ruta pedida), nunca por dentro.

Complemento relacionado que convendría añadir y que **no está implementado
en este starter**: la cabecera `X-Content-Type-Options: nosniff`, que
impide al navegador re-mirar el tipo del contenido. No aparece en ninguna
de las respuestas capturadas. Es una mejora propuesta, no una funcionalidad
existente.

Aclaración: esta plantilla **no implementa autenticación, roles ni una API
REST completa**, así que no hay cookies ni cabeceras `Authorization` que
redactar en estas trazas. Si en el futuro aparecieran, se escribirían como
`<REDACTED>`.

### Colección para repetir las peticiones

He dejado las peticiones en [`peticiones.http`](peticiones.http), formato
`.http` que entienden la extensión REST Client de VS Code y el HTTP Client
de IntelliJ. Sin secretos, solo rutas locales.

Para usarlo en **Postman o Insomnia** (o con `curl`), crear una petición
`GET` por cada una de estas rutas con la URL base
`http://localhost:18080`:

| # | Método | Ruta | Qué se espera |
|---|---|---|---|
| 1 | GET | `/api/info` | `200`, JSON con `application` y `purpose` |
| 2 | GET | `/health` | `200`, JSON `{"status":"UP"}` |
| 3 | GET | `/api/no-existe` | `404`, JSON de error controlado |

Ejemplo equivalente con `curl`:

```bash
curl -i http://localhost:18080/api/info
curl -i http://localhost:18080/health
curl -i http://localhost:18080/api/no-existe
```

No hace falta ningún token, cookie ni cabecera `Authorization`: las
peticiones son anónimas.

### Mi usuario de GitHub

Confirmado en la tabla del `README.md`: `@afriiProgramacion`.