# Pruebas de la persona 3 · 13 de diciembre de 2026

Las horas corresponden a Madrid. El monitor consultó los seis servicios y escribió en la pestaña `checks` del libro `n8n_practica2`. El notificador usó su memoria persistente. Los correos se enviaron únicamente a la cuenta de Jaime.

| Caso | Resultado de la prueba con el libro compartido | Evidencia |
|---|---|---|
| T3 | 5, 0 y 0 avisos. El primer ciclo tuvo una caída adicional por tiempo de espera. | [Ciclo 1](evidencias/T3-ciclo1-13.jpg) · [Ciclo 2](evidencias/T3-ciclo2-15.jpg) · [Ciclo 3](evidencias/T3-ciclo3-17.jpg) |
| T4 | 1 correo de recuperación tras el cambio temporal de URL. | [Mensaje](evidencias/T4-recuperado-real.jpg) |
| T10 | 6 servicios, 18 comprobaciones y un CSV con los mismos valores. | [Correo](evidencias/T10-correo-real.jpg) · [Adjunto](evidencias/informe_2026-12-13.csv) |
| T11 | Envío correcto sin filas recientes. Las pestañas tenían datos históricos. | [Correo](evidencias/T11-correo-real.jpg) · [Adjunto](evidencias/T11/informe_2026-12-13.csv) |

### T3 · Avisos entre ejecuciones automáticas

[Historial del monitor](evidencias/T3-historial.jpg) · [Ejecución 14 del notificador](evidencias/02-llamada-real-14.jpg) · [Cinco correos del primer ciclo](evidencias/T3-correos-reales.jpg)

| Inicio | Ejecución del 01 | Servicios | Avisos | Evidencias |
|---|---:|---:|---:|---|
| 17:40:07 | 13 | 6 | 5 | [Estados](evidencias/T3-estados-13.jpg) · [Decisiones](evidencias/T3-ciclo1-13.jpg) |
| 17:45:07 | 15 | 6 | 0 | [Estados](evidencias/T3-estados-15.jpg) · [Decisiones](evidencias/T3-ciclo2-15.jpg) |
| 17:50:07 | 17 | 6 | 0 | [Estados](evidencias/T3-estados-17.jpg) · [Decisiones](evidencias/T3-ciclo3-17.jpg) |

La previsión de cuatro avisos iniciales supone que `api-posts` responde correctamente. En la primera ejecución, las dos consultas a JSONPlaceholder superaron el límite de 5000 ms. El fallo de `api-posts` añadió un aviso. El de `api-404` mantuvo su clasificación de caída, aunque el motivo fue el tiempo de espera. `dominio-roto` falló por DNS. Gmail recibió los mensajes de [api-lenta, con 2287 ms](evidencias/T3-aviso-real.jpg) y [api-503, con HTTP 503](evidencias/T3-critico-real.jpg).

El segundo y el tercer ciclo mantuvieron los seis estados. El 02 devolvió seis veces `notificado = false` con el motivo «sin cambios» en cada uno. Se enviaron cero correos duplicados. Los tiempos de respuesta variaron sin cruzar el umbral de 1500 ms.

### T4 · Recuperación

Se mantuvo la clave `api-503` y se cambió temporalmente la ruta de httpbin de `/status/503` a `/status/200`. En el [cuarto ciclo, ejecución 20 a las 17:55:07](evidencias/T4-historial.jpg), el servicio [respondió con HTTP 200 en 275 ms](evidencias/T4-estados-20.jpg). El 02 devolvió [una notificación y cinco respuestas sin cambios](evidencias/T4-ciclo4-20.jpg). A las 17:56 llegó el [correo de recuperación](evidencias/T4-recuperado-real.jpg), que muestra el cambio de CAÍDO a OK.

Después de las cuatro ejecuciones se detuvo el monitor. Se restauró la URL original y se verificó la configuración tras recargar n8n. Se añadieron 24 filas en total al libro. El 02 conserva el estado OK de la última observación de `api-503`, por lo que una nueva caída generará un aviso al reactivar el monitor.

### T10 · Informe con comprobaciones reales

[Flujo ejecutado](evidencias/04-T10-real.jpg) · [Correo recibido](evidencias/T10-correo-real.jpg) · [CSV adjunto](evidencias/informe_2026-12-13.csv)

El flujo 04 se ejecutó manualmente a las 17:52, antes del ciclo de recuperación. Leyó 30 comprobaciones y 2 incidencias. El filtro dejó 18 comprobaciones recientes y ninguna incidencia reciente. El estado global fue **CAÍDO**. El adjunto y la tabla HTML coinciden en los seis servicios.

| Servicio | Checks | Caídas | Disponibilidad | Media (ms) | P95 (ms) | Último estado |
|---|---:|---:|---:|---:|---:|---|
| api-posts | 3 | 3 | 0,0 % | — | — | CAÍDO |
| api-chuck | 3 | 0 | 100,0 % | 494 | 652 | OK |
| api-lenta | 3 | 0 | 100,0 % | 2290 | 2296 | DEGRADADO |
| api-503 | 3 | 3 | 0,0 % | 294 | 314 | CAÍDO |
| api-404 | 3 | 3 | 0,0 % | — | — | CAÍDO |
| dominio-roto | 3 | 3 | 0,0 % | — | — | CAÍDO |

El guion indica que no hubo respuesta HTTP en ninguno de los tres ciclos. Para comprobar el p95 de `api-lenta`, los tiempos ordenados fueron 2287, 2287 y 2296 ms. El rango más cercano es el tercero, de modo que el p95 es 2296 ms. La media fue 2290 ms.

### T11 · Ventana sin datos

Antes de activar el monitor, el 04 [leyó las dos pestañas](evidencias/04-primera-lectura.jpg). De 12 comprobaciones y 2 incidencias anteriores, ninguna pasó el filtro de 24 horas. Se recibió el [correo sin datos](evidencias/T11-correo-real.jpg) y el [CSV con las siete cabeceras](evidencias/T11/informe_2026-12-13.csv). Se conservó el historial del grupo. La prueba con pestañas físicamente vacías queda pendiente. El anexo recoge por separado la simulación de esa entrada.

### Integración de la API

La prueba del aviso por incidencia crítica desde la API corresponde a T9 y requiere el flujo 03 del equipo. Esta entrega individual cubre el notificador y el informe diario.

## Anexo · Ensayos con datos de ejemplo

El notificador se ejecutó en la instancia local de n8n. Los mensajes llegaron por SMTP a la cuenta de pruebas. Para el informe se empleó un borrador de ensayo con la misma lógica de cálculo, conversión y envío, sustituyendo las dos lecturas de Sheets por datos de ejemplo. Estos ensayos se hicieron antes de conectar el libro del grupo.

| Prueba | Preparación | Resultado observado | Evidencia |
|---|---|---|---|
| T3 · Antispam | Un llamador programado invocó al 02 publicado con los mismos seis estados en tres ejecuciones independientes. | 4 avisos al inicio, 0 en el segundo y 0 en el tercero. Se recibieron seis respuestas por ciclo. | [Historial](evidencias/ejemplos/T3-T4-ejecuciones-automaticas.jpg) · [Recuento](evidencias/ejemplos/T3-T4-resultado-automatico.jpg) · [Gmail](evidencias/ejemplos/T3-T4-correo-automatico.jpg) |
| T4 · Recuperación | En el cuarto ciclo cambió el estado de prueba de api-503 de CAÍDO a OK. | Un único correo de recuperación, con ambos estados. | [Correo automático](evidencias/ejemplos/T4-recuperado-automatico.jpg) |
| T10 · Con datos | 18 comprobaciones, tres por servicio, y dos incidencias de ejemplo. | Estado global CAÍDO. Seis filas en el correo y el CSV. Una incidencia abierta y vencida. | [Correo recibido](evidencias/ejemplos/T10-correo-ejemplo.jpg) · [CSV original](evidencias/ejemplos/informe_2026-12-13.csv) |
| T11 · Sin datos | Se reprodujo la salida vacía de las dos lecturas con un objeto vacío en cada rama. | Mensaje «Sin datos en las últimas 24 h», cero incidencias y CSV solo con cabecera. La ejecución terminó sin error. | [Correo recibido](evidencias/ejemplos/T11-correo-ejemplo.jpg) · [CSV original](evidencias/ejemplos/T11/informe_2026-12-13.csv) |

## Comprobación de la memoria entre ejecuciones

| Ciclo | ID del llamador | Hora de inicio en Madrid | Respuestas | Avisos | Servicios que generaron correo |
|---|---|---|---|---|---|
| 1 | 4 | 12:23:16 | 6 | 4 | api-lenta, api-503, api-404 y dominio-roto |
| 2 | 6 | 12:23:46 | 6 | 0 | Ninguno |
| 3 | 8 | 12:24:16 | 6 | 0 | Ninguno |
| 4 | 10 | 12:24:46 | 6 | 1 | api-503 |

El llamador **Ensayo automático del 02** usó intervalos de 30 segundos y añadió `prueba-7482-` a cada clave. Así los estados de ensayo permanecen separados de los nombres del monitor. El recuento muestra los nombres sin el prefijo. Tras el cuarto ciclo se despublicó el llamador. El 02 sigue publicado.

## Pruebas manuales complementarias

- En el [02 original ampliado](evidencias/02-notificador-ejecucion-manual.jpg) entraron api-posts, api-lenta y api-503. Las [tres respuestas](evidencias/02-respuesta-manual.jpg) fueron falso, verdadero y verdadero.
- El borrador [Pruebas locales 02 y 04](evidencias/ejemplos/pruebas-locales-ejecucion.jpg) procesó [cuatro lotes en una ejecución](evidencias/ejemplos/T3-T4-lotes-simulados.jpg) y ambos informes. El [listado de Gmail](evidencias/ejemplos/02-04-correos-recibidos.jpg) reúne los dos mensajes anteriores y los siete de este borrador. Se conservan las vistas de [aviso](evidencias/ejemplos/T3-aviso-ejemplo.jpg), [caída](evidencias/ejemplos/T3-critico-ejemplo.jpg) y [recuperación](evidencias/ejemplos/T4-recuperado-ejemplo.jpg).
- El informe con datos registró 100,0 % de disponibilidad para api-posts, api-chuck y api-lenta, y 0,0 % para los otros tres servicios. Para api-lenta, la media fue 2387 ms y el p95 fue 2397 ms. El fallo DNS de dominio-roto dejó ambas latencias vacías en el CSV.
