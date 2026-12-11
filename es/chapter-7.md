---
layout: "article"
lang: "es"
slug: "chapter-7"
title: "Capítulo 7: construir una empresa dirigida por un equipo de agentes — resumen"
desc: "Resumen del capítulo 7: una empresa virtual y su modelo de negocio, qué pasa entre los roles, el ciclo de trabajo desde detectar a un cliente hasta el seguimiento, excepciones y escalado, permisos y revisión humana, y la operación diaria y semanal."
og: "/og-chapter-7.png"
available: [ar, en, es]
permalink: "/es/chapter-7.html"
---

<p class="lead">Tener varios agentes no hace que una empresa se dirija sola. Lo que hace manejable un modelo es que cada rol sepa qué recibe, qué entrega, qué tiene permitido hacer y cuándo se detiene y pide una decisión.</p>

<figure>
<svg viewBox="0 0 760 254" role="img" aria-label="Los seis estados de una tarea" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="105" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="190" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Nueva</text>
<text x="190" y="82" text-anchor="middle" fill="#5b6773" font-size="11">sin empezar</text>
<rect x="295" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">En curso</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">alguien la lleva</text>
<rect x="485" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="570" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Falta información</text>
<text x="570" y="82" text-anchor="middle" fill="#5b6773" font-size="11">una pregunta</text>
<rect x="105" y="138" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="190" y="168" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Espera revisión</text>
<text x="190" y="192" text-anchor="middle" fill="#5b6773" font-size="11">hace falta decidir</text>
<rect x="295" y="138" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="168" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Completa</text>
<text x="380" y="192" text-anchor="middle" fill="#5b6773" font-size="11">según un criterio</text>
<rect x="485" y="138" width="170" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="570" y="168" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">No se puede</text>
<text x="570" y="192" text-anchor="middle" fill="#5b6773" font-size="11">con un motivo</text>
</g></svg>
<figcaption>Dibujado para este sitio: los seis estados de tarea que el capítulo 7 hace visibles a cada rol.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 330" role="img" aria-label="El ciclo de trabajo, de una pregunta al seguimiento" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="12.5">
<rect x="18" y="30" width="130" height="56" rx="8" fill="#0d3b66"/><text x="83" y="54" text-anchor="middle" fill="#fff" font-weight="700">Mensaje o pedido</text><text x="83" y="72" text-anchor="middle" fill="#dbe7f0" font-size="11">de la web o el correo</text>
<rect x="168" y="30" width="130" height="56" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="233" y="54" text-anchor="middle" fill="#0d3b66" font-weight="700">Coordinador</text><text x="233" y="72" text-anchor="middle" fill="#5b6773" font-size="11">verifica y enruta</text>
<rect x="318" y="30" width="130" height="56" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="383" y="54" text-anchor="middle" fill="#0d3b66" font-weight="700">Rol especialista</text><text x="383" y="72" text-anchor="middle" fill="#5b6773" font-size="11">ventas, soporte, envíos</text>
<rect x="468" y="30" width="130" height="56" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="533" y="54" text-anchor="middle" fill="#0d3b66" font-weight="700">Traspaso</text><text x="533" y="72" text-anchor="middle" fill="#5b6773" font-size="11">datos y su fuente</text>
<rect x="618" y="30" width="116" height="56" rx="8" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/><text x="676" y="54" text-anchor="middle" fill="#0d3b66" font-weight="700">Decisión humana</text><text x="676" y="72" text-anchor="middle" fill="#5b6773" font-size="11">si afecta al dinero</text>
<path d="M152 58H164" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a7)"/><path d="M302 58H314" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a7)"/><path d="M452 58H464" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a7)"/><path d="M602 58H614" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a7)"/>
<defs><marker id="a7" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 z" fill="#8aa4b8"/></marker></defs>
<rect x="18" y="120" width="346" height="70" rx="8" fill="#fdf2f2" stroke="#8c1c2b"/>
<text x="191" y="144" text-anchor="middle" fill="#8c1c2b" font-weight="700">Una excepción no es un error menor</text>
<text x="191" y="164" text-anchor="middle" fill="#8c1c2b" font-size="11.5">datos en conflicto · fuera de política · fallo repetido</text>
<text x="191" y="182" text-anchor="middle" fill="#8c1c2b" font-size="11.5">parar, registrarlo y escalar a quien decide</text>
<rect x="396" y="120" width="346" height="70" rx="8" fill="#fff" stroke="#0d3b66" stroke-dasharray="4 3"/>
<text x="569" y="144" text-anchor="middle" fill="#0d3b66" font-weight="700">No repetir sin comprobar</text>
<text x="569" y="164" text-anchor="middle" fill="#5b6773" font-size="11.5">una acción que no se puede repetir: mira el resultado</text>
<text x="569" y="182" text-anchor="middle" fill="#5b6773" font-size="11.5">o se envían dos veces envíos y mensajes</text>
<rect x="18" y="212" width="724" height="96" rx="8" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="238" text-anchor="middle" fill="#0d3b66" font-weight="700">Estados: nuevo · en curso · falta información · revisión humana · completo · imposible</text>
<text x="380" y="264" text-anchor="middle" fill="#5b6773" font-size="11.5">Cada estado tiene dueño y paso siguiente; el día no se cierra solo porque haya muchos completados</text>
<text x="380" y="288" text-anchor="middle" fill="#5b6773" font-size="11.5">Revisión semanal: ¿dónde entró una persona? ¿Qué errores se repitieron? ¿Qué cambio se prueba después?</text>
</g></svg>
<figcaption>Dibujado para este sitio: el ciclo de trabajo tal como lo describe el capítulo 7.</figcaption>
</figure>

## De una lista de agentes a un trabajo que se conecta

El capítulo presenta una pequeña tienda imaginaria que vende material de oficina ecológico: llegan preguntas de clientes por la web y por correo, la tienda necesita contenido que explique sus productos, pedidos que se revisen y se preparen, e información que ayude a la persona propietaria a ver qué funciona y qué se atasca. Parte de ese trabajo se puede entregar a agentes, pero tener varios agentes no hace que una empresa se dirija sola.

El capítulo trata al agente como un componente que trabaja dentro de procedimientos definidos, no como un empleado independiente que carga con la responsabilidad. La persona propietaria del negocio sigue siendo responsable del propósito, de la política, de las promesas hechas a los clientes y de las acciones que pueden cambiar dinero, existencias o reputación.

El diseño empieza por el resultado: un cliente encuentra información correcta, los pedidos correctos reciben un trato adecuado y los problemas raros llegan a una persona capaz de resolverlos. Después se dibuja el flujo de trabajo, y solo entonces se decide si cada parte necesita un agente: un paso determinista como registrar un pedido o enviar un aviso fijo encaja en la automatización normal, clasificar un mensaje poco claro o resumir muchos comentarios puede necesitar un modelo que entienda lenguaje, y un agente que elige una herramienta o escoge entre caminos debería tener permisos más estrechos porque su margen de decisión es mayor.

El equipo digital puede estar formado por un coordinador de flujos, un observador del mercado, un rol de contenido y marketing, un asistente de ventas, un asistente de soporte, un asistente de operaciones de pedidos y un analista de resultados. Son roles de trabajo, no necesariamente siete programas separados: en una empresa que empieza, un agente puede ocuparse de tareas muy relacionadas. Ningún rol se añade solo porque su nombre suene útil, sino cuando hay un trabajo continuo con entradas claras y una salida que se puede comprobar.

## Qué pasa entre los roles

Un traspaso es un paquete de información que pasa de un rol a otro para que quien lo recibe pueda continuar sin adivinar. No basta con que el agente de marketing diga al de ventas "hay interés en los cuadernos"; adjunta un resumen concreto: de dónde vino la pregunta, el tipo de producto, qué dijo el cliente, si pidió precio o especificaciones y un enlace al registro original cuando hace falta. Lo que no se sabe también se dice, porque "desconocido" es mejor que rellenar el hueco con una inferencia.

Cada tarea recibe una ficha corta: identificador, hora de creación, origen, meta, entradas, acción permitida, salida, confianza o motivo de duda, estado actual y rol siguiente. Eso no significa un sistema complejo: la ficha puede ser una fila en una hoja compartida, y lo que importa es que el estado sea visible y no viva en conversaciones dispersas.

Los estados útiles son: nuevo, en curso, esperando información, esperando revisión humana, completo, no se puede hacer. Cada estado viene con un dueño claro y un paso siguiente. Si una tarea espera revisión humana, la revisión tiene que mostrar qué necesita una decisión, las opciones y el efecto de cada una; si no se puede hacer, necesita un motivo, como una conexión fallida con la fuente de datos o información de existencias contradictoria.

En la gestión de pedidos, el estado del pedido se mantiene aparte del estado de pago, de preparación y de devolución. La palabra "abierto" por sí sola no dice al equipo qué hacer; el pedido puede necesitar confirmación de pago, preparación o una devolución en curso. Cada traspaso lleva una regla de aceptación: un resumen de mercado no pasa a marketing si no indica el periodo que cubre, enlaza su evidencia y separa observación de suposición, y una consulta de ventas no pasa a operaciones como pedido confirmado hasta que aparece en el registro de la tienda como pedido real. Así se evita que una posibilidad o una frase generada se conviertan en un hecho del negocio.

## El ciclo de trabajo, de detectar a un cliente al seguimiento

<strong>Observar el mercado y dar forma al mensaje:</strong> el agente observador reúne material concreto (preguntas repetidas, reseñas, notas del equipo de soporte) y lo ordena en temas como precio, durabilidad, uso y envío. No declara un tema "tendencia de mercado" solo porque apareció en unos cuantos mensajes; adjunta la muestra y el periodo y marca la diferencia entre la información y su propia interpretación. El rol de marketing recibe después el resumen y propone temas de publicación o una mejora de la descripción de un producto, y su salida es un borrador, no una publicación, revisado para que las especificaciones y las afirmaciones se apoyen en información que aprueba la persona propietaria de la tienda, sin comparaciones inventadas con la competencia y sin prometer una función que no está probada.

<strong>Vender y responder antes de la compra:</strong> el asistente de ventas identifica el tema del mensaje y busca la respuesta en un catálogo aprobado, y puede enviar información rutinaria ya documentada cuando la respuesta coincide con los datos del producto, pero no cambia un precio, no crea un descuento ni promete disponibilidad sin verificar. Que un cliente muestre intención de compra no significa que exista un pedido pagado: el asistente registra el resumen o lo añade a una lista de seguimiento dentro de su permiso, y después pasa el enlace y el contexto a una persona de ventas o al sistema de la tienda, y el punto de traspaso es explícito: "consulta cualificada, no pedido" o "pedido registrado, número tal". Esa diferencia protege al equipo de operaciones de preparar algo que nunca se compró.

<strong>Atención al cliente y pedidos:</strong> el asistente de soporte clasifica los mensajes en preguntas de uso, estado del envío, cambios de dirección, cancelaciones, sustituciones o reclamaciones. Puede responder instrucciones generales de una base de conocimiento aprobada, anotando la fuente y la fecha de la última actualización. Cambiar datos de envío, cancelar un pedido que ya está en preparación u ofrecer una compensación se detiene en la regla que fija la tienda y se escala. El asistente de operaciones comprueba el registro oficial antes de cualquier paso, lee el estado de pago, existencias y preparación y decide después la acción permitida. Si el pago está pendiente, faltan existencias o la dirección está incompleta, no da por hecho que el pedido está listo para salir; lo retiene con un motivo claro y avisa a la persona responsable.

La separación entre sugerir y ejecutar importa aquí: un agente puede proponer cancelar un pedido, pero llevar a cabo la cancelación puede liberar dinero, liberar existencias o avisar a un cliente. Por eso la ejecución se limita a una regla de aprobación clara o se queda en manos de una persona. Las acciones que suelen quedar fuera de límites incluyen cambiar cuentas bancarias, emitir un reembolso no rutinario, borrar un registro y editar la política de devoluciones.

<strong>El bucle posterior a la venta:</strong> después de la entrega, el asistente de soporte puede resumir los motivos por los que los clientes se pusieron en contacto, destacar los casos que no se resolvieron y reunir preguntas que quizá pidan actualizar la página de un producto o una guía de uso, pasándolas al analista de resultados con referencias a los registros adecuados y no con más datos personales de los que el análisis necesita. El analista compara resultados con un periodo o un objetivo que fijó la persona propietaria y explica los límites de la muestra, y no decide por su cuenta subir la inversión publicitaria ni cambiar un precio. La opinión de los clientes se convierte así en entrada para mejorar la descripción, las instrucciones o el proceso de envío, sin que cada reclamación sea prueba de un fallo generalizado.

## Una excepción no es un error menor

Una excepción es un caso que la regla habitual no cubre, o al que le falta información que necesita: un cambio de dirección pedido cuando el envío ya empezó, una diferencia entre el registro de existencias y la estantería, un mensaje repetido porque no llegó ninguna respuesta. En esos casos el agente no empuja el camino a toda costa: clasifica la causa, detiene las acciones que podrían añadir daño y eleva el caso a la persona nombrada.

Un fallo pasajero se mantiene aparte de un fallo que necesita una decisión. Un fallo temporal al pedir datos de producto se puede reintentar tras una espera fijada y con un máximo claro, mientras que un conflicto entre los datos de pago y el pedido de un cliente no se resuelve reintentando. Decide de antemano qué se puede repetir sin riesgo y qué hay que escalar.

Una acción que no se puede repetir no se vuelve a ejecutar sin comprobar su resultado: si la conexión se corta después de que una solicitud de envío llegó a la transportista, el sistema no sabe si llegó, y reenviarla de inmediato puede crear dos envíos; así que busca primero un número de seguimiento o deja la tarea a una persona. Del mismo modo, cuando no aparece la confirmación de un mensaje a un cliente, revisa el registro de envíos antes de enviar otra vez.

Toda excepción necesita cinco elementos: una descripción de lo que pasó, los datos que se revisaron, la acción que el agente detuvo, el motivo del escalado y la decisión humana con su resultado. Si el motivo del escalado es siempre que faltan datos de producto, el arreglo probable es actualizar la base de conocimiento, no ampliar los permisos del agente.

## Permisos y revisión humana

Antes de que el equipo funcione, escribe los permisos de cada rol: qué puede leer, qué puede sugerir y qué puede cambiar de verdad. El permiso de lectura lleva menos riesgo que el de escritura, y escribir un borrador lleva menos riesgo que publicar o enviar dinero. El acceso a datos se limita a lo que el trabajo necesita: el asistente de marketing trabaja con información de producto y contenido sin ver datos de pago, y el asistente de soporte necesita los detalles de un pedido para resolver un problema concreto, no la lista entera de clientes descargada.

El permiso es gradual: un agente empieza con sugerencias que no ejecutan, después se prueba con datos de muestra o con una porción que una persona revisa, y cuando un trabajo de bajo riesgo demuestra ser fiable se puede permitir una acción limitada, como etiquetar mensajes o preparar un borrador de respuesta. Compensar a clientes, cambiar precios o publicar afirmaciones sensibles siguen bajo aprobación explícita.

La revisión humana necesita una pregunta que se pueda responder: no le muestres a quien dirige un texto largo para que "lo revise"; muestra la decisión necesaria, la fuente de los datos, las opciones, qué haría cada una y qué recomienda el agente y por qué, y deja que quien revisa rechace, edite o pida más información. Registra la identidad de quien aprueba y la hora de la decisión en las acciones que tienen efectos.

La revisión sigue siendo imprescindible sobre todo para: cambiar un precio o una política de la tienda, aprobar una campaña nueva, responder a una reclamación muy sensible, emitir un reembolso o una respuesta financiera, confirmar un pedido fuera de lo habitual, tratar información personal o financiera y cambiar un ajuste de integración o un permiso. Revisa con regularidad una muestra de las respuestas automáticas rutinarias, porque la revisión no es un castigo para el agente sino una forma de detectar un cambio en los datos, en las instrucciones o en el comportamiento de los clientes antes de que el error se repita.

## Operación diaria y semanal

El día empieza leyendo la lista de prioridades, no lanzando todos los agentes a la vez: el coordinador revisa los pedidos nuevos y las tareas atascadas, confirma el estado de las conexiones y las fuentes de datos, atiende los mensajes por efecto y por plazo (un cambio de dirección antes del envío no es lo mismo que una pregunta general sobre el color de un producto), reparte después el trabajo y se asegura de que cada elemento tenga dueño y paso siguiente. Cuando un servicio falla o faltan datos, detiene la parte que depende de ello y muestra el obstáculo en lugar de producir una salida que parece completa.

Durante el día los roles trabajan por lotes o cuando llega un evento, los casos raros van a una lista de revisión y los pedidos siguen atados a los estados del sistema de la tienda y no a los mensajes de los agentes. Al final del periodo de trabajo la persona responsable revisa las tareas abiertas y atrasadas, la salida del día que necesita aprobación y las repeticiones o fallos. El día no se cierra solo porque el número de completados sea alto; lo que importa es que ningún estado quede sin dueño.

La revisión semanal pregunta: ¿qué terminó el equipo? ¿Dónde entró una persona? ¿Qué errores se repitieron? ¿Ha cambiado la fuente de datos o la política de la tienda? ¿Han aparecido preguntas que la base de conocimiento ya no responde? ¿Y qué único paso merece probarse la semana que viene? La persona propietaria revisa una muestra de respuestas y resúmenes contra un criterio declarado, y no cambia varias instrucciones y permisos a la vez, para que el motivo de una mejora o de un retroceso siga siendo visible.

Se pueden fijar indicadores tempranos sin inventar objetivos de referencia: la proporción de tareas terminadas sin retrabajo, el tiempo medio que una tarea pasa esperando, el número de escalados y sus causas, el número de acciones que el sistema detuvo antes de causar daño y el coste de ejecutar una tarea cuando ese dato existe. Un número creciente de mensajes enviados no demuestra que la atención al cliente haya mejorado.

## Ejemplo: un pedido en estado dudoso

Llega un mensaje que dice "he pagado dos veces los cuadernos, cancela el segundo pedido". El asistente de soporte encuentra un pedido en curso, mientras que un segundo pago aparece en el mensaje del cliente y no en el registro disponible. No promete un reembolso ni crea una segunda cancelación: confirma el número de pedido, clasifica el caso como un conflicto que necesita verificación, recoge los datos necesarios sin pedir detalles completos de pago por un canal inadecuado, detiene cualquier mensaje que sugiera que el reembolso ya ocurrió y manda el caso a la persona de soporte financiero o a la persona propietaria.

Después una persona revisa el registro del proveedor de pagos y el de la tienda según el procedimiento aprobado y elige la respuesta y la acción, y el equipo registra la decisión y su motivo. Si los casos se repiten, la persona propietaria revisa cómo se muestran los pagos o cómo se forma al equipo de soporte. La fortaleza del equipo aquí no se mide por su capacidad de actuar en toda situación, sino por su capacidad de notar lo que no sabe y llevar el problema a quien decide.

## Resumen del capítulo

Una empresa de agentes es un flujo de trabajo conectado, no un conjunto de personalidades automatizadas. Cada rol tiene entradas, una salida, un permiso y un límite de parada, y un traspaso ordenado evita que una consulta se confunda con un pedido, un borrador con un mensaje publicado o un pago pendiente con uno completado. Las excepciones se tratan por un camino claro, con reintentos limitados para fallos pasajeros y escalado para los casos que podrían dejar un efecto financiero u operativo. La operación empieza con una revisión diaria de las tareas atascadas y mejora con una revisión semanal de errores, calidad y permisos, y una persona sigue siendo responsable de la política, las promesas y las decisiones sensibles.
