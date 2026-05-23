# Documentación del proyecto: arquitectura y funcionamiento

**Proyecto:** `demo` — API Gateway con Spring Cloud Gateway  
**Fecha:** 23 de mayo de 2026  
**Documento relacionado:** [DOCUMENTACION-API-GATEWAY.md](./DOCUMENTACION-API-GATEWAY.md) (incidente 404 y solución de configuración)

---

## 1. ¿Qué es este proyecto?

Este repositorio contiene una aplicación **Spring Boot** que actúa como **API Gateway** (puerta de enlace). No implementa la lógica de negocio de productos; su trabajo es:

1. Escuchar peticiones HTTP en el puerto **8080**.
2. Decidir, según la URL, a qué servicio reenviarlas.
3. Hacer de **proxy** hacia el backend real (API Django en el puerto **8000**).

En la práctica, el cliente (navegador, Postman, frontend) habla con `localhost:8080` y el gateway transparentemente llama a `127.0.0.1:8000`.

```
┌─────────────┐     HTTP :8080      ┌─────────────────────┐     HTTP :8000      ┌─────────────────┐
│   Cliente   │ ──────────────────► │  Proyecto `demo`    │ ──────────────────► │  API Django     │
│  (Postman)  │ ◄────────────────── │  (Spring Gateway)   │ ◄────────────────── │  (Technova API) │
└─────────────┘                     └─────────────────────┘                     └─────────────────┘
```

El backend Django **no está en este repositorio**; debe ejecutarse por separado. El gateway asume que ya está disponible en `http://127.0.0.1:8000`.

---

## 2. Estructura del repositorio

```
demo (1)/
├── demo/                              # Módulo principal Gradle / Spring Boot
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/demo/
│   │   │   │   └── DemoApplication.java    # Punto de entrada
│   │   │   └── resources/
│   │   │       └── application.yml           # Puerto, rutas, logs
│   │   └── test/
│   │       └── java/com/example/demo/
│   │           └── DemoApplicationTests.java # Test de contexto
│   ├── build.gradle                   # Dependencias y plugins
│   ├── settings.gradle
│   ├── gradlew / gradlew.bat          # Wrapper de Gradle
│   ├── DOCUMENTACION-API-GATEWAY.md     # Solución del incidente 404
│   └── DOCUMENTACION-PROYECTO.md      # Este documento
└── .github/java-upgrade/              # Scripts auxiliares (hooks de herramientas)
```

| Carpeta / archivo | Función |
|-------------------|---------|
| `DemoApplication.java` | Arranca Spring Boot; no hay controladores REST propios. |
| `application.yml` | Define puerto 8080, rutas del gateway y niveles de log. |
| `build.gradle` | Declara Spring Boot, Spring Cloud Gateway y Actuator. |
| `DemoApplicationTests` | Verifica que el contexto de Spring carga sin errores. |

---

## 3. Stack tecnológico

| Capa | Tecnología | Rol |
|------|------------|-----|
| Lenguaje | Java 21 | Runtime de la aplicación |
| Framework | Spring Boot 4.0.6 | Arranque, configuración, servidor embebido |
| Gateway | Spring Cloud Gateway 2025.1.1 (WebFlux) | Enrutamiento reactivo y proxy HTTP |
| Servidor HTTP | Reactor Netty | No usa Tomcat; es stack reactivo (no bloqueante) |
| Monitoreo | Spring Boot Actuator | Health check en `/actuator/health` |
| Build | Gradle 9.4.1 (wrapper) | Compilación, tests, JAR ejecutable |

### Dependencias principales (`build.gradle`)

```gradle
implementation 'org.springframework.boot:spring-boot-starter-actuator'
implementation 'org.springframework.cloud:spring-cloud-starter-gateway-server-webflux'
```

- **Actuator:** expone endpoints de salud y métricas (por defecto solo `health` está visible).
- **Gateway WebFlux:** motor de rutas; reemplaza al antiguo `spring-cloud-starter-gateway` en versiones recientes.

---

## 4. Cómo arranca la aplicación

### 4.1 Punto de entrada

`DemoApplication` es una clase mínima anotada con `@SpringBootApplication`. Al ejecutarse:

1. Spring Boot escanea el paquete `com.example.demo`.
2. Carga `application.yml` desde `classpath`.
3. Auto-configura el gateway, Netty y Actuator según las dependencias del classpath.
4. Registra las rutas definidas bajo `spring.cloud.gateway.server.webflux.routes`.
5. Levanta el servidor en el puerto **8080**.

No hay `@RestController` ni servicios de dominio en Java: **toda la lógica HTTP de negocio vive en Django**.

### 4.2 Comandos para ejecutar

```powershell
cd demo
.\gradlew.bat bootRun          # Desarrollo: arranca sin empaquetar JAR
.\gradlew.bat clean bootJar    # Genera JAR en build/libs/
java -jar build\libs\demo-0.0.1-SNAPSHOT.jar
```

Antes de probar la API, el backend Django debe estar activo en el puerto **8000**.

---

## 5. Flujo de una petición (paso a paso)

Ejemplo: `GET http://localhost:8080/api/v1/producto/` desde Postman.

```
1. Postman envía GET → localhost:8080/api/v1/producto/
         │
2. Netty (servidor embebido) recibe la conexión en el puerto 8080
         │
3. Spring WebFlux delega al handler del Gateway
         │
4. RoutePredicateHandlerMapping evalúa predicados Path de cada ruta
         │
5. Coincide la ruta "technova-productos-con-slash" (Path=/api/v1/producto/)
         │
6. Filtros globales del gateway (métricas, reescritura de URL destino, etc.)
         │
7. NettyRoutingFilter hace la petición saliente a http://127.0.0.1:8000/api/v1/producto/
         │
8. Django procesa y devuelve JSON (lista de productos)
         │
9. El gateway reenvía la respuesta al cliente sin modificar el cuerpo (en esta config)
         │
10. Postman muestra 200 OK + JSON
```

### Qué hace cada capa

| Paso | Componente | Responsabilidad |
|------|------------|-----------------|
| 4 | `PathRoutePredicateFactory` | Compara la URL de la petición con patrones como `/api/v1/**` |
| 6 | `RouteToRequestUrlFilter` | Resuelve la URI final del backend (`http://127.0.0.1:8000` + path) |
| 7 | `NettyRoutingFilter` | Ejecuta la llamada HTTP saliente de forma reactiva |
| 9 | `NettyWriteResponseFilter` | Escribe la respuesta del backend hacia el cliente |

---

## 6. Configuración del gateway (`application.yml`)

### 6.1 Puerto del servidor

```yaml
server:
  port: 8080
```

Todo el tráfico del gateway entra por este puerto.

### 6.2 Rutas

Las rutas viven bajo el prefijo obligatorio para Spring Cloud 2025+:

`spring.cloud.gateway.server.webflux.routes`

| ID de ruta | Patrón Path | Destino | Propósito |
|------------|-------------|---------|-----------|
| `technova-productos-con-slash` | `/api/v1/producto/` | `http://127.0.0.1:8000` | Endpoint principal de productos (con `/` final) |
| `technova-productos-sin-slash` | `/api/v1/producto` | `http://127.0.0.1:8000` | Misma ruta sin barra (Django puede responder 301) |
| `technova-django-v1-fallback` | `/api/v1/**` | `http://127.0.0.1:8000` | Cualquier otro recurso bajo `/api/v1/` |
| `django-admin-route` | `/admin/**` | `http://127.0.0.1:8000` | Panel de administración de Django |

Cada ruta tiene:

- **`id`:** identificador único (aparece en logs y métricas).
- **`uri`:** URL base del servicio destino (aquí, Django local).
- **`predicates`:** condiciones para activar la ruta (solo `Path` en este proyecto).
- **`filters`:** vacío; no se reescriben paths ni se añaden cabeceras extra.

El gateway **no elimina** el prefijo `/api/v1/`: reenvía la misma ruta al backend. Django debe exponer esos mismos paths.

### 6.3 Orden de evaluación

Spring Cloud Gateway evalúa rutas por **orden** y **especificidad**. Las rutas más concretas (`/api/v1/producto/`) se definen antes que el comodín `/api/v1/**`, de modo que una petición a productos no caiga por error solo en el fallback.

### 6.4 Logging

```yaml
logging:
  level:
    org.springframework.cloud.gateway: TRACE
    org.springframework.http.server.reactive: DEBUG
    reactor.netty.http.server: DEBUG
```

Útil en desarrollo para ver coincidencia de rutas, reenvíos y códigos HTTP. En producción conviene reducir a `INFO`.

---

## 7. Backend Django (externo al repo)

Aunque no forma parte de este código fuente, el sistema completo depende de él.

| Aspecto | Detalle |
|---------|---------|
| URL base | `http://127.0.0.1:8000` |
| Ejemplo de API | `GET /api/v1/producto/` → JSON con `ok`, `message`, `data.items` |
| Datos | Catálogo de productos Technova (celulares, portátiles, etc.) |
| Admin | `http://127.0.0.1:8000/admin/**` (accesible también vía gateway en `/admin/**`) |

Si Django no está levantado, el gateway puede responder con **502 Bad Gateway** o error de conexión al intentar enrutar.

---

## 8. Spring Boot Actuator

Actuator añade endpoints de observabilidad bajo `/actuator`.

| Endpoint | Uso |
|----------|-----|
| `GET /actuator/health` | Comprueba si la aplicación está viva (`status: UP`) |
| `GET /actuator` | Índice de endpoints disponibles |

Por defecto no se expone `/actuator/gateway/routes` en este proyecto; habría que añadir configuración `management.endpoints.web.exposure.include` si se desea inspeccionar rutas en caliente.

**Importante:** un `health` en 200 **no** garantiza que las rutas del gateway estén bien configuradas; solo indica que Spring Boot arrancó.

---

## 9. Modelo de ejecución: WebFlux vs MVC

Este proyecto usa **WebFlux** (reactivo):

- El servidor es **Netty**, no Tomcat.
- Las peticiones se manejan con **Project Reactor** (`Mono` / `Flux`).
- Es adecuado para un gateway que hace mucho I/O de red (proxy) con poca lógica de CPU.

No hay capa JPA, base de datos ni sesiones en este módulo: es un **proxy stateless**.

---

## 10. Build y artefactos

### 10.1 Gradle

- **`build.gradle`:** plugins `java`, `spring-boot`, `dependency-management`; BOM de Spring Cloud.
- **`settings.gradle`:** nombre del proyecto `demo`.
- **Wrapper:** permite compilar sin instalar Gradle globalmente.

### 10.2 Tareas habituales

| Comando | Resultado |
|---------|-----------|
| `./gradlew build` | Compila, ejecuta tests, genera JAR |
| `./gradlew test` | Solo tests (context load) |
| `./gradlew bootRun` | Ejecuta en modo desarrollo |
| `./gradlew bootJar` | JAR ejecutable con dependencias embebidas |

### 10.3 Salida del build

Tras `bootJar`:

```
demo/build/libs/demo-0.0.1-SNAPSHOT.jar
```

Contiene `application.yml` empaquetado en `BOOT-INF/classes/`. Cualquier cambio en rutas exige **recompilar o reiniciar** `bootRun`.

---

## 11. Tests

`DemoApplicationTests` contiene un único test:

```java
@SpringBootTest
void contextLoads() { }
```

Verifica que el **contexto de Spring arranca** con la configuración actual (gateway + actuator). No hay tests de integración HTTP contra Django; esos requerirían un backend de prueba o mocks.

---

## 12. Cómo trabajar en local (checklist)

1. **Iniciar Django** en el puerto 8000 (proyecto Technova / API REST, fuera de este repo).
2. **Comprobar Django directo:**  
   `curl http://127.0.0.1:8000/api/v1/producto/` → debe devolver JSON.
3. **Iniciar el gateway:**  
   `cd demo` → `.\gradlew.bat bootRun`
4. **Verificar logs:** debe aparecer `Routes supplied from Gateway Properties` con 4 rutas.
5. **Probar vía gateway:**  
   `curl http://localhost:8080/api/v1/producto/` → mismo JSON que Django.
6. **Postman:** método GET, URL con barra final en `producto/`.

---

## 13. Diagrama de componentes Spring (dentro del JAR)

```
                    ┌──────────────────────────────────────┐
                    │         DemoApplication              │
                    │    @SpringBootApplication            │
                    └──────────────────┬───────────────────┘
                                       │
         ┌─────────────────────────────┼─────────────────────────────┐
         ▼                             ▼                             ▼
┌─────────────────┐        ┌──────────────────────┐      ┌─────────────────┐
│ GatewayAuto     │        │ GatewayProperties    │      │ Actuator          │
│ Configuration   │◄───────│ (lee application.yml)│      │ (health endpoint) │
└────────┬────────┘        └──────────────────────┘      └─────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  Netty Web Server :8080                                                  │
│  • RoutePredicateHandlerMapping → elige ruta                             │
│  • FilteringWebHandler → cadena de filtros                             │
│  • NettyRoutingFilter → proxy a 127.0.0.1:8000                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 14. Casos de uso soportados

| Caso | URL vía gateway | Requisito |
|------|-----------------|-----------|
| Listar productos | `GET /api/v1/producto/` | Django en 8000 |
| Otros endpoints v1 | `GET/POST /api/v1/...` | Ruta fallback `/**` |
| Admin Django | `/admin/...` | Ruta `django-admin-route` |
| Health del gateway | `GET /actuator/health` | Solo gateway |

Operaciones que **no** hace este proyecto:

- Autenticación centralizada (no hay filtros JWT/OAuth configurados).
- Balanceo de carga entre varias instancias (URI fija a un solo host).
- Rate limiting o circuit breaker (no configurados).
- Caché de respuestas.

Todo eso sería una extensión futura mediante **filtros** del gateway o servicios adicionales.

---

## 15. Posibles extensiones

| Extensión | Cómo |
|-----------|------|
| HTTPS | Terminación TLS en gateway o reverse proxy (nginx) delante |
| CORS | `spring.cloud.gateway.server.webflux.globalcors` |
| Reescribir paths | Filtro `RewritePath` si el backend usa otra convención de URLs |
| Varios backends | Más rutas con distintos `uri` (microservicios) |
| Descubrimiento dinámico | Integrar Eureka / Consul y URIs `lb://servicio` |
| Exponer rutas en Actuator | `management.endpoints.web.exposure.include=gateway,health` |

---

## 16. Resumen en una frase

**El proyecto `demo` es un proxy HTTP reactivo:** Spring Boot levanta Spring Cloud Gateway en el puerto 8080, lee rutas desde `application.yml` y reenvía el tráfico de la API Technova (`/api/v1/**`) y del admin Django (`/admin/**`) hacia un servidor Django en el puerto 8000, sin implementar lógica de negocio propia.

Para el detalle del incidente de configuración (404 por prefijo YAML incorrecto), consultar [DOCUMENTACION-API-GATEWAY.md](./DOCUMENTACION-API-GATEWAY.md).
