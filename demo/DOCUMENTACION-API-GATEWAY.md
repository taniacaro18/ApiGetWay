# Documentación: configuración y solución del API Gateway

**Proyecto:** `demo` (Spring Boot + Spring Cloud Gateway)  
**Fecha:** 23 de mayo de 2026  
**Backend destino:** Django en `http://127.0.0.1:8000`

---

## 1. Resumen

Se configuró un **API Gateway** con Spring Cloud Gateway (WebFlux) que recibe peticiones en el puerto **8080** y las reenvía al backend Django en el puerto **8000**.

El problema inicial no era que Postman “no llegara” al servidor, sino que el gateway **arrancaba sin cargar las rutas**, por lo que todas las peticiones a la API respondían **404 Not Found**. La solución consistió en usar el **prefijo de configuración correcto** para Spring Cloud 2025+ y **reiniciar** la aplicación con un build actualizado.

---

## 2. Stack tecnológico

| Componente | Versión / detalle |
|------------|-------------------|
| Java | 21 |
| Spring Boot | 4.0.6 |
| Spring Cloud | 2025.1.1 |
| Gateway | `spring-cloud-starter-gateway-server-webflux` |
| Puerto gateway | 8080 |
| Puerto backend (Django) | 8000 |

---

## 3. Problema detectado

### Síntomas

- En **Postman**, `GET http://localhost:8080/api/v1/producto/` devolvía **404**.
- `GET http://localhost:8080/actuator/health` respondía **200** (el gateway estaba vivo).
- `GET http://127.0.0.1:8000/api/v1/producto/` respondía **200** con datos (Django funcionaba).

### Conclusión del diagnóstico

El gateway **recibía** las peticiones, pero **no enrutaba** porque las definiciones de rutas no se registraban al usar un prefijo de propiedades incompatible con el starter instalado.

---

## 4. Causa raíz

A partir de **Spring Cloud 2025**, el artefacto cambió de:

- `spring-cloud-starter-gateway` → `spring-cloud-starter-gateway-server-webflux`

Y con ello cambió el prefijo de configuración en `application.yml`:

| Prefijo | Estado |
|---------|--------|
| `spring.cloud.gateway.routes` | **Obsoleto** para el starter `gateway-server-webflux` |
| `spring.cloud.gateway.server.webflux.routes` | **Correcto** |

Si las rutas se declaran bajo el prefijo antiguo, Spring Boot inicia con normalidad, pero **no carga ninguna ruta**. El comportamiento es un 404 genérico de WebFlux, no un error de conexión desde Postman.

---

## 5. Solución aplicada

### 5.1 Configuración correcta en `application.yml`

Las rutas deben estar anidadas bajo `spring.cloud.gateway.server.webflux`:

```yaml
server:
  port: 8080

spring:
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: technova-productos-con-slash
              uri: http://127.0.0.1:8000
              predicates:
                - Path=/api/v1/producto/

            - id: technova-productos-sin-slash
              uri: http://127.0.0.1:8000
              predicates:
                - Path=/api/v1/producto

            - id: technova-django-v1-fallback
              uri: http://127.0.0.1:8000
              predicates:
                - Path=/api/v1/**

            - id: django-admin-route
              uri: http://127.0.0.1:8000
              predicates:
                - Path=/admin/**
```

### 5.2 Recompilación y reinicio

Tras corregir el YAML:

```powershell
cd demo
.\gradlew.bat clean bootRun
```

Es importante detener cualquier instancia anterior que siga escuchando en el puerto 8080 (por ejemplo, desde el IDE o una ejecución previa sin recompilar).

### 5.3 Verificación en logs al arrancar

Si la configuración es correcta, debe aparecer una línea similar a:

```
Routes supplied from Gateway Properties: [
  technova-productos-con-slash,
  technova-productos-sin-slash,
  technova-django-v1-fallback,
  django-admin-route
]
New routes count: 4
```

Si **no** aparece `Routes supplied from Gateway Properties`, las rutas no se cargaron.

---

## 6. Rutas configuradas

| ID | Path | Destino | Uso |
|----|------|---------|-----|
| `technova-productos-con-slash` | `/api/v1/producto/` | `http://127.0.0.1:8000` | Listado de productos (con barra final) |
| `technova-productos-sin-slash` | `/api/v1/producto` | `http://127.0.0.1:8000` | Misma ruta sin barra (Django puede redirigir con 301) |
| `technova-django-v1-fallback` | `/api/v1/**` | `http://127.0.0.1:8000` | Cualquier otro endpoint bajo `/api/v1/` |
| `django-admin-route` | `/admin/**` | `http://127.0.0.1:8000` | Panel de administración de Django |

---

## 7. Pruebas con Postman

### Petición recomendada

- **Método:** `GET`
- **URL:** `http://localhost:8080/api/v1/producto/`
- **Requisito:** Django ejecutándose en el puerto `8000`

### Respuesta esperada

- **HTTP 200**
- Cuerpo JSON con `ok`, `message` y `data.items` (lista de productos)

### Flujo confirmado en logs (petición exitosa)

1. `Pattern "/api/v1/producto/" matches against value "/api/v1/producto/"`
2. `Route matched: technova-productos-con-slash`
3. `spring.cloud.gateway.route.uri='http://127.0.0.1:8000'`
4. `httpStatusCode=200`, `status=OK`

### Nota sobre la barra final (`/`)

Django suele exigir la barra final en algunas URLs. Por eso conviene usar:

- `http://localhost:8080/api/v1/producto/` ✅

Sin barra (`/api/v1/producto`) puede devolver **301 Moved Permanently** hacia la URL con barra.

---

## 8. Logging de depuración

En `application.yml` se dejó logging detallado para diagnosticar el gateway:

```yaml
logging:
  level:
    org.springframework.cloud.gateway: TRACE
    org.springframework.http.server.reactive: DEBUG
    reactor.netty.http.server: DEBUG
```

Los mensajes `TRACE` de `GatewayAutoConfiguration` al inicio son normales y confirman qué filtros y predicados se activaron. En producción se puede bajar el nivel a `INFO` o `WARN`.

---

## 9. Comprobaciones rápidas ante fallos

| Síntoma | Posible causa | Acción |
|---------|---------------|--------|
| 404 en todas las rutas API | Rutas no cargadas (prefijo YAML incorrecto) | Revisar `server.webflux.routes` y reiniciar con `clean bootRun` |
| Connection refused en 8080 | Gateway no está corriendo | Ejecutar `.\gradlew.bat bootRun` |
| 502 / timeout | Django no está en 8000 | Iniciar el servidor Django |
| 404 solo en Postman, health OK | Instancia vieja en 8080 | Detener proceso anterior y volver a arrancar |
| 301 en `/api/v1/producto` | Falta barra final | Usar `/api/v1/producto/` o activar “Follow redirects” en Postman |

### Comandos útiles (PowerShell)

```powershell
# Health del gateway
curl.exe http://localhost:8080/actuator/health

# Probar API vía gateway
curl.exe http://localhost:8080/api/v1/producto/

# Probar Django directo (sin gateway)
curl.exe http://127.0.0.1:8000/api/v1/producto/
```

---

## 10. Arquitectura simplificada

```
Postman / Cliente
       │
       ▼
┌──────────────────────────────┐
│  Spring Cloud Gateway        │
│  localhost:8080              │
│  (spring-cloud-gateway-      │
│   server-webflux)            │
└──────────────┬───────────────┘
               │ proxy HTTP
               ▼
┌──────────────────────────────┐
│  Django REST API             │
│  127.0.0.1:8000              │
└──────────────────────────────┘
```

---

## 11. Referencias

- [Spring Cloud 2025.0 Release Notes](https://github.com/spring-cloud/spring-cloud-release/wiki/Spring-Cloud-2025.0-Release-Notes) — cambio de artefactos y prefijos `spring.cloud.gateway.server.webflux.*`
- Archivo de configuración del proyecto: `src/main/resources/application.yml`
- Dependencias: `build.gradle`

---

## 12. Historial del incidente

1. Se reportó que Postman no obtenía respuesta correcta del gateway en el puerto 8080.
2. Se comprobó que el health check respondía, pero las rutas API devolvían 404.
3. Se verificó que Django en el puerto 8000 respondía correctamente de forma directa.
4. Se identificó el uso del prefijo obsoleto `spring.cloud.gateway.routes` frente al requerido `spring.cloud.gateway.server.webflux.routes`.
5. Se actualizó `application.yml`, se recompiló con `gradlew clean bootRun` y se reinició el servicio.
6. Postman pasó a recibir **200 OK** con el JSON de productos; los logs confirmaron la ruta `technova-productos-con-slash` y el reenvío a `127.0.0.1:8000`.
