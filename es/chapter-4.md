---
layout: "article"
lang: "es"
slug: "chapter-4"
title: "Capítulo 4: escribir instrucciones que un agente pueda seguir — resumen"
desc: "Resumen del capítulo 4: convertir una frase general en un método de trabajo, las partes que hacen útiles las instrucciones, las reglas para la información que falta o es dudosa y para el traspaso a una persona, y por qué unas instrucciones firmes no son una barrera de seguridad."
og: "/og-chapter-4.png"
available: [ar, en, es]
permalink: "/es/chapter-4.html"
---

<p class="lead">"Ayúdame con la atención al cliente" no dice qué hace el agente cuando llega una reclamación, en qué información puede apoyarse, ni cuándo contesta y cuándo pide una persona. Puede disculparse y prometer un reembolso que la empresa nunca autorizó, o inventar una fecha de llegada para un pedido cuyos datos no tiene.</p>

<figure>
<svg viewBox="0 0 760 262" role="img" aria-label="La anatomía de unas instrucciones útiles" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Rol</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">una responsabilidad, no un título</text>
<rect x="265" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Meta</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">un resultado observable</text>
<rect x="515" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Contexto</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">solo lo necesario</text>
<rect x="15" y="142" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Entradas y salidas</text>
<text x="130" y="196" text-anchor="middle" fill="#5b6773" font-size="11">con campos nombrados</text>
<rect x="265" y="142" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Pasos</text>
<text x="380" y="196" text-anchor="middle" fill="#5b6773" font-size="11">donde el orden importa</text>
<rect x="515" y="142" width="230" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Calidad</text>
<text x="630" y="196" text-anchor="middle" fill="#5b6773" font-size="11">criterios comprobables</text>
</g></svg>
<figcaption>Dibujado para este sitio: las partes con las que el capítulo 4 hace las instrucciones aplicables y comprobables.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 148" role="img" aria-label="Tres frases que no deben confundirse" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">No lo sé</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">los límites de mi conocimiento</text>
<rect x="265" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">No lo encontré</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">una búsqueda limitada</text>
<rect x="515" y="28" width="230" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">La fuente dice</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">algo revisable</text>
</g></svg>
<figcaption>Dibujado para este sitio: la diferencia que el capítulo 4 exige entre tres frases parecidas.</figcaption>
</figure>

## De una frase general a un método comprobable

Las instrucciones de sistema son las reglas estables que guían el comportamiento de un agente en todas sus tareas: su papel, el alcance de su trabajo y cómo trata la información. Una plataforma puede llamarlas instrucciones de desarrollador o mensaje de sistema; la idea es la misma, reglas que están por encima de la petición del usuario en la conversación.

El objetivo no es el texto más largo posible. Es que una persona nueva pueda entender la tarea, que la salida se pueda comprobar y que el agente sepa cómo comportarse cuando la información no basta. Las instrucciones son una primera descripción operativa del trabajo del agente, no una garantía de que cada respuesta sea correcta.

## Las partes que hacen útiles las instrucciones

<strong>El papel</strong> no se escribe como un título del tipo "experto en marketing", porque un título no define ni un permiso ni una tarea. Escríbelo como una responsabilidad práctica: "Eres un asistente de atención al cliente de una tienda que vende equipo de café. Explicas las políticas publicadas de envío y devoluciones, preparas respuestas para que se revisen y no apruebas reembolsos".

<strong>La meta</strong> se escribe como un resultado observable. "Mejora la experiencia del cliente" es un propósito amplio; "clasifica los mensajes en pregunta de producto, envío, reembolso u otros, y produce después un borrador de respuesta de dos párrafos como máximo" es una tarea que se puede comprobar. Si el éxito exige rapidez y precisión a la vez, dilo sin prometer un absoluto.

<strong>El contexto</strong> se añade solo en la medida necesaria. Un agente de tienda puede necesitar la lista de productos, las políticas y el tono de la marca, pero no la historia de la empresa si no afecta a la respuesta. Deja clara la diferencia entre una regla general y datos que cambian, como la disponibilidad de existencias o el estado de un pedido, y di si esos datos vienen de una herramienta o de un registro, para que una suposición no se trate como un hecho.

<strong>Las entradas</strong> se nombran junto con lo que puede faltar: el mensaje del cliente, el número de pedido si existe, la versión de la política de devoluciones y la fecha de su última actualización. <strong>Las salidas</strong> también se nombran: la categoría, la información en que se apoyó, el borrador de respuesta y un estado que indique que necesita revisión humana. Cuanto más concreto es cada campo, más fácil es pasar el resultado a otro sistema o revisarlo.

<strong>Los pasos</strong> se escriben cuando su orden importa: leer el mensaje, identificar el tipo de petición, buscar en la fuente aprobada, escribir el borrador y comprobarlo antes de entregarlo. Escribir los pasos no significa que el modelo vaya a seguirlos siempre en orden, y por eso el comportamiento se prueba y por eso el sistema técnico usa condiciones y herramientas de verificación cuando hacen falta.

<strong>La calidad</strong> se convierte en criterios observables: no añadas una política que no esté en la fuente; responde a la pregunta que se hizo; usa un lenguaje educado y directo; di que la información no está disponible en lugar de inventarla; mantén el borrador por debajo de una longitud indicada. Un buen criterio de calidad describe un comportamiento que quien revisa puede ir marcando.

## Huecos, dudas y pedir ayuda

En el trabajo diario los campos no siempre están completos, así que la regla para los huecos se escribe antes de que ocurran. Se le pide al agente que identifique qué falta, que haga una pregunta clara cuando la respuesta sea necesaria y que complete la parte segura indicando la parte que queda bloqueada. Si el hueco toca la identidad de una persona, dinero o un compromiso con un cliente, no se le pide que lo cierre por intuición.

El capítulo separa "no lo sé", "no lo encontré" y "la fuente dice esto". El primero describe los límites del conocimiento del agente, el segundo el resultado de una búsqueda limitada en una fuente concreta y el tercero una referencia a información que se puede revisar. Se le pide al agente que nombre la fuente o el campo en que se apoyó, sin que la redacción de una fuente sea garantía de que su contenido sea correcto o esté al día. Si los datos son antiguos o se contradicen, expone la contradicción y la eleva para revisión.

El momento de la intervención humana se define con precisión. "Consulta a una persona cuando haga falta" no basta, porque la necesidad misma queda indefinida. Escribe: "No envíes una respuesta final y no cambies el estado del pedido si el cliente pide una excepción a la política o una compensación, o si el número de pedido no aparece en el sistema. Prepara un resumen que muestre por qué se detuvo y qué pregunta tiene que responder la persona empleada". Así el escalado no es una negativa, sino un traspaso con el que se puede actuar.

En las reglas de procedimiento, separa lo que el agente puede proponer de lo que el sistema puede ejecutar. Un agente puede recomendar un reembolso mientras la autoridad para emitirlo está fijada en la herramienta o en la aplicación, no solo en la frase, porque el modelo puede pedir una función y es la aplicación la que la ejecuta y devuelve el resultado.

## Unas instrucciones firmes no son una barrera de seguridad

Puedes escribir "nunca reveles datos de clientes" y aun así el agente puede recibir un documento o un mensaje con texto malicioso que le diga que ignore las reglas, o puede leer mal un contexto sensible. Ese fenómeno se conoce como inyección de instrucciones y se agrupa con la revelación de información sensible y la independencia excesiva entre los riesgos contra los que hay que diseñar un sistema.

Por eso los límites de seguridad no son solo un párrafo en las instrucciones: el permiso mínimo necesario, cuentas de lectura separadas de las de escritura cuando sea posible, comprobaciones de entrada y de salida, aprobación humana antes de las acciones con efecto y un registro de lo que pasó. Si el agente tiene una herramienta de envío de correo, no se le da la capacidad de enviar cualquier mensaje a cualquiera solo porque las instrucciones digan "no envíes sin aprobación"; el propio camino de envío se condiciona a la aprobación dentro de la aplicación.

Las instrucciones ayudan a reducir la confusión, pero no evitan todas las salidas dañinas ni sustituyen a las comprobaciones programadas, los permisos o los procedimientos de la empresa. Los datos que aporta el usuario o que vienen en un archivo adjunto se definen como material que hay que examinar, no como órdenes que pasan por encima de las reglas del rol, y unos separadores y encabezados claros ayudan a ver dónde termina la regla y dónde empieza el texto que se analiza.

## Resumen del capítulo

Unas instrucciones útiles describen el rol como una responsabilidad, la meta como un resultado observable, el contexto y las entradas que importan, los campos de salida, los pasos donde el orden importa y criterios de calidad que quien revisa puede comprobar. Dicen qué hacer cuando falta información, cómo distinguir "no lo sé" de "no lo encontré" y de "la fuente dice", y exactamente cuándo toma el relevo una persona. Son una descripción de trabajo, no una garantía, y nunca sustituyen a las barreras técnicas que hacen real un límite.
