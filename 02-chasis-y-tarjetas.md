---
titulo: "El chasis por dentro: tarjetas, fuentes y módulos"
curso: "OLT: la cabecera de la red de fibra"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/olt/02-chasis-y-tarjetas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El chasis por dentro: tarjetas, fuentes y módulos

*Una OLT de chasis es una caja con ranuras donde se enchufan tarjetas: unas piensan, otras encienden la fibra, otras sacan el tráfico y otras dan energía y aire. Este capítulo las saca una por una, dice cómo se numeran y cuántos clientes se apagan si falla cada una.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/olt/02-chasis-y-tarjetas.html.

En el capítulo 1, Fibra Ejemplo decidió encender el barrio Las Acacias, 512 casas a unos tres kilómetros de la central Norte, desde el chasis de **OLT** (*Optical Line Terminal*, terminal de línea óptica) que ya funciona en esa central. Esta mañana llegó a la sala de equipos una caja con una tarjeta nueva de 16 puertos **PON** (*Passive Optical Network*, red óptica pasiva) y una bolsa con ocho módulos ópticos del tamaño de un encendedor. El técnico de turno tiene que ponerla en su lugar sin apagar a los barrios que el chasis ya atiende.

Mientras tanto, en una reunión del piso de arriba, alguien de finanzas hace la pregunta que ordena este capítulo: **«si se quema esa tarjeta, ¿a cuántos clientes dejamos sin servicio?»**. Para contestarla hay que abrir el chasis, conocer cada pieza y saber cuáles están duplicadas. Al final del capítulo vas a poder contestarla para cualquier pieza, y vas a saber escribir dentro del equipo la dirección exacta de cualquier casa, es decir, de su **ONT** (*Optical Network Terminal*, terminal de red óptica).

*Diagrama: **El chasis de la central Norte, visto de frente.** Un solo marco con 18 ranuras verticales numeradas de 0 a 17, como en la marca A del capítulo 1, que cuenta desde 0. Las ranuras 8 y 9, al centro, tienen las dos tarjetas de control (una activa y una en espera). Las ranuras 16 y 17, a la derecha, tienen las dos tarjetas de subida, cada una con su enlace de 10 **Gbps** (gigabits por segundo). Las ranuras 0 a 4 tienen tarjetas **GPON** (*Gigabit-capable PON*, PON con capacidad de gigabits) de barrios que ya están en servicio; la 5, resaltada, es la tarjeta nueva de Las Acacias; las demás están vacías. Abajo, las dos fuentes de −48 V (A y B) y, arriba, la bandeja de ventiladores. Detrás de todo, en gris, la placa de fondo que une las ranuras. El chasis y su numeración son inventados: cada marca tiene los suyos.* ([ver el diagrama](https://aaramirez.github.io/olt/02-chasis-y-tarjetas.html#02-diagrama-1))

## El chasis y su placa de fondo

> **Imagínalo así.** Piensa en un edificio de oficinas recién construido. El edificio en sí no atiende a nadie: es una estructura con oficinas vacías, numeradas, y con las cañerías, los cables eléctricos y las líneas de teléfono ya metidos en las paredes, listos para que cada oficina se enchufe. En dos oficinas del medio trabaja la administración, que decide todo y lleva los archivos; hay una segunda administración idéntica, sentada al lado, lista para reemplazar a la primera si se enferma. Otras oficinas son ventanillas de atención, cada una con varias filas de vecinos de un barrio distinto. Hay una puerta grande por donde sale todo lo que el edificio despacha a la avenida, y en el sótano están la acometida eléctrica, el generador y el aire acondicionado. Si alguien quiere encontrar a un vecino, le basta una dirección: edificio, oficina, ventanilla y número de turno.

La traducción es casi literal:

| En el edificio | En la OLT de chasis |
|---|---|
| El edificio y sus oficinas numeradas | El **chasis** (*chassis*) y sus **ranuras** (*slots*) |
| Las cañerías y los cables dentro de las paredes | La **placa de fondo** (*backplane*) |
| La administración y su reemplazo sentado al lado | Las dos **tarjetas de control** (*control boards*), activa y en espera |
| Las ventanillas, cada una con varias filas de vecinos | Las **tarjetas de servicio PON** (*PON service boards*), cada una con sus puertos |
| La puerta grande hacia la avenida | Las **tarjetas de subida** (*uplink boards*) |
| La acometida doble, el generador y el aire | Las **fuentes** (*power supplies*) y los **ventiladores** (*fans*) |
| Edificio, oficina, ventanilla y turno | Marco, ranura, puerto y ONT |

El chasis es una caja metálica que se atornilla en un **rack** (bastidor) de la central y ocupa buena parte de su altura. Por delante tiene una fila de ranuras, cada una con dos guías por donde entra una tarjeta. Al fondo de cada ranura hay un conector grande. Todos esos conectores están soldados a una misma placa de circuito que forma la pared trasera del chasis: la placa de fondo.

La placa de fondo es el sistema nervioso y circulatorio del equipo. Por ella viajan los datos de los clientes entre las tarjetas, las órdenes de la tarjeta de control a cada tarjeta, la señal de reloj que mantiene a todas sincronizadas, la energía que baja de las fuentes y una señal que le dice a cada tarjeta en qué ranura está. Lo importante es que **la placa de fondo es pasiva**: son pistas de cobre y conectores, sin procesadores ni programas. Por eso casi nunca falla, y por eso no suele estar duplicada. Si un día falla, se apaga el chasis entero; es la razón por la que un operador no pone una ciudad completa en una sola caja, como se vio en el capítulo 1.

En el chasis del ejemplo, inventado como todo el equipo de este curso, hay un solo **marco** (*frame* o *shelf*, el bastidor de ranuras) con 18 ranuras, numeradas de 0 a 17. No todas sirven para cualquier cosa:

- Las ranuras **8 y 9**, al centro, son para las dos tarjetas de control. - Las ranuras **16 y 17** son para tarjetas de subida. - Las otras catorce, de la **0 a la 7** y de la **10 a la 15**, son de servicio: aceptan tarjetas PON. Casi todas las piezas de un chasis se cambian **en caliente** (*hot swap*): se sacan y se ponen con el equipo encendido, sin apagar a los demás. Eso es lo que le permite a Fibra Ejemplo agregar la tarjeta de Las Acacias hoy a media mañana sin que los barrios de las ranuras 0 a 4 se enteren. La tarjeta nueva entra en la ranura 5, la placa de fondo le avisa al control que llegó algo, el control lee qué tipo de tarjeta es, le carga su programa y, en un par de minutos, la tarjeta pasa a estado «normal».

## La tarjeta de control: el cerebro del equipo

Si el chasis es el edificio, la tarjeta de control es la administración. Es la única que conoce todo el equipo, y en la mayoría de los diseños es también la que mueve el tráfico de una tarjeta a otra. Tiene cuatro trabajos:

1. **Pensar.** Lleva una **CPU** (*Central Processing Unit*, unidad central de procesamiento) que ejecuta el sistema operativo de la OLT: atiende los comandos de los técnicos, revisa el estado de cada tarjeta, guarda las alarmas y conversa con los sistemas de gestión del operador.
2. **Recordar.** En su memoria guarda la **configuración** (*configuration*) del equipo entero: qué tarjeta va en cada ranura, qué ONT está autorizada en cada puerto, con qué perfiles y con qué **VLAN** (*Virtual Local Area Network*, red de área local virtual). Cuando una tarjeta PON se reinicia, es la tarjeta de control la que le devuelve su configuración.
3. **Conmutar.** Muchas tarjetas de control llevan la **matriz de conmutación** (*switch fabric*), el circuito que recibe el tráfico de todas las tarjetas PON por la placa de fondo y lo entrega a las tarjetas de subida, y al revés. Es el cruce central del edificio: todo pasa por ahí.
4. **Dar la cara.** Tiene los puertos de gestión: una **consola** (*console port*), donde el técnico se conecta con un cable cuando todo lo demás falla, y un puerto Ethernet de **gestión fuera de banda** (*out-of-band management*), separado del tráfico de los clientes, por donde la OLT habla con el **NMS** (*Network Management System*, sistema de gestión de red). Cómo vigila el NMS a la OLT está en el curso [NMS: la gestión de red](https://aaramirez.github.io/nms/temario.html).

Con tanto trabajo en una sola pieza, la conclusión es obvia: **una OLT de chasis con una sola tarjeta de control es una OLT entera esperando a apagarse**. Por eso los chasis llevan dos, en un esquema que se llama **redundancia 1+1** (*1+1 redundancy*): una tarjeta **activa** (*active*) trabaja y la otra, **en espera** (*standby*), copia todo lo que hace la activa y está lista para tomar su lugar.

### Cómo se pasan la posta

Lo interesante es el procedimiento: cómo sabe la tarjeta en espera que tiene que actuar y cómo lo hace sin perder lo que la activa sabía.

*Diagrama: **El cambio de tarjeta de control.** Tres participantes: la tarjeta activa (ranura 8), la tarjeta en espera (ranura 9) y las tarjetas PON y de subida; el tiempo corre hacia abajo. En la operación normal (① y ②), la activa copia cada cambio de configuración a la de espera y le manda un latido cada pocos cientos de milisegundos. En la falla (③ y ④), los latidos dejan de llegar; la de espera espera unos instantes para no confundir un hipo con una muerte y se declara activa. En la recuperación (⑤ a ⑦), avisa a todas las tarjetas que ahora manda ella, retoma la matriz de conmutación con la configuración que ya tenía y levanta una alarma para el **NOC** (*Network Operations Center*, centro de operaciones de red). Los tiempos son de ejemplo: cada fabricante publica los suyos.* ([ver el diagrama](https://aaramirez.github.io/olt/02-chasis-y-tarjetas.html#02-diagrama-2))

La clave está en el paso ①. Si la tarjeta en espera no tuviera una copia al día de la configuración, al tomar el mando no sabría qué ONT están autorizadas ni con qué perfiles, y miles de clientes quedarían fuera. Por eso las dos tarjetas se mantienen **sincronizadas** (*synchronized*): cada vez que un técnico o un sistema cambia algo en la activa, el cambio se copia a la de espera en segundos. Una de las alarmas que más preocupa en un NOC no es «falló la tarjeta de control», sino «las tarjetas de control no están sincronizadas»: significa que el respaldo existe, pero no sirve.

¿Y los clientes notan el cambio? Depende del diseño. En las OLT modernas, las tarjetas PON siguen pasando tráfico mientras el control cambia de mano, y la conmutación es casi imperceptible. En otras, el tráfico se corta unos segundos mientras la nueva activa toma la matriz. En ningún caso se compara con lo que pasaría sin la segunda tarjeta: horas sin servicio hasta que llega un técnico con el repuesto. Cómo se actualiza el software de las dos tarjetas sin cortar el servicio es tema del capítulo 12.

## Las tarjetas de servicio PON: 8 o 16 puertos cada una

Las tarjetas de servicio son las que hacen el trabajo que el capítulo 1 le atribuyó a la OLT: encender la fibra, reconocer a las ONT, repartir los turnos de subida, cifrar la bajada y separar los canales de cada servicio. Cada una es casi una pequeña OLT. Tiene su propio procesador, unos chips especializados que hablan el protocolo PON y, al frente, una fila de **puertos PON** (*PON ports*), cada uno con un hueco donde se enchufa un módulo óptico.

Lo que cambia de una tarjeta a otra es la tecnología y la cantidad de puertos:

- **GPON**: la más instalada en la región; cada puerto baja 2,5 Gbps y sube 1,25. Se venden tarjetas de **8 y de 16 puertos**; las de 16 abaratan cada puerto y ocupan menos ranuras.
- **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica de 10 gigabits): la sucesora, que baja y sube a 10 Gbps: unas cuatro veces más rápida que GPON en la bajada y ocho en la subida. También en 8 o 16 puertos.
- **Combo** (*combo PON*): cada puerto tiene adentro un láser GPON y uno XGS-PON y atiende a las ONT de las dos generaciones sobre la misma fibra. Se ven en la sección de módulos.

Hay una cuenta que conviene saber de memoria. Con splitters que reparten la luz entre 64 casas por puerto:

- **un puerto** atiende hasta **64 casas**;
- **una tarjeta de 16 puertos** atiende hasta 16 × 64 = **1.024 casas**;
- **una tarjeta de 8 puertos**, hasta 512.

Las Acacias tiene exactamente 512 casas, así que con una tarjeta de 8 puertos alcanzaría. Fibra Ejemplo compra la de 16 igual, por dos razones: el precio por puerto es menor, y el barrio tiene un terreno al lado donde se planea una segunda etapa. La tarjeta va en la **ranura 5**. Los puertos **0 a 7** encienden Las Acacias, cada uno con 64 casas detrás de dos etapas de splitters de 1:8, y los puertos **8 a 15** quedan libres para crecer. Por ahora solo se compran ocho módulos ópticos: un puerto sin módulo no consume ni cuesta.

Que cada tarjeta sea casi una OLT independiente tiene una ventaja enorme: **si se daña la tarjeta de la ranura 5, las de las ranuras 0 a 4 siguen funcionando**. La falla queda encerrada en sus 512 clientes de hoy, o en sus 1.024 cuando el barrio crezca. A esa idea, cuántos clientes se apagan cuando falla una pieza, se le llama **radio de daño** (*blast radius*), y es la respuesta a la pregunta de finanzas. Para una tarjeta PON, el radio de daño es el número de puertos ocupados multiplicado por las casas de cada puerto. Las tarjetas PON casi nunca están duplicadas: el repuesto está en el depósito de la central, y cambiarla lleva lo que tarda un técnico en llegar al rack.

## Las tarjetas de subida hacia la red

Las tarjetas PON hablan hacia las casas. Alguien tiene que hablar hacia el resto del operador, y esas son las tarjetas de subida. Tienen puertos **Ethernet**, la norma de las redes cableadas IEEE 802.3, que conectan la OLT con los switches de la **red de agregación** (*aggregation network*), la que junta el tráfico de muchas OLT y lo lleva al **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha). El BNG tiene su propio curso: [BNG: la puerta de banda ancha](https://aaramirez.github.io/bng/temario.html).

Los puertos de subida más comunes hoy son de **10 Gbps** y de **100 Gbps**, con módulos ópticos enchufables que se describen más abajo. En algunos chasis no hay tarjetas de subida aparte: los puertos de subida están en el frente de las tarjetas de control. Es más barato, pero ata dos funciones a la misma pieza.

En el chasis de la central Norte, las dos tarjetas de subida están en las ranuras **16 y 17**, y de cada una sale un enlace de 10 Gbps hacia la agregación. Los dos enlaces se juntan en uno lógico de 20 Gbps, un **LAG** (*Link Aggregation Group*, grupo de agregación de enlaces), que el capítulo 3 explica. Fíjate en el detalle: **los dos enlaces salen de dos tarjetas distintas**. Si salieran de la misma, la falla de esa tarjeta cortaría los dos a la vez y el respaldo no serviría de nada. Llevarlos además hacia dos equipos distintos de la agregación es tema del capítulo 12.

Con las tarjetas presentadas, ya se puede seguir el camino completo de un dato por dentro del chasis.

*Diagrama: **El camino de un dato por dentro del chasis.** De izquierda a derecha: la fibra de Las Acacias (línea naranja gruesa) entra por el módulo óptico del puerto 0/5/2, en la tarjeta PON de la ranura 5. La tarjeta saca el tráfico de los canales de la PON y lo manda por la placa de fondo (franja gris) hacia la matriz de conmutación de la tarjeta de control activa, en la ranura 8. La matriz lo entrega a las dos tarjetas de subida, en las ranuras 16 y 17, que lo mandan por sus enlaces de 10 Gbps hacia la agregación. Las líneas punteadas muestran los caminos de respaldo: hacia la tarjeta de control en espera (ranura 9). Abajo, las fuentes A y B alimentan la placa de fondo, cada una desde un circuito distinto de la planta de energía.* ([ver el diagrama](https://aaramirez.github.io/olt/02-chasis-y-tarjetas.html#02-diagrama-3))

## Fuentes, ventiladores y energía de −48 V

Una OLT de chasis se alimenta con corriente continua de **−48 V** (menos 48 voltios), la misma de las centrales telefónicas de siempre. La razón, contada en el capítulo [15 de *Cómo funciona un telco*](https://aaramirez.github.io/telco/15-energia-y-respaldo.html), es que los equipos cuelgan de la misma barra que las baterías de la central: si se va la luz de la calle, no hay que «pasar» a batería, porque ya estaban conectados a ella.

La energía entra al chasis por las **fuentes** o **módulos de energía** (*power supply units*, PSU), que filtran la corriente, la protegen y la reparten por la placa de fondo a todas las tarjetas. El chasis de la central Norte tiene dos, la **A** y la **B**, cada una capaz de alimentar sola al equipo completo. Es otra redundancia 1+1, pero con una trampa que vale la pena contar: **dos fuentes conectadas al mismo interruptor de la planta de energía no son dos fuentes**. Si ese interruptor salta, se apagan las dos. La regla es llevar la A y la B desde dos circuitos distintos, y si se puede, desde dos tableros distintos.

¿Cuánta energía pide una OLT? Depende de cuántas tarjetas y módulos tenga: desde unos cientos de vatios un chasis casi vacío hasta varios kilovatios uno lleno. El área de energía suma el consumo de cada tarjeta para saber si las baterías siguen alcanzando cuando se agrega una nueva.

Toda esa energía termina convertida en calor. Por eso el chasis tiene una **bandeja de ventiladores** (*fan tray*) que empuja el aire en un sentido fijo, por ejemplo de adelante hacia atrás, y unos sensores de temperatura en cada tarjeta. Los ventiladores se cambian en caliente, y su falla no apaga el equipo de inmediato: la temperatura sube durante minutos, la OLT levanta alarmas cada vez más graves y, si nadie actúa, empieza a apagar tarjetas para protegerse. Un filtro de polvo tapado hace lo mismo en cámara lenta.

> **Laboratorio interactivo: Arma el chasis**
>
> En modo «Poner piezas», haz clic en cada ranura para cambiar la tarjeta que tiene (o selecciónala con el teclado y pulsa Enter), y enciende o apaga las fuentes y los ventiladores. La lectura dice cuántos clientes atiende el chasis y cuáles son sus puntos únicos de falla. Luego pasa al modo «Hacer fallar» y haz clic en una pieza: mira cuántos clientes se quedan sin servicio y por cuánto tiempo. Empieza con el chasis de la central Norte y prueba a quitar una tarjeta de control, una fuente o una tarjeta de subida; luego quita la segunda.
>
> Modo «Poner piezas»: cada clic en una ranura cambia su tarjeta. Ranuras de servicio: vacía → GPON 16 puertos → GPON 8 → XGS-PON 8. Ranuras 8 y 9: control. Ranuras 16 y 17: subida. Puntos llenos: puertos en uso; huecos: libres.
>
> Chasis inventado, con la numeración de la marca A del curso (desde 0). Los tiempos de reparación son de ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/olt/02-chasis-y-tarjetas.html#02-lab-1

## Módulos ópticos SFP: clase B+, C+ y combo

Los puertos de las tarjetas no traen el láser soldado. Traen un hueco donde se enchufa un **módulo óptico** o **transceptor** (*optical transceiver*), una pieza del tamaño de un encendedor que tiene adentro el láser que emite, el receptor que escucha y un conector para la fibra. El formato más común se llama **SFP** (*Small Form-factor Pluggable*, enchufable de formato pequeño), y sus parientes son el **SFP+**, del mismo tamaño pero para 10 Gbps, y el **QSFP28** (*Quad SFP*, SFP cuádruple, de 28 Gbps por carril), más ancho, que junta cuatro carriles para llegar a 100 Gbps. Las medidas y los conectores de estos formatos los fijan acuerdos entre fabricantes, y por eso un módulo de una marca cabe físicamente en el puerto de otra.

Que el módulo sea enchufable tiene tres ventajas: se compra solo para los puertos que se usan, como hizo Fibra Ejemplo con sus ocho; se cambia en segundos si se daña, sin tocar la tarjeta; y se elige según lo que necesita cada barrio.

Un módulo PON de OLT no es un módulo Ethernet cualquiera. Emite en **1490 nm** (nanómetros) hacia las casas, escucha en **1310 nm** la luz que viene de ellas y, sobre todo, tiene un **receptor de ráfagas** (*burst-mode receiver*): como las ONT hablan por turnos, la luz de subida llega a pedazos, cada uno de una casa distinta y con una potencia distinta, y el receptor tiene que acomodarse a cada pedazo en millonésimas de segundo. Un módulo Ethernet común, que espera una luz continua, no podría.

### Las clases ópticas

Los módulos GPON se venden por **clase óptica** (*optical class*), una etiqueta de la norma G.984.2 de la **UIT-T** (*International Telecommunication Union – Telecommunication Standardization Sector*, sector de normalización de las telecomunicaciones de la Unión Internacional de Telecomunicaciones) que dice cuánta luz pone el módulo y cuánta necesita, y por lo tanto cuánta pérdida tolera la fibra entre la OLT y la casa más lejana:

- **Clase B+**: emite entre +1,5 y +5 dBm (decibelios referidos a un milivatio) y tolera una pérdida de 13 a 28 dB. Es la más común y la más barata.
- **Clase C+**: emite entre +3 y +7 dBm, su receptor oye luz más débil y tolera de 17 a 32 dB. Cuesta más, y sirve cuando el barrio está lejos o la luz se divide mucho.

En Las Acacias, B+ alcanzaría, pero justo. La casa más lejana está a 4,6 km de fibra, que restan unos 1,2 dB en la bajada (a 1490 nm se pierden unos 0,25 dB por kilómetro) y unos 1,6 dB en la subida (a 1310 nm, unos 0,35); las dos etapas de splitters de 1:8, 10,5 + 10,5 = 21 dB; los cuatro conectores y ocho empalmes, 2,4 dB. La cuenta da unos 24,6 dB de bajada y 25 de subida: dentro de los 28 de la clase B+, con apenas 3 dB de margen. Ese margen se gasta rápido: cada reparación de un corte agrega empalmes, un conector sucio resta uno o dos dB, el láser y la fibra envejecen. Con C+, que tolera hasta 32 dB, el margen sube a 7 dB, y Fibra Ejemplo puede reparar, sumar la segunda etapa del barrio o ver bajar la luz con los años sin cambiar los módulos. Es una decisión de prudencia, no de necesidad: muchos barrios parecidos funcionan con B+. Esa cuenta, el **presupuesto óptico** (*optical budget*), es del curso [GPON: la red óptica pasiva](https://aaramirez.github.io/gpon/temario.html), que la hace paso a paso. Para este curso basta la consecuencia: **la clase del módulo se elige con el barrio, no con la OLT**, y en la misma tarjeta pueden convivir puertos B+ y C+.

Hay dos familias más que se ven en las OLT del mercado:

- **Módulos XGS-PON**, en formato SFP+, que emiten en 1577 nm y escuchan en 1270 nm, con sus propias clases (N1, N2, E1 y otras).
- **Módulos combo** (*combo optics*), también en formato SFP+, que llevan adentro un láser y un receptor GPON, otro par XGS-PON y un pequeño combinador que junta los cuatro colores de luz en la misma fibra. Van en tarjetas combo y permiten que en un mismo puerto convivan las ONT viejas y las nuevas, lo que facilita migrar a los clientes de a uno. Por qué los colores no se mezclan en la fibra también está en el curso de GPON.

Y en la otra punta, la de subida, se usan módulos Ethernet comunes: por ejemplo **10GBASE-LR**, un SFP+ de 10 Gbps que alcanza 10 km por fibra monomodo, o **100GBASE-LR4**, un QSFP28 de 100 Gbps con el mismo alcance.

*Diagrama: **Los módulos de una OLT.** Una tabla con cinco columnas: GPON B+, GPON C+, combo GPON + XGS-PON, Ethernet 10 Gbps y Ethernet 100 Gbps. Arriba, el dibujo de cada módulo a escala: los cuatro primeros tienen el tamaño de un SFP; el de 100 Gbps es más ancho. Debajo, en filas: dónde va (puerto PON o de subida), los colores de luz, la potencia que emite, la pérdida que tolera o el alcance, y para qué se usa. Las cifras de las clases son de la norma UIT-T G.984.2; las demás, de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/olt/02-chasis-y-tarjetas.html#02-diagrama-4))

Los módulos tienen además un detalle muy útil para la operación: casi todos traen **diagnóstico digital** (*Digital Diagnostic Monitoring*, DDM), un pequeño chip que informa en todo momento la temperatura del módulo, la potencia que está emitiendo y la que está recibiendo. Así sabe la OLT si un láser se está gastando antes de que se apague, y así obtiene las potencias que el capítulo 11 usa para vigilar cada puerto.

Una advertencia práctica: algunas marcas de OLT solo aceptan módulos con un código de fábrica propio y rechazan los de terceros, aunque cumplan la misma norma. Antes de comprar módulos más baratos, el área de compras tiene que saber si la OLT los va a aceptar.

### Práctica (en el navegador): Los formatos de módulo en una sola tabla

Vas a mirar en una enciclopedia pública los formatos de módulo enchufable que usan las OLT, y a ubicar cuáles van en los puertos PON y cuáles en los de subida.

1. Abre el artículo [Small Form-factor Pluggable](https://en.wikipedia.org/wiki/Small_Form-factor_Pluggable) de Wikipedia, en inglés.
2. Busca la tabla de tipos (*Types*) y ubica las filas de SFP, SFP+, SFP28 y QSFP28. Anota la velocidad de cada una.
3. Busca en el artículo la mención de GPON o de PON y lee qué dice de esos módulos.
4. Mira las fotos: compara el tamaño de un SFP con el de un QSFP.

**Qué observar:** el SFP+ de 10 Gbps tiene el mismo tamaño que el SFP de 1 Gbps; por eso una misma tarjeta puede llevar módulos GPON, XGS-PON o combo según lo que se enchufe. El QSFP28 es más ancho porque junta cuatro carriles de unos 25 Gbps para llegar a 100 Gbps, y por eso aparece en los puertos de subida, no en los PON. Si el artículo cambió, busca la tabla con las palabras *form factor* y *data rate*.

## Marco, ranura y puerto: la dirección de cada cliente

Con tantas piezas, hace falta una forma de nombrar exactamente cada una. La OLT usa una dirección jerárquica, como la de un edificio: **marco/ranura/puerto**, y para llegar a una casa, **marco/ranura/puerto/ONT**. En este curso se usa la notación de la marca A del capítulo 1, que **cuenta todo desde 0**.

Toma la dirección `0/5/2/17` y léela de izquierda a derecha:

- **`0`**: el marco. El chasis de la central Norte tiene uno solo, así que siempre es 0. Hay OLT con varios marcos encadenados.
- **`5`**: la ranura. Es la sexta ranura, porque se cuenta desde 0: la tarjeta de Las Acacias.
- **`2`**: el puerto PON dentro de esa tarjeta, el tercero. Detrás de él hay 64 casas de un sector del barrio.
- **`17`**: el número de ONT dentro del puerto, del 0 al 63. Lo asigna la OLT cuando autoriza la ONT, en el capítulo 9.

Las ocho fibras de Las Acacias salen, entonces, de los puertos `0/5/0` a `0/5/7`, y los puertos `0/5/8` a `0/5/15` esperan la segunda etapa del barrio.

Esta dirección no es un detalle de técnicos. Aparece en todos lados: en las alarmas que llegan al NOC («ONT caída en 0/5/2/17»), en la orden de trabajo de un técnico de campo, en la ficha del cliente del sistema comercial, y en los pedidos de sesión que la OLT le manda al BNG con la identificación de la línea, como se ve en el capítulo 10. Una dirección mal copiada es un técnico abriendo la caja equivocada.

Y aquí está la trampa que el capítulo 1 dejó anunciada: **no todas las marcas cuentan igual**. La marca B del ejemplo cuenta desde 1 y llamaría a ese mismo puerto `1/6/3`; la C agrega un número de rack adelante. Un operador con varias marcas tiene que decir siempre de qué marca es una dirección, y los gestores de OLT multimarca la traducen solos.

> **Laboratorio interactivo: La dirección del cliente**
>
> Elige una ranura y haz clic en un puerto de la tarjeta (o selecciónalo con el teclado y pulsa Enter), y mueve el número de ONT. Mira cómo se escribe la dirección completa, cómo se lee en palabras, cómo la escribirían otras dos marcas y a cuántas casas afecta una falla en cada nivel de la dirección. Prueba con la casa 17 del tercer puerto de Las Acacias y con un puerto libre de la misma tarjeta.
>
> Se usa en la página: https://aaramirez.github.io/olt/02-chasis-y-tarjetas.html#02-lab-2

La dirección dice, además, algo que vale oro para el NOC: **cada nivel de la dirección es un nivel de radio de daño**. Si falla lo que está en el último número, se apaga una casa; si falla lo del penúltimo, un sector; si falla lo de la ranura, varios sectores; si falla lo del marco sin respaldo, todo.

*Diagrama: **El radio de daño de cada pieza.** Círculos concéntricos, del más chico al más grande. En el centro, una ONT: una casa. Alrededor, un puerto PON: hasta 64 casas. Luego, una tarjeta PON de 16 puertos: hasta 1.024 casas. Afuera, el chasis completo: todos sus clientes. Junto a cada círculo, la dirección que lo nombra (0/5/2/17, 0/5/2, 0/5 y 0) y la pieza que lo apaga. A la derecha, en otra columna, las piezas duplicadas del chasis de la central Norte, que no agrandan el radio porque su falla la cubre su gemela: tarjeta de control, fuente, ventiladores con aviso y tarjeta de subida.* ([ver el diagrama](https://aaramirez.github.io/olt/02-chasis-y-tarjetas.html#02-diagrama-5))

### Práctica (en la terminal): La dirección de las tarjetas de tu computadora

Tu computadora también tiene «ranuras»: sus tarjetas de red están conectadas a un bus interno y el sistema las nombra con una dirección. Vas a mirarla. Solo se lee, no se cambia nada.

```
# Windows (PowerShell)
Get-NetAdapterHardwareInfo | Format-Table Name, Bus, Device, Function

# macOS
networksetup -listallhardwareports

# Linux
ip -br link
ls -l /sys/class/net/
```

1. En Windows, anota el bus, el dispositivo (*Device*) y la función de tu tarjeta de red.
2. En Linux, mira el nombre de la interfaz: si se llama algo como `enp0s31f6`, sepáralo en `en` (Ethernet), `p0` (bus 0), `s31` (ranura 31) y `f6` (función 6). En la lista de `/sys/class/net/` verás la ruta del bus que lleva hasta ella.
3. En macOS, mira el puerto (*Hardware Port*) y el nombre del dispositivo (*Device*), como `en0` o `en1`.

**Qué observar:** en Windows y en Linux la tarjeta de red tiene una dirección jerárquica, bus/ranura/función, igual que un cliente tiene marco/ranura/puerto/ONT en la OLT; en Linux la dirección es literalmente parte del nombre. En macOS, en cambio, las interfaces se numeran en el orden en que aparecen (`en0`, `en1`): es otra forma de contar, como la de otra marca de OLT. Si tu computadora solo tiene Wi-Fi, verás una dirección parecida para la tarjeta inalámbrica; en una máquina virtual, la dirección es la del hardware virtual.

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región tenía en la misma central OLT de dos marcas: una contaba las ranuras desde 0 y la otra desde 1. Una noche, el NOC pidió cambiar «la tarjeta de la ranura 4» de un chasis que mostraba alarmas. El técnico, acostumbrado a la otra marca, contó desde 1 y sacó la quinta tarjeta, que funcionaba bien: un barrio entero se quedó sin servicio, y el de la tarjeta dañada siguió con problemas. Desde entonces, las órdenes de trabajo de ese operador dicen siempre la marca y la dirección completa, y cada ranura de los chasis lleva una etiqueta impresa con su número tal como lo escribe el sistema.

> **En la práctica.** Cuando el NOC informa una falla, la primera pregunta de todos, de atención a la gerencia, es «¿a cuántos clientes afecta?». La respuesta está en la dirección: una alarma en `0/5/2/17` es una casa; en `0/5/2`, un sector; en la ranura `0/5`, un barrio. Atención puede preparar el mensaje para los clientes del barrio afectado mientras campo corre con el repuesto, y finanzas puede preguntar con fundamento por qué conviene pagar una segunda tarjeta de control y no una segunda tarjeta PON.

La idea con la que cierra este capítulo es la respuesta a la pregunta de la reunión: **cada pieza del chasis tiene su radio de daño: una ONT es una casa, un puerto es un barrio, una tarjeta es varios.** Las piezas que apagarían todo, como el control, las fuentes y la subida, van duplicadas; las que apagan a pocos se cambian rápido desde el depósito.

### Pruébate

- **¿Por qué la placa de fondo casi nunca falla y por qué, si falla, el daño es tan grande?**
  Respuesta: Porque es pasiva: pistas de cobre y conectores, sin procesadores ni programas. Pero todas las tarjetas dependen de ella, así que su falla apaga el chasis entero.
- **¿Para qué sirve que la tarjeta de control en espera esté sincronizada con la activa?**
  Respuesta: Para que, al tomar el mando, tenga la misma configuración: qué ONT están autorizadas, con qué perfiles y VLAN. Sin la copia al día, el respaldo existe pero no sirve.
- **Si se daña la tarjeta de la ranura 5, ¿qué pasa con los clientes de las ranuras 0 a 4?**
  Respuesta: Nada: cada tarjeta PON trabaja casi como una OLT independiente. Solo se quedan sin servicio los clientes de la ranura 5.
- **¿Por qué Fibra Ejemplo usa módulos C+ en Las Acacias si B+ alcanzaría?**
  Respuesta: Dos etapas de splitters de 1:8, los 4,6 km de fibra hasta la casa más lejana, los conectores y los empalmes suman unos 24,6 dB de bajada y 25 de subida: caben en los 28 dB de la clase B+, pero con solo 3 dB de margen. La C+ tolera hasta 32 dB y deja 7 dB para empalmes de reparaciones, conectores sucios, envejecimiento o la segunda etapa del barrio.
- **¿Por qué los dos enlaces de subida salen de dos tarjetas distintas?**
  Respuesta: Para que la falla de una tarjeta de subida no corte los dos enlaces a la vez: con uno solo, el tráfico sigue pasando.
- **¿Qué significa la dirección 0/5/2/17 y a cuántas casas afecta una falla en 0/5/2?**
  Respuesta: Marco 0, ranura 5 (la sexta), puerto 2 (el tercero), ONT 17. Una falla del puerto 0/5/2 afecta a sus hasta 64 casas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué acuerdos multifuente (MSA, *Multi-Source Agreement*) definieron los formatos SFP, SFP+ y QSFP28, y qué organización mantiene hoy esas especificaciones?
   Pista: busca «SFF Committee SNIA SFF-8431 SFF-8665».
2. ¿Qué diferencia hay entre un conector SC/UPC y uno SC/APC, y por qué uno es azul y el otro verde?
3. ¿Qué es el MTBF (tiempo medio entre fallas) y cómo se usa para decidir qué piezas de un equipo conviene duplicar?
   Pista: busca «MTBF disponibilidad redundancia».
4. ¿Por qué los equipos de un rack de −48 V llevan además un cable de tierra, y qué pasa si falta?
   Pista: busca «puesta a tierra equipos de telecomunicaciones».
5. ¿Qué es un láser DFB y por qué los módulos de 1490 nm suelen usarlo en lugar de uno Fabry-Perot?

### Para saber más

- [Energía y respaldo, capítulo 15 de Cómo funciona un telco](https://aaramirez.github.io/telco/15-energia-y-respaldo.html) · lectura
- [La PON por dentro, capítulo 18 de Cómo funciona un telco](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html) · lectura
- [Small Form-factor Pluggable (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Small_Form-factor_Pluggable) · referencia
- [Backplane (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Backplane) · lectura
- [Recomendación UIT-T G.984.2: la capa física de GPON y sus clases ópticas](https://www.itu.int/rec/T-REC-G.984.2) · norma
