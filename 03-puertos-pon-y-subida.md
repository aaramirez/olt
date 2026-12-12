---
titulo: "Puertos PON y enlaces de subida: dimensionar la OLT"
curso: "OLT: la cabecera de la red de fibra"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/olt/03-puertos-pon-y-subida.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Puertos PON y enlaces de subida: dimensionar la OLT

*Cuántas casas caben en un puerto, cuánto tráfico generan juntas en la hora pico y qué tan grueso tiene que ser el enlace que lo saca de la OLT. Este capítulo hace la cuenta de Las Acacias en los tres lugares donde se puede trabar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/olt/03-puertos-pon-y-subida.html.

La tarjeta de Las Acacias ya está en la ranura 5 del chasis de **OLT** (*Optical Line Terminal*, terminal de línea óptica) de la central Norte, con sus ocho módulos C+ encendidos. Ventas está por lanzar la campaña del barrio: 512 casas, planes de 200 y 500 **Mbps** (*megabits per second*, megabits por segundo). Y en la reunión de lanzamiento aparecen tres preguntas que suenan distintas pero son la misma:

- Ventas: «¿podemos vender el plan de 500 a todas las casas que quieran?».
- Finanzas: «si vendemos 512 planes que suman casi 150 **Gbps** (gigabits por segundo, mil megabits), ¿por qué alcanza con un enlace de 20?».
- El **NOC** (*Network Operations Center*, centro de operaciones de red): «¿cómo nos vamos a dar cuenta antes de que el barrio se ponga lento?».

Las tres son preguntas de **dimensionamiento** (*capacity planning*): cuánto tiene que medir cada parte de la OLT para que el tráfico real quepa, con margen. Este capítulo las contesta con los números de Las Acacias.

> **Imagínalo así.** Piensa en el agua de un edificio. Cada departamento tiene su caño y su llave; los caños de un piso se juntan en un caño más grueso que baja por la pared; y todos los pisos terminan en la cañería que entra desde la calle. Si sumas lo que daría cada llave abierta al máximo, la cuenta es enorme, y sin embargo la cañería de la calle es mucho más delgada que esa suma. No es un error: nunca están todas las llaves abiertas a la vez. Pero a la hora de la cena, cuando muchos cocinan y se duchan al mismo tiempo, la presión baja en el piso que comparte el caño más angosto. **El agua de todo el edificio la limita el tramo más delgado del camino**, y para saber cuál es hay que medir los tres: el caño de cada piso, el de la pared y el de la calle.

En la OLT, los tres tramos son el **puerto PON** (de *Passive Optical Network*, red óptica pasiva; el caño de cada piso, compartido por las casas de un sector), la **tarjeta** con su conexión a la placa de fondo (el caño de la pared) y el **enlace de subida** hacia la red (la cañería de la calle). La hora de la cena es la **hora pico** (*peak hour*), que en una red residencial suele caer entre las ocho y las once de la noche.

## El puerto PON: una fibra, un splitter y hasta 64 o 128 ONT

Un puerto PON es una fibra que sale de la OLT, se divide en la calle con **splitters** (divisores ópticos) y llega a un grupo de casas. Todas comparten la misma luz y la misma capacidad. En **GPON** (*Gigabit-capable PON*, PON con capacidad de gigabits), el puerto manda 2,5 Gbps de bajada, que llegan a todas las casas del puerto, y recibe 1,25 Gbps de subida, repartidos por turnos. Descontado lo que ocupan el control y los encabezados, quedan unos **2,3 Gbps útiles de bajada**. En **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica de 10 gigabits), unos 8,5 Gbps útiles en cada sentido.

¿Cuántas **ONT** (*Optical Network Terminal*, terminal de red óptica, la caja de cada casa) caben en un puerto? Hay dos límites distintos, y conviene no mezclarlos:

- **El límite de la luz.** Cada vez que el splitter divide la luz, cada rama recibe menos. Con la división total de 1:64, la luz que llega a la casa más lejana queda cerca del mínimo que la ONT puede oír. Por eso **64 casas por puerto** es la cifra más común. Con módulos de más potencia y casas cerca, algunos operadores llegan a 1:128. La cuenta de cuánta luz llega es del curso [GPON: la red óptica pasiva](https://aaramirez.github.io/gpon/temario.html).
- **El límite del protocolo y de la OLT.** La norma GPON permite numerar hasta unas 250 ONT por puerto, pero cada OLT acepta un máximo que dice su hoja de datos, casi siempre **128** por puerto en GPON y hasta **256** en XGS-PON.

En Las Acacias manda la luz. Cada puerto sale de la central por una fibra troncal de unos tres kilómetros hasta un **splitter de primera etapa** de 1:8, en un armario a la entrada del barrio; de ahí salen ocho fibras, cada una hasta un **splitter de segunda etapa** de 1:8 en las cajas de cuatro manzanas (dos splitters por caja, uno para cada mitad de la manzana), y de cada uno de esos splitters salen ocho **acometidas** (*drop cables*), las fibras que llegan a cada casa. Ocho por ocho: 64 casas por puerto, y ocho puertos para las 512 casas. Las ONT de cada puerto se numeran del 0 al 63, el último número de la dirección `0/5/2/17` del capítulo 2.

*Diagrama: **Un puerto PON de Las Acacias, de la OLT a las casas.** A la izquierda, el puerto 0/5/0 de la tarjeta de la ranura 5, con su módulo C+. La línea naranja gruesa es la fibra troncal de unos 3 km hasta el splitter de primera etapa (1:8), en el armario de la entrada del barrio. De él salen ocho fibras hacia ocho splitters de segunda etapa (1:8), dos en cada una de las cajas de cuatro manzanas, cada uno con ocho casas: 64 en total, con las ONT numeradas del 0 al 63. Abajo, los dos límites del puerto: la luz, que con dos etapas de 1:8 se divide entre 64, y la OLT, que acepta hasta 128 ONT por puerto GPON. El que manda en Las Acacias es la luz.* ([ver el diagrama](https://aaramirez.github.io/olt/03-puertos-pon-y-subida.html#03-diagrama-1))

Ese árbol de fibra es fijo. Una casa del sector del puerto 0/5/2 no puede pasar al puerto 0/5/6 con un comando: tendría que cambiar de fibra en la calle. Esa rigidez es la que hace tan importante la sección siguiente.

## Ocupación de puertos: llenar sin desbordar

Un barrio nuevo no se llena el primer día. Las 512 casas de Las Acacias son **casas pasadas** (*homes passed*): casas por cuya puerta ya pasa la fibra y que pueden contratar cuando quieran. Las que contratan son **casas conectadas** (*homes connected*), y la proporción entre las dos se llama **penetración** (*take rate*). Ventas apunta a un 40 % el primer año, unas 205 casas, y a un 60 % al tercero.

La **ocupación de un puerto** (*port occupancy*) es cuántas ONT tiene conectadas frente a cuántas podría tener. En Las Acacias, con 205 clientes repartidos en ocho puertos, la ocupación media del primer año es de unas 26 ONT por puerto, el 40 % de 64. Pero los promedios engañan: la penetración no es pareja. Un sector con edificios o con familias jóvenes se vende más rápido que otro de casas de fin de semana.

*Diagrama: **La ocupación de la tarjeta de Las Acacias al final del primer año.** Dieciséis barras, una por puerto de la ranura 5. Los puertos 0/5/0 a 0/5/7 tienen entre 18 y 35 ONT conectadas (205 en total); la línea de arriba marca las 64 salidas de splitter de cada puerto. El puerto 0/5/3 es el más lleno, con 35, porque su sector tiene edificios. Los puertos 0/5/8 a 0/5/15 están vacíos y sin módulo, reservados para la segunda etapa del barrio. Cifras inventadas para el ejemplo.* ([ver el diagrama](https://aaramirez.github.io/olt/03-puertos-pon-y-subida.html#03-diagrama-2))

Un puerto se puede llenar de dos maneras, y cada una pide una solución distinta:

- **Lleno de casas.** El puerto tiene ocupadas casi todas las salidas de sus splitters: ya no hay dónde conectar una casa nueva del sector. Es un problema de la red de fibra, no de la OLT: hay que agregar splitters o dividir el sector.
- **Lleno de tráfico.** El puerto tiene salidas libres, pero en la hora pico su capacidad se agota. Se dice que es un **puerto caliente** (*hot port*). Puede pasar con pocas casas, si muchas tienen planes altos o usos intensos. Es un problema de capacidad, y se resuelve en la OLT.

La regla de oro es **no esperar a que un puerto se desborde**. Los operadores fijan un **umbral** (*threshold*) de ocupación y de tráfico, por ejemplo el 80 %, y cuando un puerto lo cruza abren el trabajo para crecer, porque crecer lleva semanas.

## Enlaces de subida de 10 y 100 Gbps y su agregación (LAG)

Todo el tráfico de todos los puertos de la OLT sale por los enlaces de subida hacia la **red de agregación** (*aggregation network*), que junta muchas OLT y las lleva al **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), el equipo que reconoce a cada cliente. Esos enlaces son **Ethernet** (la norma IEEE 802.3 de las redes cableadas) por fibra, y sus velocidades vienen en escalones: **1, 10, 25, 40, 100 y 400 Gbps**. En las OLT de hoy, los más comunes son los de 10 y de 100 Gbps.

Cuando un enlace no alcanza, hay dos caminos: cambiarlo por uno del escalón siguiente, lo que suele pedir módulos y a veces tarjetas nuevas en las dos puntas, o **sumar enlaces** del mismo tamaño. La suma se hace con un **LAG** (*Link Aggregation Group*, grupo de agregación de enlaces): dos o más enlaces físicos entre los mismos dos equipos que se comportan como uno solo. La norma es la **IEEE 802.1AX**, y el protocolo que los equipos usan para ponerse de acuerdo se llama **LACP** (*Link Aggregation Control Protocol*, protocolo de control de agregación de enlaces).

Fibra Ejemplo usa en el chasis de la central Norte un LAG de **2 × 10 Gbps**: un enlace sale de la tarjeta de subida de la ranura 16 y el otro de la ranura 17, como se vio en el capítulo 2. Para el resto de la red, es un solo enlace de 20 Gbps.

### Cómo se forma y cómo reparte un LAG

*Diagrama: **El LAG de la central Norte con LACP.** Tres participantes: el puerto de subida de la ranura 16, el de la ranura 17 y el switch de agregación; el tiempo corre hacia abajo. Al formarse (① a ③), cada puerto de la OLT manda un mensaje LACP con la identidad del chasis y la clave del grupo; el switch contesta con la suya, y cuando las dos puntas coinciden, ambos enlaces pasan a llevar tráfico. Al repartir (④ y ⑤), cada punta elige el enlace solo para lo que ella transmite: la OLT, para la subida, y el switch, para la bajada. Para cada conversación de subida, la OLT hace una cuenta con sus direcciones y elige un enlace: la videollamada de una casa va por el 16 y el respaldo en la nube de otra por el 17. Los mensajes LACP se repiten cada segundo con el temporizador rápido (cada 30 segundos con el lento) para confirmar que el otro lado sigue ahí. En la falla (⑥ y ⑦), el enlace del 17 pierde la luz, sale del grupo y sus conversaciones pasan al 16. Las flechas verdes son de la capa de enlace (Ethernet).* ([ver el diagrama](https://aaramirez.github.io/olt/03-puertos-pon-y-subida.html#03-diagrama-3))

Hay tres detalles de este flujo que importan para dimensionar:

1. **Cada conversación viaja entera por un solo enlace.** Ninguna punta corta un video en pedazos para mandarlo por los dos caminos: cada una elige un enlace para cada **flujo** (*flow*), la serie de paquetes entre las mismas dos direcciones, con una cuenta rápida sobre sus direcciones que se llama **función de dispersión** (*hash function*). La OLT decide así por dónde va la subida, y el switch, por dónde va la bajada. Por eso un LAG de 2 × 10 Gbps suma 20 Gbps para miles de clientes, pero **un solo cliente nunca pasa de 10 Gbps**. Con planes de 200 y 500 Mbps, no hay problema.
2. **El reparto no es perfecto.** Si muchas conversaciones grandes caen por azar en el mismo enlace, ese enlace se llena antes que el otro. Por eso se vigila cada miembro del LAG, no solo el total.
3. **Si cae un enlace, el LAG sigue, pero más chico.** Nadie se queda sin servicio, pero el grupo baja de 20 a 10 Gbps. Llevar los dos enlaces hacia dos switches distintos de la agregación, para que tampoco la caída de un switch corte el servicio, es tema del capítulo 12.

### Práctica (en la terminal): ¿A qué velocidad está conectada tu computadora?

Los enlaces de subida de una OLT son Ethernet, el mismo estándar del cable de tu computadora, solo que más rápidos. Vas a mirar a qué velocidad se puso de acuerdo tu tarjeta de red con el equipo del otro lado. Solo se lee, no se cambia nada.

```
# Windows (PowerShell)
Get-NetAdapter | Format-Table Name, Status, LinkSpeed

# macOS
ifconfig en0 | grep media

# Linux
grep -H . /sys/class/net/*/speed
```

1. Busca tu conexión activa (estado *Up* en Windows) y anota su velocidad.
2. En Linux, cada línea dice una interfaz y su velocidad en Mbps; las que no tienen cable dan error o `-1`, y es normal.
3. Compara tu número con los escalones de Ethernet: 1, 10, 25, 40, 100 y 400 Gbps.

**Qué observar:** con cable, lo más probable es que veas 1 Gbps (en Linux, `1000`), el escalón de casi todas las computadoras y ONT; un enlace de subida de la OLT es 10 o 100 veces más rápido. Si tu plan es de 500 Mbps y tu cable está a 100 Mbps (un cable viejo o dañado), el cuello de botella está en tu escritorio, no en la OLT. Por Wi-Fi verás otra cifra, que cambia con la señal; y en macOS `en0` puede ser el Wi-Fi: prueba con `en1` u otras si no ves la de cable. Ninguna computadora de casa muestra un LAG, pero algunos servidores sí suman dos cables con el mismo protocolo.

## Sobresuscripción en la OLT: la suma de los planes frente al enlace real

Ahora sí, la pregunta de finanzas. Supón que las 512 casas de Las Acacias contratan, el 70 % el plan de 200 Mbps y el 30 % el de 500. El plan promedio es de 0,7 × 200 + 0,3 × 500 = 290 Mbps, y la suma de todos los planes es 512 × 290 Mbps, unos **148 Gbps**. El LAG de subida tiene 20 Gbps: siete veces menos.

No es una estafa ni un error: es **sobresuscripción** (*oversubscription*), vender en total más capacidad de la que existe porque nadie usa todo su plan todo el tiempo. El capítulo [14 de *Cómo funciona un telco*](https://aaramirez.github.io/telco/14-anatomia-de-una-red-de-operador.html) la explica para toda la red: un plan dice qué tan rápido puede ir la conexión cuando se la necesita, no cuánto se usa siempre. Aquí interesa hacer la cuenta en los tres tramos de la OLT, y para eso hacen falta dos números por tramo: **cuánto se vendió** y **cuánto se usa de verdad en la hora pico**.

Para la segunda cifra, el operador mide su propia red. Fibra Ejemplo observa que en la hora pico cada cliente usa, en promedio, alrededor del **2 % de su plan**: unos 4 Mbps los de 200 y unos 10 Mbps los de 500. Es un promedio entre la casa que mira una serie, la que tiene la computadora apagada y la que descarga un juego. Con ese 2 %, la cuenta de Las Acacias completa queda así:

| Tramo | Capacidad | Vendido | Sobresuscripción | Hora pico | Uso en la hora pico |
|---|---|---|---|---|---|
| Un puerto PON (64 casas) | 2,3 Gbps útiles | 18,6 Gbps | 8 a 1 | 0,37 Gbps | 16 % |
| La tarjeta (8 puertos en uso) | 40 Gbps de la ranura | 148 Gbps | 3,7 a 1 | 3,0 Gbps | 7 % |
| El LAG de subida | 20 Gbps | 148 Gbps del barrio, más los otros barrios | — | 3,0 + 5 = 8 Gbps | 40 % |

La capacidad de la tarjeta merece una explicación. Cada ranura del chasis tiene una conexión con la placa de fondo de un tamaño fijo, que dice la hoja de datos; en el chasis de la central Norte, **40 Gbps por ranura**. Una tarjeta GPON de 16 puertos suma 16 × 2,5 = 40 Gbps nominales, así que entra justo. Una tarjeta XGS-PON de 16 puertos, con 160 Gbps nominales, quedaría cuatro veces más ancha que su ranura: por eso un chasis viejo a veces no sirve para la generación siguiente aunque le queden ranuras libres.

En el LAG entra también el tráfico de los barrios de las ranuras 0 a 4, que ya estaban en servicio: unos 3.300 clientes, la mayoría todavía con los planes viejos de 50 y 100 Mbps, que en la hora pico suman unos 5 Gbps. Con Las Acacias completa, el LAG llega a unos 8 Gbps de 20, un **40 %**. Y aquí aparece la cuenta que más importa: **si cae uno de los dos enlaces, esos 8 Gbps tienen que pasar por 10**, un 80 %. Es justo el umbral. La regla de diseño, que el capítulo 12 desarrolla, es que **un solo enlace tiene que poder con la hora pico**: hoy se cumple, pero sin margen, y cualquier crecimiento la rompe.

Hay una segunda prueba que ventas debería conocer: la de **la ráfaga** (*burst*). Un cliente de 500 Mbps que hace una prueba de velocidad en plena hora pico necesita que el puerto tenga 500 Mbps libres en ese momento. En un puerto de Las Acacias completo: 0,37 + 0,5 = 0,87 Gbps, menos de la mitad de los 2,3 útiles. La prueba pasa. Con planes de 1 Gbps o más, la ráfaga empieza a pesar, y es una de las razones para pasar esos puertos a XGS-PON.

La subida merece una nota aparte: en GPON el puerto recibe solo 1,25 Gbps, la mitad que la bajada, repartidos por turnos. El tráfico de subida de una casa suele ser mucho menor que el de bajada, pero las videollamadas, las cámaras y los respaldos en la nube lo hacen crecer. Cómo se reparten esos turnos es el tema del capítulo 5.

*Diagrama: **Lo vendido, la capacidad y la hora pico en los tres tramos.** Tres filas: un puerto PON, la tarjeta de la ranura 5 y el LAG de subida. En cada fila, una barra gris larga es la capacidad del tramo; la parte coloreada es lo que se usa en la hora pico; la línea punteada vertical es el umbral del 80 %. A la derecha, cuántas veces la capacidad suma lo vendido. En la fila del LAG, una segunda barra muestra el mismo tráfico con un enlace caído: llega al umbral. Datos de Las Acacias completa, con el 30 % de clientes en el plan de 500 Mbps y un uso del 2 % del plan en la hora pico.* ([ver el diagrama](https://aaramirez.github.io/olt/03-puertos-pon-y-subida.html#03-diagrama-4))

Mueve tú esos números. El laboratorio hace las tres cuentas a la vez y te dice cuál de los tres tramos se traba primero.

> **Laboratorio interactivo: Dimensiona la OLT**
>
> Mueve cuántos clientes atiende la OLT, qué parte tiene el plan de 500 Mbps y cuánto de su plan usa cada uno en la hora pico, y elige la tecnología de los puertos, la capacidad de la ranura y los enlaces de subida. Las barras muestran cuánto se llena cada tramo en la hora pico frente al umbral del 80 %; la lectura dice cuál es el cuello de botella y si un cliente de 500 Mbps todavía puede hacer su prueba de velocidad. Empieza con Las Acacias (512 clientes, 30 % en 500 Mbps, 2 %); marca el enlace caído; luego sube la mezcla al 80 % y los clientes a 1.024.
>
> Tarjetas de 16 puertos. El uso en la hora pico es un promedio de ejemplo; cada operador mide el suyo. Las cuentas son de bajada.
>
> Se usa en la página: https://aaramirez.github.io/olt/03-puertos-pon-y-subida.html#03-lab-1

### Práctica (en el navegador): La hora pico de un país entero

Vas a mirar la curva de tráfico de un punto de intercambio de Internet: el lugar donde muchas redes, entre ellas las de los operadores, se conectan entre sí. Su forma es la misma que la de cualquier OLT residencial, a otra escala.

1. Abre la página de [tráfico agregado del IX.br](https://ix.br/agregado/), el conjunto de puntos de intercambio de Brasil, que publica sus gráficos sin registro.
2. Mira el gráfico del día: busca la hora del mínimo y la del máximo.
3. Mira el gráfico de la semana: compara un día hábil con un domingo.
4. Anota cuántas veces es mayor el pico que el valle.

**Qué observar:** el tráfico cae de madrugada, sube durante el día y llega a su máximo por la noche, en la hora pico residencial. Esa curva es la razón por la que se dimensiona para la hora pico y no para el promedio del día, y también por la que la sobresuscripción funciona: el valle de la madrugada no le sirve a nadie, pero el pico lo pagan todos si no hay capacidad. Las horas están en el huso horario de Brasil; si la página cambió de diseño, busca «tráfego agregado» en el sitio.

## Cuándo crecer: más puertos, más tarjetas o tarjetas XGS-PON

Cada tramo se traba por una razón distinta, y cada traba tiene su remedio. La tabla resume las decisiones típicas, de la más barata a la más cara:

| Síntoma | Qué se hace | Dónde |
|---|---|---|
| Un puerto lleno de casas: sin salidas libres en sus splitters | Agregar splitters en el sector o pasar parte del sector a un puerto libre, con trabajo de fibra en la calle | En la red de fibra, y un puerto libre en la OLT |
| Un puerto caliente: lleno de tráfico en la hora pico | Dividir el sector en dos puertos (*port split*), o mover sus clientes más intensivos a XGS-PON | En la OLT y en la fibra |
| Muchos puertos calientes en la misma zona | Tarjetas XGS-PON o combo en el mismo chasis, sin cambiar los splitters | En la OLT |
| Una tarjeta llena: todos sus puertos ocupados | Una tarjeta nueva en una ranura libre | En la OLT |
| Una ranura angosta para la tarjeta que se necesita | Pasar la tarjeta a un chasis más nuevo | Una OLT nueva |
| El LAG cerca del umbral, o sin margen con un enlace caído | Un tercer enlace en el LAG o el salto a 100 Gbps | En la OLT y en la agregación |
| El chasis sin ranuras libres | Una segunda OLT para la zona | En la central |

Dos de estas decisiones tocan al curso de GPON. Agregar XGS-PON a la misma fibra donde ya hay GPON, con un combinador o con un puerto combo, funciona porque las dos tecnologías usan colores distintos de luz; esa convivencia está en [GPON: la red óptica pasiva](https://aaramirez.github.io/gpon/temario.html). Desde la OLT, lo que cambia es la tarjeta y su ranura.

Fibra Ejemplo tiene en Las Acacias un plan de crecimiento ya escrito. Los puertos `0/5/8` a `0/5/15` esperan la segunda etapa del barrio; si un sector del barrio actual se llena, uno de ellos puede tomar parte de sus casas. Las ranuras 6, 7 y 10 a 15 del chasis siguen libres para otras tarjetas. Y el LAG, que hoy pasa la prueba del enlace caído justo en el umbral, tiene anotado el paso siguiente: cuando la hora pico del chasis pase de 8 Gbps, un tercer enlace de 10 o el salto a 100 Gbps.

## Lo que se ve en el tablero: puertos llenos, puertos calientes y enlaces al límite

Las cuentas del diseño se hacen una vez. Lo que de verdad pasa se mira todos los días en un **tablero** (*dashboard*) que se alimenta con los contadores de la OLT. La OLT cuenta todo: cuántas ONT tiene cada puerto, cuántos bytes pasan por cada puerto en cada sentido, cuánto usa cada miembro del LAG y qué temperatura tiene cada tarjeta. Los sistemas de gestión, como el **NMS** (*Network Management System*, sistema de gestión de red), le piden esos contadores cada pocos minutos y los convierten en curvas. Cómo se recogen y cómo se convierten en alarmas es del curso [NMS: la gestión de red](https://aaramirez.github.io/nms/temario.html), y el capítulo 11 de este curso muestra qué mirar en cada puerto.

*Diagrama: **Un tablero de capacidad de la OLT al final del primer año.** Arriba, cuatro indicadores: ONT conectadas en la tarjeta de Las Acacias, el puerto más lleno, el puerto más caliente en la hora pico de ayer y el uso del LAG. A la izquierda, una tabla con los ocho puertos del barrio: ONT conectadas sobre 64, uso de bajada y de subida en la hora pico y un semáforo. Casi todos los puertos usan entre el 5 y el 8 % de su bajada en la hora pico, lo que da el modelo del 2 % del plan; el 0/5/3 aparece en rojo con un 14 %, el doble que sus vecinos, porque además de ser el más lleno su sector tiene uso intensivo (edificios con teletrabajo y mucho video). Sigue lejos del umbral, pero es el primero que hay que vigilar. A la derecha, la curva de un día del LAG, con el pico a las 21 h por debajo de la línea del umbral, y debajo cada miembro por separado: el 16 y el 17, casi parejos. Datos inventados.* ([ver el diagrama](https://aaramirez.github.io/olt/03-puertos-pon-y-subida.html#03-diagrama-5))

Tres cosas se leen en un tablero así:

- **Puertos llenos**: los que se acercan a sus 64 casas. Avisan a planta y a ventas: en ese sector, la próxima venta puede no tener dónde conectarse.
- **Puertos calientes**: los que pasan del umbral en la hora pico. Su síntoma en atención es conocido: «de noche Internet anda lento», y en todos los clientes del mismo puerto a la vez.
- **Enlaces al límite**: el LAG completo y cada uno de sus miembros. Un miembro mucho más cargado que el otro, o uno en cero, es un problema que todavía no tiene clientes que se quejen.

Un detalle sobre cómo se mide: el tablero no muestra el pico de un segundo, sino promedios de cinco o quince minutos. Un enlace puede estar lleno algunos segundos sin que el promedio lo note. Por eso los umbrales se ponen por debajo del 100 %, y por eso un 80 % en promedio ya es una alarma seria.

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región tenía un LAG de dos enlaces en cada OLT, con la regla de que uno solo debía aguantar la hora pico. En una de ellas, uno de los dos enlaces se cayó por un módulo dañado y el tablero siguió mostrando el LAG «en verde»: el total era de 9 Gbps sobre 20, un 45 %, nada alarmante, porque el tablero calculaba el porcentaje sobre la capacidad configurada del grupo y no sobre la de los enlaces vivos: sobre los 10 Gbps que quedaban, era un 90 %. Nadie miraba los miembros. Dos semanas después, la noche de una final de fútbol, el tráfico subió a 12 Gbps, el único enlace vivo se saturó y miles de clientes vieron el partido cortado. Desde entonces, ese operador alarma cada miembro del LAG por separado y trata «un miembro caído» como una falla urgente aunque nadie haya llamado todavía.

> **En la práctica.** Cuando ventas pregunta si puede ofrecer un plan de 1 Gbps en un barrio, la respuesta no sale del folleto sino de tres tramos: si el puerto tiene espacio para la ráfaga de ese cliente en la hora pico, si la tarjeta tiene margen y si el LAG aguanta con un enlace caído. Cuando atención recibe varias quejas de «lento de noche» del mismo barrio, lo primero es ver en el tablero si comparten un puerto caliente. Y cuando finanzas ve que se vendieron 148 Gbps sobre un enlace de 20, ya sabe que la cifra que importa no es esa, sino el 40 % de la hora pico.

La idea con la que cierra este capítulo es la del caño más angosto del edificio: **la capacidad de una OLT se mide en tres lugares: el puerto PON, la tarjeta y el enlace de subida; el más angosto manda.**

### Pruébate

- **¿Cuáles son los dos límites de cuántas ONT caben en un puerto PON, y cuál manda en Las Acacias?**
  Respuesta: El de la luz (cuánto se puede dividir antes de que la casa más lejana deje de oír) y el del protocolo y la OLT (hasta 128 en GPON en la mayoría de los equipos). En Las Acacias manda la luz: dos etapas de 1:8 dan 64 casas por puerto.
- **¿Qué diferencia hay entre un puerto lleno de casas y un puerto caliente?**
  Respuesta: El primero no tiene salidas libres en sus splitters para conectar casas nuevas; el segundo tiene lugar, pero su capacidad se agota en la hora pico. Uno se resuelve en la red de fibra y el otro con capacidad en la OLT.
- **Un cliente quiere saber si puede bajar a 15 Gbps porque «la OLT tiene un LAG de 20». ¿Qué le contestas?**
  Respuesta: Que no: cada conversación viaja entera por un solo enlace del LAG, así que nadie pasa de 10 Gbps, y además su plan y su puerto PON lo limitan mucho antes.
- **Si se vendieron 148 Gbps en Las Acacias, ¿por qué alcanza un LAG de 20 Gbps?**
  Respuesta: Porque en la hora pico cada cliente usa en promedio una pequeña parte de su plan (alrededor del 2 % en el ejemplo): el barrio completo genera unos 3 Gbps, que con los otros barrios suman unos 8 Gbps, el 40 % del LAG.
- **¿Por qué el LAG de la central Norte está «justo» aunque vaya al 40 %?**
  Respuesta: Porque si cae uno de los dos enlaces, los 8 Gbps de la hora pico tienen que pasar por 10 Gbps: un 80 %, justo en el umbral. Cualquier crecimiento rompe la regla de que un solo enlace aguante la hora pico.
- **¿Por qué un chasis con ranuras libres puede no servir para tarjetas XGS-PON de 16 puertos?**
  Respuesta: Porque cada ranura tiene una conexión de tamaño fijo con la placa de fondo (40 Gbps en el ejemplo), y una tarjeta XGS-PON de 16 puertos suma 160 Gbps nominales: la ranura se convierte en el cuello de botella.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué un LAG no reparte los paquetes de una misma conversación entre sus dos enlaces? ¿Qué problema causaría el reordenamiento de paquetes?
   Pista: busca «packet reordering TCP link aggregation».
2. ¿Qué es el percentil 95 y por qué muchos operadores lo usan para medir el uso de un enlace en lugar del máximo o del promedio?
   Pista: busca «95th percentile bandwidth billing».
3. ¿Qué dice la teoría de colas sobre lo que le pasa a la demora de los paquetes cuando un enlace se acerca al 100 % de uso?
   Pista: busca «teoría de colas utilización latencia M/M/1».
4. ¿Qué diferencia hay entre los módulos 100GBASE-LR4 y 100GBASE-SR4, y cuándo conviene cada uno?
5. ¿Qué es un MC-LAG (LAG multichasis) y qué problema adicional resuelve frente a un LAG común?
6. ¿Por qué la velocidad de bajada de GPON es de 2,488 Gbps y no de 2,5 exactos?
   Pista: busca «2488.32 Mbit/s SDH STM-16».

### Para saber más

- [Anatomía de una red de operador, capítulo 14 de Cómo funciona un telco (capacidad y sobresuscripción)](https://aaramirez.github.io/telco/14-anatomia-de-una-red-de-operador.html) · lectura
- [La PON por dentro, capítulo 18 de Cómo funciona un telco](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html) · lectura
- [Link aggregation (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Link_aggregation) · referencia
- [Oversubscription (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Oversubscription) · lectura
- [Recomendación UIT-T G.984.1: características generales de GPON](https://www.itu.int/rec/T-REC-G.984.1) · norma
