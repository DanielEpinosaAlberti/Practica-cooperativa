# Informe de la práctica UD1

Equipo: Daniel Espinosa y África Galindo.

Este informe recoge mi parte, la del endpoint y las pruebas. La parte de la
traza HTTP y de seguridad/error queda pendiente para África, y al final dejo
escrito lo que tiene que hacer.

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

## Lo que queda para África (pendiente)

África, tu parte es la traza HTTP y el error/medida de seguridad. El endpoint
`/api/info` ya está hecho y probado, así que puedes trabajar sobre él.

Para arrancar la aplicación en un terminal (con tu JDK 25 configurado en
`JAVA_HOME`):

```bash
./mvnw -DskipTests package
java -jar target/ud1-practica-cooperativa-0.0.1-SNAPSHOT.jar --server.port=18080
```

Y en otro terminal, las peticiones:

```bash
curl -i http://localhost:18080/api/info
curl -i http://localhost:18080/api/no-existe
```

Lo que tienes que dejar escrito, con las salidas reales que te salgan a ti:

- [ ] La traza de `GET /api/info`: quién hace de cliente, qué petición se
      envía (método y ruta) y qué devuelve el servidor (estado, cabeceras
      como `Content-Type` y cuerpo). Diferencia bien petición y respuesta.
- [ ] La prueba de la ruta inexistente `/api/no-existe`: anota el estado y el
      cuerpo reales de la respuesta, sin asumirlos antes de verlos.
- [ ] Una medida de seguridad justificada con lo que observes en la traza o
      en la respuesta. Si aparece alguna cookie, token o cabecera
      `Authorization`, escríbela como `<REDACTED>`. Recuerda que esta
      plantilla no implementa autenticación ni roles, así que no lo afirmes.
- [ ] Una colección REST o unas instrucciones breves de Insomnia/Postman
      para repetir las peticiones (`/api/info`, `/health` y la ruta que
      falla), sin secretos.
- [ ] Tu usuario de GitHub en la tabla del `README.md` y tu sección en este
      informe, con tus palabras.