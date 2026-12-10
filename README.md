# Extensión TDD de Hello Server

## Objetivo

Demostrar que el entorno es reproducible y realizar un cambio HTTP mínimo guiado por una prueba. La actividad no evalúa todavía diseño REST, persistencia ni seguridad de acceso.

## Punto de partida

Copia o clona [Hello Server](../../02-ejemplos/hello-server/README.md) en tu espacio de trabajo. No trabajes dentro del ejemplo compartido.

Comprueba la línea base:

```bash
./mvnw --version
./mvnw test
```

Debes obtener Java 25, Maven Wrapper 3.9.11 y tres pruebas verdes.

## Incremento 1 - prueba roja

Añade una prueba MockMvc para `GET /api/info` que exija:

- estado `200`;
- `Content-Type` compatible con JSON;
- `application` igual a `hello-server`;
- `purpose` igual a `observe-server-execution`.

Ejecuta solo la prueba nueva y conserva la salida RED textual y breve. El fallo debe deberse a que el endpoint aún no existe, no a un error de compilación.

## Incremento 2 - implementación mínima

Implementa `GET /api/info` en `HelloController` devolviendo exactamente el contrato probado. No añadas dependencias, capas, base de datos ni configuración adicional.

Ejecuta:

```bash
./mvnw test
```

Las cuatro pruebas deben quedar verdes.

## Incremento 3 - evidencia HTTP

Arranca la aplicación y ejecuta:

```bash
curl --include http://localhost:8080/api/info
```

Explica el recorrido desde Tomcat embebido hasta el conversor JSON y por qué el mapa Java no se envía por la red como un objeto Java.

## Entrega

- commit RED con la prueba;
- commit GREEN con la implementación mínima;
- `README.md` breve con versiones, comandos, salida de pruebas y explicación del recorrido;
- salida HTTP textual y sanitizada.

No entregues `target/`, archivos del IDE ni capturas de toda la pantalla.

---

## Evidencia de esta extensión

### Versiones verificadas

- Java 25 (Temurin)
- Maven Wrapper 3.9.11 (`./mvnw --version`)
- Spring Boot 4
- JUnit 5 + MockMvc

### Comandos de línea base

```bash
./mvnw --version
./mvnw test
```

Resultado esperado: las cuatro pruebas quedan verdes (`/`, `/api/hello`, `/health`, `/api/info`).

### Salida de pruebas

```
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
```

### Salida HTTP de `GET /api/info`

```http
HTTP/1.1 200 
Content-Type: application/json
Content-Length: 67
Date: Thu, 10 Dec 2026 18:23:46 GMT

{"application":"hello-server","purpose":"observe-server-execution"}
```

### Recorrido desde Tomcat hasta el cliente

1. El navegador o `curl` envía una petición HTTP `GET /api/info` al puerto 8080.
2. El **servidor Tomcat embebido** de Spring Boot acepta la conexión TCP y lee la petición cruda (bytes).
3. Tomcat la convierte en un objeto `HttpServletRequest` y la despacha a través del **Servlet Dispatcher** de Spring MVC (`DispatcherServlet`).
4. Spring MVC inspecciona el `@RestController` `HelloController`, encuentra `@GetMapping("/api/info")` e invoca el método `info()`.
5. El método devuelve un `Map<String, String>` (un objeto Java en memoria del servidor).
6. Spring usa un **`HttpMessageConverter`** (por defecto `MappingJackson2HttpMessageConverter` con Jackson) para serializar ese mapa a JSON.
7. El resultado es un array de bytes UTF-8 que se escribe en la respuesta HTTP con `Content-Type: application/json`.
8. Tomcat envía esos bytes por la red; el cliente los recibe como texto JSON.

### Por qué el mapa Java no viaja como objeto Java por la red

La red solo transporta bytes, no objetos Java vivos. El `Map` existe solo dentro de la JVM del servidor. El conversor JSON lo transforma en una representación textual (`{"application":"hello-server",...}`) que es independiente del lenguaje y puede ser leída por cualquier cliente HTTP.

## Política de IA

No se permite IA generativa. Esta actividad establece la línea base necesaria para evaluar herramientas de IA de forma crítica en unidades posteriores.

Consulta [rubrica.md](rubrica.md) y [ra-ce.md](ra-ce.md).
