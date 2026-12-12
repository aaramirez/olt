---
titulo: "La TV en la OLT: multicast, IGMP y el cambio de canal"
curso: "OLT: la cabecera de la red de fibra"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/olt/08-tv-en-la-olt.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La TV en la OLT: multicast, IGMP y el cambio de canal

*El sábado de la final, trescientos televisores de Las Acacias miran el mismo partido. La OLT, el equipo de la central que atiende las fibras del barrio, no manda trescientas copias: manda una por puerto PON, cada fibra que sale de ella hacia un grupo de casas, y solo a los puertos donde alguien lo pidió. Este capítulo explica cómo lo sabe, qué configura Fibra Ejemplo para lograrlo y por qué ahí se decide si el cambio de canal es rápido o lento.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/olt/08-tv-en-la-olt.html.

Es sábado y se juega la final del campeonato. En Las Acacias, a las ocho de la noche, trescientos televisores están en el canal de deportes. Si cada decodificador recibiera su propia copia del partido, a 8 Mbps cada una, por el enlace de subida de la **OLT** (*Optical Line Terminal*, terminal de línea óptica) bajarían 2,4 Gbps de un solo canal, y cada puerto **PON** (*Passive Optical Network*, red óptica pasiva: la fibra que sale de la OLT y se reparte entre unas 64 casas) cargaría con unas cuarenta copias idénticas del mismo partido. No pasa nada de eso. Por el enlace de subida baja **una** copia, y la OLT la repite **una vez por cada puerto PON** donde alguien la está mirando: como mucho, ocho copias para todo el barrio.

Ese ahorro no es automático. Depende de que la OLT sepa, en todo momento, qué canal pidió cada casa, de que mande cada canal solo por los puertos que lo necesitan y de que deje de mandarlo apenas el último televisor de un puerto cambie de canal. Si alguna de esas tres cosas falla, el barrio lo nota: la imagen se congela, el cambio de canal tarda o el Internet de todos se pone lento en pleno partido. Este capítulo abre ese trabajo.

*Diagrama: **Una copia por puerto, no una por casa.** Dos mitades. A la izquierda, sin multicast: la cabecera manda una copia del partido por cada televisor, y el enlace de subida y cada puerto PON cargan con todas. A la derecha, con multicast en la OLT: por el enlace de subida baja una sola copia; la OLT la repite solo hacia los puertos 0/5/0 a 0/5/7 que tienen al menos un televisor en el partido; dentro de cada puerto, la luz llega a todas las **ONT** (*Optical Network Terminal*, terminal de red óptica, el equipo de fibra de cada casa) y cada una deja pasar el canal solo si su decodificador lo pidió. Debajo, la cuenta para 300 televisores en 8 puertos: 300 copias contra 8.* ([ver el diagrama](https://aaramirez.github.io/olt/08-tv-en-la-olt.html#08-diagrama-1))

## Multicast e IGMP en una línea

La televisión por IP, el multicast e IGMP se explican desde cero en «Televisión por IP», el [capítulo 23 de *Cómo funciona un telco*](https://aaramirez.github.io/telco/23-television-por-ip.html). El resumen en una línea es este: **la TV en vivo se manda una sola vez y la red la copia solo donde se divide el camino, hacia quien la pidió; y para pedirla, el decodificador usa IGMP.**

Con un poco más de detalle. **Multicast** (multidifusión) es la forma de enviar en la que el destino no es una máquina sino un **grupo** (*group*): todos los que están mirando un canal. Cada canal tiene su dirección de grupo, del rango `224.0.0.0` a `239.255.255.255`; muchos operadores usan las que empiezan con `239` o, con fuente específica, las que empiezan con `232`. En Fibra Ejemplo, el canal de deportes es el grupo `239.1.1.11`.

El **decodificador** (*set-top box*), el equipo que va conectado al televisor, pide y deja canales con **IGMP** (*Internet Group Management Protocol*, protocolo de gestión de grupos de Internet). Son pocos mensajes, y cada uno tiene un número de tipo que se ve en cualquier captura:

| Mensaje | Tipo | Quién lo manda | Qué dice |
|---|---|---|---|
| Consulta (*Membership Query*) | `0x11` | el equipo de la red | «¿quién sigue mirando algo?», o «¿alguien sigue en este canal?» |
| Informe (*Membership Report*) de la versión 2 | `0x16` | el decodificador | «quiero el grupo `239.1.1.11`», y la respuesta a cada consulta |
| Abandono (*Leave Group*) | `0x17` | el decodificador | «ya no quiero ese grupo» |
| Informe de la versión 3 | `0x22` | el decodificador | lo mismo que el informe, con la lista de fuentes aceptadas |

Hay dos versiones en uso. **IGMPv2** (**RFC** 2236, de 1997; las RFC, *Request for Comments* o «pedido de comentarios», son las normas de Internet) es la más sencilla y la que todavía usan muchos decodificadores. **IGMPv3** ([RFC 3376](https://www.rfc-editor.org/rfc/rfc3376), de 2002) agrega algo importante: el decodificador puede decir no solo qué grupo quiere, sino **de qué fuente** lo acepta. Eso permite el multicast de fuente específica y evita que cualquiera que mande tráfico a ese grupo se meta en el canal. Los informes de la versión 3 van todos a una dirección fija, `224.0.0.22`, y pueden llevar varios grupos a la vez. Las OLT del mercado entienden las dos, y conviene que la OLT y los decodificadores estén de acuerdo en cuál usan.

> **Imagínalo así.** Piensa en un repartidor de diarios que atiende a varios edificios. En cada edificio, la mesa del vestíbulo es de todos: lo que el repartidor deja ahí, lo ve cualquier vecino que pase. El repartidor no deja un diario por apartamento; deja **un** ejemplar de cada diario que alguien del edificio pidió, y lleva una libreta con quién pidió qué. Cada portero de apartamento deja entrar solo el diario que su dueño encargó. Cuando el último vecino de un edificio cancela un diario, el repartidor lo borra de su libreta y deja de llevarlo a ese vestíbulo. Y de vez en cuando toca el timbre general para preguntar: «¿alguien sigue leyendo esto?».

El repartidor es la OLT; cada edificio es un puerto PON, cuya luz llega a todas las casas; el portero de cada apartamento es la ONT; la libreta es la tabla de grupos de la OLT, y el timbre es la consulta de IGMP.

### Práctica (en la terminal): Levanta la mano tú mismo: únete a un grupo multicast

Vas a hacer lo que hace un decodificador al elegir un canal: pedirle al sistema operativo que se una a un grupo multicast. Tu computadora mandará un informe IGMP a tu red local, que es inofensivo, y no recibirá ningún video, porque nadie transmite a ese grupo. Necesitas Python 3. Guarda este programa como `canal.py`:

```
import socket, struct, time
canal = "239.1.1.11"
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.bind(("", 5004))
pedido = struct.pack("4s4s", socket.inet_aton(canal), socket.inet_aton("0.0.0.0"))
s.setsockopt(socket.IPPROTO_IP, socket.IP_ADD_MEMBERSHIP, pedido)
print("Viendo el canal", canal, "durante 60 segundos...")
time.sleep(60)
s.close()
print("Canal cerrado")
```

Ejecútalo en una terminal y, mientras corre, mira en otra los grupos a los que está unida tu computadora:

```
# Windows
python canal.py
netsh interface ipv4 show joins

# macOS
python3 canal.py
netstat -g

# Linux
python3 canal.py
ip maddr show
```

1. Con el programa corriendo, busca `239.1.1.11` en la lista del segundo comando. Anota en qué interfaz aparece.
2. Espera a que el programa diga «Canal cerrado» y vuelve a ejecutar el segundo comando.
3. Si tienes Wireshark, captura en tu interfaz con el filtro `igmp` mientras corres el programa otra vez.

**Qué observar:** mientras el programa corre, el grupo `239.1.1.11` aparece en la lista; cuando termina, desaparece. En Windows puede quedar unos 20 segundos con «Referencias 0» antes de irse. En Wireshark verás el informe que manda tu computadora al empezar y el abandono, o un informe de la versión 3 que cambia de lista, al terminar. Es exactamente lo que hace un decodificador al cambiar de canal: el sistema operativo avisa a la red, y algún equipo de la red, en Fibra Ejemplo la OLT, toma nota. En casa nadie transmite el canal, así que no llega nada; en algunas redes con varias interfaces, el grupo puede aparecer en una que no esperabas.

## La VLAN de multicast

En el capítulo 7, Fibra Ejemplo le dio a Internet una **VLAN** (*Virtual Local Area Network*, red de área local virtual: una red separada por una etiqueta) por cliente. Con la TV no puede hacer lo mismo: si cada casa recibiera el partido por su propia VLAN, la OLT tendría que mandar una copia por casa, y se perdería todo el ahorro. Por eso la TV va en una **VLAN de multicast** (*multicast VLAN*) compartida, en modelo N:1: en Fibra Ejemplo, la **VLAN 40**. Por ella bajan desde la cabecera todos los canales que alguien pidió, y por ella suben, hacia la red, los pedidos IGMP.

Del lado de la PON pasa algo parecido. La TV no viaja por los canales GEM de cada cliente, los canales que **GPON** (*Gigabit-capable PON*, la PON de gigabits) abre dentro de la fibra con su método de encapsulado (*GPON Encapsulation Method*, de ahí la sigla **GEM**), sino por un **GEM multicast** (*multicast GEM port*): un solo canal por puerto PON, **solo de bajada** y **compartido por todas las ONT** del puerto. TR-156, el informe del Broadband Forum que el capítulo 7 presentó, lo pide así: la red debe poder mandar todo el tráfico de la VLAN de multicast por un único GEM multicast. Tiene dos consecuencias que conviene conocer:

- **No va cifrado.** El tráfico de cada cliente baja cifrado con una clave propia de su ONT, pero una sola copia no puede ir cifrada con la clave de cada ONT del puerto, hasta sesenta y cuatro distintas. El cifrado de GPON se apaga en el GEM multicast. La protección de los canales pagos no está ahí: la pone la cabecera, que cifra el video para que solo los decodificadores con derechos lo puedan ver.
- **Las ONT tienen que filtrar.** Como la luz llega a todas, cada ONT recibe todos los canales del puerto, y debe dejar pasar hacia su decodificador solo los que este pidió. La OLT le indica a cada ONT qué grupos tiene permitidos (por ejemplo, los del paquete básico o los del paquete con deportes) y la ONT escucha los pedidos IGMP de su casa. Cómo recibe la ONT esa configuración está en el curso [ONT: el equipo en casa del cliente](https://aaramirez.github.io/ont/temario.html).

¿Y por dónde sube el pedido del decodificador, si el GEM multicast es solo de bajada? Por uno de los canales de subida de la propia casa: TR-156 dice que los mensajes IGMP de subida usan un GEM bidireccional del cliente. La OLT los reconoce, los compara con la lista de grupos permitidos para esa casa y, si el grupo está en la lista, los pasa a la VLAN 40. A esa función, unir los pedidos que llegan de cada cliente con la VLAN de multicast, algunas marcas le dicen registro en la VLAN de multicast (*Multicast VLAN Registration*, MVR). Si el grupo no está permitido, el pedido se descarta en silencio y el canal no llega: es la forma de impedir que una casa con el paquete básico vea el canal de estreno.

*Diagrama: **El camino de la TV en Fibra Ejemplo.** De derecha a izquierda, la bajada: la cabecera codifica y cifra cada canal y lo manda a su grupo multicast; el core lo reparte con **PIM** (*Protocol Independent Multicast*, multicast independiente del protocolo, el que usan los routers para llevar cada canal solo hacia donde se pidió); la agregación lo entrega a la OLT por la VLAN 40; la OLT lo copia al GEM multicast de cada puerto PON que lo pidió; cada ONT deja pasar solo los grupos de su decodificador. De izquierda a derecha, en línea punteada, la subida: el pedido IGMP del decodificador sube por un canal propio de la casa, la OLT lo revisa contra la lista de grupos permitidos y lo pasa a la VLAN 40. El video en morado; los pedidos, en azul.* ([ver el diagrama](https://aaramirez.github.io/olt/08-tv-en-la-olt.html#08-diagrama-2))

## La OLT que escucha (snooping) o que responde en nombre de la red (proxy)

Para saber a qué puerto mandar cada canal, la OLT tiene que enterarse de los pedidos IGMP. Hay dos formas de hacerlo, y las dos aparecen en la configuración de cualquier OLT.

**IGMP snooping** («espiar IGMP»). La OLT deja pasar los mensajes IGMP hacia la red tal como vienen, pero los **lee** al pasar y anota en su **tabla de grupos** (*group table*) qué puerto y qué ONT pidieron qué grupo. Con esa tabla, manda cada canal solo hacia donde se pidió. Es lo que hace cualquier switch moderno con multicast, y la [RFC 4541](https://www.rfc-editor.org/rfc/rfc4541) de la **IETF** (*Internet Engineering Task Force*, grupo de trabajo de ingeniería de Internet, que publica las RFC) reúne cómo deben comportarse los equipos que lo hacen. Su problema en una OLT grande es el volumen: si 500 decodificadores contestan cada consulta, los 500 informes suben hasta el router de la red.

**IGMP proxy** (intermediario IGMP). La OLT ya no deja pasar los mensajes: los **contesta ella**. Hacia abajo, hacia las casas, se comporta como si fuera el router: hace las consultas y recibe los informes. Hacia arriba, hacia la red, se comporta como si fuera un solo decodificador muy grande: pide cada grupo **una vez**, en nombre de todas sus casas, y lo deja solo cuando la última casa lo dejó. Está descrito en la [RFC 4605](https://www.rfc-editor.org/rfc/rfc4605). TR-101, el otro informe del Broadband Forum que presentó el capítulo 7, define una variante intermedia que muchas OLT usan, el **snooping con informe por intermediario** (*snooping with proxy reporting*), que hace tres cosas: resume los informes (sube uno por grupo, solo cuando entra el primer televisor), resume los abandonos (sube uno solo cuando sale el último) y no les reenvía a las casas las consultas que no les tocan.

*Diagrama: **Pedir un canal y dejarlo, con la OLT como intermediaria.** Cinco participantes: el decodificador de la casa A, el de la casa B (las dos en el puerto 0/5/3), la OLT, la agregación y el router de la red; el tiempo corre hacia abajo. ① La casa A pide el grupo 239.1.1.11. ② Como es el primer televisor de toda la OLT en ese canal, la OLT lo pide hacia arriba, en su propio nombre. ③ El canal baja por la VLAN 40 y la OLT lo copia al GEM multicast del puerto 0/5/3. ④ La casa B pide el mismo canal: la OLT solo la anota; hacia arriba no sube nada. ⑤ El router consulta y la OLT contesta una sola vez por todas. ⑥ La casa A deja el canal: la OLT pregunta en el puerto o, con salida inmediata, la borra de inmediato; como B sigue, el canal sigue. ⑦ La casa B lo deja: era la última, la OLT deja de copiarlo en el puerto y ⑧ avisa hacia arriba. Las flechas azules son IGMP; la morada, el video.* ([ver el diagrama](https://aaramirez.github.io/olt/08-tv-en-la-olt.html#08-diagrama-3))

La diferencia se nota en dos lugares. Hacia la red, el proxy reduce los mensajes de miles a unos pocos, lo que alivia al router y acelera la respuesta. Y en el cambio de canal, la OLT puede cortar un canal en cuanto recibe el abandono, sin esperar, porque sabe exactamente qué ONT lo estaba mirando. Esa función se llama **salida inmediata** (*immediate leave* o *fast leave*): TR-101 la pide al nodo de acceso, y TR-156 también a la ONT.

Sin salida inmediata, la OLT hace lo que dice IGMPv2: al recibir un abandono, manda una consulta específica por ese grupo y espera a ver si alguien más del puerto contesta. Con los valores que la norma trae de fábrica, son dos consultas separadas por un segundo, así que el canal viejo sigue bajando unos dos segundos después de que el televisor lo dejó. Parece poco, pero cuando cien casas hacen zapping a la vez en el entretiempo, cada una arrastra por un momento dos canales en lugar de uno.

### Práctica (en el navegador): Lee una conversación IGMP real en Wireshark

Vas a abrir una captura pública de ejemplo con tráfico IGMP de la versión 2 y reconocer las consultas y los informes. Necesitas **Wireshark** ([wireshark.org](https://www.wireshark.org/download.html)). Solo se abre un archivo; no se captura nada.

1. Descarga [IGMP-dataset.pcap](https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/IGMP-dataset.pcap) de la página de capturas de ejemplo de Wireshark y ábrelo.
2. Escribe el filtro `igmp.type == 0x11` para ver solo las consultas. Mira su dirección de destino y anota la hora de dos consultas seguidas.
3. Cambia el filtro a `igmp.type == 0x16` para ver los informes. Despliega uno y busca el campo *Multicast Address*.
4. En *Estadísticas* → *Conversaciones* (o con el filtro `igmp.maddr == 239.255.255.250`), mira cuántas veces se informa cada grupo.

**Qué observar:** las consultas generales van a `224.0.0.1`, «todos los equipos», y llevan el grupo `0.0.0.0`, que quiere decir «cualquier grupo»; después de cada una llegan informes de los equipos que siguen interesados, uno por grupo. Compara el tiempo entre consultas con los 125 segundos que la [RFC 2236](https://www.rfc-editor.org/rfc/rfc2236) trae de fábrica: quien administra la red puede cambiarlo. Algunos grupos se repiten una y otra vez porque se renuevan en cada consulta: así es como la red sabe que alguien sigue mirando. En esta captura no hay abandonos: muchos equipos dejan que el grupo venza solo.

## Copiar el canal solo hacia los puertos PON que lo piden

Con la tabla de grupos armada, la OLT copia. Vale la pena ver **dónde** se hace cada copia del partido, porque hay varios niveles:

1. **En la red, hasta la OLT:** una copia. Los routers del core, con PIM, la llevan solo hasta las OLT que la pidieron.
2. **En la OLT, hacia los puertos PON:** una copia por cada puerto que tiene al menos un televisor en ese canal. Si en el puerto 0/5/3 hay cuarenta casas mirando el partido, sigue siendo una copia.
3. **En el puerto PON, hacia las ONT:** ninguna copia. La luz llega a todas por la física del splitter, sin costo.
4. **En la ONT, hacia sus decodificadores:** una copia por cada decodificador de la casa que lo pidió.

La tabla de grupos de la OLT, durante el partido, se parece a esto:

| Grupo | Canal | Puertos PON | ONT que lo pidieron |
|---|---|---|---|
| `239.1.1.11` | deportes | los ocho, del 0/5/0 al 0/5/7 | 0/5/0/3, 0/5/0/17, 0/5/1/2 … (296 en total) |
| `239.1.1.10` | noticias | 0/5/3 | 0/5/3/40 |
| `239.1.1.25` | películas | 0/5/5 | 0/5/5/8, 0/5/5/51 |

Esa tabla dice dos cosas a la vez. Para la copia, mira la tercera columna: deportes sale por los ocho puertos, noticias por uno y películas por uno. Para el control, mira la cuarta: cuando la ONT 0/5/3/40 deje noticias, la OLT sabe que era la única del puerto y puede cortarlo en el acto.

¿Y si la OLT no hiciera snooping ni proxy? Entonces trataría el multicast como trata un switch común el tráfico de destino desconocido: lo copiaría por **todos** los puertos de la VLAN 40. Cada canal que pidió cualquier casa de la OLT bajaría por todos los puertos PON, aunque en ese puerto nadie lo mire. Con pocos canales no se nota; en una noche de muchos canales, los puertos se llenan de televisión que nadie ve, y lo que se queda sin lugar es el Internet de los vecinos. Pruébalo.

> **Laboratorio interactivo: El partido en el barrio**
>
> Ocho puertos PON de Las Acacias con seis casas de muestra cada uno. Toca una casa para encender su televisor y cambiarle el canal (deportes, noticias o películas), o usa los botones para llenar el barrio a la hora del partido. Elige cómo trabaja la OLT: una copia por televisor, multicast sin snooping o multicast con snooping. Mira cuántas copias de cada canal baja por cada puerto, cuántas llegan por el enlace de subida y qué parte del puerto se lleva la TV.
>
> Cada puerto real tiene 64 casas; aquí se muestran 6 de muestra. Un puerto GPON tiene 2.488 Mbps de bajada para todo: TV e Internet.
>
> Se usa en la página: https://aaramirez.github.io/olt/08-tv-en-la-olt.html#08-lab-1

## Cuántos canales a la vez por puerto

Un puerto GPON tiene 2,5 Gbps de bajada (2,488 para ser exactos), compartidos por todas sus casas. La TV multicast sale de ese mismo total: lo que ocupan los canales no lo puede usar Internet. Así que vale la pena hacer la cuenta para un puerto de Las Acacias, con 64 casas:

- Un canal en alta definición, codificado como la mayoría de los canales de hoy, ocupa unos **8 Mbps**; uno en 4K con un códec moderno, unos **25 Mbps**.
- Lo que importa no es cuántos televisores hay encendidos, sino **cuántos canales distintos** se miran en el puerto. Cuarenta casas en el partido son un canal.
- En una noche normal, en un puerto de 64 casas se miran a la vez entre 10 y 30 canales distintos: entre 80 y 240 Mbps en alta definición, menos del 10 % del puerto.
- El peor caso posible, cada televisor en un canal distinto, con dos decodificadores por casa, serían 128 canales: unos 1.000 Mbps, el 41 % del puerto. Es muy improbable, pero no imposible si el operador tiene una grilla grande.

*Diagrama: **Cuánto del puerto se lleva la TV.** Cuatro barras horizontales, cada una del largo de un puerto GPON de 2,488 Gbps de bajada. En morado, lo que ocupa la TV multicast; en gris, lo que queda para Internet. Noche del partido: 3 canales, 24 Mbps, casi nada. Noche normal: 25 canales, 200 Mbps, el 8 %. Peor caso en alta definición: 128 canales, unos 1.000 Mbps, el 41 %. El mismo peor caso con la mitad de los canales en 4K: unos 2.100 Mbps, el 85 %, y el Internet del puerto se queda casi sin espacio. A la derecha, el límite de ancho de banda de multicast que Fibra Ejemplo configura en cada puerto.* ([ver el diagrama](https://aaramirez.github.io/olt/08-tv-en-la-olt.html#08-diagrama-4))

Por eso las OLT dejan poner **límites**, y TR-101 pide al menos uno:

- **Grupos simultáneos por puerto de usuario.** Cuántos canales a la vez puede pedir cada ONT. Tiene sentido igualarlo al número de decodificadores contratados: una casa con dos decodificadores no necesita veinte canales abiertos. También protege contra un equipo mal configurado o malicioso que pida cientos de grupos.
- **Ancho de banda de multicast por puerto PON.** Un tope para la suma de canales del puerto. Para aplicarlo, la OLT tiene que saber cuánto ocupa cada canal, así que se le carga una lista con el caudal de cada grupo. Cuando un pedido haría pasar el tope, la OLT lo rechaza: a esa decisión se le llama **control de admisión** (*admission control*).
- **Lista de grupos permitidos por cliente**, la que ya apareció en la sección de la VLAN de multicast, que de paso impide pedir grupos que no existen.

El control de admisión es una decisión de negocio disfrazada de parámetro técnico. Si el tope es bajo, el Internet del barrio queda protegido, pero alguna noche un televisor verá un mensaje de «canal no disponible». Si es alto, nadie ve ese mensaje, pero en una noche rara el Internet del puerto se aprieta. Fibra Ejemplo lo pone en 600 Mbps por puerto: unos 75 canales distintos en alta definición, muy por encima de lo que se ve en una noche normal, y deja libre más de las tres cuartas partes del puerto. Con **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica de 10 gigabits), cuya bajada es de 10 Gbps, la cuenta se vuelve mucho más holgada.

## Los reclamos típicos: canal congelado o que tarda en cambiar

Los problemas de TV que nacen en la OLT tienen síntomas reconocibles. Esta tabla resume los más comunes y dónde mirar:

| Lo que dice el cliente | Causa probable en la OLT o su entorno | Qué mirar |
|---|---|---|
| «Se congela a los pocos minutos de elegir el canal, y vuelve si cambio y regreso» | Nadie hace consultas en la VLAN 40: la entrada del grupo vence y la OLT corta el canal | Si hay un consultador (*querier*) en la VLAN 40 o si la OLT trabaja como proxy y hace sus propias consultas |
| «El cambio de canal tarda cada vez más; si reinicio el decodificador, se arregla» | Los abandonos no se procesan y los canales viejos siguen bajando hasta llenar el límite de grupos | La tabla de grupos de esa ONT: cuántos grupos tiene abiertos; si la salida inmediata está activa |
| «Algunos canales dicen "no disponible", otros andan» | Se alcanzó el tope de grupos por ONT o el de ancho de banda del puerto | Contadores de pedidos rechazados del puerto y de la ONT |
| «Un canal no aparece nunca, los otros sí» | El grupo no está en la lista de permitidos de ese cliente o de esa VLAN de multicast | La lista de grupos del perfil de multicast del cliente |
| «En toda la zona se pixela la TV y el Internet anda lento» | Multicast sin snooping, o un puerto lleno de canales | Uso de bajada del puerto PON y si el snooping está activo en la VLAN 40 |
| «Se congela un solo canal en todas las casas» | El problema no es la OLT: es la cabecera o el core | Si otras OLT tienen el mismo canal mal; va al NOC (*Network Operations Center*, centro de operaciones de la red) |

El primer caso merece una explicación, porque confunde a todos. En IGMP, un equipo que lleva una tabla de grupos da por vencida una entrada si no oye ningún informe durante el **intervalo de pertenencia** (*Group Membership Interval*), que con los valores de fábrica de IGMPv2 es de 260 segundos: dos consultas de 125 segundos más 10 de margen. Los decodificadores solo mandan informes cuando alguien les pregunta. Si en la VLAN 40 nadie pregunta, porque el router que debía hacerlo no está configurado o porque la OLT es nueva y nadie activó la función, el decodificador pide el canal una vez, nadie le vuelve a preguntar, y a los cuatro minutos y pico la entrada vence y el canal se corta. El cliente cambia de canal y regresa, con lo que manda otro informe, y vuelve a ver… durante otros cuatro minutos.

Mira esos relojes en acción.

> **Laboratorio interactivo: El reloj de IGMP**
>
> Una casa de Las Acacias enciende el partido en el minuto 0 y cambia a noticias en el minuto 5. Activa o desactiva quién hace las consultas en la VLAN 40, la salida inmediata en la OLT y si el decodificador manda el abandono al cambiar de canal. Mira en la línea de tiempo cuándo baja cada canal por el puerto, cuándo se congela la imagen y cuánto tiempo arrastra el puerto dos canales en lugar de uno.
>
> Valores de fábrica de IGMPv2 (RFC 2236): consulta cada 125 s, intervalo de pertenencia de 260 s, y sin salida inmediata dos consultas específicas separadas por 1 s. En la línea de tiempo, la espera de 2 s se dibuja más ancha para que se vea. En la fila «Imagen», verde es imagen normal y naranja, congelada.
>
> Se usa en la página: https://aaramirez.github.io/olt/08-tv-en-la-olt.html#08-lab-2

> **Un caso real.** Un operador FTTH de la región encendió una OLT nueva en un barrio y, a los pocos días, empezaron los reclamos: la TV se congelaba «cada cuatro o cinco minutos», siempre en los clientes de esa OLT y en ningún otro lado. Los técnicos cambiaron decodificadores y revisaron potencias, todo sin resultado. La clave estaba en el reloj: los cortes ocurrían unos cuatro minutos después de cada cambio de canal. En las OLT antiguas, la función de proxy hacía las consultas; en la nueva, la plantilla dejaba la VLAN de multicast en snooping puro, y el router de la red no consultaba en esa VLAN. Activar el proxy en la plantilla, y aplicarla a todas las OLT de ese modelo, terminó con los reclamos.

> **En la práctica.** «Se congela la TV pero el Internet anda» es, casi siempre, un asunto de multicast y no de luz. Para atención, dos preguntas ordenan el caso: ¿le pasa en todos los canales o en uno?, y ¿le pasa a un cliente o a toda una zona? Un solo cliente, todos los canales: decodificador, cable o la configuración multicast de su ONT. Toda una zona, todos los canales: la VLAN 40 o la configuración IGMP de la OLT. Un solo canal en todas partes: la cabecera. Y si el corte llega siempre unos cuatro minutos después de cambiar de canal, ya sabes qué reloj mirar.

La idea con la que cierra este capítulo es la que ordena toda la TV en la red de acceso: **la OLT copia el canal lo más cerca posible de quien lo ve: una sola copia por puerto, no una por casa.**

### Pruébate

- **¿Cuántas copias del partido baja la OLT si 40 casas lo miran en el puerto 0/5/3 y 10 en el 0/5/6?**
  Respuesta: Dos: una por cada puerto PON con al menos un televisor en ese canal. Por el enlace de subida llega una sola.
- **¿Por qué la TV no puede viajar en la VLAN 1:1 de Internet de cada cliente?**
  Respuesta: Porque la OLT tendría que mandar una copia por casa y se perdería el ahorro del multicast; por eso usa una VLAN de multicast compartida, N:1.
- **¿Por qué el GEM multicast no va cifrado y quién protege entonces los canales pagos?**
  Respuesta: Porque una sola copia compartida por todas las ONT no puede ir cifrada con la clave de cada una; los canales pagos los protege el cifrado que aplica la cabecera al video.
- **¿Qué diferencia hay entre IGMP snooping y proxy en la OLT?**
  Respuesta: Con snooping, la OLT deja pasar los mensajes IGMP y los lee para armar su tabla; con proxy, los contesta ella: hace las consultas hacia las casas y pide cada grupo una sola vez hacia la red.
- **¿Qué gana el cliente con la salida inmediata?**
  Respuesta: Que la OLT corte el canal viejo en cuanto recibe el abandono, sin esperar unos dos segundos de consultas, lo que libera el puerto y acelera el zapping.
- **Un cliente dice que la TV se congela unos cuatro minutos después de cada cambio de canal. ¿Qué sospechas?**
  Respuesta: Que nadie hace consultas IGMP en la VLAN de multicast: la entrada del grupo vence a los 260 segundos (valores de fábrica de IGMPv2) y la OLT corta el canal.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se convierte una dirección IP multicast en una dirección MAC multicast, y por qué varios grupos IP terminan con la misma MAC?
   Pista: busca «multicast MAC 01:00:5e mapping 32 groups».
2. ¿Qué es MLD y por qué el multicast de IPv6 no usa IGMP?
   Pista: busca «Multicast Listener Discovery [RFC 3810](https://www.rfc-editor.org/rfc/rfc3810)».
3. ¿Qué diferencia hay entre PIM-SM y PIM-SSM, y qué tiene que ver con IGMPv3?
   Pista: busca «PIM-SSM [RFC 4607](https://www.rfc-editor.org/rfc/rfc4607)».
4. ¿Cuánto reduce el códec HEVC (H.265) el caudal de un canal frente a H.264, y por qué no todos los decodificadores lo usan?
5. ¿Qué es el video por radiofrecuencia sobre fibra (*RF overlay*) en 1.550 nm y por qué algunos operadores de fibra lo prefieren a la TV por IP?
   Pista: busca «RF video overlay 1550 nm GPON».

### Para saber más

- [Televisión por IP, capítulo 23 de Cómo funciona un telco](https://aaramirez.github.io/telco/23-television-por-ip.html) · lectura
- [RFC 4541: consideraciones para los switches con IGMP snooping (IETF, inglés)](https://www.rfc-editor.org/rfc/rfc4541) · norma
- [RFC 3376: IGMP versión 3 (IETF, inglés)](https://www.rfc-editor.org/rfc/rfc3376) · norma
- [TR-156: Using GPON Access in the context of TR-101, sección de multicast (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-156-4-0-0.pdf) · norma
- [IGMP snooping (Wikipedia, inglés)](https://en.wikipedia.org/wiki/IGMP_snooping) · lectura
