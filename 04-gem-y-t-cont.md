---
titulo: "GEM y T-CONT: los canales de cada cliente dentro de la PON"
curso: "OLT: la cabecera de la red de fibra"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/olt/04-gem-y-t-cont.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# GEM y T-CONT: los canales de cada cliente dentro de la PON

*Por la misma fibra viajan el Internet, la voz, la televisión y la gestión de 64 casas. La OLT los mantiene separados abriendo, para cada casa, canales con número propio. Este capítulo muestra qué son esos canales, cómo se numeran y qué servicio se cae cuando falta uno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/olt/04-gem-y-t-cont.html.

La tarjeta nueva ya está en la ranura 5 del chasis de la central Norte, y los puertos 0/5/0 a 0/5/7 tienen sus fibras conectadas hacia Las Acacias: ocho puertos, 64 casas por puerto, 512 en total. Si mañana se enciende una **ONT** (*Optical Network Terminal*, terminal de red óptica: el equipo que el cliente tiene en casa) en una de esas casas, la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central, la va a ver. Pero verla no basta para que el cliente navegue, hable por teléfono y mire la televisión. Falta decidir **por dónde** viaja cada uno de esos servicios dentro de la fibra compartida.

En la parte 1 del curso Fibra Ejemplo armó el equipo. En esta parte convierte sus planes comerciales en reglas dentro de la **PON** (*Passive Optical Network*, red óptica pasiva: la fibra que une un puerto de la OLT con sus casas), y la primera regla es la más básica: cada servicio de cada casa tiene su propio canal. Este capítulo presenta esos canales, el capítulo 5 explica cómo se reparten los turnos entre ellos y el capítulo 6 los escribe en perfiles que se aplican a miles de casas a la vez.

*Diagrama: **Dónde estamos.** De izquierda a derecha, la casa con su ONT, la fibra con el splitter (divisor óptico) y la OLT en la central Norte; a la derecha, atenuados, la agregación y el BNG (*Broadband Network Gateway*, la puerta de enlace que autentica a cada cliente de banda ancha), que son de otros capítulos y otros cursos. El tramo de fibra está ampliado: adentro se ven los canales de una casa, cuatro canales de servicio (los puertos GEM) agrupados en dos filas de subida (los T-CONT) que suben hacia la OLT y un canal de televisión que solo baja. Este capítulo vive dentro de ese tubo.* ([ver el diagrama](https://aaramirez.github.io/olt/04-gem-y-t-cont.html#04-diagrama-1))

## La analogía de la autopista

Antes de las siglas, un resumen de lo que ya sabes si leíste [«La PON por dentro»](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html), el capítulo 18 de *Cómo funciona un telco*: en una PON la bajada llega a todas las casas del puerto a la vez, y cada ONT se queda con lo suyo; la subida, en cambio, va por turnos que reparte la OLT, porque si dos casas transmitieran a la vez sus luces se mezclarían en el splitter. Ese capítulo presenta los puertos GEM y los T-CONT en un párrafo. Aquí los abrimos.

> **Imagínalo así.** Piensa en un barrio con una sola autopista de salida hacia la ciudad. Cada casa tiene su propio **carril de acceso** a la autopista, con un semáforo que controla una central de tránsito: cuando el semáforo de tu carril se pone en verde, los vehículos de tu casa entran a la autopista; cuando está en rojo, esperan en fila. Por ese carril salen vehículos distintos, cada uno con su patente: la camioneta de las compras (Internet), la ambulancia que no puede esperar (la voz) y la moto del técnico que viene a revisar la casa (la gestión). Una casa puede tener dos carriles, uno con prioridad para la ambulancia y la moto, y otro común para la camioneta. De vuelta, desde la ciudad, todos los vehículos entran al barrio por la misma calle, y en cada portón se mira la patente: si es tuya, entra; si no, sigue. Hay además un bus escolar, el de la televisión, que recorre todo el barrio y en el que se suben todos los que quieran.

La traducción es directa:

| En la autopista | En la PON |
|---|---|
| El carril de acceso de cada casa, con su semáforo | El **T-CONT** (*Transmission Container*, contenedor de transmisión): una fila de subida de la ONT a la que la OLT le da turnos |
| El número del carril, que usa la central de tránsito | El **Alloc-ID** (*Allocation Identifier*, identificador de asignación), el número con el que la OLT nombra cada T-CONT en sus turnos |
| Cada vehículo con su patente | Cada **puerto GEM** (*GEM port*), un canal lógico por servicio, con su número de puerto |
| La patente | El **GEM Port-ID** (identificador de puerto GEM), que va escrito en cada trozo de tráfico |
| El portón que mira la patente | La ONT, que en la bajada se queda solo con los puertos GEM que son suyos |
| El bus escolar del barrio | El puerto GEM **multicast** (multidifusión), compartido por todas las casas que miran televisión |

Hay tres ideas que la analogía deja claras y que vale la pena fijar. La primera: **el T-CONT es de subida**. Los semáforos existen porque la salida es compartida; en la bajada no hacen falta, porque la OLT es la única que transmite. La segunda: **los puertos GEM van en los dos sentidos** y viajan *dentro* de un T-CONT cuando suben. La tercera: **un T-CONT agrupa a uno o varios puertos GEM**, pero cada puerto GEM sale por un único T-CONT.

## El puerto GEM: un canal lógico por servicio

La sigla viene de **GEM** (*GPON Encapsulation Method*, método de encapsulado de GPON), la forma en que **GPON** (*Gigabit-capable PON*, PON con capacidad de gigabits, la tecnología de este curso) empaqueta el tráfico para mandarlo por la fibra. Lo que entra a la PON por un lado, por ejemplo una trama **Ethernet** (la norma de las redes cableadas IEEE 802.3) que sale de la computadora del cliente, se mete en una o varias **tramas GEM** (*GEM frames*) con una cabecera corta adelante. Esa cabecera mide 5 bytes y tiene cuatro campos:

- **PLI** (*Payload Length Indicator*, indicador de largo de la carga): cuántos bytes trae la trama.
- **Port-ID** (identificador de puerto): el número del puerto GEM, de 12 bits en GPON, es decir, del 0 al 4.095.
- **PTI** (*Payload Type Indicator*, indicador de tipo de carga): si es un trozo intermedio o el último de una trama más grande, porque GEM puede partir una trama en pedazos y la ONT o la OLT la vuelven a armar.
- **HEC** (*Header Error Control*, control de errores de la cabecera): un código que permite detectar y corregir errores en la propia cabecera.

*Diagrama: **La patente de cada trozo y el filtro de la bajada.** Arriba, una trama GEM: los 5 bytes de cabecera con sus cuatro campos y, a la derecha, la carga, que es la trama Ethernet del cliente. Abajo, la OLT difunde por el puerto PON una fila de tramas GEM con distintos Port-ID. Tres ONT las reciben todas; cada una deja pasar solo los Port-ID que la OLT le asignó (en verde) y descarta las demás (en gris). La trama del Port-ID multicast de la televisión pasa en las tres. Los números son de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/olt/04-gem-y-t-cont.html#04-diagrama-3))

El campo que importa para este capítulo es el **Port-ID**. En la bajada, la OLT manda por el puerto PON una sola corriente de tramas GEM que llega entera a todas las casas, y **cada ONT deja pasar solo las tramas cuyo Port-ID le asignaron**. Las demás las descarta sin mirarlas, y aunque las mirara no podría leerlas: la OLT puede cifrar, y en la práctica suele hacerlo, cada canal de bajada con **AES** (*Advanced Encryption Standard*, norma de cifrado avanzado) y una clave que solo conoce esa ONT. En la subida, la OLT lee el Port-ID de cada trama para saber a qué servicio pertenece y qué hacer con ella: por ejemplo, ponerle la etiqueta de la **VLAN** (*Virtual Local Area Network*, red de área local virtual) de Internet o la de voz, que es el tema del capítulo 7.

Por eso la regla de oro de los puertos GEM es esta: **el número de puerto GEM es único dentro de cada puerto PON.** Si dos casas del puerto 0/5/0 tuvieran el mismo Port-ID, las dos se quedarían con el tráfico de la otra. La OLT lleva la cuenta y no deja repetir. En otros puertos PON los números sí se pueden repetir, porque son fibras distintas.

### Un canal por servicio, y por qué

¿Por qué no mandar todo el tráfico de una casa por un único canal? Porque cada servicio tiene necesidades distintas, y el canal es la manera de tratarlos distinto:

- **La voz** manda poco, pero no puede esperar: un paquete de voz que llega tarde ya no sirve.
- **Internet** manda mucho y en ráfagas, y tolera unos milisegundos de espera.
- **La gestión**, el tráfico con el que el operador configura y vigila el equipo a distancia, es poco, pero tiene que llegar siempre, incluso cuando el cliente satura su conexión: es justo el momento en que atención quiere mirar el equipo.
- **La televisión** baja igual para muchas casas a la vez.

Con un canal por servicio, la OLT puede poner cada uno en la fila que le corresponde, contar su tráfico por separado y, si un servicio falla, el canal de los otros sigue intacto. Esa es la idea con la que cierra este capítulo.

Los puertos GEM no tienen velocidad propia en la subida: la velocidad la da el turno del T-CONT en el que viajan. En la bajada la OLT sí puede limitar o priorizar por puerto GEM, y eso se escribe en los perfiles de tráfico del capítulo 6.

### El puerto GEM de la televisión

Hay un puerto GEM especial que no pertenece a ninguna casa: el de la televisión **multicast**, la forma de mandar un mismo contenido a muchos receptores a la vez. La OLT manda cada canal de TV que alguien está viendo una sola vez por el puerto PON, en un puerto GEM que **todas** las ONT con televisión tienen habilitado. Por eso ese canal no se cifra con la clave de una casa: es de todas. Y por eso no tiene T-CONT: solo baja. El pedido de cambiar de canal sí sube, como un mensaje pequeño por un canal de subida de la casa; cómo la OLT lo escucha y decide qué copiar está en el capítulo 8.

## El T-CONT y su identificador: la cola de subida de cada ONT

Un **T-CONT** es una fila de subida dentro de la ONT, con un contrato de turnos. La ONT pone en esa fila las tramas GEM de los servicios que le tocan, y espera a que la OLT le dé el turno. La OLT no le da turnos a «la ONT 1» ni a «el Internet de la casa 1», sino a un número: el **Alloc-ID** de ese T-CONT.

Cada 125 microsegundos (millonésimas de segundo) la OLT publica en la bajada un **mapa de ancho de banda** (*bandwidth map*, o BWmap), que es la lista de turnos de subida del próximo instante: «Alloc-ID 257, transmite desde aquí hasta aquí; Alloc-ID 300, a continuación; Alloc-ID 412, después». Cada ONT busca en el mapa los Alloc-ID de sus T-CONT y, cuando llega su momento, vacía esa fila por la fibra. Cómo encajan esos turnos en el tiempo sin chocar, lo que se llama **TDMA** (*Time Division Multiple Access*, acceso múltiple por división de tiempo), es tema del curso [GPON: la red óptica pasiva](https://aaramirez.github.io/gpon/temario.html).

*Diagrama: **Los canales de una casa de Las Acacias.** A la izquierda, los servicios de la casa: Internet, voz, gestión y televisión. En el medio, dentro de la ONT, el puerto GEM de cada uno (GEM 1, 2 y 3) y las dos filas de subida: el T-CONT 1, asegurado (tipo 2), que lleva la voz y la gestión, y el T-CONT 2, de mejor esfuerzo (tipo 4), que lleva Internet. Las flechas verdes suben por la fibra hacia la OLT, cada una con el Alloc-ID de su T-CONT. Abajo, en línea punteada, el puerto GEM multicast de la TV baja desde la OLT sin pasar por ningún T-CONT. A la derecha, la OLT convierte cada GEM en una VLAN distinta (capítulo 7).* ([ver el diagrama](https://aaramirez.github.io/olt/04-gem-y-t-cont.html#04-diagrama-2))

### Cómo se numera

El Alloc-ID es un número de **12 bits en GPON**, del 0 al 4.095, y la norma UIT-T G.984.3 reparte ese rango así:

| Rango | Para qué |
|---|---|
| 0 a 253 | El Alloc-ID **por defecto** de cada ONT, igual a su número de ONT dentro del puerto (el **ONU-ID**, de *Optical Network Unit*, unidad de red óptica, el nombre que la norma le da a la ONT). Es la fila que lleva el canal de control **OMCI** (*ONT Management and Control Interface*, interfaz de gestión y control de la ONT), que se ve al final del capítulo, y los mensajes de control de la PON |
| 254 | Difusión: el turno abierto para que las ONT nuevas que todavía no tienen número respondan |
| 255 | Sin asignar |
| 256 a 4.095 | Los que la OLT **asigna** a los T-CONT de servicio |

En **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica de 10 gigabits), regida por la norma G.9807.1, la idea es la misma pero los números son más grandes: el Alloc-ID tiene 14 bits y los asignables van del 1.024 al 16.383; y el puerto GEM, que allí se llama **XGEM**, tiene un Port-ID de 16 bits.

Como el GEM Port-ID, **el Alloc-ID es único dentro de cada puerto PON**. Si la OLT le diera el mismo Alloc-ID a dos ONT, las dos transmitirían en el mismo turno y sus ráfagas chocarían en el splitter.

Aquí aparece una distinción que confunde a todo el que empieza. En los perfiles se habla de «T-CONT 1» y «T-CONT 2», de «GEM 1, 2 y 3». Esos son **índices locales**: «el primer T-CONT de esta ONT», «el tercer puerto GEM de esta ONT». Todas las casas de Las Acacias tienen un «T-CONT 1» y un «GEM 1». El número que viaja por la fibra, en cambio, el Alloc-ID y el GEM Port-ID, lo elige la OLT para cada casa y es distinto en cada una. El perfil dice **cuántos** canales y **de qué tipo**; la OLT pone **los números**.

### Lo que el T-CONT trae en su contrato

Cada T-CONT tiene un **tipo**, del 1 al 5, que dice qué turnos se le garantizan: fijos, asegurados, no asegurados, de mejor esfuerzo o una mezcla. Los tipos, por qué la voz va en uno y el Internet en otro, y cómo la OLT reparte los turnos según la demanda son el tema completo del capítulo 5. Para este capítulo basta saber que **los T-CONT no son todos iguales**: hay filas con prioridad y filas comunes, y por eso importa en cuál pones cada servicio.

Un detalle de capacidad: cada ONT admite un número limitado de T-CONT y de puertos GEM. Las ONT residenciales suelen aceptar del orden de ocho T-CONT y algunas decenas de puertos GEM; el número exacto está en la hoja de datos de cada modelo. Un perfil que pide más de lo que la ONT acepta no se puede aplicar, y es uno de los errores comunes del final del capítulo.

### Práctica (en la terminal): Encuentra los rangos de Alloc-ID y de puerto GEM en un modelo público

El **Broadband Forum**, el consorcio que escribe las normas de gestión de las redes de banda ancha, publica en GitHub los modelos de datos con los que se configuran las OLT modernas, escritos en **YANG** (*Yet Another Next Generation*), un lenguaje para describir configuraciones. Vas a descargar dos de esos archivos y buscar los rangos de números. Solo se lee un archivo público.

```
# Windows (PowerShell)
curl.exe -s https://raw.githubusercontent.com/BroadbandForum/yang/master/standard/interface/bbf-xpongemtcont-tcont-body.yang | Select-String "range is"
curl.exe -s https://raw.githubusercontent.com/BroadbandForum/yang/master/standard/interface/bbf-xpongemtcont-gemport-body.yang | Select-String "range is"

# macOS y Linux
curl -s https://raw.githubusercontent.com/BroadbandForum/yang/master/standard/interface/bbf-xpongemtcont-tcont-body.yang | grep "range is"
curl -s https://raw.githubusercontent.com/BroadbandForum/yang/master/standard/interface/bbf-xpongemtcont-gemport-body.yang | grep "range is"
```

1. En la salida del primer comando, busca la línea de G-PON y la de XGS-PON: es el rango de Alloc-ID que se puede asignar a un T-CONT.
2. En la del segundo, haz lo mismo con el rango de GEM Port-ID.
3. Compara las dos tecnologías.

**Qué observar:** para G-PON el Alloc-ID asignable va de 256 a 4.095, exactamente lo que deja libre la tabla de arriba después de los Alloc-ID por defecto, de difusión y sin asignar; para XGS-PON, de 1.024 a 16.383. El puerto GEM de G-PON cabe en 12 bits (hasta 4.095) y el de XGS-PON llega a 65.534, porque la tecnología nueva espera más casas y más servicios por puerto. Fíjate en que el archivo cita las cláusulas de las normas UIT-T de cada tecnología: el modelo de datos no inventa los números, los toma de la norma. Si el archivo cambió de lugar en el repositorio, busca su nombre en github.com/BroadbandForum/yang.

## Un cliente típico: Internet, voz, TV y gestión, cada uno con su canal

Fibra Ejemplo escribe ahora el diseño de canales que tendrán todas las casas de Las Acacias. Es el mismo para el plan de 200 y para el de 500 Mbps: lo que cambia entre los dos planes son los límites, no la cantidad de canales.

| Canal (índice local) | Servicio | Sentido | Va en | Por qué |
|---|---|---|---|---|
| T-CONT 1, tipo 2 (asegurado) | — | Subida | — | Fila con turnos garantizados para lo que no puede esperar |
| T-CONT 2, tipo 4 (mejor esfuerzo) | — | Subida | — | Fila común para el tráfico grande y tolerante |
| GEM 1 | Internet | Los dos | T-CONT 2 | Mucho tráfico en ráfagas; tolera esperar unos milisegundos |
| GEM 2 | Voz | Los dos | T-CONT 1 | Poco tráfico, pero no puede llegar tarde |
| GEM 3 | Gestión | Los dos | T-CONT 1 | Poco tráfico, y tiene que llegar aunque el cliente sature su conexión |
| GEM multicast | TV | Solo bajada | Ninguno | Compartido por todas las casas con TV del puerto; los T-CONT son de subida |

**¿Por qué tipo 4 para Internet y no tipo 3?** Las dos opciones son de las que se adaptan a la demanda. El tipo 3 da un pequeño piso garantizado y, encima, lo que sobre; el tipo 4 no garantiza nada, pero puede usar todo lo que quede libre hasta un máximo. Para un plan residencial de Las Acacias, un piso garantizado por casa para Internet obligaría a reservar capacidad para 64 casas que casi nunca suben a la vez, y la voz y la gestión ya tienen su turno asegurado en el T-CONT 1. Fibra Ejemplo elige el **tipo 4 con un máximo** para Internet (220 o 550 Mbps según el plan) y un tipo 2 con 2 Mbps asegurados para la voz y la gestión y guarda el tipo 3 para los planes empresariales, que pagan por un mínimo garantizado. El capítulo 5 muestra la diferencia con números.

Así se ve la segunda casa autorizada del puerto 0/5/0 de Las Acacias, la ONT 1, con la dirección completa **0/5/0/1** (marco 0, ranura 5, puerto 0, ONT 1; se cuenta desde 0, como en el capítulo 2). Los números de la columna de la derecha son de ejemplo: los elige la OLT.

| Canal | Número en la fibra (ejemplo) |
|---|---|
| Canal de gestión OMCI | Alloc-ID 1 (el de defecto, igual al ONU-ID) |
| T-CONT 1 (voz y gestión) | Alloc-ID 257 |
| T-CONT 2 (Internet) | Alloc-ID 258 |
| GEM 1 (Internet) | Port-ID 1001 |
| GEM 2 (voz) | Port-ID 1002 |
| GEM 3 (gestión) | Port-ID 1003 |
| GEM multicast (TV) | Port-ID 4000, el mismo en las 64 casas del puerto |

La vecina, la ONT 2 del mismo puerto, tendrá los mismos índices locales y otros números: Alloc-ID 259 y 260, Port-ID 1004 a 1006, por ejemplo. Y el mismo Port-ID 4000 para la televisión.

### Quién decide qué tráfico va a qué canal

Falta una pieza. Cuando el teléfono de la casa manda un paquete de voz, ¿cómo sabe la ONT que va al GEM 2 y no al GEM 1? Porque la ONT tiene reglas de clasificación: el tráfico que entra por el puerto de teléfono va al GEM 2; el tráfico de la propia ONT hacia el sistema de gestión, al GEM 3; el resto, al GEM 1. Esas reglas suelen apoyarse en la VLAN o en la prioridad de cada trama, y del lado de la OLT la regla inversa une cada GEM con su VLAN de salida: Internet con doble etiqueta y la etiqueta de zona 2010, voz en la VLAN 30, televisión en la 40 y gestión en la 50. Esa unión, el **puerto de servicio** (*service port*), es el tema del capítulo 7.

### Hay un canal más, que no se configura

Toda ONT tiene, además de los canales de servicio, un canal de control propio: el de OMCI, por el que la OLT le dice a la ONT qué canales crear. Ese canal viaja en el Alloc-ID por defecto de la ONT y en un puerto GEM reservado para eso. Nadie lo escribe en un perfil: aparece solo cuando la ONT se registra. No hay que confundirlo con el GEM 3 de gestión, que lleva el tráfico de un servidor de gestión remota, por ejemplo un **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), y que sí se configura.

> **Laboratorio interactivo: Arma los canales**
>
> Prende y apaga los dos T-CONT y los cuatro puertos GEM de una casa de Las Acacias, y elige en qué T-CONT viaja cada GEM. Mira en el dibujo cómo quedan las filas y en la lectura qué servicio funciona, cuál queda degradado y cuál deja de funcionar, en hora tranquila y en hora pico. Empieza con «Diseño de Las Acacias»; luego apaga el GEM 3, mueve la voz al T-CONT 2 en hora pico o apaga el T-CONT 1 entero.
>
> Simplificado: una casa con los canales del ejemplo del curso. El T-CONT 1 asegura 2 Mbps (perfil DBA-VOZ-GEST), suficientes para voz y gestión; el T-CONT 2 no garantiza nada, pero puede usar lo que sobra en el puerto. El pedido de cambiar de canal de TV también sube, pero por un canal de la casa: el capítulo 8 lo explica.
>
> Se usa en la página: https://aaramirez.github.io/olt/04-gem-y-t-cont.html#04-lab-1

## Cómo llega esta configuración a la ONT

Hasta aquí, todo lo que se describió se escribe en la OLT: el operador, desde la línea de comandos o desde un gestor, le dice qué T-CONT y qué puertos GEM tiene cada casa. Pero la ONT también tiene que saberlo: tiene que crear sus filas, saber qué Alloc-ID atender en el mapa y qué Port-ID dejar pasar. Esa información llega por dos caminos.

El primero es **PLOAM** (*Physical Layer Operations, Administration and Maintenance*, operación, administración y mantenimiento de la capa física), el canal de mensajes cortos con el que la OLT registra a la ONT, le da su número y le asigna los Alloc-ID. Es parte del funcionamiento básico de la PON y se ve en el curso de GPON.

El segundo es **OMCI**. Con mensajes de OMCI, definidos en la norma UIT-T G.988, la OLT le pide a la ONT que cree, una por una, las piezas que representan cada T-CONT, cada puerto GEM y cada regla de clasificación. Cómo se ven esos mensajes, qué entidades crea y por qué una ONT de una marca a veces no entiende a una OLT de otra es el tema del curso [ONT: el equipo en casa del cliente](https://aaramirez.github.io/ont/temario.html). Desde la OLT basta saber dos cosas:

- **La OLT es la que manda.** El perfil que se configura en la OLT es la única fuente de verdad; la ONT recibe una copia. Si alguien cambia algo en la ONT por otro camino, la OLT lo vuelve a escribir en la siguiente sincronización.
- **Si OMCI falla, los canales no existen.** Una ONT puede estar en línea, con buena potencia y su número asignado, y aun así no tener ningún canal de servicio porque la configuración por OMCI se detuvo a mitad de camino. En la pantalla del gestor suele verse como una ONT «en línea» pero «configuración fallida» o «sin sincronizar».

*Diagrama: **Cómo nacen los canales de una casa.** Tres participantes: el gestor de OLT o el operador, la OLT y la ONT; el tiempo corre hacia abajo. ① Cuando la ONT nueva aparece, la OLT le da por PLOAM su número en el puerto (ONU-ID). ② El operador la autoriza con su perfil, por ejemplo LINEA-500. ③ Por PLOAM, la OLT le asigna los Alloc-ID de sus T-CONT. Por OMCI le pide ④ crear los T-CONT con esos Alloc-ID, ⑤ crear los puertos GEM y unirlos a su T-CONT y ⑥ armar las reglas que mandan cada servicio a su GEM. ⑦ Desde ahí, la OLT incluye esos Alloc-ID en cada mapa de turnos y ⑧ la ONT sube por ellos. La flecha gris es la orden del operador; las verdes viajan dentro de la PON. A la derecha, las tres fases: registro, configuración y servicio.* ([ver el diagrama](https://aaramirez.github.io/olt/04-gem-y-t-cont.html#04-diagrama-4))

## Errores comunes: canales que faltan o que se cruzan

Casi todos los reclamos que vienen de los canales caen en unas pocas familias. Conocerlas ahorra horas al NOC (*Network Operations Center*, centro de operaciones de red) y a atención, porque cada una tiene un síntoma característico.

*Diagrama: **Cinco errores de canales y lo que siente el cliente.** Una tabla con cinco filas, una por error: el GEM de un servicio que falta, la voz en el T-CONT de Internet, el GEM unido a la VLAN equivocada, la ONT que no admite tantos canales y el GEM multicast que no está habilitado. En cada fila, los cuatro servicios de la casa: en naranja el afectado, en verde los que siguen funcionando; a la derecha, la frase con la que el reclamo llega a atención. Salvo cuando falla toda la configuración, el error toca un solo servicio.* ([ver el diagrama](https://aaramirez.github.io/olt/04-gem-y-t-cont.html#04-diagrama-5))

**El canal que falta.** Si el perfil no tiene el GEM de un servicio, o el GEM existe pero no está unido a ninguna VLAN en la OLT, ese servicio no funciona y los demás sí. El síntoma es muy claro: «el Internet anda, pero el teléfono no tiene tono», o «el Wi-Fi anda, pero no puedo cambiar la clave desde la aplicación», que suele ser el canal de gestión. La ONT aparece en línea y con buena potencia, y por eso a veces el caso rebota entre áreas.

**El canal en la fila equivocada.** Si la voz se pone en el T-CONT de Internet, todo funciona en las pruebas de la instalación y en las horas tranquilas. El problema aparece en la hora pico, cuando la fila de Internet se llena: los paquetes de voz esperan detrás de los del Internet y la llamada se entrecorta. Es el error más difícil de ver, porque no se nota de inmediato. El capítulo 5 lo reproduce en un laboratorio.

**Los canales cruzados.** Si en la OLT el GEM de voz queda unido a la VLAN de Internet, o al revés, el tráfico llega al equipo equivocado de la red: el pedido del teléfono va al servidor de Internet, que no lo entiende. El cliente ve un servicio que no funciona aunque «todo está configurado». Este cruce es frecuente cuando los canales se escriben a mano, y desaparece cuando se escriben en perfiles (capítulo 6).

**Más canales de los que la ONT admite.** Si el perfil pide cuatro T-CONT y la ONT acepta tres, la configuración por OMCI falla y la ONT queda en línea pero sin servicio. Pasa cuando se instala un modelo de ONT distinto del previsto, o con ONT viejas.

**La televisión sin su canal.** Si el GEM multicast no está habilitado en esa ONT, todo funciona menos la televisión en vivo: la pantalla del decodificador se queda en negro o congelada al elegir un canal, aunque el video a pedido, que viaja como Internet, sí funcione.

> **Un caso real.** Un operador FTTH (*Fiber To The Home*, fibra hasta el hogar) de la región empezó a recibir reclamos de llamadas entrecortadas en un barrio entero, siempre de noche. La red óptica estaba impecable y las ONT no mostraban errores. La pista vino de comparar: todas las casas con el problema se habían instalado en la misma semana, con un perfil escrito a mano para un modelo nuevo de ONT. En ese perfil la voz viajaba en el mismo T-CONT que Internet. De día las filas estaban vacías y la voz pasaba sin esperar; de noche, con las subidas de video de todo el barrio, esperaba. La corrección fue cambiar el perfil y reaplicarlo a esas casas, y desde entonces el operador revisa los perfiles nuevos con una lista de control antes de usarlos.

> **En la práctica.** Cuando un cliente dice que «anda todo menos una cosa», piensa en canales. Un servicio que falla solo, con los demás funcionando, casi nunca es la fibra: si la fibra fallara, fallaría todo. Es un canal que falta, que está unido a la VLAN equivocada o que viaja en la fila equivocada. Para atención la pregunta útil es «¿qué servicio funciona y cuál no?»; para el NOC, mirar en la OLT los canales de esa ONT y compararlos con los de una vecina que funciona.

La idea con la que cierra este capítulo es la que explica todos esos síntomas: **cada servicio viaja por su propio canal dentro de la fibra, y por eso puede fallar uno sin que fallen los demás.**

### Pruébate

- **¿Cuál es la diferencia entre un puerto GEM y un T-CONT?**
  Respuesta: El puerto GEM es un canal lógico por servicio, en los dos sentidos, identificado por su Port-ID. El T-CONT es una fila de subida de la ONT, identificada por su Alloc-ID, a la que la OLT le da turnos; uno o varios GEM viajan dentro de un T-CONT.
- **¿Por qué el GEM de la televisión no tiene T-CONT?**
  Respuesta: Porque el T-CONT es una fila de subida y la televisión multicast solo baja. La OLT la manda una vez por el puerto PON en un GEM que todas las ONT con TV dejan pasar.
- **Dos casas del mismo puerto PON tienen ambas un «GEM 1». ¿Es un error?**
  Respuesta: No. «GEM 1» es un índice local del perfil. El número que viaja por la fibra, el GEM Port-ID, lo elige la OLT y es distinto en cada casa del mismo puerto.
- **¿Qué rango de Alloc-ID puede asignar una OLT GPON a los T-CONT de servicio?**
  Respuesta: Del 256 al 4.095. Del 0 al 253 son los Alloc-ID por defecto de cada ONT, el 254 es de difusión y el 255 queda sin asignar.
- **Un cliente navega bien pero su teléfono no tiene tono, y la ONT está en línea con buena potencia. ¿Qué revisarías primero?**
  Respuesta: Los canales de voz de esa ONT: que exista el GEM de voz, que esté en su T-CONT y que en la OLT esté unido a la VLAN de voz.
- **¿Por qué Fibra Ejemplo pone la voz y la gestión en un T-CONT asegurado y no en el de Internet?**
  Respuesta: Porque necesitan llegar a tiempo aunque la conexión esté saturada. En el T-CONT de mejor esfuerzo esperarían detrás del tráfico de Internet en la hora pico.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un bit y por qué un campo de 12 bits permite exactamente 4.096 valores distintos?
   Pista: busca «potencias de 2 número de combinaciones».
2. ¿Cómo funciona el cifrado AES y qué significa que la clave sea de 128 bits?
3. ¿Qué es YANG y por qué los operadores lo prefieren para configurar equipos de red frente a la línea de comandos?
   Pista: busca «NETCONF YANG modelo de datos».
4. ¿Cómo se llaman los equivalentes del T-CONT y del puerto GEM en EPON, la familia de PON del IEEE?
   Pista: busca «EPON LLID».
5. ¿Qué es un código de detección y corrección de errores, como el HEC, y por qué no basta con detectar el error?
   Pista: busca «código BCH corrección de errores».

### Para saber más

- [La PON por dentro, capítulo 18 de Cómo funciona un telco](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html) · lectura
- [Recomendación UIT-T G.984.3: la capa de convergencia de transmisión de GPON](https://www.itu.int/rec/T-REC-G.984.3) · norma
- [Recomendación UIT-T G.988: OMCI](https://www.itu.int/rec/T-REC-G.988) · norma
- [Modelos YANG del Broadband Forum, con los de T-CONT y puertos GEM (inglés)](https://github.com/BroadbandForum/yang) · referencia
