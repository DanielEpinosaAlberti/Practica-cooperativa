# Borradores de issues para GitHub

Textos listos para pegar en GitHub → *Issues → New issue* (o para rellenar
con las plantillas de `.github/ISSUE_TEMPLATE/`). Asigna responsable y
etiqueta al crear cada uno.

## Issue 1 — [Hito] Endpoint `GET /api/info` con TDD

- **Responsable:** `@DanielEpinosaAlberti`
- **Etiquetas:** `hito`, `pruebas`

### Slice o evidencia

Endpoint y TDD.

### Qué se ha hecho

Test `servesApiInfo` escrito antes de la ruta (rojo con 404) y método
mínimo en `HelloController` que cumple el contrato `application` =
`hello-server`, `purpose` = `observe-server-execution`.

### Cómo se comprueba

```bash
./mvnw test   # Tests run: 4, Failures: 0, Errors: 0
curl -i http://localhost:18080/api/info   # 200, JSON con los dos campos
```

Evidencia del rojo y el verde en `informe.md` y en el `README.md`.

### Revisión del equipo

- [ ] Otra persona del equipo ha revisado la evidencia.
- [ ] No hay credenciales, cookies, tokens ni datos personales.

## Issue 2 — [Hito] Traza HTTP de `GET /api/info`

- **Responsable:** `@afriiProgramacion`
- **Etiquetas:** `hito`

### Slice o evidencia

HTTP (traza).

### Qué se ha hecho

Captura con `curl -v`/`curl -i` de la petición (`GET /api/info HTTP/1.1`,
`Host: localhost:18080`) y de la respuesta (`200`, `Content-Type:
application/json`, `Content-Length: 67`, cuerpo con `application` y
`purpose`). Explicación de la diferencia entre petición y respuesta en
`informe.md`.

### Cómo se comprueba

```bash
curl -i http://localhost:18080/api/info
```

### Revisión del equipo

- [ ] Otra persona del equipo ha revisado la evidencia.
- [ ] No hay credenciales, cookies, tokens ni datos personales.

## Issue 3 — [Hito] Ruta inexistente y medida de seguridad

- **Responsable:** `@afriiProgramacion`
- **Etiquetas:** `hito`, `seguridad`

### Slice o evidencia

Seguridad/error.

### Qué se ha hecho

`GET /api/no-existe` responde `404 Not Found` con JSON controlado
(`timestamp`, `status`, `error`, `path`), sin traza de pila. Medida
justificada: mantener el detalle de error al mínimo (no activar
`include-stacktrace`). Mejora propuesta —no implementada—:
`X-Content-Type-Options: nosniff`. La plantilla no implementa
autenticación ni roles.

### Cómo se comprueba

```bash
curl -i http://localhost:18080/api/no-existe
```

### Revisión del equipo

- [ ] Otra persona del equipo ha revisado la evidencia.
- [ ] No hay credenciales, cookies, tokens ni datos personales.

## Issue 4 — [Entrega UD1]

- **Responsable:** equipo completo
- **Etiquetas:** `documentacion`

### Integrantes y slices

| Integrante | Usuario GitHub | Slice |
|---|---|---|
| Daniel Espinosa | `@DanielEpinosaAlberti` | Endpoint y TDD: `GET /api/info` |
| África Galindo | `@afriiProgramacion` | HTTP (traza) y seguridad/error |

### Evidencias

- [x] README con integrantes, slices, versiones y comandos.
- [x] Traza HTTP sanitizada con método, destino, estado, cabeceras y cuerpo.
- [x] Endpoint implementado y probado desde un cliente HTTP.
- [x] Evidencia TDD: test rojo por el comportamiento pendiente y test verde
      tras la implementación.
- [x] Error o límite observado y medida de seguridad justificada.
- [x] Todas las pruebas pasan desde Maven Wrapper (`Tests run: 4, Failures:
      0, Errors: 0`).
- [ ] Cada integrante está preparado para defender su slice *(se cierra en
      la defensa)*.
- [ ] Declaración de uso de IA según la normativa de UD1 *(cada integrante
      la rellena en Moodle según la política aplicada)*.

### Enlaces

- Repositorio: https://github.com/DanielEpinosaAlberti/Practica-cooperativa
- Issue/release de entrega: este mismo issue.
- Colección o instrucciones del cliente HTTP: [`peticiones.http`](peticiones.http)
  e «Informe de la práctica UD1 → Colección para repetir las peticiones».

### Revisión de seguridad

- [x] Cookies, tokens y `Authorization` están redactados como `<REDACTED>`
      (no aparecen en las trazas: la app no los usa).
- [x] No hay credenciales, rutas personales ni datos personales.
