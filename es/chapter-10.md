---
layout: "article"
lang: "es"
slug: "chapter-10"
title: "Capítulo 10: medir el rendimiento de un equipo de agentes — resumen"
desc: "Resumen del capítulo 10: la línea base, el set de evaluación, medidas de exactitud, finalización, tiempo, coste y errores, una comparación justa antes de escalar, un cuadro de mando para equipos pequeños y un registro periódico de evaluación."
og: "/og-chapter-10.png"
available: [ar, en, es]
permalink: "/es/chapter-10.html"
---

<p class="lead">"Se siente más rápido" o "me gustó la salida" no basta. Medir aquí es una herramienta para tomar una decisión: mejorar el agente, mantenerlo, estrechar su papel o pararlo.</p>

<figure>
<svg viewBox="0 0 760 144" role="img" aria-label="De la línea base a la decisión" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="10" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="95" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Línea base</text>
<text x="95" y="82" text-anchor="middle" fill="#5b6773" font-size="11">cómo se trabaja hoy</text>
<rect x="200" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="285" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Set de prueba</text>
<text x="285" y="82" text-anchor="middle" fill="#5b6773" font-size="11">casos reales y criterios</text>
<rect x="390" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="475" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Comparación justa</text>
<text x="475" y="82" text-anchor="middle" fill="#5b6773" font-size="11">misma dificultad, mismas condiciones</text>
<rect x="580" y="28" width="170" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="665" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Decisión</text>
<text x="665" y="82" text-anchor="middle" fill="#5b6773" font-size="11">mejorar, ampliar o parar</text>
</g></svg>
<figcaption>Dibujado para este sitio: el camino que une la medición con una decisión en el capítulo 10.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 340" role="img" aria-label="Un cuadro de mando para un equipo pequeño" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="12">
<rect x="30" y="26" width="220" height="120" rx="10" fill="#0d3b66"/>
<text x="140" y="56" text-anchor="middle" fill="#fff" font-weight="700">1. Línea base</text>
<text x="140" y="82" text-anchor="middle" fill="#dbe7f0" font-size="11">qué pasa hoy exactamente</text>
<text x="140" y="102" text-anchor="middle" fill="#dbe7f0" font-size="11">tiempo · tiempo humano · errores · coste</text>
<text x="140" y="126" text-anchor="middle" fill="#dbe7f0" font-size="11">nunca supongas que es "cero"</text>
<rect x="270" y="26" width="220" height="120" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="56" text-anchor="middle" fill="#0d3b66" font-weight="700">2. Set de evaluación</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">casos usuales, difíciles y ambiguos</text>
<text x="380" y="102" text-anchor="middle" fill="#5b6773" font-size="11">criterios antes de ver resultados</text>
<text x="380" y="126" text-anchor="middle" fill="#5b6773" font-size="11">y un set nunca usado para ajustar</text>
<rect x="510" y="26" width="220" height="120" rx="10" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/>
<text x="620" y="56" text-anchor="middle" fill="#0d3b66" font-weight="700">3. Comparación justa</text>
<text x="620" y="82" text-anchor="middle" fill="#5b6773" font-size="11">tareas de dificultad y datos similares</text>
<text x="620" y="102" text-anchor="middle" fill="#5b6773" font-size="11">ajustes fijos durante la ronda</text>
<text x="620" y="126" text-anchor="middle" fill="#5b6773" font-size="11">quien revisa no sabe de dónde viene</text>
<rect x="30" y="164" width="700" height="66" rx="8" fill="#fff" stroke="#e2e8ee"/>
<text x="380" y="190" text-anchor="middle" fill="#0d3b66" font-weight="700">Las medidas se leen juntas, nunca solas</text>
<text x="380" y="214" text-anchor="middle" fill="#5b6773" font-size="11.5">exactitud · finalización · tiempo y mediana · coste por tarea · errores y retrabajo · satisfacción · intervención humana · retorno</text>
<rect x="30" y="248" width="700" height="76" rx="8" fill="#fdf2f2" stroke="#8c1c2b"/>
<text x="380" y="274" text-anchor="middle" fill="#8c1c2b" font-weight="700">De una medida a una decisión</text>
<text x="380" y="296" text-anchor="middle" fill="#8c1c2b" font-size="11.5">localiza el fallo: entrada escasa, criterios vagos, instrucciones, una herramienta, un permiso o un juicio humano</text>
<text x="380" y="314" text-anchor="middle" fill="#8c1c2b" font-size="11.5">después: mejorar · operar con alcance limitado · escalar poco a poco · parar</text>
</g></svg>
<figcaption>Dibujado para este sitio: el camino de la medición tal como lo describe el capítulo 10.</figcaption>
</figure>

## Empieza por el resultado, no por el número de agentes

Un equipo digital no tiene éxito porque contenga muchos agentes ni porque use una plataforma concreta. El éxito se mide por hasta dónde llega a un resultado útil dentro de límites aceptables de calidad, permiso y coste. Así que la medición empieza por una pregunta práctica: ¿qué decisión nos va a ayudar a tomar esta medición? Puede ser: ¿puede el agente preparar un borrador de descripción de producto para revisión? ¿O es mejor dejar las respuestas a reclamaciones en manos de una persona empleada?

Para cada tarea, escribe un resultado que se pueda observar. "Mejorar la atención al cliente" es un propósito general, mientras que "clasificar un mensaje de cliente en el tema correcto, resumirlo y enviarlo a la persona adecuada sin perder un dato esencial" es un resultado que se puede probar. Define también qué cuenta como fallo: enviarlo al departamento equivocado, perder una petición de reembolso o enviar una respuesta no autorizada. Los errores no son iguales; un error de formato en un párrafo no es lo mismo que una acción financiera o una revelación de información privada.

## La línea base: ¿qué pasa hoy?

Una línea base es una descripción documentada de cómo rinde el método actual antes del cambio, sea trabajo manual, automatización normal o un solo asistente. No des por hecho que la línea base es "cero" solo porque aún no se han usado agentes; el trabajo manual puede ser muy bueno, y tiene un coste, un tiempo y unos riesgos que hay que contar.

Elige un periodo o una muestra que represente el trabajo normal y anota para cada tarea: el tamaño del trabajo, el tiempo desde el inicio hasta la entrega, el tiempo que pasó de verdad una persona, el resultado aceptado, los errores, el retrabajo y el coste directo. Mantén el tiempo de espera aparte del tiempo de trabajo activo cuando el retraso viene de esperar una aprobación o unos datos, y deja escrito el contexto de la muestra: tipo de tarea, canal por el que llegó, nivel de complejidad y condiciones poco habituales.

No compares un día tranquilo después del lanzamiento con una semana cargada anterior. Compara tareas parecidas, o sepáralas en categorías como pregunta común, petición que exige investigación y reclamación sensible. Cuando cambian el volumen de solicitudes, la experiencia de la persona empleada o las instrucciones de la tarea, anótalo, para que el efecto de un cambio no se atribuya por error al agente. La línea base puede ser un sistema de referencia sencillo: si el agente maneja facturas, compáralo con la persona o con las reglas automáticas que ya existen, no con un sistema imaginario que nunca falla.

## El set de evaluación: una muestra de prueba a la que vuelves

Un set de evaluación es un grupo de casos y entradas que se usan para probar el rendimiento contra criterios definidos: mensajes anteriores con los datos personales quitados, peticiones sintéticas escritas por el equipo o casos que revisa una persona experta en la materia. Cada caso lleva una descripción de lo que pasó, qué resultado es aceptable y qué errores importan. No llenes el set con ejemplos fáciles; incluye lo usual, lo difícil, lo ambiguo y las excepciones que aparecen en el trabajo real.

Empieza con registros que se puedan usar legítimamente, quitando o alterando lo que identifique a personas cuando haga falta, y añade casos diseñados para probar puntos débiles concretos: un mensaje incompleto, instrucciones contradictorias, una pregunta fuera del alcance del agente. Una persona que conoce el trabajo revisa las respuestas de referencia, y las sugerencias del modelo no se tratan como verdad de referencia solo porque estén escritas con seguridad. Mantén un set fijo para comparar y añade casos nuevos que vengan de la operación después de revisarlos.

Escribe los criterios de éxito antes de ver los resultados de la versión nueva: "el agente debe identificar el departamento correcto, conservar la fecha y el número de pedido y no enviar una respuesta final cuando la política no esté clara". Eso limita el movimiento de las reglas de evaluación para justificar un resultado deseado. Una tarea puede necesitar más de un criterio: clasificación correcta, campos completos, cumplimiento de la política y un resumen claro. Evaluar no significa que cada respuesta tenga una sola forma; al resumir, varias versiones pueden ser correctas, así que define los rasgos esenciales que deben sobrevivir y valora después su exactitud y su completitud, combinando una lista humana con una medida automática.

## Las medidas que explican el rendimiento

- <strong>Exactitud:</strong> la proporción de resultados correctos según una definición declarada, mostrando por separado la tasa de cada tipo de error cuando algunos son más graves que otros, porque una media global puede esconder que el sistema es excelente en preguntas comunes y flojo en peticiones sensibles.
- <strong>Tasa de finalización:</strong> tareas terminadas con el estándar de calidad divididas entre tareas empezadas, con una nota sobre si terminar significa producir un borrador o acabar después de la revisión humana. Un texto parcial o fuera de alcance no cuenta como finalización.
- <strong>Tiempo hasta terminar:</strong> desde un inicio definido hasta un final definido, anotando tiempo total, tiempo humano activo y tiempo de espera. Muestra la mediana junto a la media, porque unos pocos casos largos pueden distorsionar la media.
- <strong>Coste por tarea:</strong> cuotas de plataforma, de uso y de servicios relacionados, más el coste del tiempo de revisión, del retrabajo y del mantenimiento atado a la tarea. Muestra los costes de puesta en marcha aparte del coste recurrente, para que el coste de construir no se confunda con el de operar.
- <strong>Tasa de error:</strong> tareas con un error definido divididas entre tareas evaluadas, anotando el tipo de error, su gravedad y dónde ocurrió, con una escala simple: baja, media, alta. Los incidentes importantes deberían poder rastrearse hasta el caso, la versión y los ajustes que los produjeron.
- <strong>Tasa de retrabajo:</strong> la proporción de tareas que necesitaron corrección o repetición, con el motivo (falta información, error de hecho, redacción inaceptable, fallo de integración, el usuario cambió la petición) y el tiempo extra que causó.
- <strong>Satisfacción del cliente:</strong> medida con una pregunta adecuada después del servicio, con una revisión posterior de reclamaciones o con una medida operativa de relación clara, no por el tono de la respuesta del agente. Anota cuántas personas respondieron, porque quienes responden pueden no representar a todos los clientes.
- <strong>Tasa de intervención humana:</strong> definida con precisión: una revisión rápida, una corrección sustancial, una decisión que no es del agente o el rescate de una tarea fallida. Una tasa baja no es un objetivo en sí mismo; cuando la intervención evita un error de alto impacto es una parte deliberada del diseño.
- <strong>Productividad:</strong> el volumen de trabajo aceptado en un periodo o por hora de trabajo, no el recuento bruto de salidas, indicando si la cifra incluye tiempo de puesta en marcha y de mantenimiento. Léela junto a la exactitud, los errores y la satisfacción, porque la productividad puede subir mientras la calidad baja.
- <strong>Retorno de la inversión:</strong> el valor de los beneficios comparado con los costes en un periodo, en la forma simple (beneficio − coste) ÷ coste. Explica cómo se atribuyó el beneficio al sistema: horas realmente ahorradas o pérdidas evitadas que se puedan demostrar. No confundas el tiempo liberado en teoría con ingresos realmente ganados; cuando el valor en dinero no se puede estimar con confianza, muestra las diferencias de tiempo y de calidad por separado en lugar de un ratio falso.

## Una comparación justa antes de escalar

Cuando compares un método humano con otro ejecutado por un agente, haz que las tareas sean parecidas en dificultad, información disponible y plazo. Usa los mismos casos cuando sea posible, o repártelos al azar en dos grupos equilibrados. No reutilices el mismo ejemplo sin cambios si el sistema se ajustó con él; mantén un set de prueba que nunca se usó para ajustar, para medir generalización y no memorización.

Compara las salidas de los dos métodos contra un mismo estándar y, a ser posible, evita que quien evalúa sepa qué resultado vino del agente, porque eso reduce el efecto de la expectativa. Cuando se pueda, pide a una segunda persona que evalúe una muestra y anota dónde discrepan, para que las definiciones se afinen. La evaluación automática es útil para clasificar de forma repetida, pero necesita calibrarse contra muestras revisadas por una persona, porque los juicios del modelo pueden verse afectados por el orden o la longitud de las respuestas.

Mantén fija la versión de las instrucciones, del modelo, de las herramientas y de los ajustes durante toda la ronda de prueba, y anota cualquier cambio en la base de conocimiento, en un permiso de conexión o en la versión de la plataforma. Los sistemas generativos pueden dar resultados distintos para la misma entrada, así que repite las pruebas en los casos importantes o anota la variación, en lugar de escoger la mejor salida. Desglosa el resultado por categoría de trabajo, canal y nivel de riesgo, respeta la privacidad de los datos y no escondas una categoría pequeña y débil metiéndola en una media grande.

## Un cuadro de mando para un equipo pequeño

Mantén el cuadro de mando en una página, con cada medida definida, el periodo y la fuente indicados, y no lo llenes con cifras que no llevan a ninguna decisión. El capítulo presenta una plantilla en la que cada medida tiene: su cálculo o definición, la línea base, el valor actual del equipo, el objetivo local y una señal que pide revisión. Ejemplos de señales: una caída en una categoría de alto riesgo, muchas tareas que se paran o se completan solo en apariencia, un ahorro aparente acompañado de una carga humana mayor, un error consecuente que se repite, una intervención sustancial escondida por una media baja, salidas brutas que suben mientras la calidad baja, o un beneficio no ganado y un coste contado de menos.

Las cifras de las celdas vienen de tu propia medición, y un objetivo local se fija después de entender la línea base, el nivel de riesgo y lo que el equipo puede soportar. No importes el objetivo de otra empresa a tu contexto sin comprobarlo. Una regla de parada puede ser descriptiva: "nada de envío automático mientras no se confirme la exactitud de precios y reembolsos", en lugar de un umbral numérico que los datos no sostienen.

## El registro periódico de evaluación

Guarda un registro corto de cada ronda: la fecha de medición, el nombre de la tarea, una descripción de la línea base, la fuente de la muestra y cómo se eligió, el número y las categorías de casos, los criterios de aceptación, la versión de instrucciones y herramientas, los resultados de cada medida, ejemplos representativos de error, el tiempo de revisión humana, condiciones de operación poco habituales y, por último, la decisión, el dueño y la fecha de la siguiente revisión. Este registro es lo que permite entender por qué cambió un resultado en lugar de adivinar.

Ejemplo de tienda: antes de la prueba, el equipo anota una muestra de mensajes corrientes, marca a mano el departamento correcto y los campos que no se pueden perder, y mide el tiempo activo, el tiempo total, los errores y el recuento de retrabajo. Después el agente maneja otro conjunto parecido sin enviar ningún mensaje a un cliente, y una persona empleada revisa la clasificación y el resumen. Si el tiempo de clasificación baja pero aparecen casos en los que el agente confundió una petición de cancelación con una pregunta de estado, declarar la prueba un éxito porque fue más rápido no basta: quien dirige revisa el tipo de error y su efecto, mejora la regla de clasificación y vuelve a probar con los mismos casos y con un set nuevo. Si la categoría objetivo mejora sin que bajen las demás medidas, se puede pasar a una operación limitada con seguimiento continuo; si el error consecuente se repite, la decisión humana se queda en el punto de enrutado.

## De una medida a una decisión

Cuando un resultado es flojo, localiza el fallo antes de cambiarlo todo: entrada escasa, criterios vagos, las instrucciones del agente, una herramienta que no devuelve los datos, permiso insuficiente o un caso que necesita criterio humano. Ata cada cambio al tipo de error al que apunta y vuelve a probar con un set fijo más casos nuevos, para saber si la mejora es real o solo una mejora en ejemplos conocidos.

Revisa el cuadro de mando con un ritmo que encaje con el volumen y el riesgo del trabajo: una tarea de poco volumen puede revisarse cada semana o cada mes, mientras que una acción que afecta al dinero o a los datos de clientes necesita una revisión más cercana y señales de parada claras. Revisa también las propias medidas: una medida de velocidad puede volverse inútil cuando lo que preocupa es la calidad, y una tasa de exactitud puede no bastar cuando los errores raros tienen efectos grandes.

Da a cada medida un dueño y una responsabilidad clara: ¿quién confirma que la muestra es sólida? ¿Quién clasifica un error? ¿Quién aprueba subir el agente a un nivel de permiso mayor? ¿Quién lo para cuando un fallo se repite? El objetivo es entender y mejorar el proceso respetando la privacidad de empleados y clientes, no una vigilancia estéril de personas.

La medición apoya el criterio, no lo sustituye: la decisión de escalar combina lo bien que encajan los resultados, los límites del riesgo, el coste completo y la satisfacción de los usuarios. Si el rendimiento es bueno en un alcance estrecho, amplíalo poco a poco con la evaluación en marcha; si el resultado es inestable o no cubre los casos importantes, mantén la operación limitada; si el riesgo o el coste superan el valor esperado, para el experimento o rediseña la tarea.

## Resumen del capítulo

La medición empieza con una línea base que describe el trabajo actual, después un set de evaluación que representa casos reales y unos criterios de éxito escritos antes de la prueba. Exactitud, finalización, velocidad, coste, satisfacción, errores, retrabajo, intervención humana, productividad y retorno se leen juntos, el resultado no se reduce a un solo número y no se comparan muestras distintas ni ajustes que cambian como si la comparación fuera justa. Todo queda registrado, y cada ronda se convierte en una decisión concreta: mejorar, operar con alcance limitado, escalar poco a poco o parar.
