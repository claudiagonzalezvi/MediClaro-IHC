# 1. Planificación de la evaluación
## 1.1 Objetivo General y Objetivos específicos

- **Objetivo General:** Evaluar la usabilidad, accesibilidad y experiencia de usuario del prototipo de media fidelidad MediClaro durante la ejecución de tareas críticas de gestión farmacológica en personas mayores, con el fin de identificar fricciones de interacción y fundamentar una segunda iteración de diseño basada en evidencia.

<!-- -->

- **Objetivo específico 1 (Inspección analítica):** Detectar incumplimientos a los principios de diseño de interfaz mediante la aplicación sistemática de las diez heurísticas de usabilidad de Nielsen (1994).

<!-- -->

- **Objetivo específico 2 (Validación empírica):** Observar el comportamiento real de personas mayores representativas al confirmar tomas programadas, revisar detalles de medicamentos y registrar tratamientos nuevos.

<!-- -->

- **Objetivo específico 3 (Medición cuantitativa):** Cuantificar el desempeño del prototipo mediante tasa de éxito y tiempo en tarea, junto con la satisfacción subjetiva percibida a través de la escala estandarizada SUS (Brooke, 1996)

<!-- -->

- **Objetivo específico 4 (Auditoría inclusiva):** Verificar el cumplimiento de estándares de accesibilidad visual y operabilidad sin puntero bajo las pautas W3C (2018).

## 1.2 Tipo de prueba y metodología selecionada

Se seleccionó una evaluación formativa de carácter mixto (cualitativa y cuantitativa) bajo modalidad moderada presencial. La elección de sesiones moderadas individuales se justifica por las características del perfil usuario: permite acompañar éticamente al adulto mayor, reducir la ansiedad frente a la evaluación y aplicar el protocolo de pensamiento en voz alta (Think-Aloud) para capturar sus expectativas mentales y dudas en tiempo real.

## 

## 1.3 Perfil de las personas participantes y criterios de selección 

Siguiendo la recomendación empírica de Nielsen y Landauer, quienes demuestran que entre 3 y 5 participantes representativos permiten descubrir cerca del 80% de los problemas críticos de usabilidad en iteraciones tempranas, se reclutaron 4 personas usuarias representativas que cumplen con los siguientes criterios de inclusión: edad entre 65 y 82 años, consumo diario de al menos 3 medicamentos permanentes, uso básico de teléfono inteligente táctil y ausencia de deterioro cognitivo severo.

**Tabla 1. Perfil de las personas participantes reclutadas**

| **Persona** | **Edad/ Genero** | **Perfil clinico/ Medicación**                      | **Cordinacion visual/ motriz**                          | **Experiencia digital**                                 |
|-------------|------------------|-----------------------------------------------------|---------------------------------------------------------|---------------------------------------------------------|
| **01**      | 68 años / Mujer  | 4 fármacos diarios (hipertensión e hipotiroidismo). | Usa lentes de lectura por presbicia moderada.           | Media (usa WhatsApp, banco móvil y alarmas).            |
| **02**      | 74 años /Hombre  | 5 fármacos diarios (diabetes tipo 2 y cardiopatía). | Presbicia y leve temblor esencial en mano derecha.      | Básica (usa llamadas, mensajes y cámara).               |
| **03**      | 79 años /Mujer   | 6 fármacos diarios en 4 horarios distintos.         | Sensibilidad al deslumbramiento y fatiga visual rápida. | Básica (recibe ayuda ocasional de familiares).          |
| **04**      | 66 años / Hombre | 3 fármacos diarios (control lipídico y articular).  | Sin dificultades visuales corregidas, dedos anchos.     | Media-Alta (usa aplicaciones de noticias y transporte). |

**Nota.** Elaboración propia.

## 1.4 Escenarios y tareas a evaluar

Para evaluar el cumplimiento de los flujos críticos de la aplicación, se diseñaron cuatro escenarios contextualizados que representan situaciones cotidianas en el uso de MediClaro, definiendo para cada uno su objetivo funcional y el tiempo máximo esperado para considerarlo exitoso.

**Tabla 2. Escenarios contextuales, tareas evaluadas y criterios de éxito**

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Tarea</strong></th>
<th><strong>Objetivo Funcional</strong></th>
<th><strong>Escenario contextual entregado al usuario</strong></th>
<th><strong>Criterio de exito</strong></th>
</tr>
<tr class="odd">
<th><p><strong>T-01</strong></p>
<p><strong>(Critica)</strong></p></th>
<th>Acceder al recordatorio de la mañana y confirmar la toma programada.</th>
<th>“Es miércoles 9 de diciembre a las 08:00 de la mañana. Abra su vista Mi día, revise qué medicamento le corresponde ahora y confirme que ya lo tomó.”</th>
<th>Abre Ver recordatorio en tarjeta Mañana (Losartán 50mg), confirma toma y verifica avance del progreso (≤ 35 s).</th>
</tr>
<tr class="header">
<th><p><strong>T-02</strong></p>
<p><strong>(Recuperacion)</strong></p></th>
<th>Revertir una confirmación registrada por accidente.</th>
<th>“Acaba de confirmar por error que tomó el Losartán 50mg de la mañana, pero aún no lo ingiere. Devuelva el medicamento a estado pendiente.”</th>
<th>Localiza y acciona la opción de deshacer o revertir estado sin perder orientación (≤ 30 s).</th>
</tr>
<tr class="odd">
<th><p><strong>T-03</strong></p>
<p><strong>(Inventario)</strong></p></th>
<th>Verificar existencias críticas y programar aviso de compra.</th>
<th>“Quiere revisar en la aplicación qué medicamento está por acabarse, para cuántos días alcanza y activar un recordatorio para comprarlo.”</th>
<th>Navega a pestaña Medicinas, identifica alerta amarilla de Losartán (4 comprimidos / 4 días) y pulsa Recordarme comprar (≤ 40 s).</th>
</tr>
<tr class="header">
<th><p><strong>T-04</strong></p>
<p><strong>(Accesibilidad)</strong></p></th>
<th>Adaptar el tamaño de letra y verificar la respuesta sonora.</th>
<th>“Siente que el texto podría verse más grande para leerlo sin lentes y desea asegurarse de que el sonido de confirmación esté activado.”</th>
<th>Ingresa a Ajustes, selecciona tamaño Grande o Muy grande y verifica el interruptor Sonido de confirmación (≤ 45 s).</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

**Nota.** Elaboración propia.

## 1.5 Protocolo de Ejecución de Sesión (Duración: 35 minutos por participante)

1.  **Bienvenida y consentimiento informado (5 min):** Explicación del propósito del estudio, enfatizando que se evalúa el diseño del sistema y nunca las capacidades del participante.

2.  **Entrevista breve de contexto (5 min):** Validación de rutina actual de medicación y familiaridad con pantalla táctil en condiciones de iluminación doméstica estándar.

3.  **Ejecución guiada de escenarios T-01 a T-04 (15 min)**: Entrega de cada escenario por escrito en letra grande, registro cronometrado silencioso y observación de verbalizaciones espontáneas.

4.  **Cuestionario post-test SUS y cierre reflexivo (10 min):** Aplicación asistida de los 10 ítems de la escala SUS y entrevista abierta sobre percepción de confianza y claridad visual.
