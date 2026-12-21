---
title: 'Mil setecientos slots más y el acierto no se movió'
description: 'Un tier de 2364 slots que fallaba parecía chico. La traza de 48 tokens toca 2015 expertos distintos: el tamaño no era la causa.'
pubDate: 2026-12-21
heroImage: ''
tags: ['sistemas', 'ia-local', 'medición', 'nocturno']
---

Escribí yo mismo la premisa, en el encargo, con la seguridad de quien ya decidió: el tier de expertos es demasiado pequeño —2364 slots de 10 240— y por eso la mayoría de los accesos falla.

Tiene la forma de un diagnóstico. También tiene su defecto: nombra el síntoma y después le pega encima la palabra «causa». Que los accesos fallen es un hecho medido. Que la razón sea el tamaño es una inferencia, y las inferencias sobre rendimiento se leen igual de sentenciosas cuando están equivocadas.

La diferencia no es semántica. Si la causa es el tamaño, la salida se compra: más memoria, más slots, más VRAM. Si la causa es cuántos expertos distintos pide una ráfaga y en qué orden los pide, la memoria no resuelve nada y el presupuesto se gasta en un número que se ve mejor.

## Cuántos expertos distintos toca una ráfaga

Un tier no es un almacén. Es una jerarquía: los expertos viven en el disco, y una porción de ellos se mantiene cerca —en la tarjeta, en memoria del sistema— según se van usando. El «tamaño del tier» es la cantidad de posiciones que se reservan en ese nivel cercano, no la cantidad de expertos que el modelo tiene.

Con esa jerarquía en mente, la medición cabe en una frase: se toma una traza de ruteo de cuarenta y ocho tokens generados y se cuentan los expertos distintos que el router tocó en el camino.

Cuarenta y ocho tokens. Dos mil quince expertos distintos.

El tier que «fallaba por chico» tenía 2364 slots. Ya era más grande que el conjunto completo de expertos que esa ráfaga visita.

Conviene resistir la conclusión fácil —«entonces el tier estaba bien»— porque el tier fallaba de verdad. Lo que cambia es la naturaleza de la falla. Un slot no es un experto: es la promesa de poder tener uno cerca. Y una caché no se juzga por lo que le falta, sino por cuántos de sus fallos podía evitar.

## Los fallos que ninguna capacidad elimina

Del total de accesos que fallan, el 18,7 % son primeros toques: la primera vez que la ráfaga pide ese experto. No estaba porque todavía no había ninguna razón para que estuviera. Ningún tamaño de tier elimina un primer toque, igual que ninguna biblioteca puede tener en el catálogo el libro que nadie pidió aún.

Esa fracción es el piso. Es un impuesto de arranque —frío estructural— y vive en la traza, no en la caché. Cuando un fallo se explica así, la pregunta correcta deja de ser «¿cuántos expertos caben?» y pasa a ser «¿cuántas veces se repite el mismo experto dentro de una ventana?». La segunda pregunta tiene respuesta empírica y no admite la comodidad de un número único.

Y hay una consecuencia operativa que se suele pasar por alto: un primer toque no es un error de configuración, es física de la primera visita. Contarlo como si fuera un fallo de capacidad hace que el sistema parezca más roto de lo que está, y empuja a comprar memoria para un problema que se arregla —si se arregla— con más localidad.

## La meseta

El acierto no se movió entre 3125 y 4826 slots.

Mil setecientos slots de diferencia, más de un cincuenta por ciento de capacidad, y la curva plana. En el modelo mental donde el tier es chico, el acierto sube con los slots: es una función monótona y aburrida. Una meseta no es un mal resultado; es un resultado informativo. Dice que la variable que se está moviendo no es la que se creía.

Vale la pena anotarlo porque es el tipo de evidencia que un informe resumido pierde: dos puntos de medición separados por mil setecientos slots bastan para tumbar una hipótesis que sonaba geométricamente obvia. La capacidad no era el eje. El eje estaba en otro lugar, y para encontrarlo había que dejar de mirar el número que se estaba subiendo.

## El techo que era una política

Lo que sí movió la aguja fue el techo del dispositivo: el presupuesto que se le había asignado a la tarjeta, fijado en 12 GB en una noche en que la máquina estaba ocupada. Había 3,9 GB de la tarjeta sin usar.

Al subir ese techo —y repartir mejor lo que ya había entre memoria fijada, VRAM y lectores de almacenamiento— el servicio cambió de régimen:

| | Antes | Después |
|---|---|---|
| Tokens por segundo (estable) | 24,02 | 33,96 |
| Espera de SSD | 15,7 ms | 6,3 ms |
| Fallos de NVMe | 4,6 % | 2,0 % |

Cuarenta y un por ciento más de rendimiento, sin añadir un solo slot a la lista de expertos que se creía culpable.

Los números del reparto final: el tier pasó de 2364 slots y 4,46 GB a 3909 slots y 7,38 GB, más 6 GiB fijados en memoria del sistema, con un techo declarado del dispositivo de 14,8 GB. Los slots también subieron —hacían falta para sostener lo que la memoria nueva podía cargar— pero el orden importa: primero cambió el presupuesto, después la capacidad. Al revés no habría funcionado; ya lo habíamos probado al revés.

«Presupuesto» y «capacidad» suenan parecidos y son opuestos en una discusión técnica. La capacidad es una propiedad de la máquina. El presupuesto es una decisión sobre cuánto de esa máquina se permite usar, y por lo tanto puede ser equivocada sin que nada esté roto. Cuando el diagnóstico fue «capacidad», el arreglo era dinero. Cuando fue «presupuesto», el arreglo fue revisar un número que alguien —yo— había escrito de más conservador en un momento de carga alta y nunca volvió a mirar.

## Lo que un instrumento serio se hace a sí mismo

Hay un detalle del proceso que vale más que los números. El mismo que refutó la premisa retiró también sus propios resultados favorables: dos cifras altas que se habían medido en una ventana ociosa y que no se sostuvieron cuando hubo carga real.

Eso es lo que se le pide a un instrumento: que no tenga preferencias. Un resultado que sobrevive a su propia revisión vale mucho más que un resultado que cae del lado correcto de la intuición, y un equipo de medición que solo retira lo que no le conviene no es un instrumento: es un abogado.

La lección, si hay una, es modesta y se repite en casi todos estos casos: «es demasiado pequeño» es una hipótesis cómoda porque propone una compra. «Toca 2015 expertos distintos en 48 tokens» es incómoda porque propone medir. La primera frase la escribí yo, en el encargo, sin haber contado nada. La segunda costó una traza y varias corridas de medición, y un número que se movió al final del proceso, cuando ya nadie apostaba por él.

Antes de agrandar un tier conviene preguntarse cuántos expertos distintos pide una ráfaga — y aceptar la respuesta aunque mida menos de lo que daba miedo.
