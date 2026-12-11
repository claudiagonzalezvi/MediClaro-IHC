# 5. Evaluación de accesibilidad
Para garantizar que la aplicación MediClaro tenga una utilización adecuada, es importante considerar las limitaciones que estos presentan de acuerdo con su edad. Por esto mismo, al presentar usuarios de entre 65 a 82 años con limitaciones asociadas a la edad, como menor presbicia y disminución en la precisión motora. Se realizó una evaluación de accesibilidad tomando como estándar de referencia las pautas Web Contect Accesisibility Guidelines (WCAG) 2.2 en los niveles de conformidad del AA y AAA (World Wide Web Consortium \[W3C\], 2023).

Siguiendo las directrices de Firth (2024), se aplicaron dos técnicas complementarias, una automatizada y otra de inspección manual móvil sobre las vistas principales del prototipo en Figma, en las funciones de Mi día, Alerta de tomar, Mis medicinas y Ajustes.

**5.1 Técnica de evaluación aplicada**

| **Técnica/Herramienta**                                                                   | **Tipo de evaluación** | **Principio WCAG evaluado**                                                                                     | **Objetivo y Criterio de Verificación**                                                                                                                                                                                                                           |
|-------------------------------------------------------------------------------------------|------------------------|-----------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Selector de color/ Contrast Checker (WCAG)**                                            | Automatizada           | Perceptible (Criterio 1.4.3 Contraste mínimo AA y 1.4.6 Contraste mejorado AAA)                                 | Verificar la relación de contraste entre textos, botones, insignias de estado e íconos frente a sus fondos en pantalla móvil (exigiendo $\geq 4,5:1$ para AA y $\geq 7:1$ para AAA comprometido en los requisitos iniciales).                                     |
| **Inspección manual de compatibilidad con lector de pantalla móvil (TalckBack/VoiceOver** | Manual                 | Perceptible (1.1.1 Contenido no textual, 1.4.1 Uso del color) y Operable (2.5.5 Tamaño del objetivo, 2.4.7 Foco | Auditar en el prototipo móvil que los controles cumplan el área táctil mínima de $56 \times 56px$, que no existan obstrucciones visuales al hacer desplazamiento (*scroll*) y que los íconos y botones posean etiquetas claras para lectores de pantalla móviles. |

**5.2 Resultados y Hallazgos de Accesibilidad Documentados.**

Se documentaron 5 hallazgos producto de la revisión sistemática del prototipado, entregando 3 oportunidades de mejora y 2 fortalezas validadas.

<table style="width:100%;">
<colgroup>
<col style="width: 8%" />
<col style="width: 20%" />
<col style="width: 15%" />
<col style="width: 13%" />
<col style="width: 22%" />
<col style="width: 18%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Id</strong></th>
<th><strong>Pantalla/ Elemento Evaluado</strong></th>
<th><strong>Técnica Utilizada</strong></th>
<th><strong>Principio y Criterio WCAG</strong></th>
<th><strong>Hallazgo documentado con Evidencia</strong></th>
<th><strong>Nivel de cumplimiento/ Severidad</strong></th>
</tr>
<tr class="odd">
<th>ACC-01</th>
<th>Encabezado superior en <em>Mi día</em> (1 de 4 toma…) y contenedor en <em>Ajustes</em> al hacer <em>scroll</em></th>
<th>Manual (Inspección visual de área segura móvil)</th>
<th>Perceptible. (1.4.10 Reflujo / legibilidad sin obstrucción)</th>
<th>Al desplazarse verticalmente en el dispositivo móvil, la barra superior no respeta el área segura (<em>safe area</em>) de la muesca/cámara frontal (Dynamic Island), tapando parcialmente el texto "1 de 4 tomas listas" en <em>Mi día</em> y cubriendo el botón "Normal" en <em>Ajustes</em>.</th>
<th><strong>No cumple AA</strong> (Severidad Alta)</th>
</tr>
<tr class="header">
<th>ACC-02</th>
<th>Enlace - Ver recordatorio - en la tarjeta <em>Mi Día</em></th>
<th>Manual (Inspección dimensional táctil en Figma)</th>
<th><p>Operable</p>
<p>(2.5.5 Tamaño del objetivo / Ley de Fitts)</p></th>
<th>El acceso para abrir la alerta desde la tarjeta principal está implementado como un enlace textual delgado sin contorno ni relleno de botón, incumpliendo el área táctil mínima de <span class="math inline">56 × 56<em>p</em><em>x</em></span> definida para personas mayores con temblor esencial leve.</th>
<th><strong>No cumple criterio interno</strong> (Severidad Alta)</th>
</tr>
<tr class="odd">
<th>ACC-03</th>
<th>Íconos de barra inferior (Mi día, Medicina y Ajustes) e íconos genéricos de Pildora</th>
<th>Manual (Inspección para TalkBack / VoiceOver y cognición)</th>
<th>Perceptible (1.1.1 contenido no textual) y Comprensible (3.2.4 identificación coherente)</th>
<th>Las pestañas Mi día y Ajustes comparten exactamente el mismo ícono circular punteado, generando ambigüedad visual y semántica; además, los íconos decorativos de píldora carecen de descripciones alternativas (alt text) para lectores de pantalla móviles.</th>
<th><strong>Cumple parcialmente AA</strong> (Severidad Media)</th>
</tr>
<tr class="header">
<th>ACC-04</th>
<th>Botones de acción en alerta (Confirmar, Posponer, Recordarme, Comprar) y tarjetas de ajustes</th>
<th>Automatizada (Contrast Checker) + Inspección táctil</th>
<th>Perceptible (1.4.6 contraste A.A.A) y operable (2.5.5 tamaño del objetivo.</th>
<th>Los botones principales utilizan azul marino oscuro (#0B4F8A) con tipografía blanca de alto contraste (<span class="math inline"> &gt; 8 : 1</span>, cumpliendo <strong>WCAG AAA</strong>), altura superior a <span class="math inline">56<em>p</em><em>x</em></span> y separación adecuada entre opciones, facilitando una pulsación segura a una mano.</th>
<th><strong>Cumple AAA</strong> (Fortaleza validada)</th>
</tr>
<tr class="odd">
<th>ACC-05</th>
<th>Módulo de personalización en ajustes (Tamaño de letra, Color principal y sonido de confirmación)</th>
<th>Manual (Inspección de adaptabilidad y redundancia)</th>
<th>Perceptible (1.4.1 Uso del color, 1.4.4 Escalado de texto)</th>
<th>La pantalla ajustes incorpora colores explícitos para ampliar la tipografía, elegir entre paletas de alto contraste y activar retroalimentación sonora.</th>
<th><strong>Cumple AAA</strong> (Fortaleza validada)</th>
</tr>
</thead>
<tbody>
</tbody>
</table>
