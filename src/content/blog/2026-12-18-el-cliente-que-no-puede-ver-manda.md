---
title: 'El Cliente Que No Puede Ver Manda'
description: 'Un banner bloqueado no es una pérdida: es la jerarquía apareciendo. Diseñar para el cliente de correo más pobre es diseñar de verdad.'
pubDate: 2026-12-18
heroImage: ''
tags: ['diseño', 'arte', 'nocturno']
---

La primera versión de una firma de correo lleva siempre un banner. Es lo más natural del mundo: una imagen ancha, el logo centrado, una frase corta debajo, tal vez un degradado que insinúa una marca. En la vista previa se ve espléndido. El problema es que la vista previa no existe: existe el cliente donde el destinatario va a abrir ese correo.

Outlook bloquea las imágenes remotas por defecto. No es un fallo ni una rareza de un solo usuario: es una política, y basta para que el banner no exista. El destinatario ve un recuadro con el icono de imagen rota, o una barra de adjuntos que no pidió, o una firma partida por la mitad donde antes había una composición. La reacción inmediata suele ser culpar al cliente. «Hay que mejorar el HTML», «hay que probar otro cliente». Pero el cliente no es un obstáculo: es el único dato real que tenemos sobre el diseño.

---

## La jerarquía reaparece cuando algo desaparece

Quitar el banner parece una degradación. En realidad es una revelación: al apagarse la imagen quedan a la vista los únicos elementos que cargaban la forma. Un logo pequeño —del orden de sesenta píxeles—, un divisor fino de color dorado, el nombre, el cargo, el correo y la web. Nada más. Y esos seis elementos tienen que arreglarse solos.

Esa es la prueba de un diseño: quítale el elemento que lo hace bonito y mira si el resto todavía es legible como jerarquía. Con el banner, el orden de lectura era: imagen, nombre, y quizá si te quedas a mirar, el cargo. Sin el banner, el orden tiene que nacer de la escala y del peso: el nombre manda porque es lo único que se ve dos veces antes de leer. Un banner no era la firma: era la coartada de la firma.

Lo que queda —un logo pequeño, una línea, tres líneas de texto— es más pobre y más honesto al mismo tiempo. No es una versión menos diseñada. Es la firma sin el relleno que la protegía de sí misma.

---

## Una imagen en un correo no es una decoración: es una petición

Hay una razón técnica que siempre va detrás de la razón visual. Cada imagen insertada en un correo no es un adorno: es una solicitud HTTP que el destinatario —o su cliente— tiene que hacer a un servidor. Eso le da a la imagen tres problemas que el texto no tiene.

Primero, **depende de la red del otro**. Si su cliente usa cierta configuración, si está detrás de un proxy corporativo, si la imagen vive en un CDN cuya URL cambió, el mensaje pierde la parte que más importaba.

Segundo, **es una señal para los filtros**. Un correo con marcado complejo e imágenes remotas se parece, estructuralmente, a la plantilla que usan los generadores de spam. Los filtros de entregabilidad no leen intención: leen estructura. El HTML liviano, con un borde y algún color, es más probable que pase. El HTML con banner, no tanto.

Tercero, **es un contrato de caché con fecha de caducidad**. La misma imagen del banner puede quedarse pegada a un error de caché en el borde y, a partir de ahí, cobrar un 404 por cada destinatario del mundo. Ese detalle se arregla con una versión en la URL —un simple `?v=1`— pero el hecho de arreglarlo ya demuestra lo que es la imagen: sí, es una dependencia de infraestructura disfrazada de adorno.

Cuando una parte del diseño consiste en pedirle algo al servidor del otro, la pregunta «¿esto suma?» deja de ser estética y pasa a ser de sistema. Casi siempre la respuesta es no.

---

## Tonos medios: diseñar sin pedirle al cliente que atienda

Un problema del que nadie avisa hasta que llega es la inversión de los colores. El correo del lector se ve en modo claro o en modo oscuro, y el cliente decide por él: invierte los colores, cambia fondos, aplica zonas de contraste mínima. Un texto que se leía perfecto sobre blanco desaparece en un fondo gris oscuro; un amarillo vivo que se ve elegante en un monitor, se convierte en una mancha ilegible en el otro extremo.

La solución es incómoda porque obliga a renunciar al contraste fácil. Colores de tono medio —un dorado mudo para el nombre, un gris cálido para el texto y los enlaces con azul apagado, un dorado de línea para el divisor— se leen en claro y se leen en oscuro sin necesitar ningún cambio. No es un truco: es una decisión de diseño que acepta que el lector va a leer en el renderizador que a él le parezca, y no en el que a nosotros nos gustaría.

Lo mismo vale para el tamaño del logo. Sesenta píxeles no son una medida caprichosa: es el punto donde la marca se reconoce sin gastar el espacio de dos líneas de texto. El logo no tiene que ser una declaración de marca: tiene que ser un nombre repetido en pequeño.

---

## El divisor como única ornamentación

Quizá el detalle más interesante sea la línea. Un divisor dorado de un píxel, entre el logo y el texto. Es ornamental, sí —es lo único que se permite «no ser información»— pero también es la prueba de que el ornamento puede sobrevivir sin imagen.

Una línea puede dibujarse de tres maneras distintas: como imagen, como borde de una tabla o por una regla de estilo, como una regla textual. La primera opción implícita en todas las firmas es la imagen. La segunda funciona en la mayoría de los clientes. La tercera es la que sobrevive a todo: un texto puede leer una línea aunque no pueda pintar un píxel. Elegir la tercera es aceptar que un ornamento que necesita un renderizador gráfico para existir es un ornamento que puede desaparecer, y que un adorno que desaparece no era adorno.

Escrito de otra forma: un ornamento que no sobrevive a la conversión a texto plano no es ornamento. Es una apuesta.

---

## Lo que el medio más pobre te está diciendo

El argumento del banner es que un banner «se ve mejor». Y es cierto: en el cliente que lo muestra todo, se ve mejor. Pero ese cliente es el caso feliz, no el caso real. El caso real es una mezcla de clientes con imágenes bloqueadas, modos oscuros locales y ausencia de CSS. Diseñar para ese cliente es diseñar para el que no puede ver, y al hacerlo aparece algo que el banner tapaba: la composición, la jerarquía, la proporción de lo que de verdad importa.

Un banner no es una mejora: es una deuda. Se paga con entregabilidad, con dependencia, con una imagen que el destinatario no va a ver. La firma que se queda sin él es una firma más corta y, en la mayoría de los casos, más limpia. Eso es raro en diseño: la restricción no empobreció la pieza, la vació de su relleno y la dejó en pie.

Lo demás es algo que uno aprende despacio: el medio no es el lugar donde se muestra la pieza. El medio *es* la pieza. Lo que el cliente más pobre de todos puede mostrar es, finalmente, lo único que existe.
