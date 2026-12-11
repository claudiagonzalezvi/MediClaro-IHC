# 6. Análisis cualitativo y cuantitativo
Para comprender en profundidad los resultados obtenidos tras evaluar el prototipo **MediClaro,** se separaron los hallazgos cualitativos como observaciones, comentarios y problemas de diseño detectados, de los resultados cuantitativos como métricas numéricas de desempeño, frecuencia y severidad, permitiendo cruzar ambos enfoques antes de priorizar las mejoras.

## 6.1 Distinción entre hallazgos cualitativos y resultados cuantitativos

**Hallazgos cualitativos (lo que observaron los evaluadores y expresearon los usuarios)**

- **Bloqueo tras confirmar una toma:** Los participantes notaron que el aviso *“Toma registrada - Deshacer”* desaparece muy rápido y que la tarjeta verde con *“Tomado”* no ofrece opciones visibles para corregir si se equivocaron al presionar (PU-01/EH-03).

<!-- -->

- **Contradicción entre progreso y estados:** Varios usuarios se confundieron al ver en la parte superior *“1 de 4 tomas listas (25%)”,* mientras que todas las tarjetas de abajo aparecían simultáneamente como *“Pendiente”* en amarillo (PU-02/EH-01).

- **Inconsistencia visual en las tarjetas:** Solo la tarjeta de la mañana tiene el enlace azul “Ver recordatorio”, lo que hizo dudar a los participantes sobre si las demás tarjetas también se podían abrir (PU-03/EH04).

- **Falta de control de inventario y configuración:** Los usuarios creen que debiese existir un botón para sumar comprimidos cuando compran una caja nueva (PU-04/EH-07), así como una vista de ejemplo y un botón para volver a los valores originales en *Ajustes* (PU-05/EH-09).

<!-- -->

- **Aspectos positivos valorados:** La redacción cercana en Medicinas (“Solo quedan 4 comprimidos… Alcanzan para 4 días”) y el diseño limpio de Ajustes fueron comprendidos sin dificultades (EH-02/EH-08)

**Resultados cuantitativos (datos medidos en la evaluación):**

- **Desempeño en tareas:** Se alcanzó un 87,5 % de éxito general sin ayuda (14 de 16 ejecuciones). Tres de las cuatro tareas lograron un 100% de completitud (T-01, T-03 y T-04), mientras que la tarea de revertir una toma (T-02) cayó a un 50% de éxito autónomo (2/4 usuarios fallaron sin asistencia).

<!-- -->

- **Tiempos de ejecución:** Los promedios se mantuvieron dentro de los límites previstos (23,5 en T-01; 19 s en éxitos de T-02; 28,5 en T-03; 30,8 s en T-04), aunque los participantes de mayor edad (U-02 y U-03) tardaron entre 10 y 19 segundos más que los usuarios con mayor manejo digital.

<!-- -->

- **Satisfacción percibida (SUS):** El promedio general fue de 76,25 puntos sobre 100 (usabilidad buena), pero con una brecha marcada entre usuarios con más experiencia (90,0 y 82,5) frente a quienes tienen menor experiencia digital (67,5 y 65).

<!-- -->

- **Conteo de hallazgos:** Se registraron 8 problemas de usabilidad en la inspección heurística (excluyendo 2 criterios sin problema) y 6 hallazgos empíricos en las pruebas con usuarios, muchos de ellos coincidentes.

## 6.2 Agrupación de hallazgos por frecuencia y severidad

Al cruzar los problemas detectados en la evaluación heurística (EH) con los observados en la prueba con usuarios (PU), los hallazgos consolidados se agrupan según su frecuencia de aparición (cantidad de participantes afectados de un total de 4) y su nivel de severidad (escala de Nielsen de 0 a 4).

**Tabla ?. Frecuencia y severidad**

| **ID Consolidado** | **Problema detectado**                                                                                        | **Origen (Heuristíca/Prueba)** | **Frecuencia en usuarios** | **Severidad (0-4)** | **Impacto en la experiencia**                                                         |
|--------------------|---------------------------------------------------------------------------------------------------------------|--------------------------------|----------------------------|---------------------|---------------------------------------------------------------------------------------|
| **H-01**           | Desaparición rápida de Deshacer y falta de botón para revertir una toma ya confirmada.                        | EH-03/PU-01                    | Alta (¾ - 75%)             | 4 (Catástrofe)      | Impide corregir errores de forma autónoma;, genera miedo de equivocarse.              |
| **H-02**           | Contradicción entre el porcentaje de progreso superior y las tarjetas marcadas como *Pendiente.*              | EH-01/PU-02                    | Alta (¾ - 75%)             | 3 (Mayor)           | Causa desorientación inicial sobre qué medicamento ya fue tomado.                     |
| **H-03**           | Solo la tarjeta *Mañana* muestra el enlace *“Ver recordatorio”*, generando duda en las demás.                 | EH-04/PU-03                    | Media (2/4 - 50%)          | 3 (Mayor)           | Reduce la claridad sobre qué tarjetas son interactivas.                               |
| **H-04**           | Falta de botón para agregar fármacos o sumar cajas nuevas compradas en *Medicinas*.                           | EH-07/PU-04                    | Media (2/4 - 50%)          | 3 (Mayor)           | Deja incompleto el ciclo de control de inventario del usuario.                        |
| **H-05**           | Al elegir letra “Muy grande” en *Ajustes,* no hay tarjeta de muestra ni botón para restablecer valores.       | EH-09/PU-05                    | Media (2/4 - 50%)          | 2 (Menor)           | Obliga a cambiar de pestaña para ver el resultado y genera inseguridad al configurar. |
| **H-06**           | Falta de indicación alimentaria directa (ej. *“con el desayuno”*) en las tarjetas de *Mi día.*                | PU-06                          | Baja (¼ - 25%)             | 2 (Menor)           | Obliga a abrir el detalle de la tarjeta para recordar cómo ingerir el remedio.        |
| **H-07**           | Uso del mismo icono genérico de cápsula para distintos tipos de pastillas y falta la opción *“Ya lo compré”*. | EH-05/EH-06                    | Solo heurística (0 de 4)   | 2 (Menor)           | Disminuye el reconocimiento visual rápido y la flexibilidad del aviso de compra.      |
| **H-08**           | Ausencia de una sección breve de ayuda, o contacto rápido con un familiar/cuidador.                           | EH-10                          | Solo heurística (0 de 4)   | 2 (Menor)           | Deja al adulto mayor sin soporte directo dentro de la aplicación ante una duda.       |

**Nota.** Elaboración propia

Este cruce de datos confirma que los problemas más graves y frecuentes son **H-01** y **H-02**, ambos presentes en el 75% de los participantes y con severidad 4, y 3, los cuales se concentran en la pantalla principal *Mi día,* específicamente en la visibilidad del estado y la reversión de acciones. Esto explica de forma directa el por qué el éxito en T-02 cayó al 50% y por qué los usuarios mayores calificaron más bajo los ítems de seguridad e inconsistencia en el cuestionario SUS, aún cuando valoraron positivamente la claridad visual general de la aplicación.
