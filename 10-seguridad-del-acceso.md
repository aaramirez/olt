---
titulo: "Seguridad del acceso: vecinos aislados y líneas identificadas"
curso: "OLT: la cabecera de la red de fibra"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/olt/10-seguridad-del-acceso.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Seguridad del acceso: vecinos aislados y líneas identificadas

*La OLT es el primer equipo del operador que toca el tráfico de cada casa. Este capítulo muestra lo que hace con esa ventaja: que un vecino no vea al otro, que nadie se haga pasar por otro, que cada pedido llegue con la dirección de su puerto y que la propia OLT no quede abierta a cualquiera.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/olt/10-seguridad-del-acceso.html.

Un mes después del alta, Las Acacias ya tiene doscientas casas encendidas. Un sábado por la tarde, el **NOC** (*Network Operations Center*, centro de operaciones de red) de Fibra Ejemplo recibe una alerta extraña: una **ONT** (*Optical Network Terminal*, terminal de red óptica, la caja de fibra de cada casa) del puerto 0/5/2 está mandando miles de pedidos por segundo hacia las demás ONT del barrio, por la **VLAN** (*Virtual Local Area Network*, red de área local virtual) de gestión, la red aparte por la que el operador administra los equipos. Alguien conectó a esa casa una computadora infectada, o la ONT tiene una clave de fábrica que alguien adivinó, y ahora busca a sus vecinas.

No llega a ninguna. Los pedidos entran a la **OLT** (*Optical Line Terminal*, terminal de línea óptica, el equipo de la central donde terminan las fibras del barrio) y mueren ahí, porque la OLT no deja que una casa hable directo con otra. El NOC desactiva la ONT, llama al cliente y el lunes se cambia el equipo. Nadie más en el barrio se enteró.

Ese es el trabajo de este capítulo. La OLT es el primer equipo del operador que toca el tráfico de cada casa, y por eso es el mejor lugar para tres controles: **aislar** a cada cliente de los demás, **impedir que se haga pasar** por otro y **ponerle a su tráfico la dirección de su puerto**, para que el resto de la red sepa siempre de qué casa viene. A eso se suma un cuarto control, que no mira hacia las casas sino hacia adentro: **proteger a la propia OLT** de quien no debería tocarla.

> **Imagínalo así.** Piensa en el conserje de un edificio de departamentos con un solo buzón de entrada. Cada carta que sale de un departamento pasa por su mesa. El conserje no deja que un vecino meta cartas por debajo de la puerta de otro: todo lo que sale va a la oficina de correos. No acepta cartas con un remitente que no corresponde al departamento de donde salieron. Y a cada carta le pone un sello con el número del departamento, para que el correo sepa de dónde viene aunque el remitente esté mal escrito. La llave de su oficina, por supuesto, no se la presta a nadie.

## Aislar a los vecinos: clientes en la misma VLAN que no se ven entre sí

El capítulo 7 separó el tráfico en VLAN. Algunas son de un solo cliente, como la C-VLAN de Internet de cada casa dentro de la S-VLAN 2010 de Las Acacias: esa VLAN es **1:1** (una por cliente) y en ella no hay vecinos que ver. Pero otras son **N:1** (una para muchos clientes): la VLAN 30 de voz y la VLAN 50 de gestión llevan el tráfico de todo el barrio en la misma etiqueta.

En una red Ethernet común, dos equipos en la misma VLAN se hablan directo: uno pregunta «¿quién tiene esta dirección?» y el otro contesta. Esa pregunta se hace con **ARP** (*Address Resolution Protocol*, protocolo de resolución de direcciones), que traduce una dirección IP a la **dirección MAC** (*Media Access Control address*, dirección de control de acceso al medio), el número de fábrica de cada tarjeta de red. En una oficina eso está bien. En un barrio, quiere decir que una ONT puede ver y atacar a las de sus vecinos por la VLAN de gestión, como la del puerto 0/5/2 en la historia del principio.

Por eso la OLT practica el **aislamiento de usuarios** (*user isolation*), que el Broadband Forum define en su documento **TR-101** como la regla de que ningún cliente tenga conexión directa, a nivel Ethernet, con otro cliente. En la práctica, la OLT trata cada puerto de servicio de un cliente como un puerto que **solo puede hablar hacia arriba**: el tráfico que entra desde una ONT puede salir por el enlace de subida, pero nunca hacia otra ONT, ni del mismo puerto **PON** (*Passive Optical Network*, red óptica pasiva, la fibra compartida que sale de cada puerto) ni de otro. A esa regla se le llama también **horizonte dividido** (*split horizon*): lo que llega desde el lado de los clientes no vuelve al lado de los clientes.

*Diagrama: **Dos vecinos en la misma VLAN.** A la izquierda, dos casas de Las Acacias, la 14 y la 12, con sus ONT en el mismo puerto PON. En el medio, la OLT; a la derecha, el enlace de subida hacia el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha, el equipo que abre la sesión de cada cliente) y los servidores de voz y de gestión. Arriba, sin aislamiento: la flecha roja muestra a la casa 14 llegando directo a la ONT de la casa 12 por la VLAN 50. Abajo, con aislamiento: la OLT corta esa flecha y solo deja pasar el tráfico de cada casa hacia el enlace de subida. La bajada sigue llegando como luz a las dos casas, pero cifrada con una clave distinta para cada ONT.* ([ver el diagrama](https://aaramirez.github.io/olt/10-seguridad-del-acceso.html#10-diagrama-1))

Hay un detalle propio de la PON que conviene no confundir. En la bajada, la luz llega a todas las casas del puerto, y por eso **GPON** (*Gigabit-capable PON*, PON con capacidad de gigabits) **cifra** (*encrypts*) el tráfico de cada ONT con su propia clave, con el algoritmo **AES** (*Advanced Encryption Standard*, norma de cifrado avanzado) de 128 bits: el vecino recibe la luz, pero no puede leer lo que no es suyo. Ese cifrado protege la bajada dentro de la fibra. El aislamiento es otra cosa: impide que una casa le **mande** algo a otra. Hacen falta los dos.

¿Y si dos clientes de verdad necesitan hablarse, como dos sucursales de una misma empresa? Entonces el tráfico sube hasta el BNG o hasta un router del operador y baja otra vez, pasando por las reglas y los filtros de ese equipo. El aislamiento no prohíbe la comunicación: obliga a que pase por un lugar donde se puede controlar.

> **Laboratorio interactivo: Dos vecinos, una VLAN**
>
> Elige la VLAN en la que están las dos casas (la de voz, la de gestión o la de Internet) y activa o desactiva el aislamiento en la OLT. Después aprieta cada acción de la casa 14 (preguntar por ARP quién es la casa 12, intentar entrar a la gestión de su ONT o llamar al servidor de voz) y mira hasta dónde llega cada paquete.
>
> Verde: el paquete llega. Rojo: llega adonde no debería. Una cruz en la OLT: la OLT lo descarta.
>
> Se usa en la página: https://aaramirez.github.io/olt/10-seguridad-del-acceso.html#10-lab-1

## Límite de direcciones MAC por cliente y protección contra suplantación

Aislar no basta. En una VLAN compartida, alguien puede intentar **suplantar** (*spoof*) a otro, es decir, mandar tramas con una dirección que no es la suya. TR-101 describe tres trucos y pide a la OLT defensas para cada uno.

**Inundar con direcciones falsas.** La OLT, como cualquier switch, aprende qué direcciones MAC hay detrás de cada puerto de servicio y lo anota en su **tabla de direcciones MAC** (*MAC address table*). Un atacante puede mandar miles de tramas, cada una con una dirección inventada, hasta llenar esa tabla. Cuando se llena, el equipo ya no sabe por dónde mandar el tráfico legítimo. La defensa es el **límite de direcciones MAC** (*MAC address limit*) por puerto de servicio: la OLT aprende, por ejemplo, hasta 4 direcciones de cada cliente en cada servicio y descarta las tramas con direcciones de más.

Ese número depende del servicio. Con una ONT con router, como la de la calle Los Sauces, la OLT ve en el servicio de Internet una sola dirección: la del router de la ONT, porque los celulares y televisores de la casa quedan detrás del router. Con una ONT sin router, en modo **puente** (*bridge*), la OLT ve la dirección de cada equipo de la casa, y el límite tiene que ser mayor.

**Copiar la dirección de otro.** Un cliente puede configurar en su equipo la dirección MAC de su vecino para robarle tráfico o cortarle el servicio. La OLT puede detectar la **MAC duplicada** cuando la misma dirección aparece en dos puertos de servicio y, según cómo esté configurada, descartarla en el segundo o avisar.

**Hacerse pasar por el BNG.** El truco más peligroso: que un cliente anuncie la dirección MAC del BNG para que los switches de la agregación le manden a él el tráfico de todo el barrio. La OLT conoce la dirección del BNG porque llega por el enlace de subida, y **nunca la acepta como origen desde el lado de los clientes**.

*Diagrama: **Lo que la OLT anota de cada cliente.** Una tabla con los puertos de servicio de tres casas. Cada fila dice el servicio, el límite de direcciones MAC y las que la OLT aprendió. La casa 14, con router, muestra una sola dirección en Internet. La casa 12, con ONT en modo puente, muestra tres equipos. La casa 16 manda miles de direcciones inventadas: la OLT aprende las cuatro primeras y descarta las demás (en rojo). A la derecha, la tabla de direcciones IP que la OLT anotó al espiar las respuestas **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos, el que reparte las direcciones IP): solo deja pasar tráfico con esa dirección de origen. Abajo, la regla que protege al BNG: su dirección MAC solo vale si llega por el enlace de subida.* ([ver el diagrama](https://aaramirez.github.io/olt/10-seguridad-del-acceso.html#10-diagrama-4))

Lo mismo vale para las direcciones IP. Si la OLT escucha las conversaciones DHCP de cada cliente, lo que se llama **espiar DHCP** (*DHCP snooping*), sabe qué dirección IP le dio el servidor a cada casa y por qué puerto de servicio. Con esa lista puede aplicar la **protección del origen IP** (*IP source guard*): solo deja pasar paquetes cuya dirección de origen coincide con la que DHCP entregó en ese puerto. Así nadie puede usar la dirección IP de otro, ni mandar paquetes con remitentes inventados hacia Internet. Esa última es la práctica que en Internet se conoce como **BCP 38** (*Best Current Practice 38*, la «mejor práctica vigente» número 38 del IETF, publicada como [RFC 2827](https://www.rfc-editor.org/rfc/rfc2827)), y la OLT es el lugar más cercano a la casa para cumplirla.

Espiar DHCP tiene un segundo premio: la OLT descarta las respuestas DHCP que llegan **desde el lado de los clientes**. Si alguien conecta en su casa un router mal configurado que reparte direcciones, lo que se llama un **servidor DHCP intruso** (*rogue DHCP server*), sus ofertas no salen de la casa y no confunden a los vecinos. TR-101 lo dice en sus términos: los puertos hacia los clientes son **no confiables** (*untrusted*), y solo el enlace de subida es **confiable** (*trusted*).

### Práctica (en la terminal): Las direcciones MAC que verías desde la OLT

Vas a mirar la dirección MAC de tu computadora y la tabla de vecinos que tu equipo armó con ARP. Solo se lee: no se cambia nada.

```
# Windows
getmac /v
arp -a

# macOS
ifconfig en0 ether
arp -a

# Linux
ip link show
ip neigh show
```

1. En la primera salida, anota la dirección física (MAC) de tu conexión: seis pares de dígitos hexadecimales, como `48-4D-7E-xx-xx-xx`. Los tres primeros pares son el prefijo del fabricante.
2. En la tabla ARP, busca la dirección IP de tu router, la que termina en `.1` casi siempre, y su dirección MAC.
3. Cuenta cuántos equipos de tu casa aparecen en la tabla ARP.

**Qué observar:** tu computadora conoce las direcciones MAC de los equipos de tu propia red, porque están en la misma red Ethernet. La OLT de tu operador, en cambio, si tu ONT tiene router, ve una sola dirección MAC de tu casa: la del lado de afuera del router, que no aparece en esta tabla. Todos los equipos que cuentas en el paso 3 quedan escondidos detrás de él, y por eso un límite de pocas direcciones por cliente alcanza. Si usas una VPN o tu conexión no es de fibra, verás otras interfaces, y la idea es la misma.

## Identificar la línea: la OLT agrega el puerto del cliente a sus pedidos

Aislar y filtrar protege a los vecinos. Falta resolver una pregunta que el BNG se hace cada vez que llega un pedido de conexión: **¿de qué casa viene esto?** El usuario y la clave de **PPPoE** (*Point-to-Point Protocol over Ethernet*, protocolo punto a punto sobre Ethernet) pueden estar copiados en otra ONT, y una dirección MAC se puede cambiar. Lo único que el cliente no puede falsificar es **por dónde entró**: el marco, la ranura, el puerto y la ONT de la OLT. Y eso solo lo sabe la OLT.

Por eso la OLT le agrega a los pedidos de sesión de cada cliente una etiqueta con la **identificación de la línea** (*access loop identification*), su dirección física en la red. Lo hace de dos formas, según cómo se conecte el cliente, y el resumen de las dos está en [De la casa al core, capítulo 19 de Cómo funciona un telco](https://aaramirez.github.io/telco/19-de-la-casa-al-core.html).

### En DHCP: la opción 82

Si el cliente pide su dirección con DHCP, la OLT actúa como un **agente de retransmisión DHCP de capa 2** (*Layer 2 DHCP Relay Agent*): no cambia el pedido ni lo redirige, pero le agrega la **opción 82** (*DHCP Relay Agent Information Option*, opción de información del agente de retransmisión), definida en la [RFC 3046](https://www.rfc-editor.org/rfc/rfc3046). La opción 82 lleva dos datos, en dos **subopciones** (*sub-options*):

- **Subopción 1, el identificador del circuito** (*Agent Circuit ID*): un texto que la OLT arma con su nombre y la dirección del puerto. TR-101 propone una forma por defecto para las redes Ethernet, «nombre-del-equipo eth ranura/puerto:vlan», y su compañero para GPON, el **TR-156**, la adapta para incluir el número de la ONT. En la práctica, cada fabricante lo escribe a su manera, y el operador suele elegir el formato.
- **Subopción 2, el identificador remoto** (*Agent Remote ID*): un texto de hasta 63 caracteres que identifica al cliente en esa línea; muchos operadores ponen el número de serie de la ONT o un código de cliente.

Para la casa de la calle Los Sauces, el identificador del circuito podría quedar como `OLT-NORTE-1 xpon 0/5/3:1` y el remoto como `EJMP0001A2B3`. El formato exacto es una decisión de cada operador; lo que importa es que lo escribe la OLT, no el cliente.

*Diagrama: **Un pedido DHCP con la opción 82.** Cuatro participantes: la ONT de la casa 14, la OLT, el BNG y el servidor de autenticación (**RADIUS**, *Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios). ① La ONT pide una dirección (Discover) sin saber nada de su puerto. ② La OLT le agrega la opción 82 con el identificador del circuito `OLT-NORTE-1 xpon 0/5/3:1` y el remoto `EJMP0001A2B3`, y lo manda por el enlace de subida. ③ El BNG pregunta a RADIUS por ese puerto y ④ recibe el perfil de 500 Mbps. ⑤ El BNG ofrece una dirección (Offer) con la opción 82 de vuelta. ⑥ La OLT reconoce la línea por la opción, la borra y entrega la oferta solo a esa ONT. Después siguen el pedido (Request) y la confirmación (Ack), con la misma regla. Las flechas azules son DHCP y las rosadas, RADIUS; los dos son protocolos de aplicación y el color solo sirve para distinguirlos.* ([ver el diagrama](https://aaramirez.github.io/olt/10-seguridad-del-acceso.html#10-diagrama-2))

Hay tres reglas que la OLT cumple con la opción 82, y las tres son de seguridad. Primero, **la agrega a todos los mensajes que el cliente manda**, no solo al primero. Segundo, **la borra de las respuestas** antes de entregarlas a la casa: el cliente nunca ve cómo se llama su puerto. Y tercero, si un pedido llega desde una casa **con una opción 82 ya puesta**, la OLT no le cree: según su configuración, la reemplaza por la verdadera o descarta el pedido. Si no lo hiciera, un cliente podría escribir en su pedido el puerto del vecino.

### En PPPoE: el agente intermedio

Si el cliente se conecta con usuario y clave por PPPoE, la OLT hace lo mismo con otro nombre: **agente intermedio PPPoE** (*PPPoE Intermediate Agent*), también definido en TR-101. El inicio de una sesión PPPoE es una conversación de cuatro mensajes, el **descubrimiento** (*discovery*): la ONT busca un BNG (**PADI**, *PPPoE Active Discovery Initiation*, inicio del descubrimiento), el BNG se ofrece (**PADO**, *Offer*, oferta), la ONT lo elige (**PADR**, *Request*, pedido) y el BNG confirma (**PADS**, *Session-confirmation*, confirmación de sesión). Cuando la sesión termina, cualquiera de los dos lo avisa con un quinto mensaje, el **PADT** (*PPPoE Active Discovery Terminate*, fin de la sesión).

La OLT intercepta el PADI y el PADR que suben, y les agrega una **etiqueta** (*tag*) del tipo «específica del fabricante» (*Vendor-Specific*, código `0x0105` en PPPoE). Adentro va el número que identifica al Broadband Forum en el registro de la **IANA** (*Internet Assigned Numbers Authority*, autoridad de números asignados de Internet), el 3561, y después las mismas dos subopciones de la opción 82: el identificador del circuito y el remoto. El BNG lee la etiqueta, la puede usar para decidir si acepta la conexión y no la devuelve en sus respuestas. La autenticación con usuario y clave viene después y es independiente.

*Diagrama: **El descubrimiento PPPoE con el agente intermedio.** Tres participantes: la ONT, la OLT y el BNG. ① La ONT manda un PADI a toda la VLAN. ② La OLT lo intercepta, le agrega la etiqueta `0x0105` del Broadband Forum con el circuito `OLT-NORTE-1 xpon 0/5/3:1` y lo sube. ③ El BNG responde con un PADO sin la etiqueta. ④ La ONT pide la sesión con un PADR y ⑤ la OLT le vuelve a agregar la etiqueta. ⑥ El BNG confirma con un PADS y le da un número de sesión. Después siguen la autenticación con usuario y clave y la entrega de la dirección IP, que son del BNG. Todo el descubrimiento es capa de enlace: flechas verdes.* ([ver el diagrama](https://aaramirez.github.io/olt/10-seguridad-del-acceso.html#10-diagrama-3))

¿Para qué sirve todo esto? Para tres cosas que a cualquier área del operador le importan:

- **Reconocer al cliente sin clave.** En las redes que usan DHCP no hay usuario ni clave: el BNG reconoce a la casa 14 porque su pedido llegó con el identificador `0/5/3:1`, y RADIUS sabe que ese puerto es de un cliente con plan de 500 Mbps.
- **Atar la clave a una línea.** En las redes PPPoE, el BNG puede exigir que el usuario de la casa 14 solo se conecte desde el puerto de la casa 14. Una clave copiada en otra ONT no sirve.
- **Encontrar a quién se le cortó el servicio, o quién hizo algo.** Cuando una autoridad pregunta quién usaba una dirección IP a una hora, o cuando atención busca por qué un cliente no navega, el registro del BNG dice qué puerto la tenía. Sin identificación de línea, solo diría un usuario o una dirección MAC, y las dos se pueden falsificar.

> **Laboratorio interactivo: ¿De dónde viene?**
>
> Elige cómo se conecta la casa 14 (DHCP o PPPoE), activa o desactiva la identificación de línea en la OLT y elige qué pasa en la casa: nada raro, un router nuevo con otra dirección MAC, o un cliente que escribe en su pedido el puerto del vecino. Mira el pedido tal como lo recibe el BNG y decide: ¿puede saber de qué casa es?
>
> Se usa en la página: https://aaramirez.github.io/olt/10-seguridad-del-acceso.html#10-lab-2

### Práctica (en el navegador): Una opción 82 de verdad, en una captura pública

Vas a abrir una captura de ejemplo de la colección pública de Wireshark que trae una respuesta DHCP con la opción 82 de un puerto PON. Necesitas **Wireshark**, el analizador de tráfico gratuito y de código abierto, que se descarga sin registro desde [wireshark.org](https://www.wireshark.org/download.html). No capturas nada de tu red: solo abres un archivo.

1. Descarga la captura [dhcp-auth.pcap.gz](https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/dhcp-auth.pcap.gz) de la página [SampleCaptures](https://wiki.wireshark.org/SampleCaptures) y ábrela con Wireshark (*File* → *Open*; no hace falta descomprimirla).
2. Haz clic en el único paquete. En el panel del medio, despliega *Dynamic Host Configuration Protocol* y busca la línea *Option: (82) Agent Information Option*.
3. Despliégala y mira la subopción *Agent Circuit ID*.
4. Más arriba, en el mismo paquete, mira el tipo de mensaje (*DHCP Message Type*) y el campo *Relay agent IP address*.

**Qué observar:** el identificador del circuito dice ` PON 1/1/07/01:1.0.1`: el equipo que lo escribió lo armó con la palabra PON y la dirección del puerto, a su manera, distinta de la de Fibra Ejemplo. El paquete es una oferta (*Offer*) del servidor que todavía lleva la opción 82: es la copia que el servidor devuelve para que el agente de retransmisión sepa a qué línea entregarla, y que el agente borra antes de mandarla a la casa. La dirección del agente es la del equipo de la red que retransmitió el pedido. La captura es antigua y anónima: no es de ningún operador de la región.

## ONT robadas o clonadas: lo que la OLT puede detectar

El capítulo 9 autorizó la ONT de la calle Los Sauces por su número de serie. Ese número viaja por la fibra sin cifrar durante el registro, y una ONT se puede comprar, robar o reprogramar. ¿Qué puede ver la OLT cuando alguien lo intenta?

**Una ONT robada que aparece en otro lado.** Si la ONT se autorizó atada a su puerto, como hace la mayoría de los operadores, y alguien la enchufa en otro barrio, aparece en la lista de **sin configurar** de ese otro puerto, con un número de serie que la OLT ya conoce. Un gestor bien armado lo marca: «este equipo está autorizado en 0/5/3 y apareció en 0/7/1». Puede ser una mudanza que nadie avisó o un equipo robado; en los dos casos alguien tiene que mirarlo.

**Un número de serie clonado.** Alguien programa en una ONT genérica el número de serie de un cliente legítimo. Si el clon aparece en el mismo puerto que el original, la OLT ve dos equipos con el mismo número a la vez y levanta una alarma de **número de serie duplicado**; muchas OLT dejan afuera a los dos hasta que se resuelva. Si el original está apagado, el clon puede ocupar su lugar y recibir su servicio, y lo único que lo delata es que la potencia, el modelo o la versión de software no coinciden con lo que se veía antes. Por eso se agregan barreras: la **clave** de la ONT o el **LOID** (*Logical ONT Identifier*, identificador lógico de la ONT) del capítulo 9, que el clon no conoce, y en las tecnologías más nuevas, como **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica de 10 gigabits), una autenticación mutua más fuerte. Cómo funciona esa autenticación del lado de la ONT es tema del curso [ONT: el equipo en casa del cliente](https://aaramirez.github.io/ont/temario.html).

**Una ONT que habla cuando no le toca.** Una ONT dañada, o modificada a propósito, puede transmitir luz fuera de su turno y pisar a todas las demás del puerto. Se le llama **ONT rebelde** (*rogue ONT*). No roba nada, pero apaga un puerto entero. Las OLT modernas detectan el ruido fuera de turno, buscan cuál es la ONT culpable y le ordenan apagar su láser. El síntoma, una caída de muchas casas de un mismo puerto a la vez, lo retoma el capítulo 11.

Ninguna de estas defensas sirve si nadie mira las alarmas. La identificación de línea ayuda también aquí: si una sesión aparece desde un puerto que no corresponde a su usuario, el BNG puede negarla y dejar el aviso.

## Proteger el acceso a la OLT misma: usuarios, roles, SSH y listas de acceso

Todo lo anterior protege a los clientes entre sí. Pero la OLT es también un blanco: quien entra a su consola puede apagar un barrio, cambiar un perfil para cien clientes o abrir un servicio gratis. Por eso el acceso a la OLT se cuida con cinco capas, de afuera hacia adentro.

*Diagrama: **Cinco puertas antes de tocar la OLT.** Un pasillo con cinco puertas, de izquierda a derecha, entre una persona o un sistema y la consola de la OLT. Primera, la **red de gestión separada**: a la OLT no se llega desde Internet ni desde la red de los clientes. Segunda, la **lista de acceso**: la OLT solo atiende a las direcciones de los gestores y los servidores de salto. Tercera, el **protocolo cifrado**: **SSH** (*Secure Shell*, intérprete de comandos seguro), **NETCONF** (*Network Configuration Protocol*, protocolo de configuración de red), **HTTPS** (la versión cifrada del protocolo de la web) y **SNMPv3** (versión 3 del *Simple Network Management Protocol*, protocolo simple de gestión de red), nunca Telnet ni SNMP con la comunidad «public». Cuarta, **quién eres**: cada persona entra con su propio usuario, verificado contra un servidor central. Quinta, **qué puedes hacer**: un rol de lectura, de operador o de administrador. Debajo de todas, el **registro**: cada comando queda anotado con su autor y su hora.* ([ver el diagrama](https://aaramirez.github.io/olt/10-seguridad-del-acceso.html#10-diagrama-5))

**Una red de gestión separada.** La interfaz de gestión de la OLT vive en una red propia del operador, a la que no se llega desde Internet ni desde la VLAN de ningún cliente. Puede ser un puerto físico aparte, llamado **gestión fuera de banda** (*out-of-band management*), o una VLAN dedicada en los mismos enlaces de subida, **gestión en banda** (*in-band*). Muchos operadores obligan además a entrar desde un **servidor de salto** (*jump server* o *bastion host*), una sola máquina vigilada desde la que se llega a los equipos.

**Listas de acceso.** Una **lista de control de acceso** (**ACL**, *Access Control List*) en la propia OLT dice qué direcciones pueden abrir una sesión de gestión: los gestores de OLT, el orquestador y los servidores de salto. Cualquier otra dirección es ignorada, aunque tenga la clave correcta.

**Protocolos cifrados.** Las personas entran con SSH, que cifra la sesión y usa el puerto 22, nunca con **Telnet**, su antecesor, que manda las claves en texto claro por el puerto 23. Los sistemas usan NETCONF sobre SSH (puerto 830) o la API del gestor sobre HTTPS. Y si se usa SNMP para leer contadores, se usa su versión 3, que autentica y cifra, en lugar de las versiones 1 y 2c, cuya única protección es una palabra, la **comunidad** (*community*), que muchos equipos traen de fábrica como «public».

**Cada persona con su usuario.** Nada de un usuario «admin» compartido por todo el equipo. Cada técnico entra con su propio usuario, que la OLT verifica contra un servidor central con **TACACS+** (*Terminal Access Controller Access-Control System Plus*, sistema de control de acceso del controlador de terminales, [RFC 8907](https://www.rfc-editor.org/rfc/rfc8907)) o RADIUS. Así, cuando alguien deja la empresa, se le borra el usuario en un solo lugar y deja de entrar a todas las OLT. Las claves de fábrica se cambian el primer día.

**Roles.** No todos necesitan todo. Atención y el NOC necesitan **leer**: estado de las ONT, potencias, alarmas. Aprovisionamiento necesita **operar**: autorizar ONT y asignar perfiles. Solo unos pocos **administran**: cambian perfiles compartidos, actualizan el software o tocan los enlaces de subida. A esta forma de dar permisos se le llama **control de acceso basado en roles** (**RBAC**, *Role-Based Access Control*).

**Registro.** Cada sesión y cada comando quedan anotados con su autor y su hora, y se mandan a un servidor central de registros con **syslog** (el protocolo de registro de eventos de sistema), para que no se pierdan si alguien los borra en la OLT. Cuando un perfil cambió y cien clientes navegan lento, el registro dice quién lo cambió y cuándo.

### Práctica (en la terminal): Lo que sabe hablar tu cliente SSH

Windows 10 y 11, macOS y Linux traen el cliente de **OpenSSH**, el mismo tipo de programa con que un técnico entra a la consola de una OLT. Vas a pedirle la lista de algoritmos de cifrado que conoce. No se conecta a ningún equipo.

```
ssh -V
ssh -Q cipher
ssh -Q kex
```

1. Ejecuta la primera línea y anota la versión de OpenSSH.
2. Ejecuta la segunda: es la lista de **cifradores** (*ciphers*) con que tu cliente puede cifrar una sesión.
3. Ejecuta la tercera: es la lista de formas de **intercambio de claves** (*key exchange*), la manera en que cliente y servidor acuerdan una clave sin mandarla por la red.

**Qué observar:** la lista mezcla algoritmos modernos, como `aes256-gcm@openssh.com` o `chacha20-poly1305@openssh.com`, con otros antiguos, como `3des-cbc`, que se mantienen para hablar con equipos viejos. Una OLT con software desactualizado puede aceptar solo los antiguos, y por eso actualizar su software (capítulo 12) también es seguridad. Si en Windows el comando no existe, la función opcional «Cliente OpenSSH» no está instalada; basta con mirar esta lista en otra computadora.

## La seguridad de toda la red

La OLT es el primer guardia, no el único. La seguridad física de las centrales y los gabinetes, la defensa contra ataques de denegación de servicio, el filtrado de direcciones falsas en el borde de la red, la protección de los datos de los clientes y la forma de responder a un incidente son temas de toda la red, y están resumidos en [Seguridad en un telco, capítulo 32 de Cómo funciona un telco](https://aaramirez.github.io/telco/32-seguridad-en-un-telco.html). La seguridad de los equipos de la casa y de su gestión remota está en [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html), y la del BNG y la sesión, en [BNG: la puerta de banda ancha](https://aaramirez.github.io/bng/temario.html).

Lo que este capítulo agrega a ese mapa es el lugar: la OLT está en la frontera exacta entre la casa del cliente y la red del operador. Lo que no se detiene ahí viaja por toda la agregación antes de encontrar el próximo control.

> **Un caso real.** Un operador FTTH (*Fiber to the Home*, fibra hasta la casa) de la región tenía todas sus ONT en una sola VLAN de gestión por OLT, sin aislamiento, porque así venía la configuración del fabricante. Cuando apareció un programa malicioso que buscaba ONT con la clave de fábrica, bastó con que un cliente tuviera su equipo comprometido para que ese equipo recorriera la VLAN probando claves en cientos de ONT vecinas. La corrección fue rápida en la OLT, activar el aislamiento en la VLAN de gestión, y más lenta en la casa: cambiar las claves de fábrica de todo el parque por claves únicas, desde el servidor de gestión remota. Desde entonces, la revisión de cada perfil nuevo incluye una pregunta fija: ¿esta VLAN tiene aislamiento?

> **En la práctica.** Cuando atención recibe el reclamo «me cobran un servicio que no uso» o el NOC investiga una dirección IP que atacó a alguien, la respuesta sale del registro del BNG, y ese registro solo es confiable si la OLT puso la identificación de línea en cada pedido. Cuando un técnico pide «dame la clave de admin de la OLT», la respuesta correcta es «te creamos tu usuario con el rol que necesitas». Y cuando un cliente pregunta si su vecino puede ver lo que hace, la respuesta es no: la bajada va cifrada para cada ONT y la OLT no deja que una casa le hable a otra.

La idea con la que cierra este capítulo es la que lo resume: **la OLT es el primer guardia: aísla a cada cliente y le pone a su tráfico la dirección de su puerto.**

### Pruébate

- **¿Qué significa el aislamiento de usuarios en una VLAN N:1?**
  Respuesta: Que la OLT no deja que el tráfico de un cliente vaya directo a otro cliente de la misma VLAN: todo lo que entra desde una ONT solo puede salir por el enlace de subida.
- **Si la bajada de GPON ya va cifrada para cada ONT, ¿para qué hace falta aislar?**
  Respuesta: El cifrado impide que el vecino lea lo que no es suyo en la bajada; el aislamiento impide que una casa le mande tráfico a otra. Son protecciones distintas.
- **¿Por qué con una ONT con router la OLT ve una sola dirección MAC de la casa?**
  Respuesta: Porque los equipos de la casa quedan detrás del router, y hacia la OLT solo sale la dirección MAC del lado de afuera del router.
- **¿Qué agrega la OLT con la opción 82 y quién la puede leer?**
  Respuesta: El identificador del circuito (su nombre y el puerto, por ejemplo 0/5/3:1) y el identificador remoto (por ejemplo el número de serie de la ONT). La leen el BNG y RADIUS; la OLT la borra de las respuestas antes de entregarlas al cliente.
- **Un cliente manda un pedido DHCP que ya trae una opción 82 con el puerto del vecino. ¿Qué hace la OLT?**
  Respuesta: No le cree: el puerto del cliente es no confiable, así que reemplaza la opción por la verdadera o descarta el pedido.
- **¿Por qué cada técnico debe entrar a la OLT con su propio usuario y no con uno compartido?**
  Respuesta: Para que el registro diga quién hizo cada cambio, para darle a cada uno solo el rol que necesita y para quitarle el acceso en un solo lugar cuando deja la empresa.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el «envenenamiento de ARP» (*ARP spoofing*) y por qué funciona en una red sin aislamiento?
   Pista: busca «ARP spoofing man in the middle».
2. ¿Qué es un número de empresa privada (*Private Enterprise Number*) de la IANA y quién puede pedir uno?
   Pista: busca «IANA Private Enterprise Numbers».
3. ¿Cómo funciona el intercambio de claves de Diffie-Hellman, que permite acordar una clave secreta a la vista de todos?
   Pista: busca «Diffie-Hellman explicado con colores».
4. ¿Qué diferencia hay entre TACACS+ y RADIUS cuando se usan para controlar el acceso de personas a los equipos de red?
   Pista: busca «TACACS+ vs RADIUS device administration».
5. ¿Qué obligaciones tienen los operadores de tu país de guardar registros de qué cliente usaba cada dirección IP, y por cuánto tiempo?
   Pista: busca «retención de datos de tráfico» y la ley de telecomunicaciones de tu país.

### Para saber más

- [Seguridad en un telco, capítulo 32 de Cómo funciona un telco](https://aaramirez.github.io/telco/32-seguridad-en-un-telco.html) · lectura
- [RFC 3046: DHCP Relay Agent Information Option (inglés)](https://www.rfc-editor.org/rfc/rfc3046) · norma
- [TR-101: Migration to Ethernet-Based Broadband Aggregation (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-101-2-0-0.pdf) · norma
- [RFC 2516: PPP sobre Ethernet, o PPPoE (inglés)](https://www.rfc-editor.org/rfc/rfc2516) · norma
- [Capturas de ejemplo de Wireshark (inglés)](https://wiki.wireshark.org/SampleCaptures) · herramienta
