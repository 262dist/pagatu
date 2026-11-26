# S16 - Continuación de la Evaluación de la Unidad III

## 1. Propósito de la sesión

Esta sesión no agrega contenido ni rúbrica nueva: es la continuación de [S15](S15_Evaluacion_Unidad_3.md), reservada por el sílabo (sesión 16) para dos situaciones, no una sola:

1. Completar la evaluación final individual o las presentaciones y sustentaciones que no alcanzaron a realizarse en S15, mediante demostración en vivo, preguntas técnicas y revisión de evidencias, con el mismo rigor que S15.
2. Para los equipos que ya sustentaron en S15: entregar la versión final del producto, las evidencias y la documentación, incorporando las observaciones del jurado, y cerrar el curso con una reflexión individual sobre lo aprendido.

No hay un segundo producto ni una segunda rúbrica: todo lo evaluado aquí sigue siendo el mismo [`u3-producto.md`](../proyecto-sello/u3-producto.md) de S15, con la misma rúbrica.

**Práctica del examen práctico:** el examen final práctico consiste en crear, sobre tu propio proyecto, un microservicio nuevo que se registra en Eureka, se conecta por Kafka, resuelve una saga dentro de sí mismo y se muestra como activo o caído en Grafana. Para prepararte, desarrolla completa la [variante de práctica (notificaciones)](../examenes/examen-final-practico-v4-notificacion.md) en tu proyecto; el día del examen tendrás una variante distinta con la misma estructura.

## 2. Para equipos o integrantes pendientes de sustentar

Repite exactamente la secuencia de la sección 4 de [S15](S15_Evaluacion_Unidad_3.md#4-sustentacion-del-producto-final) — video pitch o introducción, exposición técnica, demostración en vivo y preguntas individuales — y responde a la evaluación teórico-práctica de la sección 3 de esa misma guía, sobre S13-S14.

**Criterios mínimos de aceptación:** los mismos de S15, sección 4. No hay una versión reducida de la exigencia por sustentar una semana después. Antes de presentar, ejecuta una vez más, sobre una copia limpia del repositorio, el procedimiento de reproducción que documentaste en S14: la demostración en vivo depende de eso.

## 3. Para equipos que ya sustentaron en S15

El sílabo pide actualizar la entrega final con lo que el jurado observó. La entrega final no es una versión nueva del producto: es **la misma entrega, corregida**, con la evidencia de que cada observación se atendió.

**Tabla 1. Cierre del producto final**

| Entregable | Qué revisar antes de la entrega final |
|---|---|
| `u3-producto.md` | Observaciones del jurado de S15 incorporadas, con evidencia actualizada si algún comando o prueba se volvió a ejecutar. |
| Matriz de trazabilidad | Los módulos de todos los integrantes completos, y cada fila con su evidencia actualizada tras las observaciones del jurado. |
| Manual de ejecución | El de S14 (3.4), probado otra vez sobre una copia limpia tras los cambios posteriores a S15; problemas conocidos al día. |
| Bitácoras de validación y estabilización | Las de S13 (3.10) y S14 (3.9), con una fila nueva por cada hallazgo corregido después de S15 y su prueba de corrección. |
| Guion de demostración | El de S14 (3.6), ajustado a lo que pasó realmente en la sustentación: qué paso falló, qué plan alternativo se usó. |
| Documentación (MkDocs o equivalente) | Publicada, navegable y alineada con el producto final — el mismo criterio del subaspecto 6 de la sustentación ([`u3-producto.md`, Tabla 2](../proyecto-sello/u3-producto.md#2-rubrica-de-evaluacion)). |
| Repositorio | Lista de comprobación de S14 (3.7) repetida sobre el **remoto**, no sobre tu laptop: ramas por sesión, sin archivos que no deben versionarse, historial coherente con las evidencias. |

**Error frecuente**: entregar la versión final sin volver a clonarla. Un cambio hecho después de S15 puede haber dejado la documentación describiendo un estado que el código ya no cumple — exactamente lo que S14 enseñó a detectar.

## 4. Reflexión final individual

Con esta sesión cierra el curso, y el sílabo pide que cada estudiante reflexione sobre sus aprendizajes, fortalezas y oportunidades de mejora. Se entrega como una página adicional del informe final, de 12 a 20 líneas, con estas tres partes — cada una anclada en algo que hiciste, no en una declaración general:

1. **Aprendizajes.** Dos o tres cosas que ahora sabes hacer y al inicio del curso no. Para cada una, nombra la sesión y la evidencia concreta (un comando que ejecutaste, un hallazgo que corregiste, un diagrama que explicas).
2. **Fortalezas.** Qué parte del producto defiendes con más solvencia y por qué: qué decisión tomaste, qué falló al construirla y cómo lo resolviste.
3. **Oportunidades de mejora.** Una limitación real de tu producto o de tu forma de trabajar, y qué harías distinto con una semana más. Una oportunidad de mejora sin una acción concreta no cuenta.

Este texto es un criterio mínimo de aceptación (pasa o no pasa), no una fila de la rúbrica: la rúbrica de [`u3-producto.md`](../proyecto-sello/u3-producto.md#2-rubrica-de-evaluacion) califica el producto y su defensa.

## 5. Rúbrica de evaluación

La misma rúbrica de [S15](S15_Evaluacion_Unidad_3.md#5-rubrica-de-evaluacion), en [`u3-producto.md`](../proyecto-sello/u3-producto.md#2-rubrica-de-evaluacion) — no se duplica ni se reemplaza aquí. Para un equipo que sustenta recién en esta sesión, la nota se calcula exactamente igual que si hubiera sustentado en S15.

## 6. Cierre académico

Con esta sesión cierra **Desarrollo de Aplicaciones Distribuidas**: el servicio base, la configuración, el registro y el Gateway de la Unidad I; la comunicación resiliente, la seguridad, la mensajería, la consistencia, la observabilidad y el frontend de la Unidad II; y la validación y estabilización de la Unidad III quedan entregados como un solo producto — verificado en vivo con más de un usuario, reproducible desde el repositorio y defendido con sus decisiones y lo que cada una cuesta.
