---
layout: "article"
lang: "es"
slug: "chapter-6"
title: "Capítulo 6: conectar agentes con herramientas y aplicaciones — resumen"
desc: "Resumen del capítulo 6: API, webhook, OAuth y MCP, dónde conectar las herramientas de trabajo, cómo pasar el contexto entre agentes, permisos, fallos y registros."
og: "/og-chapter-6.png"
available: [ar, en, es]
permalink: "/es/chapter-6.html"
---

<p class="lead">¿Cómo pasa la tarea de un agente de la conversación al correo, a una hoja de cálculo o al sistema de clientes, y cómo vuelve el resultado a la persona correcta? Conectarse a las aplicaciones hace posibles las acciones, pero una conexión por sí sola no decide qué hay que hacer.</p>

<figure>
<svg viewBox="0 0 760 144" role="img" aria-label="Las cuatro piezas de cualquier conexión agente-sistema" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="10" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="95" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">API</text>
<text x="95" y="82" text-anchor="middle" fill="#5b6773" font-size="11">lee y escribe</text>
<rect x="200" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="285" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Webhook</text>
<text x="285" y="82" text-anchor="middle" fill="#5b6773" font-size="11">un aviso de evento</text>
<rect x="390" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="475" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">OAuth</text>
<text x="475" y="82" text-anchor="middle" fill="#5b6773" font-size="11">delegación limitada</text>
<rect x="580" y="28" width="170" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="665" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">MCP</text>
<text x="665" y="82" text-anchor="middle" fill="#5b6773" font-size="11">estándar de herramientas</text>
</g></svg>
<figcaption>Dibujado para este sitio: las cuatro piezas que el capítulo 6 separa antes de conectar un sistema.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 320" role="img" aria-label="El camino de conectar un agente con el sistema de una tienda" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="12.5">
<rect x="24" y="30" width="140" height="58" rx="8" fill="#0d3b66"/><text x="94" y="55" text-anchor="middle" fill="#fff" font-weight="700">Evento</text><text x="94" y="74" text-anchor="middle" fill="#dbe7f0" font-size="11.5">webhook o sondeo</text>
<rect x="184" y="30" width="130" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="249" y="55" text-anchor="middle" fill="#0d3b66" font-weight="700">Verificar</text><text x="249" y="74" text-anchor="middle" fill="#5b6773" font-size="11.5">firma, sin duplicados</text>
<rect x="334" y="30" width="130" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="399" y="55" text-anchor="middle" fill="#0d3b66" font-weight="700">Leer</text><text x="399" y="74" text-anchor="middle" fill="#5b6773" font-size="11.5">API, solo lectura</text>
<rect x="484" y="30" width="130" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="549" y="55" text-anchor="middle" fill="#0d3b66" font-weight="700">Entrega</text><text x="549" y="74" text-anchor="middle" fill="#5b6773" font-size="11.5">datos y su fuente</text>
<rect x="634" y="30" width="100" height="58" rx="8" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/><text x="684" y="55" text-anchor="middle" fill="#0d3b66" font-weight="700">Borrador</text><text x="684" y="74" text-anchor="middle" fill="#5b6773" font-size="11.5">sin enviar</text>
<path d="M168 59H180" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a6)"/><path d="M318 59H330" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a6)"/><path d="M468 59H480" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a6)"/><path d="M618 59H630" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a6)"/>
<defs><marker id="a6" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 z" fill="#8aa4b8"/></marker></defs>
<rect x="394" y="130" width="340" height="52" rx="8" fill="#fdf2f2" stroke="#8c1c2b"/><text x="564" y="152" text-anchor="middle" fill="#8c1c2b" font-weight="700">¿Sin número de pedido?</text><text x="564" y="170" text-anchor="middle" fill="#8c1c2b" font-size="11.5">una pregunta concreta al cliente y una cola de revisión</text>
<rect x="394" y="196" width="340" height="52" rx="8" fill="#fdf2f2" stroke="#8c1c2b"/><text x="564" y="218" text-anchor="middle" fill="#8c1c2b" font-weight="700">¿Sistema ilegible?</text><text x="564" y="236" text-anchor="middle" fill="#8c1c2b" font-size="11.5">"no se pudo verificar", nunca una suposición</text>
<rect x="26" y="130" width="340" height="52" rx="8" fill="#fff" stroke="#0d3b66" stroke-dasharray="4 3"/><text x="196" y="152" text-anchor="middle" fill="#0d3b66" font-weight="700">Revisión humana antes de enviar</text><text x="196" y="170" text-anchor="middle" fill="#5b6773" font-size="11.5">la persona aprueba la respuesta o el reembolso</text>
<rect x="26" y="196" width="340" height="52" rx="8" fill="#fff" stroke="#e2e8ee"/><text x="196" y="218" text-anchor="middle" fill="#0d3b66" font-weight="700">Registro de la tarea</text><text x="196" y="236" text-anchor="middle" fill="#5b6773" font-size="11.5">identificador, hora, fuente, resultado</text>
<text x="380" y="286" text-anchor="middle" fill="#5b6773" font-size="12">El webhook avisa de un evento; la API lee o escribe; OAuth fija el acceso; MCP estandariza las herramientas</text>
<text x="380" y="306" text-anchor="middle" fill="#5b6773" font-size="12">Ninguno sustituye a la aprobación, los permisos y el tratamiento de fallos</text>
</g></svg>
<figcaption>Dibujado para este sitio: el camino de conexión tal como lo describe el capítulo 6.</figcaption>
</figure>

## Qué es una API

Una interfaz de programación de aplicaciones (API) es una forma descrita de que un programa pida a otro un servicio o unos datos: listar los pedidos, añadir una nota a la ficha de un cliente, crear un borrador de mensaje. El programa llega normalmente al servidor mediante una petición y una respuesta HTTP: la petición nombra la operación y el destino y puede llevar datos, y la respuesta trae el resultado y un código de estado.

Tener una conexión con el correo no significa que un agente tenga disponibles todas las acciones; la conexión puede permitir solo algunas y estar limitada a una cuenta o a una carpeta. La API es el canal y sus reglas. La decisión sobre qué operación usar depende del diseño del flujo o del agente, de las instrucciones y de los permisos. Una API no tiene entendimiento ni meta propia; incluso cuando un modelo de lenguaje lee sus respuestas para elegir un paso, la capacidad de decidir viene del diseño global, no de la API.

Antes de elegir una conexión, escribe respuestas prácticas a cuatro preguntas: ¿qué evento inicia la tarea? ¿Qué datos hacen falta? ¿Qué cambio está permitido? ¿Y qué prueba demuestra que el paso salió bien? Por ejemplo: llega un mensaje sobre un pedido devuelto (el evento), el número de pedido y el motivo de la devolución son los datos, crear una incidencia interna es el cambio y la aparición del número de incidencia con su estado es la prueba.

## El webhook: un aviso cuando ocurre algo

Un webhook es un mensaje que un servicio envía automáticamente a una dirección receptora cuando ocurre un evento concreto. Con una API tradicional, otro programa pregunta "¿hay un pedido nuevo?" cada cierto tiempo; un webhook dice "hay un pedido nuevo ahora". Eso reduce las consultas repetidas, pero no significa que el aviso esté completo ni que quien lo recibe deba fiarse de él sin comprobar nada.

Cuando configuras uno eliges los eventos que quieres, la dirección que recibe y la acción siguiente. El sistema receptor comprueba que el aviso viene de quien se espera y que su contenido no cambió por el camino, como en el patrón de firma compartida que documentan servicios como GitHub. Un servicio puede reenviar un aviso cuando no recibe una respuesta adecuada, así que el receptor se diseña para sobrevivir a que el mismo evento llegue dos veces: comprueba el identificador del evento o del pedido antes de crear un registro duplicado.

Un webhook solo a menudo no basta: puede traer únicamente el número de pedido y el tipo de evento, así que el sistema usa el número para pedir los detalles por la API. Ayuda separar "llegó un aviso" de "el procesamiento terminó": registra la llegada, verifícala y después pide los datos y continúa. Si no se puede llegar al servicio de la tienda, reintenta según una política definida o deja la tarea en una cola para revisión en lugar de perderla en silencio.

## OAuth: delegar sin compartir la contraseña

OAuth 2.0 es un marco de delegación que permite a una aplicación obtener acceso limitado a un servicio en nombre de la persona titular de la cuenta y con su consentimiento. En vez de dar a una herramienta la contraseña del correo o de la tienda, la persona acepta un conjunto definido de permisos y la aplicación recibe un token de acceso que usa al pedir recursos protegidos. El alcance describe el permiso, como leer mensajes o editar filas de una hoja.

Si un flujo necesita leer mensajes y añadir una etiqueta, no necesita permiso para enviar ni para borrar. Pide solo los permisos que necesitas, y cuando un paso posterior necesite uno nuevo, conviértelo en un punto de consentimiento aparte en lugar de concederlo desde el principio. Un token de acceso no es una contraseña de repuesto que se pasa por las conversaciones: guárdalo en un almacén de secretos o en un ajuste de conexión segura, y no lo pongas nunca en instrucciones, registros o archivos del proyecto. Tener OAuth no hace segura a una aplicación por sí solo: sigues necesitando saber quién recibe los datos, revisar los permisos que se muestran y limitar las cuentas y los recursos a los que puede llegar.

## MCP: una forma estándar de ofrecer contexto y herramientas

El Model Context Protocol (MCP) es un estándar abierto para organizar la conexión entre aplicaciones de IA y fuentes de datos y herramientas. En lugar de construir un enfoque distinto desde cero para cada aplicación, el protocolo define roles y mensajes con una forma común: el anfitrión (la aplicación de IA que inicia la conexión), el cliente (el componente de conexión dentro del anfitrión) y el servidor (el servicio que ofrece capacidades o contexto, y que puede exponer recursos, instrucciones ya preparadas o herramientas que el sistema ejecuta cuando se le piden).

El protocolo no concede permiso automático a cada aplicación: estandariza cómo se ofrecen las capacidades y cómo se intercambian los mensajes, mientras que la identidad de la persona, el consentimiento, los permisos y la decisión de ejecutar una herramienta siguen siendo cuestiones de diseño y de operación. La especificación insiste en el consentimiento de la persona, el control sobre los datos y las operaciones, y la prudencia con las herramientas que realizan acciones con efectos. Así que no instales un servidor o un conector solo porque "soporta MCP"; mira qué puede leer o cambiar, de dónde viene, qué cuenta va a usar y si se puede aislar o restringir. Si la conexión es con un servidor local que ejecuta un programa en tu máquina, trátala con la misma seriedad que ejecutar una aplicación de confianza.

## Dónde conectar las herramientas de trabajo

- <strong>Correo:</strong> puedes vigilar una carpeta o etiqueta elegida, extraer información y después crear un borrador o añadir una etiqueta, manteniendo la lectura separada del envío, porque enviar es una acción externa que puede llegar a un cliente. No le entregues todo el buzón a cada agente cuando solo hacen falta los mensajes de pedidos.
- <strong>Hojas de cálculo:</strong> van bien para listas de trabajo y seguimiento de estado, con columnas claras (número de pedido, hora de llegada, estado, responsable, enlace a la fuente). Usa un identificador estable para cada registro en lugar de fiarte del orden de las filas, y bloquea la sobrescritura de los datos originales cuando el trabajo sea sugerir, con un campo que muestre de dónde viene cada dato y cuándo se actualizó.
- <strong>Archivos:</strong> asigna una carpeta o un conjunto de archivos en vez de abrir todo el almacenamiento, y mantén los archivos de conocimiento aprobados aparte de los archivos entrantes no fiables, porque el texto dentro de un archivo puede contener instrucciones engañosas; trata el contenido de un documento como algo que analizar, no como una orden que cambie los permisos del agente. Los documentos nuevos van a una carpeta de revisión antes de pasar a las oficiales.
- <strong>Sistema de clientes (CRM):</strong> conéctalo para registrar el resumen de una llamada o añadir un seguimiento, recordando que un cliente puede aparecer en más de un registro, que las actualizaciones deben usar el identificador del cliente y no un nombre parecido, y que "actualización sugerida" y "actualización aprobada" son estados distintos.
- <strong>Tienda online:</strong> puedes recibir el aviso de un pedido, leer sus detalles y añadir una nota interna, manteniendo la información operativa aparte de los datos de pago sensibles y la lectura aparte de acciones como cancelar, reembolsar o cambiar un precio, porque esas necesitan límites y aprobaciones y no están disponibles por defecto para un agente que resume mensajes.
- <strong>Bases de datos:</strong> quien empieza está mejor con un conector listo o una capa de servicio que ofrezca operaciones concretas que con una conexión administrativa directa. Mantén las consultas específicas, usa una cuenta que solo tenga las tablas u operaciones necesarias, prueba los cambios sobre una copia con un plan de recuperación y no pongas nunca contraseñas ni claves de conexión en el texto de las instrucciones.

## Contexto y traspaso de información entre agentes

El contexto es la información que un agente necesita para la tarea actual, no la base de datos entera. Pasa la cantidad más pequeña que baste, con una forma clara y constante: en lugar de una conversación larga sobre un cliente, un resumen con el número de cliente, el motivo del contacto, los datos confirmados y lo que queda por comprobar.

Cuando una tarea pasa de un agente a otro, "continúa desde aquí" no basta por sí solo. Arma un paquete de traspaso corto que contenga el identificador de la tarea, la meta, los datos relevantes, lo que se ha hecho, el resultado, la fuente de cada dato y lo que queda o necesita aprobación. Añade una fecha o un estado a los datos que pueden cambiar, como el estado de un pedido, para que un agente no actúe con información caducada.

Ayuda que cada dato lleve una descripción de dónde salió: "dicho en el mensaje del cliente", "leído del registro del pedido" o "una inferencia sin confirmar". Cuando dos sistemas se contradicen, no dejes la elección al azar: nombra el sistema de referencia para cada tipo de dato, o levanta una excepción para revisión.

## Ejemplo: de una pregunta sobre un pedido a una respuesta sugerida

Llega un mensaje preguntando cuándo se enviará un pedido. El camino empieza con un webhook cuando el mensaje cae en la carpeta de consultas, o con una ejecución programada que revisa la carpeta. El sistema verifica el aviso si se usó uno, extrae el número de pedido, lee el estado del pedido y la fecha de envío prevista por el conector de la tienda, y un agente de análisis escribe un resumen corto con el dato y su fuente. Después el flujo busca el número de pedido en la hoja de seguimiento y añade el enlace al registro y la hora de la comprobación, un agente de atención al cliente crea un borrador de respuesta y no lo envía, y una persona empleada revisa el borrador y lo envía ella misma.

Si no hay número de pedido, el agente no adivina: prepara una pregunta pidiendo al cliente el número y la pone en la cola de revisión. Si el estado de envío de la hoja no coincide con el sistema de la tienda, el sistema usa la fuente elegida de antemano o eleva el caso a una persona. Si el servicio de la tienda está caído, la tarea se registra como "no se pudo verificar" y nunca se anota como enviado. La calidad del camino no depende de la capacidad del modelo para escribir una frase convincente, sino de nombrar la fuente, el estado de fallo y los límites de la acción.

## Permisos, fallos y registros

Escribe los permisos como acciones concretas, no como una frase general del tipo "acceso a la tienda": el agente de clasificación lee el asunto y el cuerpo de un mensaje y pone una etiqueta, el agente de estado lee pedidos y no los cambia, el agente de respuesta crea un borrador y no envía, y solo la persona empleada aprueba un envío o un reembolso. Separa las cuentas de conexión cuando sea posible y no uses la cuenta de administrador general para todo. La aprobación debe corresponder al peso de la acción: leer una hoja interna no sensible no necesita revisión de cada fila, mientras que enviar un mensaje externo, cambiar el estado de un pedido o borrar un archivo es mejor que vaya precedido de una confirmación humana.

Los fallos no son todos iguales: una caída temporal, un token de autorización caducado, una operación rechazada porque falta un permiso, un resultado vacío o datos que faltan por parte del usuario. Cada uno necesita un mensaje claro y un paso distinto: reintentar un fallo temporal tras una espera, no repetir una acción que puede tener doble efecto sin comprobar antes, revisar el estado actual cuando no está claro si la operación salió bien y elevar un error de permisos en lugar de reintentar para siempre.

Mantén un registro corto y revisable: el identificador de la tarea, la hora del evento, el sistema de origen, la acción pedida, quién o qué la inició, el resultado, el motivo del fallo si lo hubo y la referencia de la excepción. Un identificador de correlación ayuda a reunir los eventos relacionados aunque pasen por varios servicios. No conviertas el registro en una segunda copia del buzón o de la base de clientes: oculta los campos sensibles, decide quién ve los registros y cuánto tiempo se guardan, y no registres nunca tokens de acceso ni contraseñas.

Ten preparada una forma de parar el flujo cuando aparezca un patrón inesperado: un aumento de fallos, un cambio brusco en el volumen de mensajes o un intento de realizar una acción fuera del alcance. Parar puede significar desactivar temporalmente el paso de escritura, mandar todos los casos a revisión humana o revocar el token de acceso. Lo que importa es saber de antemano quién es el dueño de la decisión de parar y cómo se reanuda el trabajo cuando la causa está entendida.

## Resumen del capítulo

La API define cómo pedir datos o realizar operaciones en otro servicio, el webhook envía un aviso cuando ocurre un evento, OAuth organiza un acceso delegado y limitado sin compartir la contraseña de la cuenta, y MCP estandariza cómo se ofrecen contexto y herramientas entre aplicaciones de IA y servicios, aunque no sustituye a las aprobaciones ni a los controles de seguridad. En todos los casos: parte del evento, los datos, la acción y el resultado, y después diseña el traspaso de contexto, los permisos, el tratamiento de fallos y el registro. Conectar aplicaciones hace posible un flujo de trabajo; no decide su propósito por sí solo ni lo convierte en un agente por sí solo.
