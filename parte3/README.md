# Práctica 2 · Monitorización e incidencias con n8n
**Aportación de Jaime Mas, persona 3 del grupo** · UCJC · Despliegue y Automatización

Este paquete contiene el notificador reutilizable y el informe diario. Los flujos 01 y 05 de Mario se usaron en la instancia de prueba. El 03 corresponde a otro miembro del equipo. Las [evidencias de prueba](pruebas.md) distinguen los envíos reales de los datos de ejemplo.

```mermaid
flowchart LR
  M[01 Monitor] -->|Estado de cada servicio| N[02 Notificador]
  A[03 API] -->|Incidencia crítica| N
  M --> C[(checks)]
  A --> I[(incidencias)]
  C --> D[04 Informe diario]
  I --> D
  N --> S[Correo SMTP]
  D --> S
  E[05 Gestor de errores] --> S
  M -.-> E
  A -.-> E
  N -.-> E
  D -.-> E
```

Las líneas discontinuas indican el envío de errores al 05. En la instancia local está configurado para 01, 02 y 04. Falta integrar el 03.

## 02 · Notificador

[JSON del flujo](workflows/02-notificador.json) · [Llamada real desde el monitor](evidencias/02-llamada-real-14.jpg) · [Prueba manual](evidencias/02-notificador-ejecucion-manual.jpg) · [Salida del último nodo](evidencias/02-respuesta-manual.jpg)

| Nodo | Función |
|---|---|
| Entrada del notificador | Recibe `tipo`, `clave`, `estado` y `detalle` como texto. |
| Detectar cambio | Consulta el último estado por clave. Guarda el primer OK sin avisar. Avisa ante el primer fallo, los cambios y cada incidencia. |
| ¿Hay que avisar? | Envía únicamente los elementos que requieren un correo al selector de tipo. |
| Tipo de aviso | Separa las ramas crítica, degradada y recuperada. |
| Marca CRÍTICO | Asigna el prefijo rojo a caídas e incidencias. |
| Marca AVISO | Asigna el prefijo naranja a estados degradados. |
| Marca RECUPERADO | Asigna el prefijo verde al regreso a OK. |
| Unir avisos | Agrupa las tres salidas antes de preparar el correo. |
| Construir mensaje | Genera el asunto y una tabla HTML con identificador, ambos estados, detalle y hora de Madrid. Escapa los caracteres de HTML. |
| Enviar aviso | Envía un mensaje por aviso mediante SMTP. |
| Juntar caminos | Reúne los envíos y los elementos que no necesitaban correo. |
| Respuesta al llamador | Recupera las decisiones en el orden de entrada y devuelve `notificado` y `motivo` por elemento. |

### ¿Por qué una ejecución manual parece notificar todo?

En una prueba manual, los cambios de `$getWorkflowStaticData('global')` no quedan guardados para la ejecución siguiente. Si no había estado previo, los estados degradados y caídos vuelven a tratarse como primeras observaciones. Un primer OK sigue sin generar correo. Por eso se comprobó la persistencia mediante llamadas automáticas separadas al 02 publicado. [Documentación de n8n sobre Static Data](https://docs.n8n.io/code/cookbook/builtin/get-workflow-static-data/).

### Decisiones

El 01 necesita una respuesta por servicio. Contar las salidas de SMTP perdería los casos sin aviso y la agrupación por tipo podría cambiar el orden. Por eso la respuesta se reconstruye desde las decisiones originales. Las incidencias se notifican siempre y no cambian la memoria de servicios.


## 04 · Informe diario

[JSON del flujo](workflows/04-informe-diario.json) · [Ejecución con datos](evidencias/04-T10-real.jpg) · [Ventana sin datos](evidencias/04-primera-lectura.jpg)

| Nodo | Función |
|---|---|
| Diario a las 08 h | Inicia el informe a las 08:00, hora de Madrid. |
| Ejecución manual | Permite probar ambas lecturas en cualquier momento. |
| Leer checks | Lee la pestaña de comprobaciones de `n8n_practica2`. |
| Leer incidencias | Lee la pestaña de incidencias del mismo libro. |
| Unir lecturas | Espera a que terminen las dos lecturas. |
| Filtrar últimas 24 h | Filtra por `timestamp` y `creada`, descartando fechas futuras o inválidas. |
| Calcular métricas | Devuelve una fila por servicio y un resumen de incidencias y estado global. |
| Preparar informe HTML | Colorea la disponibilidad, muestra el resumen y genera el asunto fechado. |
| Preparar filas CSV | Excluye el resumen, formatea la disponibilidad con un decimal y conserva la ruta vacía. |
| ¿Hay servicios? | Selecciona la creación del fichero según haya o no filas. |
| Convertir a CSV | Genera el adjunto con las siete columnas del informe. |
| CSV solo con cabecera | Genera un CSV válido sin añadir un servicio ficticio. |
| Unir archivos | Recibe el único adjunto generado por la rama seleccionada. |
| Adjuntar CSV al informe | Une por posición el único HTML y el único binario `data`. |
| Enviar informe diario | Envía el HTML y el fichero `informe_AAAA-MM-DD.csv` por SMTP. |

### Criterios de cálculo y tratamiento de hojas vacías

- Se ordenan los controles de cada servicio por fecha antes de tomar el más reciente. El peor estado actual determina el global.
- La disponibilidad incluye OK y DEGRADADO. Se pinta en verde desde el 99 %, en naranja desde el 95 % hasta menos del 99 % y en rojo por debajo del 95 %.
- Las latencias requieren una respuesta HTTP y un tiempo válido. Los errores DNS no aportan ceros artificiales. Para el p95 se ordenan las latencias y se toma la posición `ceil(0,95 × n)`, contando desde 1.
- Se cuentan las incidencias de la ventana por severidad. Solo vence una incidencia abierta cuya fecha límite ya ha pasado.
- Se activó **Always Output Data** en ambas lecturas. Cuando faltan comprobaciones, la rama de cabecera evita que el nodo de conversión deje al correo sin entrada. El resumen de incidencias se mantiene aunque no haya comprobaciones.

## Problemas resueltos en el 02 y el 04

- Los avisos de prueba compartían la misma lógica que el monitor. Se usaron claves con prefijo durante los ensayos para conservar intacto el estado inicial de los seis servicios reales.
- Las lecturas de Sheets requerían autorización en la instancia local. Tras conectar Google se asignó la cuenta a ambos lectores del 04 y al nodo de escritura del 01. Se comprobó primero la ventana vacía y después la ventana con registros recientes.
- En la ventana vacía, el informe conservó su adjunto con las siete cabeceras. El envío llegó por SMTP en ambos casos.

## Estado de la integración

El 02 y el 05 están publicados en la instancia local. El 01 apunta al 02 y espera su respuesta. Los ajustes del 01, 02 y 04 remiten los fallos al 05. La cuenta de Google Sheets quedó conectada y se usó en las pruebas. Tras los cuatro ciclos se desactivó el monitor y se comprobó su configuración original. El 04 tiene configuradas las 08:00 de Madrid y se dejó sin publicar para evitar envíos diarios. Para activar el envío programado se debe publicar el 04 en la instancia de destino.

1. Usar el contenedor existente. En este ordenador, levantar Docker Compose desde la carpeta original para conservar el volumen.
2. En un entorno nuevo, importar primero 05 y 02, asignar SMTP y revisar los destinatarios. Los JSON se entregan inactivos y sin datos fijados. Los identificadores internos pueden cambiar en otra instancia.
3. En el 01, seleccionar el 02 publicado como destino de **Llamar al notificador (02)**. Asignar la misma credencial de Google Sheets a **Guardar en checks** del 01 y a **Leer checks** y **Leer incidencias** del 04. El libro compartido es `n8n_practica2`.
4. Comprobar **Settings → Error Workflow** en cada flujo para que apunte al 05 de la instancia de destino. El 05 no debe llamarse a sí mismo.
5. Incorporar el 03 del equipo y comprobar el aviso asíncrono al 02 para incidencias críticas.
6. Verificar los resultados de [pruebas.md](pruebas.md). Para repetir T11 con ambas pestañas físicamente vacías, usar una copia con las cabeceras y conservar el libro compartido.
