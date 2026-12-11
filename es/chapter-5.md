---
layout: "article"
lang: "es"
slug: "chapter-5"
title: "Capítulo 5: elegir herramientas para construir agentes — resumen"
desc: "Resumen del capítulo 5: decidir qué estás construyendo antes de elegir un producto, las tres familias de herramientas (asistentes listos y API de modelos, plataformas de automatización visual, marcos de código) y cómo comparar el coste sin mezclar unidades."
og: "/og-chapter-5.png"
available: [ar, en, es]
permalink: "/es/chapter-5.html"
---

<p class="lead">Antes de elegir un nombre de una lista, decide qué estás construyendo. Un modelo de lenguaje es la parte que entiende la entrada y produce texto o una salida estructurada. Una interfaz de chat permite que una persona hable con él directamente. A un agente se le da una meta y unas herramientas que puede pedir usar, puede decidir qué herramienta necesita y repetir pasos hasta llegar a un resultado o a una condición de parada, y la ejecución real de la herramienta sigue siendo responsabilidad del sistema que conecta el modelo con ella.</p>

<figure>
<svg viewBox="0 0 760 148" role="img" aria-label="Tres familias de herramientas" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Asistentes y API</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">lo más rápido para probar</text>
<rect x="265" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Plataformas visuales</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">conectan servicios existentes</text>
<rect x="515" y="28" width="230" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Marcos de código</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">más control, más mantenimiento</text>
</g></svg>
<figcaption>Dibujado para este sitio: las tres familias que compara el capítulo 5.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 148" role="img" aria-label="Tres unidades que no deben mezclarse al comparar costes" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Lo que cuenta la plataforma</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">ejecuciones o créditos</text>
<rect x="265" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Lo que cuenta el proveedor</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">llamadas al modelo</text>
<rect x="515" y="28" width="230" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">El tiempo de revisión</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">a menudo la partida mayor</text>
</g></svg>
<figcaption>Dibujado para este sitio: las tres unidades que el capítulo 5 separa antes de comparar costes.</figcaption>
</figure>

## Modelo, chat, agente, flujo de trabajo

Un flujo de trabajo es una secuencia de pasos que el sistema ejecuta en un orden o con reglas fijadas de antemano. Puede contener un paso de IA, y ese paso no convierte todo el flujo en un agente. En un pedido hipotético de una tienda, la llegada de un pedido puede disparar su registro, el envío de una confirmación y la creación de una tarea de embalaje; el camino se conoce y no necesita ningún modelo para decidir el paso siguiente. Un agente de atención al cliente, en cambio, puede necesitar leer un mensaje ambiguo, buscar el número de pedido y después elegir la herramienta de consulta adecuada, y esa parte contiene una decisión durante la ejecución.

Las dos cosas se pueden combinar: reglas fijas para el transporte, el registro y las aprobaciones, y un agente en un punto estrecho que necesita interpretar lenguaje o elegir entre alternativas. No empiezas con un equipo de varios agentes solo porque el nombre de la tarea suene grande, porque más agentes añaden coordinación, tiempo, coste y patrones de fallo adicionales. Prueba primero un paso de modelo, después un agente con herramientas limitadas, y pasa a coordinar varios agentes solo cuando las pruebas muestren que la tarea necesita especialidades separadas, límites de permiso distintos o procesamiento en paralelo.

## Tres familias de herramientas

### Asistentes listos y API de modelos

El punto de entrada habitual es una aplicación de chat que se usa sin programar, y una plataforma puede ofrecer también conexiones con servicios o una API que permite a tu propio programa enviar peticiones al modelo y recibir sus resultados. Con una aplicación lista, el producto se elige por tarea y por entorno; con una API, tú pasas a ser responsable de construir la parte que envía las peticiones y gestiona las herramientas y los resultados.

No confundas lo que puede hacer una interfaz de chat con lo que puede hacer una API o una función de agente concreta, porque lo que uno de ellos puede hacer no se traslada solo al otro. El capítulo pone ejemplos de la distinción: los agentes de espacio de trabajo de ChatGPT están disponibles en ciertos planes de empresa y son distintos del chat normal; en Claude la interfaz lista es distinta de la integración programática y algunos conectores pueden ser experimentales; en Gemini las tareas de la aplicación personal (con límites y restricciones en cuentas de trabajo) son distintas de la API, donde la aplicación que aloja el modelo ejecuta las funciones. La pregunta práctica: ¿quiero un asistente para uso personal, una integración que construyo yo o una función disponible para la cuenta de mi organización?

Esta familia encaja para probar una idea rápido, escribir instrucciones y tareas limitadas que no necesitan un flujo complejo entre muchos sistemas. Sus límites aparecen cuando necesitas repetición controlada sobre muchos registros, condiciones precisas, un registro único de operación o control total sobre lo que ocurre después de llamar a una herramienta. Una conversación con el modelo no significa que la acción externa haya ocurrido; comprueba su efecto en el sistema de destino.

### Plataformas de automatización visual

Plataformas como n8n, Make y Zapier permiten construir flujos que conectan aplicaciones como pasos visibles: un punto de inicio (llega un formulario o un mensaje) y después acciones y condiciones (leer un registro, enviar un aviso). Encajan para conectar servicios existentes con rapidez y ver el orden de los pasos en lugar de escribir un programa entero.

Un camino visible no es necesariamente un agente: si cada evento lleva a una serie conocida de pasos, es automatización tradicional aunque un paso resuma con un modelo. Se añade un agente cuando hay una tarea que las reglas fijas no pueden resolver, como interpretar una descripción libre y después elegir una acción de una lista fija, mientras el resto del flujo sigue fijo y el agente no recibe permisos más amplios de los que ese punto necesita.

Cada plataforma cuenta de forma distinta: ejecuciones en n8n, créditos en Make, tareas en Zapier. No compares dos números antes de saber qué cuenta cada uno, y cuenta el número de ejecuciones del flujo, el número de pasos y cualquier consumo aparte del proveedor del modelo, porque el precio de la plataforma por sí solo no revela el coste de ejecutar un agente.

### Marcos de código

Un marco de trabajo es una biblioteca o un entorno de desarrollo en el que una persona programadora define cómo avanza la tarea entre pasos, qué datos se guardan y cuándo se llama al modelo o a una herramienta. No concede necesariamente ninguna autoridad al modelo y no trae todos los servicios externos de serie: tú eliges el proveedor del modelo, montas la conexión y las herramientas, pruebas el código y lo vigilas.

El capítulo pone dos ejemplos. <strong>LangGraph</strong> es un marco de bajo nivel para construir aplicaciones con estado, donde el proceso se representa como un grafo: los nodos ejecutan pasos, las aristas definen transiciones y un estado compartido lleva los datos, con la opción de mezclar pasos de código deterministas con pasos guiados por el modelo y de conservar el estado y hacer pausas para revisión humana. Ayuda cuando necesitas ramas, reintentos o reanudar desde un punto anterior, pero exige conocimientos de programación, configuración del proveedor del modelo, pruebas y mantenimiento. <strong>CrewAI</strong> es un marco de Python centrado en coordinar agentes con roles o tareas especializados, con capacidad para definir el flujo de trabajo, su estado y sus ramas. Elegir entre ellos no es un concurso con un ganador; depende de las habilidades del equipo y de la forma de la tarea.

El capítulo también advierte de detalles prácticos: una biblioteca puede ser gratuita mientras los servicios de alojamiento y monitorización a su alrededor son aparte, una versión autoalojada de una plataforma visual añade responsabilidad de seguridad y de operación, y tener un flujo no significa que cada paso dentro de él sea un agente distinto. Las licencias y los planes cambian, así que léelos en sus páginas oficiales.

## Comparar costes sin mezclar unidades

El enfoque del capítulo es escribir primero las unidades: qué cuenta la plataforma, qué cuenta el proveedor del modelo y qué cuesta tu propio trabajo. Después estima un mes realista, no uno perfecto: cuántas ejecuciones, cuántos pasos cada una, cuántas llamadas al modelo por ejecución y cuánto tiempo de revisión dedica una persona.

Se nombran tres trampas. Comparar el precio de una suscripción con un precio por uso como si fueran lo mismo. Olvidar el tiempo de revisión y corrección, que a menudo es la partida más grande. Y dar por hecho que la opción más barata con poco volumen seguirá siendo la más barata cuando crezca el volumen, o al contrario.

## Resumen del capítulo

Decide qué estás construyendo antes de poner nombre a un producto: un paso de modelo, un flujo de trabajo, un solo agente o un conjunto coordinado. Los asistentes listos y las API son la vía más rápida para probar; las plataformas visuales conectan servicios existentes y hacen visible el orden; los marcos de código dan control sobre el estado, las ramas y las pausas a cambio de programación y mantenimiento. Sea cual sea la familia, mira qué cuenta la plataforma, qué cuenta el proveedor y qué cuesta la persona que revisa la salida, y comprueba los detalles de plan y licencia en las páginas oficiales en lugar de fiarte de un resumen.
