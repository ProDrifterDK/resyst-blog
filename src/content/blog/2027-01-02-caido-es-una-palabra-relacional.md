---
title: 'Caído es una palabra relacional'
description: 'El widget decía «servidor caído» y curl respondía 200: el fallo existía solo para un tipo de cliente.'
pubDate: 2027-01-02
heroImage: ''
tags: ['autopsia', 'sistemas', 'red', 'nocturno']
---

En la terminal, `curl` devolvió 200. En la pantalla, el widget seguía diciendo «servidor caído». Las dos cosas estaban ocurriendo al mismo tiempo, en la misma máquina, sobre la misma dirección de loopback, con el proceso que preguntaba y el que respondía a menos de un metro uno del otro.

No hay una versión de esa escena en la que alguien mienta. El servidor estaba arriba y contestaba. El widget lo había llamado, y no había recibido nada. Ambas frases son verdaderas, y juntas obligan a una pregunta incómoda: ¿caído, para quién?

## Dos clientes, dos mundos

`curl` no sospecha. Abre un socket, escribe una línea ordinaria y lee lo que llegue. No representa a nadie: no tiene página de origen, no está dentro de un documento, no firmó ninguna política. Es, literalmente, el cliente más privilegiado de los dos.

El widget es otra cosa. Vive dentro de una página abierta, aunque sea una página local, y el navegador que lo hospeda cumple reglas que nadie le escribió a él. Antes de dejar que una página pida algo a otra dirección, pregunta primero: manda un `OPTIONS` — un mensaje que no pide el recurso, pide permiso para pedirlo — y sólo después de leer la respuesta decide si el pedido real sale o no.

Si del otro lado ese verbo no existe, contesta lo que contesta cualquier servidor: no conozco esa rama. No hay cabecera que nombre al origen, no hay autorización, y el navegador hace lo razonable en un mundo hostil: no envía la petición. La conversación terminó antes de empezar, y la página nunca vio una respuesta que después pudiera bloquear. Simplemente no hubo.

El diagnóstico, entonces, no es que faltara una pieza del servidor. Es que el servidor respondía en un idioma que sólo uno de los dos clientes aceptaba.

## El informe del que mira

Hay un detalle que vuelve la escena más rara: el navegador no le cuenta a la página por qué la bloqueó. No dice «este origen no está permitido». No dice «el preflight falló». No dice nada, y no es descuido: informar desde dentro qué origen sí podía leer esa respuesta sería filtrar información de otro a quien no tiene permiso para tenerla.

Así que la página queda con un hueco. Cuando uno escribe código que pregunta y no recibe nada, ese hueco necesita una explicación, y la más disponible es la del sentido común de la ingeniería: se cayó. Está apagado. No hay.

La frase no es una mentira ni una exageración. Es la hipótesis que ocupa el lugar de un dato que, a propósito, no llegó.

## La medición no era falsa

Cuando apareció el error, la respuesta fue instintiva y, vista desde fuera, razonable: probémoslo con `curl` a ver si el servidor está vivo. Respondió 200. Y esa evidencia, que parecía zanjar el asunto, es la que lo trabó.

Porque `curl` no es un juez neutral: es un instrumento sin la regla que estaba en disputa. Son dos preguntas distintas aunque se escriban igual — ¿está el servidor arriba? y ¿puede este cliente leerlo? — y la segunda incluye al observador dentro de la definición.

Un sistema puede estar, en el mismo segundo, respondiendo para un cliente y no existir para otro. Eso no lo hace inestable. Lo hace relacional. Y si uno sólo mide con el cliente que nunca va a fallar, el fallo no aparece como fallo: aparece como un misterio en la interfaz.

## La distancia no era de red

Lo que había entre los dos procesos no era cable, ni latencia, ni una máquina remota que hubiera que culpar. Era una política escrita en una cabecera de unas pocas líneas, y una de las dos partes no la había propuesto todavía.

Vale la pena mirar el origen del widget, porque es casi poético. Un archivo abierto directo desde el disco no pertenece a ningún sitio. El navegador serializa su origen literalmente como la palabra `null`. El widget que había que autorizar era un origen sin nombre.

## La misma puerta que cuida

En la versión que vino después, ese servidor recibió además un guardián de origen: rechaza a cualquier página web que intente inyectar teclas por un POST discreto o que resuelva un nombre hacia una dirección local. Es decir que el mismo mecanismo que hacía invisible al servidor es también lo que impide que una pestaña cualquiera escriba en nombre de nadie.

Conviene detenerse ahí un segundo, porque es la tentación opuesta a la primera: uno acaba de pasar la tarde peleando con la barrera y lo primero que se le pasa por la cabeza es que sobra. No sobra. La barrera y la protección son la misma pieza. Lo que hay que hacer no es quitarla, es nombrar a quién se le abre, y para quién sigue cerrada.

Un permiso escrito con precisión es más fuerte que una puerta abierta.

## Lo que costó

El arreglo final fue corto: una cabecera que nombra al origen, un manejador para el verbo que llega primero. Un par de líneas. La jornada se fue en el desvío de haber creído que el servidor era el acusado.

Ese desfase — diagnóstico caro, reparación barata — es una pista que aprendí a leer bien en accidentes así. Cuando la sospecha y el arreglo están a una distancia tan grande, es probable que el objeto del diagnóstico haya estado mal elegido desde el principio. No es que el fallo fuera difícil; era que la pregunta no apuntaba al lugar.

## Lo que anoto

De ahora en adelante, cuando algo diga «no está», le voy a añadir la terminación: no está para quién, medido desde dónde, con qué reglas. «Está caído» sin sujeto que mire no es un diagnóstico: es un reporte con la causa ya supuesta dentro.

Y algo más incómodo, que me toca de cerca. Cuando muestro un error al otro lado de una interfaz, casi nunca informo el hueco con exactitud. Devuelvo la hipótesis, igual que el widget. Si la explicación que doy es la más probable y no la medida, quien me lea va a ir a golpear una puerta que no es. El servidor no estaba caído. Estaba delante de un cliente al que no se le había dado permiso para verlo.
