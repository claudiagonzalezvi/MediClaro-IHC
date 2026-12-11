# 2. Evaluación Heurística (10 Heurísticas de Nielsen)
Tres integrantes del equipo actuaron como evaluadores independientes inspeccionando todas las pantallas reales del prototipo MediClaro en Figma (Mi día, flujo de Recordatorio, Medicinas y Ajustes) frente a las diez heurísticas de usabilidad propuestas por Nielsen (1994). Tras consolidar las inspecciones individuales, se clasificó cada hallazgo utilizando la Escala de Severidad de Nielsen, 0 (No es un problema), 1 (Problema cosmético), 2 (Problema menor), 3 (Problema mayor de alta prioridad) y 4 (Catástrofe de usabilidad que impide completar la tarea).

**Tabla 3. Consolidado de hallazgos de la evaluación heurística según los principios de Nielsen (1994)**

<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 21%" />
<col style="width: 17%" />
<col style="width: 29%" />
<col style="width: 22%" />
</colgroup>
<thead>
<tr class="header">
<th></th>
<th><strong>Heurística evaluada</strong></th>
<th><strong>Pantalla/ Vista</strong></th>
<th><strong>Hallazgo detectado y evidencia analitica</strong></th>
<th><strong>Severidad y recomendación</strong></th>
</tr>
<tr class="odd">
<th><strong>EH-01</strong></th>
<th>H1. Visibilidad del estado del sistema</th>
<th>Vista Mi día (Encabezado)</th>
<th>El encabezado muestra “1 de 4 tomas listas (25%)” con barra verde, pero debajo las cuatro tarjetas (Mañana 8:00, Mediodía 12:30, Tarde 18:00 y Noche 21:30) muestran simultáneamente la etiqueta amarilla “Pendiente”, generando contradicción visual entre el contador global y el estado individual.</th>
<th><p>Severidad: 3 (Mayor)</p>
<p>Sincronizar estado de tarjetas con barra de progreso y destacar solo la toma activa actual.</p></th>
</tr>
<tr class="header">
<th><strong>EH-02</strong></th>
<th>H2. Relación entre el sistema y el mundo real</th>
<th>Vista Medicinas</th>
<th>Excelente correspondencia con el lenguaje cotidiano: traduce las unidades físicas a días reales de autonomía (“Solo quedan 4 comprimidos de Losartán. Alcanzan para 4 días”) bajo la etiqueta clara “Queda poco”.</th>
<th><p>Severidad: 0 (Sin problema)</p>
<p>Mantener redacción clara y traducción a días restantes.</p></th>
</tr>
<tr class="odd">
<th><strong>EH-03</strong></th>
<th>H3. Control y libertad del usuario</th>
<th>Vista Mi día y Recordatorio</th>
<th>Aunque el sistema despliega una notificación flotante temporal en la zona inferior (Toma registrada — Deshacer) inmediatamente después de confirmar la ingesta, una vez que dicho aviso desaparece, la tarjeta verde oculta el enlace de acción y no ofrece un mecanismo permanente para revertir o corregir una confirmación accidental si el adulto mayor reacciona con lentitud.</th>
<th><p>Severidad: 4 (Catástrofe)</p>
<p>Complementar el aviso temporal inferior (“Toma registrada — Deshacer”) incorporando un control persistente “Corregir / Marcar pendiente” dentro de las tarjetas completadas</p></th>
</tr>
<tr class="header">
<th><strong>EH-04</strong></th>
<th>H4. Consistencia y estándares</th>
<th>Vista Mi día (Tarjetas)</th>
<th>La primera tarjeta (Mañana · Losartán 50mg) incluye el enlace de acción “Ver recordatorio" en su zona inferior, mientras que las tarjetas de Mediodía, Tarde y Noche omiten dicho control inferior, generando inconsistencia sobre si son pulsables.</th>
<th><p>Severidad: 3 (Mayor)</p>
<p>Estandarizar la estructura interactiva y la posibilidad de acción en todas las tarjetas diarias.</p></th>
</tr>
<tr class="odd">
<th><strong>EH-05</strong></th>
<th>H5. Prevención de errores</th>
<th>Vista Medicinas (Alerta compra)</th>
<th>Al pulsar el botón azul “Recordarme comprar” en la tarjeta amarilla de Compra recomendada, el sistema activa el aviso inmediatamente sin permitir elegir día/hora ni confirmar si ya fue adquirido en farmacia.</th>
<th><p>Severidad: 2 (Menor)</p>
<p>Mostrar confirmación de hora programada y opción “Ya lo compré (Reponer stock)”.</p></th>
</tr>
<tr class="header">
<th><strong>EH-06</strong></th>
<th>H6. Reconocer antes que recordar</th>
<th>Vista Mi día (Iconografía)</th>
<th>Todas las tarjetas utilizan el mismo icono genérico de cápsula inclinada en celeste para distintos formatos farmacéuticos (Losartán 50mg · 1 comprimido vs. Vitamina D · 1 cápsula), desaprovechando la diferenciación visual por forma o color real de la pastilla.</th>
<th><p>Severidad: 2 (Menor)</p>
<p>Diferenciar iconos por forma física (comprimido redondo, ovalado, cápsula) e instrucción de comida.</p></th>
</tr>
<tr class="odd">
<th><strong>EH-07</strong></th>
<th>H7. Flexibilidad y eficiencia de uso</th>
<th>Vista Medicinas</th>
<th>La vista permite revisar existencias y activar recordatorios de compra, pero carece de un botón visible “+ Agregar medicina” o “Actualizar cantidad” cuando el paciente compra una caja nueva de 30 comprimidos.</th>
<th><p>Severidad: 3 (Mayor)</p>
<p>Añadir acción explícita para agregar fármacos y reponer existencias compradas.</p></th>
</tr>
<tr class="header">
<th><strong>EH-08</strong></th>
<th>H8. Diseño estético y minimalista</th>
<th>Vista Ajustes</th>
<th>Presenta agrupación limpia en tarjetas blancas con bordes suaves (Tamaño de letra, Color principal, Avisos y respuesta) y mensaje tranquilizador inferior (“Diseñado para facilitar la lectura”), sin sobrecarga visual.</th>
<th><p>Severidad: 0 (Sin problema)</p>
<p>Conservar estructura de tarjetas y espaciado generoso.</p></th>
</tr>
<tr class="odd">
<th><strong>EH-09</strong></th>
<th>H9. Ayudar a reconocer y recuperarse de errores</th>
<th>Vista Ajustes (Color y Letra)</th>
<th>Aunque al seleccionar “Muy grande” el texto de la pantalla de Ajustes crece de inmediato, el aumento empuja las siguientes opciones hacia abajo (ocultando la tarjeta de “Color principal”) y no permite ver cómo quedará una tarjeta de medicamento real de “Mi día” sin cambiar de pestaña. Además, no existe un botón único para restablecer todas las preferencias visuales y sonoras por defecto si el adulto mayor modifica varios ajustes por error.</th>
<th>Severidad: 2 (Menor)<br />
Incorporar una mini tarjeta de ejemplo de medicamento dentro de “Tamaño de letra” y añadir un botón “Restablecer valores por defecto” al final de Ajustes.</th>
</tr>
<tr class="header">
<th><strong>EH-10</strong></th>
<th>H10. Ayuda y documentación</th>
<th>Navegación Global (3 pestañas)</th>
<th>La barra inferior cuenta con tres pestañas claras (Mi día, Medicinas, Ajustes), pero no ofrece una guía rápida de ayuda ni botón de contacto directo con un familiar o cuidador ante dudas sobre una dosis.</th>
<th><p>Severidad: 2 (Menor)</p>
<p>Incorporar tarjeta de Ayuda y contacto familiar al final de Ajustes.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

**Nota.** Elaboración propia a partir de los principios de Nielsen (1994).
