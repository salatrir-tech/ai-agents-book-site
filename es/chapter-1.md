---
layout: "article"
lang: "es"
slug: "chapter-1"
title: "Capítulo 1: entender el mundo de los agentes de IA — resumen"
desc: "Resumen del capítulo 1: modelo, asistente, agente y flujo de trabajo, las piezas de las que se compone un agente, el ciclo de planificar, actuar y observar, los cinco niveles de independencia y cuándo basta la automatización simple."
og: "/og-chapter-1.png"
available: [ar, en, es]
permalink: "/es/chapter-1.html"
---

<p class="lead">Una tarea digital se puede hacer en una sola conversación, con un flujo de trabajo automatizado y fijo, o con un agente que elige sus pasos y sus herramientas mientras avanza. La elección correcta parte de la naturaleza de la tarea, no de lo atractiva que suene la palabra "agente".</p>

<figure>
<svg viewBox="0 0 760 144" role="img" aria-label="Cinco niveles de independencia" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="-5" y="28" width="138" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="64" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Sugiere</text>
<text x="64" y="82" text-anchor="middle" fill="#5b6773" font-size="11">sin ejecutar</text>
<rect x="153" y="28" width="138" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="222" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Prepara</text>
<text x="222" y="82" text-anchor="middle" fill="#5b6773" font-size="11">y se revisa</text>
<rect x="311" y="28" width="138" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Acción limitada</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">tras comprobar</text>
<rect x="469" y="28" width="138" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="538" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Elige pasos</text>
<text x="538" y="82" text-anchor="middle" fill="#5b6773" font-size="11">dentro de límites</text>
<rect x="627" y="28" width="138" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="696" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Delegación amplia</text>
<text x="696" y="82" text-anchor="middle" fill="#5b6773" font-size="11">con supervisión</text>
</g></svg>
<figcaption>Dibujado para este sitio: la escalera de cinco niveles de independencia del capítulo 1.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 330" role="img" aria-label="Las piezas de un agente y el ciclo que ejecuta" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="14">
<rect x="30" y="30" width="230" height="70" rx="9" fill="#eef5f9" stroke="#0d3b66"/><text x="145" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700">Modelo</text><text x="145" y="80" text-anchor="middle" fill="#5b6773" font-size="12">lee, sugiere, redacta</text>
<rect x="30" y="115" width="230" height="70" rx="9" fill="#eef5f9" stroke="#0d3b66"/><text x="145" y="143" text-anchor="middle" fill="#0d3b66" font-weight="700">Instrucciones y meta</text><text x="145" y="165" text-anchor="middle" fill="#5b6773" font-size="12">qué cuenta como hecho, cuándo parar</text>
<rect x="30" y="200" width="230" height="70" rx="9" fill="#eef5f9" stroke="#0d3b66"/><text x="145" y="228" text-anchor="middle" fill="#0d3b66" font-weight="700">Herramientas</text><text x="145" y="250" text-anchor="middle" fill="#5b6773" font-size="12">leer o escribir en otro sistema</text>
<rect x="520" y="115" width="210" height="70" rx="9" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/><text x="625" y="143" text-anchor="middle" fill="#0d3b66" font-weight="700">Orquestador</text><text x="625" y="165" text-anchor="middle" fill="#5b6773" font-size="12">ejecuta, para, pide aprobación</text>
<path d="M265 65 L515 140" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#e1)"/>
<path d="M265 150 H515" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#e1)"/>
<path d="M265 235 L515 175" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#e1)"/>
<defs><marker id="e1" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 z" fill="#8aa4b8"/></marker></defs>
<rect x="520" y="230" width="210" height="70" rx="9" fill="#fff" stroke="#0d3b66" stroke-dasharray="4 3"/><text x="625" y="258" text-anchor="middle" fill="#0d3b66" font-weight="700">Contexto y memoria</text><text x="625" y="280" text-anchor="middle" fill="#5b6773" font-size="12">lo que necesita ahora, no todo</text>
<path d="M625 205 V228" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#e1)"/>
<text x="380" y="320" text-anchor="middle" fill="#5b6773" font-size="12">El ciclo: entender la meta, elegir un paso, actuar, leer el resultado, decidir</text>
</g></svg>
<figcaption>Dibujado para este sitio: las piezas de un agente tal como las describe el capítulo 1.</figcaption>
</figure>

## Modelo, asistente, agente y flujo de trabajo

Un modelo de lenguaje es un programa que aprende patrones en el lenguaje y después produce texto según lo que recibe. Es la parte que entiende la petición y genera la respuesta, pero no envía un correo ni cambia un registro en una tienda por su cuenta. Puede sugerir qué hacer; llegar a un servicio externo y llevar la acción a cabo exigen una conexión y un permiso.

Un asistente es una interfaz que permite a una persona interactuar con un modelo, normalmente mediante conversación. Tener una ventana de chat no convierte cada uso en un agente: si pides una descripción de producto y recibes un párrafo que pegas tú mismo, un modelo te ayudó y el sistema no llevó la tarea más lejos.

Un agente es un sistema que usa un modelo para decidir qué hará después dentro de una meta conocida y unos límites conocidos. Puede llamar a herramientas, leer sus resultados y decidir si necesita otro paso. Un flujo de trabajo es una serie de pasos que una persona diseñó de antemano, normalmente lanzados por un evento o una condición. Puede incluir un paso que use un modelo para clasificar o redactar, y los pasos siguientes siguen fijados de antemano.

La distinción práctica es una sola pregunta: ¿quién decide el paso siguiente? Si el diseñador fijó el orden, las transiciones y los resultados esperados, tienes automatización. Si el modelo elige entre acciones disponibles según el estado y los resultados, tienes comportamiento de agente. Muchos sistemas combinan las dos cosas: un flujo fijo recibe la petición, entrega una parte ambigua a un agente y después recupera el control para comprobar el resultado o pedir la aprobación de una persona.

## De qué está hecho un agente

Un agente no es un modelo mágico que trabaja solo. Es un conjunto de piezas, y cada una define un lado de su capacidad y de sus límites.

- <strong>El modelo</strong> lee la entrada, sugiere el paso siguiente y escribe la salida. La aparente inteligencia de una respuesta no debe confundirse con tener un permiso real.
- <strong>Las instrucciones y la meta</strong> describen el resultado que se quiere, el contexto, la forma de la salida y lo que el sistema no debe hacer. "Atiende a los clientes" es una meta vaga. "Lee el mensaje del cliente, decide si pregunta por el estado de un pedido o por un producto, recoge el número de pedido cuando haga falta, produce después un borrador de respuesta y no lo envíes" es una instrucción que se puede probar.
- <strong>Las herramientas</strong> son la vía para llegar a información o acciones fuera del texto: buscar, leer un archivo, consultar existencias, crear un borrador de correo. Una herramienta tiene entradas, salidas y permisos, y su capacidad real es la que el sistema le concedió, no la que sugiere su nombre.
- <strong>El contexto</strong> es lo que el modelo necesita en este momento: la petición, las instrucciones, la información recuperada, los resultados de las herramientas y los mensajes anteriores que importan. El contexto se elige, no se rellena a tope, porque el detalle innecesario hace más difícil ver lo importante.
- <strong>La memoria</strong> es la vía para conservar información de cara al futuro, desde el registro de la conversación hasta preferencias que sobreviven entre sesiones. No toda tarea necesita memoria a largo plazo, y retener de más añade cosas que hay que organizar y proteger.
- <strong>El orquestador</strong> gestiona el intercambio entre el modelo y las herramientas: envía la petición, recibe la herramienta elegida y sus entradas, la ejecuta si está permitida y devuelve el resultado. Puede detener la tarea al llegar a un límite, cuando falla una herramienta o cuando una persona tiene que aprobar algo.

Aquí hay un punto de gestión que importa: no le des a un agente permiso de escritura en todos los sistemas solo porque necesita leer un dato. Si su trabajo es consultar el estado de un pedido, una herramienta de lectura estrecha basta; si tiene que enviar una respuesta, haz del envío un paso aparte que se pueda revisar.

## Cómo planifica un agente, cómo actúa y cómo aprende de lo que ve

Ejecutar un agente se puede describir como un ciclo de cuatro movimientos: entiende la meta y lo que tiene disponible, elige un paso o un plan corto, realiza una acción con una herramienta o produce una respuesta, y después lee el resultado y lo compara con lo que esperaba para decidir si la tarea está terminada o necesita más trabajo.

El ejemplo del envío retrasado lo muestra. El sistema lee el número de pedido, llama a la herramienta de la tienda y después lee el resultado de la transportista. Si el resultado dice que hay que aclarar la dirección, pregunta al cliente por el dato que falta en lugar de inventar un motivo del retraso. Si no hay herramienta de seguimiento disponible o no se puede identificar el pedido, esa observación es una señal para parar o derivar, no una invitación a adivinar.

Planificar no significa escribir una lista larga antes de cada acción. Un agente puede elegir un paso, revisar el resultado y decidir después el siguiente, lo que ayuda cuando la información no se conoce de antemano. Pero cuanto más largo es el ciclo, más margen hay para desviarse, así que recibe un alcance: un número máximo de intentos, acciones permitidas y condiciones claras para terminar. En el diseño de negocio el objetivo no es exponer todo lo que ocurre dentro del modelo, sino hacer comprensibles los pasos: qué información recibió, qué herramienta, qué devolvió la herramienta y qué le hizo continuar o parar. Un registro de acciones se revisa mejor que una respuesta final por sí sola.

El capítulo pone un ejemplo hipotético de una tienda de suministros de café en la que un cliente pregunta si un molinillo concreto sirve para su máquina. El agente puede buscar las especificaciones en el catálogo, pedir el modelo de la máquina si no se mencionó y después comparar. Si falta información, el buen comportamiento es una pregunta concreta; si el catálogo no indica la compatibilidad con claridad, dice que el catálogo no la establece y pasa la pregunta a una persona. Sin descuentos, sin cambios de pedido, sin confirmar compatibilidades por nombres parecidos. La calidad de un agente se ve en saber cuándo avanzar, cuándo preguntar y cuándo parar, no en cuántas herramientas puede llamar.

## Niveles de independencia: una escalera de diseño, no una propiedad

La independencia es una escala, no algo que un sistema tenga o no tenga. El capítulo propone cinco niveles prácticos que describen cuánto decide el sistema, cuánto cuesta si se equivoca y dónde entra una persona.

1. <strong>Sugerir, sin ejecutar:</strong> el agente lee la petición y da una respuesta o una recomendación, y una persona realiza cada acción externa. Encaja en resúmenes y redacción de bajo riesgo.
2. <strong>Preparar y revisar:</strong> reúne los datos y prepara un borrador o rellena un formulario, y una persona revisa antes de que se envíe o se guarde. Encaja en respuestas a clientes y presupuestos.
3. <strong>Ejecución limitada tras una comprobación:</strong> realiza una acción definida bajo una regla comprobable, como etiquetar un mensaje o registrar una solicitud clara, y los casos raros quedan para revisión.
4. <strong>Elegir pasos dentro de unos límites:</strong> el agente decide qué herramienta disponible usar y en qué orden, y el sistema lo detiene cuando se cruza un límite o aparece un efecto importante.
5. <strong>Delegación amplia con supervisión:</strong> asume una cadena más larga de pasos, sigue los resultados y deriva las excepciones, y necesita condiciones de parada, un registro y revisión periódica. No significa autoridad sin límites.

El nivel se elige por las consecuencias de la acción, no por lo que el modelo consiguió hacer en una prueba que salió bien. Preparar un borrador que se puede deshacer es menos arriesgado que enviar un compromiso a un cliente, y leer un registro de existencias importa menos que cambiar una cantidad. El nivel también se mueve con la calidad de los datos y la posibilidad de comprobar: si el sistema puede verificar el resultado de forma automática, se puede permitir un paso limitado; si el éxito depende de una interpretación difusa, es mejor pedir aclaración o pasar la tarea a una persona.

## Tipos de agente en el trabajo comercial

Los tipos se diferencian por el trabajo, no por el nombre de la plataforma, y un mismo producto puede combinar varios.

- <strong>Agente de búsqueda y recuperación:</strong> reúne información de las fuentes disponibles y la resume mostrando en qué se apoyó, y no rellena un hueco de la evidencia con una suposición.
- <strong>Agente de atención al cliente:</strong> clasifica el mensaje, consulta el estado del pedido y prepara una respuesta. Puede enviar casos simples predefinidos y pasar una reclamación compleja a una persona. Crear la respuesta y enviarla son dos permisos distintos.
- <strong>Agente de análisis:</strong> convierte archivos o datos de operación en observaciones y preguntas de seguimiento, y la decisión comercial, como cambiar un precio o retirar un producto, sigue en manos del dueño del negocio.
- <strong>Agente de coordinación:</strong> recibe una meta más amplia, la divide y reparte las partes entre herramientas o subsistemas. Coordinar no exige un equipo de agentes independientes; basta un coordinador con un flujo fijo y un punto de revisión humana.
- <strong>Agente de producción de contenido:</strong> ayuda a preparar la descripción de un producto o el borrador de una campaña a partir de especificaciones aprobadas, y no publica directamente cuando el texto contiene afirmaciones que hay que revisar o un compromiso con una marca.

En el ejemplo de convertir una pregunta en un borrador de atención al cliente, el mensaje dice que el producto llegó incompleto y que el cliente quiere una solución hoy. El agente establece que el mensaje trata de un pedido existente, encuentra o pide el número de pedido, lee el registro del envío y prepara un borrador que dice lo que el sistema sabe y propone el paso siguiente según la política. Si el caso encaja en una regla clara, pone el borrador delante de una persona para que lo apruebe; si el registro se contradice o la política no cubre el caso, lo pasa sin prometer compensación.

## Cuándo basta la automatización simple

Elige automatización simple cuando los pasos se conocen, las entradas están estructuradas y la decisión no necesita interpretaciones variables. Si cada pedido nuevo necesita el mismo mensaje de confirmación con la misma forma, una regla que envía la confirmación cuando llega un pedido se prueba más fácil que un agente que decide cada vez cómo confirmar. La automatización también deja a la vista el punto de fallo: no llegó el evento, falló la conexión o la regla no coincidió.

Elige un agente cuando los casos cambian de una petición a otra y el sistema necesita entender texto o contexto, elegir una herramienta entre varias alternativas o continuar tras un resultado inesperado. Eso no es licencia para una libertad amplia: la ejecución puede seguir en un camino controlado con la elección limitada a unas pocas opciones. A menudo el mejor diseño es una mezcla: reglas explícitas para las partes fijas, un modelo o un agente para la parte que necesita interpretación y aprobación humana para la acción que pesa.

Antes de añadir un agente, describe la tarea en una frase: qué evento la inicia, qué resultado quieres, con qué frecuencia aparecen casos que la regla no cubre, si el resultado se puede comprobar y qué pasa si el sistema se equivoca. Compara en cada caso la calidad del resultado, el coste de funcionamiento y el tiempo de revisión con lo que ocurría antes de automatizar.

El ejemplo del capítulo: una tienda que quiere un aviso cuando las existencias llegan a cinco unidades se resuelve con una alerta automática. Proponer una cantidad de compra a partir de una demanda cambiante, los plazos de los proveedores y la estacionalidad necesita un modelo analítico o un agente que reúna los factores y redacte una recomendación, y la decisión de compra sigue necesitando límites fijados por el dueño: proveedores aprobados, un techo de gasto y quizá una aprobación antes de enviar.

## Preguntas que hacer antes de elegir una solución

- ¿Los pasos de la tarea son fijos o cambian con el significado de la entrada?
- ¿Necesito solo una respuesta, o una lectura o una escritura en un sistema externo?
- ¿Qué herramientas son realmente necesarias y qué permiso mínimo necesita cada una?
- ¿Qué resultado se puede comprobar antes de dar la tarea por terminada?
- ¿Qué casos deben detener la ejecución o pedir más información?
- ¿Qué acciones necesitan aprobación humana antes de tener efecto?

## Resumen del capítulo

El modelo genera una respuesta, el asistente ofrece una interfaz, el agente puede dirigir sus pasos y usar herramientas dentro de unos límites, y el flujo de trabajo ejecuta un orden fijado de antemano. Un agente se compone de un modelo, instrucciones, herramientas, contexto y memoria cuando hace falta, con un mecanismo de orquestación que ejecuta las llamadas y devuelve los resultados. La independencia va por niveles marcados por el efecto de la acción y por hasta dónde se puede comprobar: donde los pasos son claros y las entradas están estructuradas, la automatización es más simple; donde los casos varían y la decisión necesita interpretación, la tarea puede merecer un agente limitado o un diseño que combine las dos cosas.
