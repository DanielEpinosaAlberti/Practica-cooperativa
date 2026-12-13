# Plantilla de equipo — práctica cooperativa UD1

Este repositorio es el punto de partida técnico para la práctica. La
[descripción completa, criterios y rúbrica](https://github.com/IES-Rafael-Alberti/dwes/blob/main/ud01-introduccion-entorno-servidor/03-ejercicios/03-practica-cooperativa-2026/README.md)
prevalece si alguna instrucción de este fichero queda desactualizada.

Este repositorio es una plantilla pública. El profesorado crea desde ella un
repositorio privado por equipo y añade a sus integrantes; el equipo trabaja y
entrega en ese repositorio privado, no en la plantilla pública. En GitHub, el
equipo no debe pulsar «Use this template» para trabajar directamente sobre la
plantilla común.

## 1. Completar al crear el repositorio

- **Equipo:** Daniel Espinosa y África Galindo (equipo de 2 personas).
- **Integrantes y usuario GitHub:** completar la tabla.
- **Responsabilidades/slices:** identificar quién se responsabiliza de cada
  evidencia; el trabajo puede revisarse en equipo.

| Integrante | Usuario GitHub | Slice o responsabilidad |
|---|---|---|
| Daniel Espinosa | `@DanielEpinosaAlberti` | Endpoint y TDD: `GET /api/info` |
| África Galindo | `@afriiProgramacion` | HTTP (traza) y seguridad/error |

No añadas contraseñas, tokens, cookies reales, datos personales ni rutas
locales del equipo.

## 2. Preparar y comprobar la línea base

Requisitos: JDK 25, Git y acceso inicial a Maven Central. Abre una terminal en
la raíz del repositorio:

```bash
java -version
./mvnw --version
./mvnw test
```

En Windows, ejecuta `mvnw.cmd --version` y `mvnw.cmd test`. La plantilla debe
pasar primero las tres pruebas existentes. En esta fase no se modifica aún la
aplicación: confirma que el entorno y las pruebas de partida funcionan.

Hay que usar un JDK 25 (en `java -version` tiene que salir la versión 25). Si
el `java` del PATH es otra versión, se configura `JAVA_HOME` apuntando al
JDK 25 de cada máquina antes de ejecutar Maven; no se versionan rutas locales.

## 3. Repartir y construir evidencias

### Slice HTTP

- Capturar una petición y su respuesta con HTTPie o Insomnia/Postman.
- Explicar método, ruta, estado, cabeceras y cuerpo.
- Redactar cualquier cookie, token o valor `Authorization` como
  `<REDACTED>`.

### Slice endpoint y TDD

- Añadir un test para `GET /api/info` **antes** de implementar la ruta.
- El contrato mínimo del endpoint es JSON con `application` igual a
  `hello-server` y `purpose` igual a `observe-server-execution`.
- Ejecutar el test nuevo: debe fallar porque la ruta aún no está implementada,
  no por un error de compilación.
- Añadir el cambio mínimo y volver a ejecutar `./mvnw test`.
- Conservar evidencia textual breve del paso rojo y del paso verde.

### Slice seguridad/error

- Probar una ruta inexistente o documentar un error/límite controlado.
- Justificar una medida HTTP relacionada con la respuesta o la traza.
- No afirmar que el starter implemente autenticación, roles o una API REST
  completa.

## 4. Trabajo en Git y revisión

1. Crear issues pequeños para los slices y asignar responsables.
2. Trabajar en ramas o commits que permitan identificar las contribuciones.
3. Revisar cambios de otros integrantes antes de integrar.
4. Usar el issue de entrega como checklist y cerrar solo lo que esté demostrado.

Se incluyen formularios iniciales de issue en `.github/ISSUE_TEMPLATE/`.
Etiquetas sugeridas para organizar el trabajo: `hito`, `pruebas`, `seguridad`
y `documentacion`.

## 5. Entrega y defensa

- README del equipo actualizado con integrantes, slices, comandos y resultado
  de las pruebas.
- Issue de entrega con enlaces y checklist completado. Textos listos para
  pegar en GitHub (entrega y issues por slice) en
  [`borradores-issues.md`](borradores-issues.md).
- Traza HTTP y cualquier colección/instrucción de cliente necesaria
  ([`peticiones.http`](peticiones.http)).
- Cada integrante entrega **individualmente en Moodle el enlace al mismo
  repositorio** y puede explicar su slice en la defensa de grupo.
- Aplicar la política de IA indicada en la tarea y las normas de UD1; no usar
  IA generativa para resolver o redactar esta actividad.

## Estado de nuestro trabajo

### Daniel Espinosa — endpoint y TDD (hecho)

Empecé añadiendo el test de `GET /api/info` en `HelloControllerTest`
(`servesApiInfo`) antes de tocar el controlador. Al ejecutarlo solo, falló
porque la ruta todavía no existía:

```text
[ERROR] HelloControllerTest.servesApiInfo:45 Status expected:<200> but was:<404>
[ERROR] Tests run: 1, Failures: 1, Errors: 0, Skipped: 0
```

Después añadí el método mínimo en `HelloController`, igual en estilo a
`/health`, devolviendo `application` = `hello-server` y `purpose` =
`observe-server-execution`. Al volver a ejecutar `./mvnw test` pasaron las
4 pruebas (las 3 iniciales más la nueva). Revisé el controlador y no hizo
falta ningún cambio más, porque el método ya era lo mínimo.

También arranqué la aplicación en el puerto 18080 y pedí el endpoint con
`curl -i http://localhost:18080/api/info`. La respuesta fue un 200 con
`Content-Type: application/json`, `Content-Length: 67` y este cuerpo:

```json
{"application":"hello-server","purpose":"observe-server-execution"}
```

### África Galindo — HTTP y seguridad/error (hecho)

Arranqué yo misma la aplicación en el puerto 18080 con el comando de la
sección 2 y usé `curl` como cliente HTTP desde otra terminal (detalle
completo en `informe.md`).

- [x] Capturé la petición y la respuesta de `GET /api/info` con `curl -i`
      y `curl -v`. Petición: `GET /api/info HTTP/1.1` con `Host:
      localhost:18080`. Respuesta: `200 OK`, `Content-Type:
      application/json`, `Content-Length: 67` y el cuerpo
      `{"purpose":"observe-server-execution","application":"hello-server"}`.
- [x] Probé `/api/no-existe`: estado real `404 Not Found` con cuerpo JSON
      `{"timestamp":"...","status":404,"error":"Not Found","path":"/api/no-existe"}`
      y `Transfer-Encoding: chunked` (anotado de la traza, sin asumirlo).
- [x] Medida de seguridad justificada: el error no incluye traza de pila ni
      clases internas, así que conviene mantener el detalle de error al
      mínimo (no activar `include-stacktrace`). Como mejora propuesta —no
      implementada—, añadir `X-Content-Type-Options: nosniff`. No hay
      cookies ni `Authorization` que redactar en estas trazas; si
      aparecieran, irían como `<REDACTED>`.
- [x] Colección sin secretos en [`peticiones.http`](peticiones.http)
      (formato REST Client) y equivalente en `curl`/Postman/Insomnia en el
      informe: `/api/info`, `/health` y `/api/no-existe`.
- [x] Usuario de GitHub confirmado en la tabla: `@afriiProgramacion`.

## Alcance del starter

Incluye Spring Boot 4.0.5, JDK 25, Maven Wrapper, un controlador mínimo con
HTML, JSON y `/health`, y tres pruebas verdes. Nuestro trabajo añade
`/api/info` con su prueba (ver «Estado de nuestro trabajo»). CRUD,
persistencia, OpenAPI y autenticación completa quedan fuera de este ejercicio
de UD1.
