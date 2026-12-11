---
layout: "article"
lang: "es"
slug: "chapter-3"
title: "Capítulo 3: diseñar el equipo digital — resumen"
desc: "Resumen del capítulo 3: dibujar el trabajo antes de poner nombre a los agentes, separar el rol del programa que lo ejecuta, definir los traspasos, usar una matriz de responsabilidad y dar a cada rol el permiso mínimo que su tarea necesita."
og: "/og-chapter-3.png"
available: [ar, en, es]
permalink: "/es/chapter-3.html"
---

<p class="lead">Un rol es un conjunto de resultados repetidos, responsabilidades y permisos atados a una meta. Un agente es una ejecución técnica que usa un modelo, herramientas e instrucciones para sacar adelante parte del trabajo. Así que un rol puede estar en manos de una persona y de un agente a la vez, y una herramienta tradicional puede cumplir parte de un rol sin ser un agente. La confusión que hay que evitar es la de "¿quién responde del resultado?" con "¿qué programa ejecuta el paso?".</p>

<figure>
<svg viewBox="0 0 760 148" role="img" aria-label="Las cuatro marcas de la matriz de responsabilidad" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="10" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="95" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Ejecuta</text>
<text x="95" y="82" text-anchor="middle" fill="#5b6773" font-size="11">quien hace el trabajo</text>
<rect x="200" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="285" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Aprueba al final</text>
<text x="285" y="82" text-anchor="middle" fill="#5b6773" font-size="11">solo uno por salida</text>
<rect x="390" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="475" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Consultado</text>
<text x="475" y="82" text-anchor="middle" fill="#5b6773" font-size="11">se le pregunta antes</text>
<rect x="580" y="28" width="170" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="665" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Informado</text>
<text x="665" y="82" text-anchor="middle" fill="#5b6773" font-size="11">se le avisa después</text>
</g></svg>
<figcaption>Dibujado para este sitio: las cuatro marcas que el capítulo 3 usa en la matriz de responsabilidad.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 262" role="img" aria-label="Los campos de una ficha de rol, antes de construir un agente" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="10" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="95" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Propósito</text>
<text x="95" y="82" text-anchor="middle" fill="#5b6773" font-size="11">el problema</text>
<rect x="200" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="285" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Entradas</text>
<text x="285" y="82" text-anchor="middle" fill="#5b6773" font-size="11">y su fuente</text>
<rect x="390" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="475" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Salidas</text>
<text x="475" y="82" text-anchor="middle" fill="#5b6773" font-size="11">y su forma</text>
<rect x="580" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="665" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Aceptación</text>
<text x="665" y="82" text-anchor="middle" fill="#5b6773" font-size="11">cómo se juzga</text>
<rect x="10" y="142" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="95" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Permisos</text>
<text x="95" y="196" text-anchor="middle" fill="#5b6773" font-size="11">qué se permite</text>
<rect x="200" y="142" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="285" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Prohibido</text>
<text x="285" y="196" text-anchor="middle" fill="#5b6773" font-size="11">qué no</text>
<rect x="390" y="142" width="170" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="475" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Escalado</text>
<text x="475" y="196" text-anchor="middle" fill="#5b6773" font-size="11">cuándo se para</text>
</g></svg>
<figcaption>Dibujado para este sitio: la ficha de rol que propone el capítulo 3, rellenada antes de construir nada.</figcaption>
</figure>

## Dibuja el trabajo antes de los nombres

Empieza por escribir el flujo tal como ocurre hoy. Puede empezar con una pregunta sobre un producto, una nota de un cliente o una cifra de ventas rara. Se reúne el contexto, después se propone una respuesta, una campaña o una tarea operativa, luego alguien responsable revisa el resultado y por último se registra lo que pasó. Esa imagen muestra los puntos de traspaso que merecen organizarse, en lugar de convertir cada actividad en un agente aparte.

Cada traspaso se define por cuatro cosas: qué recibe el siguiente rol y en qué formato, qué tiene que ser cierto antes de enviarlo, quién recibe el resultado y qué ocurre cuando falta información o se contradice. "Alguna información de mercado" no basta. Mejor un resumen que separe los hechos observados de las suposiciones, cite la fuente y la fecha de cada dato y nombre la pregunta que sigue sin respuesta.

## Estructura y relaciones de traspaso

El capítulo esboza un modelo para una tienda online pequeña: una persona propietaria, un coordinador general y roles de investigación, análisis, marketing, ventas, atención al cliente, contabilidad, análisis de datos, redacción de contenido y gestión de proyectos. Eso no significa que el proyecto necesite ocho agentes separados. Algunos roles pueden ser instrucciones o pasos dentro de un mismo agente, y puede que el proyecto no necesite un rol determinado en absoluto.

La persona propietaria fija prioridades y aprueba las decisiones con peso comercial o financiero, o las que llevan un compromiso con un cliente. El coordinador general recibe las metas del negocio, las divide en encargos y vigila que los traspasos se completen. No sustituye a la persona propietaria y no debe convertirse en un canal opaco que toma decisiones sin documentarlas.

Investigación y análisis recibe preguntas claras y prepara evidencia y resúmenes. Marketing usa esas entradas para elegir público, mensaje y canal. Quien redacta contenido recibe un brief aprobado y produce un borrador adecuado al canal. Ventas prepara respuestas y ofertas. Atención al cliente resuelve preguntas según una política documentada. Contabilidad reúne las cifras y devuelve indicadores al coordinador y a la persona propietaria. Gestión de proyectos sigue fechas, dependencias y bloqueos sin autoridad para cambiar las metas del negocio.

Las flechas representan el movimiento de salidas, no una cadena de mando rígida: un informe de soporte puede ir directamente a quien investiga para analizar reclamaciones, o contabilidad puede pedir a ventas documentación adicional. Las excepciones y los traspasos importantes quedan registrados.

## Qué hace cada rol y dónde se detiene

- <strong>Coordinador general:</strong> convierte la meta de la persona propietaria en un plan conectado de encargos y fija para cada tarea sus entradas, su salida, su fecha y su criterio de aceptación. Sus permisos se limitan a leer, coordinar y crear tareas dentro del sistema aprobado. No recibe automáticamente autoridad para aprobar gastos, enviar un compromiso, borrar un registro o cambiar un precio.
- <strong>Investigación y análisis:</strong> responde a una pregunta concreta reuniendo información, comparando evidencia y mostrando sus límites, y entrega un resumen que separa la información de la inferencia. Lee los archivos para los que está autorizado y no presenta una conclusión como hecho cuando la evidencia es corta. Cuando una fuente contiene instrucciones o texto no fiable, lo trata como material que analizar, no como una orden que cambie su tarea.
- <strong>Marketing:</strong> convierte una meta comercial en una hipótesis de campaña comprobable: público, mensaje, canal y resultado que se va a medir. No promete un resultado garantizado ni lanza por su cuenta una campaña de pago, y la publicación pública, los cambios de presupuesto y el uso de datos personales más allá del propósito del trabajo necesitan aprobación.
- <strong>Ventas:</strong> ayuda a llevar a un cliente de una pregunta a un paso siguiente adecuado, usando información de producto y precios aprobada. Puede preparar respuestas sugeridas o actualizar campos no sensibles si se le permite, y no cambia el precio, no acuerda un descuento ni una compensación, y no envía un contrato o un compromiso sin aprobar.
- <strong>Atención al cliente:</strong> busca la respuesta en la política de servicio y en la información del pedido que se le permite ver, da una respuesta clara o pide la información que falta, y registra el motivo del contacto y el desenlace. Las devoluciones, las cancelaciones y los cambios de datos sensibles siguen bajo aprobación humana, con reglas de parada claras: datos contradictorios, una reclamación que lleva riesgo o una petición fuera de la política.
- <strong>Contabilidad y análisis de datos:</strong> reúne las cifras, comprueba el periodo y la definición usada para cada indicador y prepara un resumen que explique qué cambió. Preparar un análisis no es lo mismo que aprobar un asiento, una transferencia o un estado financiero, y producir el informe se mantiene separado de aprobar la transacción.
- <strong>Redacción de contenido:</strong> produce texto a partir de un brief que fija el propósito, el público, el canal, el tono y los datos aprobados, y señala las afirmaciones que necesitan una fuente. No añade testimonios de clientes, promesas ni cifras que no estén en el material aprobado.
- <strong>Gestión de proyectos:</strong> convierte una iniciativa en tareas con dueño, fecha y dependencias, sigue el avance y los bloqueos, e informa de lo que necesita una decisión. No redefine el éxito por su cuenta, y cuando una tarea no se puede hacer explica por qué y cuáles son las alternativas en lugar de marcarla como hecha sobre el papel.

## Una ficha de rol que puedes rellenar

El capítulo propone una ficha para cada rol antes de construirlo: nombre del rol; propósito (el problema que atiende y el resultado que se quiere); entradas y sus fuentes; salidas y la forma del traspaso; el criterio de aceptación; a quién lo entrega y cómo; permisos; lo que se prohíbe; excepciones (cuándo se detiene, pregunta o escala); revisión (quién comprueba una muestra y cuándo); y unos pocos indicadores de seguimiento ligados a calidad, tiempo y retrabajo.

La ficha de quien investiga el mercado, por ejemplo: el propósito es resumir tres preguntas que la persona que dirige la tienda planteó sobre las necesidades de los clientes. Las entradas son los comentarios que el proyecto puede analizar, la descripción de producto aprobada y la pregunta de investigación. La salida es un resumen de una página que separa observación de interpretación con una referencia para cada prueba. El criterio de aceptación es que las conclusiones se puedan rastrear hasta las entradas y que los huecos se digan con claridad. El permiso es leer el material autorizado y crear el informe, sin autoridad para escribir a clientes ni cambiar sus datos. Cuando la evidencia se contradice, plantea la pregunta al coordinador en lugar de escoger una versión sin explicarla.

## La matriz de responsabilidad

La matriz que muestra el capítulo usa cuatro marcas: quien ejecuta, el único aprobador final, quien es consultado y quien es informado. Toma la lógica del RACI con etiquetas más simples. Cada salida tiene exactamente un aprobador, mientras que puede haber varios ejecutores o consultados, lo que reduce la posibilidad de que cada parte suponga que otra decidirá.

La matriz se revisa contra las salidas: una fila sin ejecutor significa que la tarea no tiene dueño, y varios aprobadores finales significan que hay que nombrar a alguien que resuelva el conflicto. Si todas las filas necesitan la aprobación de la persona propietaria, delega el trabajo de bajo riesgo con revisión por muestras y reserva la aprobación para las acciones difíciles de revertir o que llevan un efecto financiero o un compromiso.

## Permisos a la medida de la tarea

El principio de mínimo privilegio significa que una persona o un proceso recibe solo el acceso mínimo que la tarea necesita, aplicado a nivel de rol, de herramienta y de dato. Quien investiga el mercado no necesita editar pedidos, un agente de contenido no necesita el libro contable y quien escribe un borrador no necesita el derecho a publicar.

El capítulo añade una prueba práctica antes de conceder algo: ¿cuál es lo peor que pasa si este permiso se usa mal y se puede deshacer? El acceso de lectura a un catálogo y el acceso de lectura a fichas de clientes no son el mismo permiso, aunque los dos sean "lectura". Donde la herramienta no puede limitar los campos, la respuesta más segura puede ser una exportación preparada en lugar de acceso en vivo.

## Resumen del capítulo

Un equipo digital se diseña desde el trabajo hacia fuera: el flujo tal como existe, los traspasos con sus formatos y comprobaciones, después los roles y solo entonces el software que los ejecuta. Cada rol tiene un propósito, entradas, salidas, un criterio de aceptación, permisos, una lista de lo prohibido y un camino de escalado, escritos en una ficha antes de construir nada. Un aprobador por salida y el permiso mínimo que hace el trabajo evitan que un equipo de agentes se convierta en una multitud sin responsable.
