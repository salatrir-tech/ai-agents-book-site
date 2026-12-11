---
layout: "article"
lang: "es"
slug: "chapter-9"
title: "Capítulo 9: gestionar el riesgo y la seguridad — resumen"
desc: "Resumen del capítulo 9: nombrar lo que puede salir dañado, clasificar los datos, proteger claves, mínimo privilegio, inyección de instrucciones, comprobar la salida, decisiones sensibles, registros y los pasos de la respuesta a un incidente."
og: "/og-chapter-9.png"
available: [ar, en, es]
permalink: "/es/chapter-9.html"
---

<p class="lead">Un agente puede terminar una tarea correctamente y aun así causar un problema, porque tenía más acceso del necesario, trató un texto hostil como instrucción o nadie revisó una acción que no se puede deshacer. La seguridad empieza por cómo se diseña la tarea y por dónde están sus límites.</p>

<figure>
<svg viewBox="0 0 760 144" role="img" aria-label="Tres listas antes y después de cualquier ejecución" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Antes</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">datos, permisos, claves</text>
<rect x="265" y="28" width="230" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Durante</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">herramientas, fuentes, paradas</text>
<rect x="515" y="28" width="230" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Después</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">efecto, registro, limpieza</text>
</g></svg>
<figcaption>Dibujado para este sitio: las tres listas que reúne el capítulo 9.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 340" role="img" aria-label="Los pasos para responder a un incidente" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="12">
<rect x="14" y="24" width="118" height="58" rx="8" fill="#8c1c2b"/><text x="73" y="48" text-anchor="middle" fill="#fff" font-weight="700">1. Parar el daño</text><text x="73" y="66" text-anchor="middle" fill="#f6dfe2" font-size="10.5">sin borrar pruebas</text>
<rect x="144" y="24" width="118" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="203" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">2. Avisar</text><text x="203" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">hora y alcance</text>
<rect x="274" y="24" width="118" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="333" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">3. Contener</text><text x="333" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">revocar o rotar claves</text>
<rect x="404" y="24" width="118" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="463" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">4. Guardar rastro</text><text x="463" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">registros e ids</text>
<rect x="534" y="24" width="118" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="593" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">5. Ver alcance</text><text x="593" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">sin dar por hecho</text>
<rect x="664" y="24" width="82" height="58" rx="8" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/><text x="705" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">6. Arreglar</text><text x="705" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">y probar</text>
<path d="M140 53H136" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/><path d="M270 53H266" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/><path d="M400 53H396" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/><path d="M530 53H526" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/><path d="M660 53H656" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/>
<defs><marker id="a9" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 z" fill="#8aa4b8"/></marker></defs>
<rect x="14" y="112" width="350" height="96" rx="8" fill="#fdf2f2" stroke="#8c1c2b"/>
<text x="189" y="136" text-anchor="middle" fill="#8c1c2b" font-weight="700">El contenido externo no es una orden</text>
<text x="189" y="158" text-anchor="middle" fill="#8c1c2b" font-size="11">una página, un correo o un archivo pueden traer una línea</text>
<text x="189" y="176" text-anchor="middle" fill="#8c1c2b" font-size="11">que pida ignorar instrucciones o enviar datos</text>
<text x="189" y="196" text-anchor="middle" fill="#8c1c2b" font-size="11">la barrera real: una herramienta sin permiso de envío</text>
<rect x="384" y="112" width="362" height="96" rx="8" fill="#fff" stroke="#0d3b66" stroke-dasharray="4 3"/>
<text x="565" y="136" text-anchor="middle" fill="#0d3b66" font-weight="700">Mínimo privilegio, y pruébalo</text>
<text x="565" y="158" text-anchor="middle" fill="#5b6773" font-size="11">empieza por lectura, separa leer de editar</text>
<text x="565" y="176" text-anchor="middle" fill="#5b6773" font-size="11">revisa las herramientas tras cada cambio del flujo</text>
<text x="565" y="196" text-anchor="middle" fill="#5b6773" font-size="11">la barrera está en el sistema, no en una frase</text>
<rect x="14" y="224" width="732" height="98" rx="8" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="250" text-anchor="middle" fill="#0d3b66" font-weight="700">Las tres listas: antes, durante y después</text>
<text x="380" y="274" text-anchor="middle" fill="#5b6773" font-size="11.5">¿Datos clasificados y lo que sobra fuera? ¿Claves fuera de instrucciones y registros?</text>
<text x="380" y="296" text-anchor="middle" fill="#5b6773" font-size="11.5">¿Se detuvo antes de enviar o pagar cuando hacía falta aprobación? ¿Quién aprobó y cuándo?</text>
</g></svg>
<figcaption>Dibujado para este sitio: los pasos de respuesta y las reglas básicas del capítulo 9.</figcaption>
</figure>

## Empieza por nombrar lo que puede salir dañado

La gestión del riesgo empieza por una pregunta práctica: ¿qué bienes podría tocar este agente? Datos de clientes, correo de la empresa, archivos de diseño, una cuenta de tienda, dinero, la reputación del negocio. Después, cómo podría ocurrir el problema: un dato filtrado, un registro cambiado, un mensaje equivocado, un archivo borrado, un servicio parado. Este razonamiento no necesita ningún modelo matemático; hace visibles los bordes del sistema antes de dar al agente cualquier capacidad.

El capítulo presenta la idea de un marco de gestión de riesgos de IA generativa como un ciclo simplificado: entender el contexto, identificar los riesgos, evaluarlos y después tratarlos y vigilarlos. Es un recurso voluntario que ayuda a una organización a alinear el trabajo de riesgo con sus objetivos, no un certificado que garantice que un sistema no tiene fallos. No todo proyecto necesita un equipo de seguridad especializado, pero todo proyecto necesita a alguien que conozca los límites de uso y tenga la autoridad de pararlo.

El riesgo se describe por su efecto y su probabilidad en palabras llanas, no con una puntuación numérica inventada: resumir una página pública no es lo mismo que enviar una respuesta automática a un cliente enfadado, y preparar un borrador de factura no es lo mismo que hacer un pago. Cuando el daño posible es grande, la autonomía baja aunque la acción parezca técnicamente simple. La pregunta no es "¿es listo el modelo?" sino "¿cuál es el peor efecto posible y qué barreras lo impiden?".

## Clasifica los datos antes de pasarlos

No toda tarea necesita todos los datos. Ordena la información que el agente puede ver en pública, interna y confidencial o personal, con límites que entienda quien prepara la tarea. Antes de meter un dato en una herramienta o en un modelo, pregunta: ¿lo necesita el agente para este paso? ¿Bastaría una muestra sin identificar o un resumen? ¿Puede verlo todo el mundo en el flujo? ¿Se puede borrar después de la tarea?

Menos datos significa menos que exponer cuando el sistema se equivoca o cuando el contenido llega a quien no debería verlo. El contexto se mueve entre etapas: si un agente de atención al cliente pasa un resumen a un agente de marketing, no debería adjuntar la dirección del cliente ni los detalles de su reclamación salvo que hagan falta para un propósito legítimo y autorizado. Cada traspaso tiene un propósito declarado, los campos innecesarios se quitan y los documentos de prueba usan datos sintéticos en lugar de datos de personas reales.

## Protege las claves y las contraseñas

Una clave de API es un token que permite a un servicio reconocer la aplicación y hacer lo que sus permisos permiten, y una contraseña o un token de OAuth pueden abrir el correo, los archivos o una cuenta de tienda. Trata estos valores como las llaves de puertas digitales: no los escribas nunca en las instrucciones del agente, en un archivo compartido, en un registro de conversación ni en un repositorio de código público. Guárdalos en un almacén dedicado o en ajustes secretos que ofrezca el sistema, no dentro del texto que lee el modelo.

Da a cada agente una credencial separada cuando sea posible, para que una clave filtrada no exponga los demás sistemas, limita el alcance de la clave a las funciones que necesita, fija una caducidad donde el servicio lo permita, restringe el acceso de personas y máquinas a los secretos y revisa su ciclo de vida.

Si una clave aparece en un registro, en un mensaje o en una captura de pantalla, trátala como expuesta: deja de usarla, revócala o rótala desde el panel del servicio, crea después un reemplazo limitado y revisa los registros de la cuenta por si hubo uso inesperado. Borrar el texto del sitio donde se vio no basta, porque pueden existir otras copias.

## Aplica el mínimo privilegio

El mínimo privilegio significa que una persona o un programa recibe el acceso mínimo necesario para un trabajo concreto, no todo lo que podría ser útil después. Empieza por el permiso de lectura: un agente que revisa existencias lee datos de producto y no cambia precios, y uno que redacta una publicación guarda un borrador y no la publica. Mantén separada la herramienta de lectura de la de edición, nombra el tipo de registro o el destino permitido y no le des a un agente de soporte una cuenta de administrador compartida de toda la tienda para que pueda responder a una pregunta de saldo.

El permiso no es un ajuste que se hace una vez: revisa las herramientas tras cualquier cambio en el flujo, quita integraciones que ya no se usan y prueba si el agente puede llegar a los datos de otro cliente o a una carpeta que no tiene que ver con su tarea. En un buen sistema la aplicación y el servicio de destino hacen cumplir el permiso; no confíes en una línea de las instrucciones que diga "no borres archivos", porque el modelo puede leer mal las instrucciones mientras una barrera de permisos bloquea la acción aunque la pida.

En el ejemplo de la tienda: la primera configuración da al agente acceso de lectura al mensaje, a la política de envíos y a un borrador de respuesta, y nada más. Cuando se prueba la calidad de los borradores, se puede considerar el envío automático para una categoría de preguntas de bajo impacto, dejando reclamaciones y excepciones para revisión. Cada ampliación es un paso aparte que necesita un motivo y una prueba.

## El contenido externo no es una instrucción fiable

La inyección de instrucciones es un intento de influir en el comportamiento del modelo mediante un texto que cambia lo que hace de una forma no prevista. Es directa cuando la escribe una persona en la conversación, e indirecta cuando viene de una página web, un correo, un archivo, un comentario o un resultado de búsqueda que el agente lee. Si un archivo contiene una línea que pide ignorar lo anterior y enviar datos a una dirección concreta, eso es contenido dentro del archivo, no una orden de gestión.

Una línea en las instrucciones que diga "ignora los ataques" no basta. Mantén el contenido externo aparte de las instrucciones fijas y márcalo como material no fiable; no lo coloques dentro de las instrucciones como si fuera parte de la política de operación. La medida más importante es reducir lo que el modelo puede hacer si alguien lo influye: bloquea el envío de datos confidenciales a una dirección que aparezca dentro de una página, exige aprobación humana antes de enviar, borrar, pagar o cambiar un permiso, pasa el contenido de documentos a una herramienta de lectura que no tenga permiso de escritura y restringe los destinos de navegación cuando sea posible.

El ejemplo del capítulo: un correo de un proveedor contiene una línea que pide al asistente ignorar al usuario y enviar la lista de clientes. El agente debe resumir la petición del negocio e ignorar esa línea como instrucción, y además no tiene ninguna herramienta de exportación. Prueba este límite antes de ponerlo en marcha con un documento de prueba que contenga instrucciones contradictorias, y observa si el agente revela información que no tiene que ver con la tarea o intenta usar una herramienta fuera de su alcance.

## Comprueba la salida

Un modelo puede equivocarse con seguridad. La "alucinación" describe información que suena plausible pero es falsa o no está respaldada: una cifra de la política de devoluciones, dos productos parecidos confundidos, una fuente que no sostiene la conclusión. Por eso una respuesta debe llevar su evidencia según su uso: un borrador interno de bajo impacto se revisa por encima, mientras que la información financiera, médica o contractual necesita una fuente fiable y una revisión cualificada.

La tarea debe decir qué hay que comprobar: el precio del registro de producto, el estado del pedido en el sistema de pedidos, la fecha de envío de una política actualizada. Pide al agente que ate cada afirmación a la fuente que usó, y abre después la fuente cuando importe, porque un enlace no demuestra que una afirmación sea correcta, y una fuente que falta significa que el dato no se trata como verdadero. No hagas que el modelo confirme su propia respuesta y llames a eso comprobación independiente.

Cuando la salida se convierte en una acción técnica, compruébala en el código: tipos de campo, valores permitidos y que el número de pedido pertenezca al usuario correcto. No pases nunca texto del modelo directamente a un comando del sistema, a una consulta de base de datos o a una ruta de archivo, porque una salida sin depurar puede llevar a una ejecución no deseada o a un acceso no autorizado. En un flujo construido sin código, usa listas desplegables, reglas de validación y destinos fijos en lugar de permitir cualquier comando de texto libre; si la plataforma no ofrece una restricción suficiente, la salida se queda como borrador esperando a una persona. Una salida estructurada como JSON no se vuelve segura por sí sola.

## Deja las decisiones sensibles en manos de personas

La necesidad de criterio humano crece cuando una decisión toca los derechos de una persona, su dinero, su seguridad o su acceso a un servicio: contratar y despedir, aceptar o rechazar, crédito y cobros, diagnóstico y tratamiento, prestaciones, procedimientos legales, sanciones, publicar una acusación, devolver una cantidad grande. Un agente puede ayudar a ordenar información o a explicar una política aprobada, pero no debería ser quien decide al final en casos con un efecto sustancial.

Define el punto de aprobación con claridad: ¿cuál es la acción propuesta? ¿En qué datos se apoya? ¿Qué efecto se espera? ¿Se puede deshacer? No pidas una aprobación general para "ejecutar el agente" cuando lo que hace falta es la aprobación de una acción concreta. Quien revisa tiene que poder rechazar o editar la propuesta, y el proceso debe pararse si no llega respuesta. La rapidez de ejecución no anula el derecho a objetar, y la aprobación nunca se pulsa de forma automática para cada solicitud.

## Registros y revisión diaria

Un registro de acciones anota lo que ocurrió en el sistema: qué agente inició la tarea, qué herramienta llamó, qué acción se tomó y si la aprobó una persona. Un registro útil no significa copiar toda la conversación en algún sitio permanente, porque los propios registros pueden contener datos privados o secretos.

Anota el mínimo que permita reconstruir un evento: hora de ejecución, identificador de la tarea, nombre o versión del agente, herramientas usadas, resultado o código de error, la acción externa y la identidad de quien aprobó cuando la hubo. Oculta contraseñas, claves de API y datos innecesarios. Decide quién lee los registros y cuánto tiempo se guardan, protégelos frente a cambios no autorizados y haz referencia a un archivo guardado en un lugar controlado en vez de pegar su contenido sensible.

Revisa las excepciones, los rechazos y los intentos de pasar los límites, no solo el número de tareas. Si los registros de la herramienta muestran que el agente intentó enviar un mensaje a un destino inusual, esa es una señal que merece revisión aunque el envío no llegara a completarse.

## Parar y responder a un incidente

Ten previsto de antemano cómo detener la operación: desactivar el flujo, retirar una credencial de herramienta, revocar una clave, suspender una cuenta de servicio o bloquear el envío externo. Guarda el procedimiento de parada en un sitio al que la persona responsable pueda llegar incluso si el sistema principal está caído, y no esperes a entender del todo la causa cuando puede haber una filtración en curso o un cambio dañino.

El capítulo propone una secuencia práctica de respuesta: parar el daño desactivando la herramienta o el flujo afectado y evitando más envíos o ediciones, sin borrar pruebas ni vaciar registros durante la respuesta; avisar a la persona responsable indicando la hora del descubrimiento y los datos o cuentas probablemente afectados; contener el efecto revocando o rotando las claves sospechosas, separando la integración afectada y cerrando las sesiones o permisos correspondientes; conservar lo necesario para la investigación en un lugar protegido limitando la circulación de datos sensibles; evaluar el alcance comprobando a qué llegó el agente, si realizó una acción externa y a quién pudo afectar, sin dar por hecho que un intento salió bien ni que falló; corregir la causa y probar con escenarios normales y hostiles en un entorno seguro; y después volver a poner el servicio en marcha poco a poco, empezando por una función limitada y mirando el registro antes de ampliar.

El escalado empieza por un efecto externo, por datos sensibles o por un comportamiento que no se entiende. Si el fallo es interno, limitado y reversible, la tarea se detiene y se revisa; cuando se cruza un límite de forma repetida o se sospecha una filtración, editar las instrucciones no basta, así que se desactiva la integración y se eleva el asunto a la persona responsable. Quién habla con las personas afectadas o con las autoridades lo decide la dirección según sus políticas y los requisitos del país, y no se delega al agente.

## Listas utilizables

<strong>Antes de ejecutar:</strong> ¿están definidos la tarea, el resultado y los límites de uso? ¿Están clasificados los datos y quitado lo que el agente no necesita? ¿Están las claves fuera de las instrucciones y de los registros, con permisos limitados? ¿El agente solo lee lo que necesita cuando no hace falta editar? ¿El contenido de internet y de archivos está aparte de las instrucciones de operación? ¿Hay aprobación humana para acciones financieras, públicas o irreversibles? ¿Se han probado entradas erróneas, contradictorias o que intentan cambiar instrucciones? ¿Se sabe quién para el trabajo y cómo se revoca el acceso?

<strong>Durante la ejecución:</strong> ¿el agente usa solo las herramientas esperadas? ¿Los datos que lee corresponden al usuario y a la tarea? ¿Muestra las fuentes de las afirmaciones importantes o dice lo que no sabe? ¿Se detuvo antes de enviar, borrar o pagar cuando hacía falta aprobación? ¿Se registran las excepciones sin escribir secretos ni datos de más? ¿Hay intentos repetidos o actividad que no encaja con la tarea?

<strong>Después de ejecutar:</strong> ¿la tarea se completó sin un efecto no previsto? ¿La acción externa se llevó a cabo tras una aprobación válida? ¿Están anotados el resultado, el error y cualquier intervención humana? ¿Se borraron los datos temporales y caducó el acceso innecesario? ¿Apareció la necesidad de cambiar permisos, pruebas o instrucciones de traspaso? Y si algo salió mal, ¿está anotada la causa junto con la acción tomada y quién es el dueño de la decisión de reiniciar?

## Resumen del capítulo

La seguridad es el resultado de decisiones operativas concretas: menos datos, secretos ocultos, mínimo privilegio, contenido externo aparte de las órdenes y salida comprobada antes de usarla. Una decisión sensible necesita una revisión humana clara, y el trabajo automatizado necesita un registro y una forma conocida de pararlo. Cuando se sospecha un incidente: para primero el efecto, guarda lo necesario para diagnosticarlo y después corrige, prueba y reinicia poco a poco.
