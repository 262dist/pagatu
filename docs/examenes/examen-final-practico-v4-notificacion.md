# Examen final práctico de Distribuidas — Variante 4: `<tunombre>-notificacion-ms` (práctica)

## 1. Propósito

Demuestras que sabes **sumar un microservicio nuevo a un sistema distribuido que ya funciona**: lo registras, lo conectas por Kafka, lo haces tolerante a fallos con una saga y compruebas desde Grafana si está activo o caído. Lo creas desde cero, pequeño y con un comportamiento acotado, y lo haces funcionar de punta a punta.

## 2. Reglas

- **Duración:** 100 minutos en el examen; esta variante es de práctica, tómate el tiempo que necesites. **Puntaje:** 20 puntos. **Sin IA.**
- **Se construye sobre tu proyecto grupal**, no sobre `pagatu`: usas el Config Server, Eureka, Gateway, Kafka, Prometheus y Grafana de tu propio sistema. Los puertos de este documento son los de referencia de `pagatu`; cámbialos por los de tu proyecto si son distintos.
- **El nombre lleva tu nombre.** `<tunombre>` es tu nombre y apellido en minúsculas, sin tildes ni espacios (por ejemplo `angelsullon`). El artefacto, `spring.application.name`, el archivo del Config Server, la ruta del Gateway, el `group-id` y el contenedor de Postgres usan ese prefijo. Un microservicio sin tu nombre no se califica.
- **Sin seguridad:** el examen no usa Keycloak ni JWT. Tu microservicio no lleva Spring Security.
- Tu microservicio nuevo **no depende de ningún otro microservicio** del sistema: la saga ocurre dentro de él, usando Kafka como bus.
- Un ítem se califica **funcionando en vivo**. Si no lo puedes demostrar funcionando, vale 0.
- Al terminar, el docente pasa por tu equipo y revisa cada ítem en vivo (Tabla 4).

## 3. Qué construyes

No recibes código. Creas el microservicio `<tunombre>-notificacion-ms` **desde cero** dentro de tu proyecto, igual que creaste los demás: desde Spring Initializr, con las dependencias que usan tus otros microservicios más Spring for Apache Kafka. Es pequeño: una entidad, un repositorio, un controlador, un productor y un consumidor.

**Comportamiento que debe cumplir:**

1. `POST /api/v1/notificaciones` recibe los datos, publica el evento `notificacion.solicitada` en el topic (con la `referencia` como llave del mensaje) y responde `202 Accepted`. No guarda nada todavía.
2. El consumidor del mismo microservicio recibe `notificacion.solicitada` y registra la fila en estado `PENDIENTE`. Si esa `referencia` ya existe, ignora el mensaje.
3. Si el dato cumple el disparador de fallo (Tabla 2), la compensación deja la fila en `CANCELADA` y publica `notificacion.fallida`. Si no, la deja en `ENVIADA` y publica `notificacion.enviada`.
4. `GET /api/v1/notificaciones` lista las filas con su estado.

**Tabla 1. Datos que debes usar**

| Dato | Valor |
|---|---|
| Nombre del microservicio (`spring.application.name` y artefacto de Initializr) | `<tunombre>-notificacion-ms` |
| Puerto del microservicio | `8088` (referencial) |
| Base de datos PostgreSQL | `pagatu_notificacion_db` (usuario `pagatu`, clave `pagatu`), puerto de host `15437` (referencial) |
| Topic de Kafka | `notificacion-eventos` |
| `group-id` del consumidor | `<tunombre>-notificacion-ms` |
| Clase del evento (la creas tú, en el paquete de tu ms) | `NotificacionEvento`, con `tipo`, `referencia` y los campos del `POST` |
| Ruta del recurso | `/api/v1/notificaciones` |

**Figura 1. Saga dentro de `<tunombre>-notificacion-ms`**

```mermaid
flowchart TB
    A["POST /api/v1/notificaciones"] -->|"202 Accepted"| B["Productor publica<br/>notificacion.solicitada"]
    B --> K[("Topic notificacion-eventos")]
    K --> C["Consumidor del mismo ms<br/>registra en PENDIENTE"]
    C -->|"dato válido"| D["ENVIADA<br/>publica notificacion.enviada"]
    C -->|"cumple el disparador de fallo"| E["Compensación: CANCELADA<br/>publica notificacion.fallida"]
    D --> K
    E --> K
```

**Tabla 2. Estados, eventos y disparador de fallo**

| Concepto | Valor |
|---|---|
| Evento de entrada | `notificacion.solicitada` |
| Estado inicial | `PENDIENTE` |
| Camino feliz | `ENVIADA` y evento `notificacion.enviada` |
| Camino de fallo (compensación) | `CANCELADA` y evento `notificacion.fallida` |
| Falla cuando | `destinatario` es exactamente `INVALIDO` |

El `POST` válido recibe, por ejemplo:

```json
{ "referencia": "NOT-001", "destinatario": "ana@correo.com", "canal": "EMAIL", "mensaje": "Tu pedido salió" }
```

y el que dispara el fallo:

```json
{ "referencia": "NOT-002", "destinatario": "INVALIDO", "canal": "EMAIL", "mensaje": "Tu pedido salió" }
```

La respuesta es `202 Accepted`: el resultado final se consulta con `GET /api/v1/notificaciones` unos segundos después. Las pruebas de la saga las haces **directo al puerto del microservicio** (`http://localhost:8088`); solo el ítem del Gateway usa el Gateway.

## 4. Preguntas

### Pregunta 1 — Base del microservicio (3 puntos)

1. **Base de datos (1 pto).** Levanta un contenedor PostgreSQL propio (`compose-dev.yml`, contenedor `<tunombre>-postgres-notificacion-dev`, puerto de host `15437`) y crea la migración Flyway `V1__crear_notificaciones.sql` en `src/main/resources/db/migration`. Pega este script dentro de ese archivo; al arrancar el ms, Flyway crea la tabla `notificaciones`:

   ```sql
   CREATE TABLE notificaciones (
       id           BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
       referencia   VARCHAR(40) NOT NULL,
       destinatario VARCHAR(120) NOT NULL,
       canal        VARCHAR(20) NOT NULL,
       mensaje      VARCHAR(255) NOT NULL,
       estado       VARCHAR(20) NOT NULL,
       creado_en    TIMESTAMP   NOT NULL DEFAULT CURRENT_TIMESTAMP,
       CONSTRAINT uk_notificaciones_referencia UNIQUE (referencia)
   );
   ```

   La restricción `UNIQUE` sobre `referencia` es la que evita filas duplicadas en la Pregunta 3.
2. **Configuración centralizada y registro (1 pto).** Crea `<tunombre>-notificacion-ms-dev.yml` en el repositorio del Config Server con el puerto, el datasource, `ddl-auto: validate`, Flyway, la exposición de Actuator (`health,info,metrics,prometheus`) y Eureka (`hostname: localhost`). El microservicio que creaste arranca leyendo ese archivo y aparece en el panel de Eureka.
3. **Gateway (1 pto).** Agrega la ruta `lb://<tunombre>-notificacion-ms` con `Path=/api/v1/notificaciones/**`. Como el examen no usa Keycloak, permite esa ruta en la configuración de seguridad del Gateway (`permitAll` para `/api/v1/notificaciones/**`, antes de la regla que autentica el resto). Un `GET /api/v1/notificaciones` por el Gateway, sin token, responde `200`.

### Pregunta 2 — Kafka (5 puntos)

1. **Configuración de Kafka (3 ptos).** En `<tunombre>-notificacion-ms-dev.yml` agrega `spring.kafka`: servidor de arranque, serializador de la llave y del valor del productor, `group-id` del consumidor, `auto-offset-reset`, deserializador del valor con `ErrorHandlingDeserializer`, tipo por defecto y paquete confiable de tu clase `NotificacionEvento`, y el nombre del topic en la propiedad `app.kafka.topic.eventos`. En Kafka UI el grupo `<tunombre>-notificacion-ms` aparece en estado **Stable**.
2. **Topic y mensaje (2 ptos).** El Kafka de este entorno **no crea topics automáticamente**: créalo (`notificacion-eventos`) desde Kafka UI o por comando. Haz el `POST` válido de la Tabla 2 y muestra en Kafka UI el mensaje `notificacion.solicitada` dentro del topic.

### Pregunta 3 — Saga (6 puntos)

1. **Camino feliz e idempotencia (3 ptos: 2 + 1).** Con el `POST` válido, `GET /api/v1/notificaciones` muestra el registro en `ENVIADA`. Después, desde Kafka UI, vuelve a producir en el topic el mismo mensaje `notificacion.solicitada` (misma `referencia`): la tabla `notificaciones` sigue teniendo **una sola fila** para esa referencia.
2. **Compensación (3 ptos).** Con el `POST` que dispara el fallo, el registro queda en `CANCELADA` y en Kafka UI se ve el mensaje `notificacion.fallida`. El microservicio no se cae ni deja el registro en `PENDIENTE`.

### Pregunta 4 — Grafana (6 puntos)

Tu objetivo es un panel que dice **ACTIVO** o **CAÍDO** según el estado de `<tunombre>-notificacion-ms`.

**Figura 2. Prototipo del panel**

```text
+--------------------------------------+
| Estado de <tunombre>-notificacion-ms |
+--------------------------------------+
|                                      |
|                ACTIVO                |
|            (fondo verde)             |
|                                      |
+--------------------------------------+
```

1. **Prometheus ve el microservicio (1 pto).** En la página *Targets* de Prometheus, `<tunombre>-notificacion-ms` aparece en estado **UP**. No lo configuras: Prometheus lo descubre solo por Eureka; compruébalo.
2. **Consulta del panel (2 ptos).** En Grafana crea un panel de tipo **Stat** con la fuente Prometheus y una consulta que devuelva `1` cuando el microservicio está arriba y `0` cuando no. Eureka escribe el nombre de la aplicación en mayúsculas, así que compara sin distinguir mayúsculas:

   ```text
   max(up{application=~"(?i)<tunombre>-notificacion-ms"}) or vector(0)
   ```

3. **Mapeo de valores (1 pto).** `1` se muestra como **ACTIVO** en verde y `0` como **CAÍDO** en rojo (*Value mappings* y color del panel).
4. **Apagar (1 pto).** Detén `<tunombre>-notificacion-ms`: el panel pasa a **CAÍDO**. Puede tardar hasta 2 minutos, porque Eureka retiene la instancia un tiempo antes de olvidarla.
5. **Encender (1 pto).** Vuelve a iniciar `<tunombre>-notificacion-ms`: el panel regresa a **ACTIVO**.

## 5. Calificación

**Tabla 3. Puntaje por ítem**

| Pregunta | Ítem | Puntos | Puntaje obtenido |
|---|---|---|---|
| 1 | Postgres y migración `V1__crear_notificaciones.sql` | 1 |  |
| 1 | Config Server y Eureka de `<tunombre>-notificacion-ms` | 1 |  |
| 1 | Ruta del Gateway y `permitAll` para `/api/v1/notificaciones` | 1 |  |
| 2 | Configuración de Kafka y grupo `<tunombre>-notificacion-ms` estable | 3 |  |
| 2 | Topic `notificacion-eventos` y mensaje `notificacion.solicitada` en Kafka UI | 2 |  |
| 3 | Camino feliz: el registro llega a `ENVIADA` | 2 |  |
| 3 | Idempotencia: una sola fila en `notificaciones` | 1 |  |
| 3 | Compensación: INVALIDO deja `CANCELADA` | 3 |  |
| 4 | Target UP de `<tunombre>-notificacion-ms` en Prometheus | 1 |  |
| 4 | Consulta del panel para `<tunombre>-notificacion-ms` | 2 |  |
| 4 | Mapeo ACTIVO / CAÍDO de `<tunombre>-notificacion-ms` | 1 |  |
| 4 | Apagar `<tunombre>-notificacion-ms`: el panel marca CAÍDO | 1 |  |
| 4 | Encender `<tunombre>-notificacion-ms`: el panel marca ACTIVO | 1 |  |
|  | **Total** | **20** |  |

Los ítems de apagar y encender solo se califican si la consulta del panel funciona; si no, valen 0 sin descontar otra vez el mismo error.

**Tabla 4. Qué revisa el docente en vivo**

| Pregunta | Qué mira |
|---|---|
| 1 | `docker ps`, el archivo `<tunombre>-notificacion-ms-dev.yml`, el panel de Eureka y la llamada por el Gateway |
| 2 | Kafka UI: el grupo `<tunombre>-notificacion-ms`, el topic `notificacion-eventos` y el mensaje `notificacion.solicitada` |
| 3 | La tabla `notificaciones` y los mensajes del topic en Kafka UI, con el `POST` válido, el repetido y el de fallo |
| 4 | Prometheus (*Targets*) y el panel de Grafana con el microservicio encendido, apagado y otra vez encendido |

**Tabla 5. Tiempo sugerido**

| Pregunta | Minutos |
|---|---|
| 1 Base | 10 |
| 2 Kafka | 20 |
| 3 Saga | 25 |
| 4 Grafana | 35 |
| Margen y revisión en vivo | 10 |
