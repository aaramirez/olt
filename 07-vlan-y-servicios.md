---
titulo: "VLAN y servicios: separar Internet, voz, TV y gestión"
curso: "OLT: la cabecera de la red de fibra"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/olt/07-vlan-y-servicios.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# VLAN y servicios: separar Internet, voz, TV y gestión

*Dentro de la PON cada servicio viaja por su canal; afuera, por el enlace de subida, solo quedan tramas Ethernet. La OLT le pone a cada una la etiqueta que dice de qué cliente es y qué servicio lleva. Este capítulo explica esas etiquetas, los modelos para repartirlas y por qué Fibra Ejemplo eligió el suyo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/olt/07-vlan-y-servicios.html.

Los primeros vecinos de Las Acacias ya tienen encendida su **ONT** (*Optical Network Terminal*, terminal de red óptica), el aparato donde termina la **PON** (*Passive Optical Network*, red óptica pasiva), la fibra con sus divisores que llega desde la central. En el capítulo 4 Fibra Ejemplo les abrió un canal por servicio dentro de la fibra, cada uno un **puerto GEM** (*GPON Encapsulation Method*, método de encapsulado de GPON, la PON de gigabits): el 1 para Internet, el 2 para la voz, el 3 para la gestión y un canal compartido de bajada para la televisión. En el capítulo 6 escribió todo eso en los perfiles «LINEA-200» y «LINEA-500». Dentro de la PON, cada trama sabe por qué canal viaja.

Pero la PON termina en la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende todas esas fibras. Del otro lado, por los dos enlaces de 10 Gbps que suben hacia la agregación, ya no hay canales GEM: hay tramas Ethernet, todas mezcladas, de las 512 casas de Las Acacias y de los demás barrios de la OLT, y de cuatro servicios. El **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el equipo que abre la sesión de Internet de cada cliente y está a varios equipos de distancia, recibe una trama y tiene que saber de inmediato de qué casa viene y si es Internet, voz o gestión. La respuesta está en una etiqueta que la OLT le pone a cada trama antes de soltarla.

*Diagrama: **El plan de VLAN de Fibra Ejemplo.** A la izquierda, una casa de Las Acacias con su ONT y sus servicios; en el medio, la OLT de la central Norte; a la derecha, los equipos que reciben cada servicio. Dentro de la PON (línea naranja) los servicios viajan por canales GEM. De la OLT sale un **LAG** (*Link Aggregation Group*, grupo de enlaces agregados), dos enlaces de 10 Gbps que trabajan como uno solo, y de ese lado (líneas verdes) los servicios viajan por VLAN, las redes con etiqueta que explica la sección siguiente: Internet con dos etiquetas (la 2010 de la zona y una por cliente) hacia el BNG, la voz en la VLAN 30 hacia la plataforma de voz, la TV en la VLAN 40 desde la cabecera y la gestión de las ONT en la VLAN 50 hacia el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), que las administra a distancia. Las letras U y V marcan los dos bordes del nodo de acceso según el Broadband Forum: U del lado del cliente, V del lado de la red.* ([ver el diagrama](https://aaramirez.github.io/olt/07-vlan-y-servicios.html#07-diagrama-1))

## Lo básico de VLAN y QinQ, y cómo los usa la OLT

Las VLAN y las etiquetas dobles se explican desde cero en «Ethernet y switching», el [capítulo 4 de *Cómo funciona un telco*](https://aaramirez.github.io/telco/04-ethernet-y-switching.html). Aquí va el resumen que hace falta.

Una **VLAN** (*Virtual Local Area Network*, red de área local virtual) parte una red Ethernet en varias redes lógicas que no se ven entre sí, aunque compartan los mismos cables y los mismos switches. Cuando una trama tiene que viajar por un cable que lleva muchas VLAN a la vez, como el enlace de subida de la OLT, se le agrega una **etiqueta** (*tag*) de 4 bytes definida en la norma **IEEE 802.1Q** (el **IEEE**, *Institute of Electrical and Electronics Engineers*, instituto de ingenieros eléctricos y electrónicos, es el que publica las normas de Ethernet). La etiqueta tiene cuatro campos:

- El **TPID** (*Tag Protocol Identifier*, identificador del protocolo de la etiqueta), 2 bytes que avisan «aquí viene una etiqueta». Para una etiqueta común vale `0x8100`.
- La **prioridad** o **PCP** (*Priority Code Point*, código de prioridad), 3 bits que van del 0 al 7 y dicen qué tramas se atienden primero cuando hay congestión.
- El **DEI** (*Drop Eligible Indicator*, indicador de descartable), 1 bit que marca las tramas que se pueden tirar primero.
- El **VID** (*VLAN Identifier*, identificador de VLAN), 12 bits con el número de la VLAN. Doce bits dan 4.096 valores, pero el 0 y el 4095 están reservados: quedan **4.094 VLAN útiles**, del 1 al 4094.

Cuando 4.094 no alcanzan, se ponen **dos etiquetas**, una encima de la otra. Es lo que se llama **QinQ** (una «Q» de 802.1Q dentro de otra), definido originalmente en la norma **IEEE 802.1ad**, que hoy forma parte de la propia 802.1Q. La etiqueta de afuera es la **S-VLAN** (*Service VLAN*, VLAN de servicio) y lleva el TPID `0x88A8`; la de adentro es la **C-VLAN** (*Customer VLAN*, VLAN de cliente) y lleva el `0x8100` de siempre. Con dos etiquetas caben 4.094 × 4.094, unos 16,7 millones de combinaciones.

*Diagrama: **La misma trama sin etiqueta, con una y con dos.** Tres filas, de arriba abajo. Arriba, una trama Ethernet normal: destino, origen, tipo, datos y la cola de control. En el medio, la misma trama con una etiqueta 802.1Q de 4 bytes metida entre el origen y el tipo; la lupa abre sus cuatro campos: TPID `0x8100`, prioridad (3 bits), DEI (1 bit) y número de VLAN (12 bits). Abajo, con dos etiquetas: la de afuera (S-VLAN, TPID `0x88A8`) dice la zona y la de adentro (C-VLAN, `0x8100`) dice el cliente. Los números son los de Las Acacias: S-VLAN 2010 y C-VLAN 1312.* ([ver el diagrama](https://aaramirez.github.io/olt/07-vlan-y-servicios.html#07-diagrama-2))

> **Imagínalo así.** Piensa en una empresa de mensajería que recibe miles de paquetes en un galpón y los despacha en camiones hacia el resto del país. Mientras los paquetes están en el galpón, cada uno está en su estante y nadie se confunde. Pero en el camión van todos juntos, así que antes de cargarlos alguien les pega una etiqueta de color que dice el tipo de envío (documentos, encomiendas, valores) y, si hace falta, otra con el código del cliente. En el destino nadie abre las cajas para saber qué son: les basta leer las etiquetas. Si alguien pega una etiqueta equivocada, la caja llega intacta, pero a la oficina equivocada.

La OLT es ese galpón. Del lado de la PON no hay VLAN que hagan falta para separar a los clientes: cada servicio de cada casa ya viaja por su puerto GEM, que es un canal propio. Del lado del enlace de subida no hay puertos GEM: solo hay Ethernet, y lo único que distingue una trama de otra es su etiqueta. Por eso **la OLT es la que traduce entre canales GEM y VLAN**, en los dos sentidos. Una trama que sube por el GEM 1 de una casa sale con la etiqueta de Internet de esa casa; una trama que baja con esa etiqueta entra al GEM 1 de esa casa y a ningún otro.

### Práctica (en el navegador): Mira tramas etiquetadas de verdad en Wireshark

Vas a abrir una captura pública de ejemplo con tramas 802.1Q y leer sus etiquetas. Necesitas **Wireshark**, el analizador de tráfico gratuito ([wireshark.org](https://www.wireshark.org/download.html)). No se captura nada de tu red: solo se abre un archivo.

1. Descarga la captura [vlan.cap.gz](https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/vlan.cap.gz) de la página de capturas de ejemplo de Wireshark y ábrela (Wireshark lee el archivo comprimido sin descomprimirlo).
2. En la barra de filtro escribe `vlan` y presiona Enter.
3. Haz clic en una trama y despliega la línea *802.1Q Virtual LAN*: verás `PRI` (la prioridad), `DEI` e `ID` (el número de VLAN).
4. En el panel de bytes, de abajo, busca los dos bytes `81 00` justo después de las dos direcciones **MAC** (*Media Access Control*, control de acceso al medio), las direcciones físicas de los equipos.
5. Haz clic derecho sobre el campo `ID`, elige *Aplicar como columna* y cuenta cuántas VLAN distintas hay.

**Qué observar:** en la misma captura conviven tramas de unas diez VLAN distintas, cada una con su número, como en el enlace de subida de una OLT. La etiqueta siempre está en el mismo lugar, después de las direcciones y antes del tipo, y empieza con `81 00`. Ningún equipo necesita mirar los datos para saber a qué red pertenece la trama.

## Una VLAN por servicio (N:1) frente a una por cliente (1:1)

La primera decisión de diseño es cuántas casas comparten una etiqueta. Hay dos respuestas, y los nombres los fijó el Broadband Forum.

En el modelo **N:1** (muchos a uno), todas las casas comparten la VLAN de un servicio: por ejemplo, la VLAN 30 lleva la voz de todos los clientes de la OLT. Es simple: hay pocas VLAN que crear, el BNG o la plataforma de voz tienen una sola interfaz por servicio y la VLAN no se acaba nunca, porque no depende del número de clientes. A cambio, todas esas casas quedan en una misma red Ethernet, y eso trae dos problemas. El primero es de seguridad: dos vecinos en la misma VLAN podrían verse, así que la OLT tiene que aislarlos a propósito. El segundo es de identificación: la etiqueta solo dice «es voz», no «es la ONT 12 del puerto 3»; para saber de quién es una trama, la OLT tiene que agregar la dirección del puerto dentro de los pedidos del cliente. Las dos cosas son el tema del capítulo 10.

En el modelo **1:1** (uno a uno), cada casa tiene su propia VLAN para ese servicio. La separación es total sin hacer nada: lo que entra por la VLAN de un cliente no puede llegar a otro. Y la etiqueta ya identifica al cliente, así que el BNG sabe de quién es la trama antes de mirar cualquier otra cosa. Hasta se puede apagar el **aprendizaje de MAC** (*MAC learning*), la tabla en la que un switch anota qué dirección física vive detrás de cada puerto: en cada VLAN hay un solo cliente. El precio es el número: una etiqueta sola da 4.094 VLAN, y un operador con cien mil clientes las agota enseguida.

*Diagrama: **Tres maneras de etiquetar a cinco vecinos.** Tres columnas. En N:1, las cinco casas entran a la misma VLAN de Internet: una sola tubería compartida, con un aviso de que los vecinos quedan en la misma red y hay que aislarlos. En 1:1 con una etiqueta, cada casa tiene su tubería, numerada del 1300 al 1304: la separación es completa, pero las tuberías se acaban en 4.094. En doble etiqueta, las cinco tuberías de cliente van dentro de una tubería de zona, la S-VLAN 2010: la separación es completa y el número de tuberías deja de ser un problema. Debajo de cada columna, cuántas VLAN usa, si el BNG reconoce al cliente por la etiqueta y cuántos clientes caben.* ([ver el diagrama](https://aaramirez.github.io/olt/07-vlan-y-servicios.html#07-diagrama-3))

## Doble etiqueta: la de afuera dice la zona, la de adentro el cliente

La doble etiqueta junta lo mejor de los dos modelos. Fibra Ejemplo la usa para Internet así:

- La **S-VLAN** dice la **zona**. Las 512 casas de Las Acacias, en los puertos 0/5/0 al 0/5/7, comparten la S-VLAN **2010**. Otra zona de la misma OLT tendrá otra.
- La **C-VLAN** dice el **cliente** dentro de esa zona. Fibra Ejemplo eligió una regla que se lee a simple vista: mil, más cien por el número de puerto, más el número de ONT. La ONT 12 del puerto 0/5/3, que se escribe 0/5/3/12, tiene la C-VLAN **1312**; la ONT 40 del puerto 0/5/7, la 1740. La regla no es una norma: es una costumbre útil, porque quien ve la etiqueta en el BNG sabe en qué puerto buscar.

Como las C-VLAN solo tienen que ser únicas dentro de su S-VLAN, la zona vecina puede reusar los mismos números 1000 a 1763 con otra S-VLAN. El techo pasa de 4.094 clientes a más de 16 millones.

Hay un beneficio más, que se nota en la red de agregación. Los switches que están entre la OLT y el BNG **solo miran la etiqueta de afuera**: para ellos, todo Las Acacias es una sola VLAN, la 2010, y la llevan entera de un lado a otro. No tienen que conocer a cada cliente ni guardar sus direcciones. El que lee las dos etiquetas es el BNG, que al recibir la pareja 2010/1312 sabe que la trama viene de la ONT 12 del puerto 3 (0/5/3/12) y de su servicio de Internet.

*Diagrama: **El viaje de las etiquetas de Internet, de ida y de vuelta.** Cinco participantes: la computadora de la casa, la ONT, la OLT, la agregación y el BNG; el tiempo corre hacia abajo. De ida (① a ④): la computadora manda la trama sin etiqueta; la ONT le pone la VLAN 100 y la sube por el GEM 1; la OLT cambia la 100 por la C-VLAN 1312 y le agrega encima la S-VLAN 2010; la agregación la lleva mirando solo la 2010; el BNG lee las dos, reconoce al cliente 0/5/3/12 y quita ambas. De vuelta (⑤ a ⑧) cada equipo deshace lo que hizo: el BNG pone 2010/1312, la OLT quita la 2010, cambia la 1312 por la 100 y mete la trama en el GEM 1 de esa ONT, y la ONT quita la 100. Las flechas son de la capa de enlace; a la derecha, qué etiquetas lleva la trama en cada tramo.* ([ver el diagrama](https://aaramirez.github.io/olt/07-vlan-y-servicios.html#07-diagrama-4))

Cada etiqueta suma 4 bytes a la trama. Con dos, una trama de 1.518 bytes pasa a 1.526, y todos los equipos del camino tienen que aceptar ese tamaño. Olvidarlo produce fallas raras: páginas que cargan a medias y descargas que se cortan.

Ahora prueba los tres modelos con cinco vecinos de Las Acacias.

> **Laboratorio interactivo: Asignación de VLAN**
>
> Elige el modelo para Internet (N:1, 1:1 con una etiqueta o doble etiqueta) y da de alta, uno por uno, a cinco clientes de Las Acacias con tres servicios: Internet, voz y TV. Mira las líneas que salen de cada casa, las VLAN que aparecen en el enlace de subida y la lectura: cuántas VLAN usa el modelo, si el BNG reconoce al cliente por la etiqueta, si los vecinos quedan en la misma red y cuántos clientes caben antes de que se acaben las VLAN.
>
> Regla de Fibra Ejemplo para la C-VLAN: 1.000 + 100 × puerto + ONT. En N:1, la VLAN 10 de Internet es un ejemplo; Fibra Ejemplo no la usa.
>
> Se usa en la página: https://aaramirez.github.io/olt/07-vlan-y-servicios.html#07-lab-1

### Práctica (en la terminal): Escribe tú las etiquetas en bytes

Vas a pedirle a Python que arme las etiquetas de un cliente de Las Acacias y las muestre como bytes, tal como viajan por el cable. Necesitas Python 3 instalado. No se envía nada a la red.

```
# Windows
python -c "import struct; print(struct.pack('!HHHH', 0x88A8, 2010, 0x8100, 1312).hex(' '))"
python -c "import struct; print(struct.pack('!HH', 0x8100, (5 << 13) | 30).hex(' '))"

# macOS y Linux
python3 -c "import struct; print(struct.pack('!HHHH', 0x88A8, 2010, 0x8100, 1312).hex(' '))"
python3 -c "import struct; print(struct.pack('!HH', 0x8100, (5 << 13) | 30).hex(' '))"
```

1. El primer comando arma la doble etiqueta de Internet del cliente 0/5/3/12: S-VLAN 2010 y C-VLAN 1312, sin prioridad. Anota los ocho bytes que imprime.
2. Separa los bytes de a dos: el TPID de afuera, el número de la S-VLAN, el TPID de adentro y el número de la C-VLAN. Convierte `07 da` y `05 20` a decimal con la calculadora del sistema en modo programador.
3. El segundo comando arma la etiqueta de la voz: VLAN 30 con prioridad 5. Compara sus dos últimos bytes con los de una VLAN 30 sin prioridad (que serían `00 1e`).

**Qué observar:** la primera línea es `88 a8 07 da 81 00 05 20`: `88 a8` anuncia la etiqueta de afuera, `07 da` es 2010, `81 00` anuncia la de adentro y `05 20` es 1312. En la segunda, `81 00 a0 1e`, el número 30 (`1e`) sigue en su lugar y la prioridad 5 ocupa los tres bits más altos, por eso el primer byte pasa de `00` a `a0`. Así de poco ocupa decirle a toda la red «esto es voz, atiéndelo primero».

## El puerto de servicio: la regla que une un canal GEM con una VLAN

Hasta aquí, la idea. En la OLT, esa idea se escribe con una pieza de configuración que la mayoría de las marcas llama **puerto de servicio** (*service port*); otras la llaman flujo de servicio (*service flow*) o puerto virtual. No es un puerto físico: es **una regla**, una línea en una tabla, que dice:

> lo que llegue de **esta ONT**, por **este puerto GEM**, con **esta VLAN de la casa**, sale por el enlace de subida con **esta VLAN de la red** (y al revés).

Cada puerto de servicio une, entonces, cinco datos: la ubicación de la ONT (marco/ranura/puerto/ONT), el puerto GEM, la VLAN que pone la ONT, la VLAN o el par de VLAN de la red y, casi siempre, un perfil de tráfico con los límites que vimos en el capítulo 6. Para el cliente 0/5/3/12 de Las Acacias quedan así:

| Servicio | ONT | GEM | VLAN de la casa | VLAN de la red | Recibe |
|---|---|---|---|---|---|
| Internet | 0/5/3/12 | 1 | 100 | S 2010 / C 1312 | el BNG |
| Voz | 0/5/3/12 | 2 | 30 | 30 | la plataforma de voz |
| Gestión | 0/5/3/12 | 3 | 50 | 50 | el ACS |
| TV | todo el puerto 0/5/3 | multicast | — | 40 | (baja desde la cabecera) |

La TV es distinta: no tiene un puerto de servicio por cliente, porque el canal multicast de bajada es uno solo para todo el puerto PON. Se configura una vez por puerto, y el capítulo 8 explica cómo.

La cuenta para Las Acacias es sencilla: 512 casas con tres puertos de servicio cada una son **1.536 reglas**, más la configuración de TV de los ocho puertos. Nadie las escribe a mano: las crea el aprovisionamiento a partir del perfil del plan, como se verá en el capítulo 9. Pero conviene saber que existen, por dos razones. La primera es que las OLT tienen un máximo de puertos de servicio por tarjeta y por equipo, que se consulta en la hoja de datos y puede limitar cuántos servicios por cliente se pueden ofrecer. La segunda es que **un puerto de servicio que falta es un servicio que no funciona**, aunque la ONT esté en línea con luz perfecta. Es una de las primeras cosas que mira el **NOC** (*Network Operations Center*, centro de operaciones de la red) cuando un cliente tiene Internet pero no tono.

*Diagrama: **Los puertos de servicio de una casa.** A la izquierda, la ONT 0/5/3/12 con sus tres canales GEM de subida y bajada y el canal multicast compartido. En el medio, la tabla de puertos de servicio de la OLT: una fila por regla, que une el canal y la VLAN de la casa con la VLAN de la red. A la derecha, el enlace de subida con las VLAN que salen: el par 2010/1312, la 30 y la 50, y la 40 que entra. Si se borra una fila, se corta solo ese servicio: las otras dos siguen funcionando.* ([ver el diagrama](https://aaramirez.github.io/olt/07-vlan-y-servicios.html#07-diagrama-5))

## Traducir etiquetas: la VLAN de la casa no tiene por qué ser la de la red

En la tabla anterior hay un detalle a propósito: la ONT etiqueta Internet con la VLAN **100**, pero el BNG recibe **2010/1312**. Alguien cambió la etiqueta por el camino. Eso se llama **traducción de VLAN** (*VLAN translation*), y es una de las herramientas más útiles de la OLT.

¿Para qué tomarse la molestia? Porque así **todas las ONT del operador se configuran igual**. Las 512 de Las Acacias, y las cien mil de Fibra Ejemplo, ponen la VLAN 100 a Internet, la 30 a la voz y la 50 a la gestión. Nadie que instale, mire o configure una ONT tiene que saber en qué zona está. La numeración de la red, en cambio, la decide el área de red como más le convenga, y puede cambiarla sin tocar ninguna casa. La VLAN 100 que aparecía en el diagrama del capítulo 1, entre la casa y la OLT, era justamente esa: la de la casa.

La OLT sabe hacer tres operaciones con las etiquetas, y cada una tiene su contraria en el sentido de vuelta:

| Operación | En inglés | De subida | De bajada |
|---|---|---|---|
| Agregar una etiqueta | *push* | pone la S-VLAN 2010 encima | la quita |
| Cambiar el número | *translate* o *swap* | cambia la 100 por la 1312 | cambia la 1312 por la 100 |
| Quitar una etiqueta | *pop* | quita la etiqueta de la casa | la vuelve a poner |

Las tres pueden tocar también la prioridad: la OLT puede copiar la que trae la trama o escribir una propia, por ejemplo un 5 para toda la voz, sin confiar en lo que diga la casa.

Hay un matiz sobre **dónde** se hace cada cosa. Lo que describe el Broadband Forum para GPON es que la ONT pone o traduce la etiqueta de adentro y la OLT agrega la de afuera. En la práctica, según la marca y el diseño, la traducción de la 100 a la 1312 la puede hacer la ONT, por orden de la OLT, o la propia OLT. Para el resto de la red da igual: lo que sale por el enlace de subida es lo mismo. Cómo recibe la ONT esas órdenes, por **OMCI** (*ONT Management and Control Interface*, interfaz de gestión y control de la ONT), está en el curso [ONT: el equipo en casa del cliente](https://aaramirez.github.io/ont/temario.html).

## Los modelos de referencia del Broadband Forum (TR-101 y TR-156)

Todo esto no lo inventó cada operador por su cuenta. El **Broadband Forum**, el consorcio de fabricantes y operadores de banda ancha que también publica TR-069 (la norma con la que se administran a distancia los equipos de los clientes), escribió las reglas en dos informes técnicos que casi todas las OLT del mercado siguen.

**TR-101** (*Migration to Ethernet-Based Broadband Aggregation*, migración a una agregación de banda ancha basada en Ethernet) es de 2006, cuando todavía se llamaba «agregación DSL», y su segunda edición, de 2011, le dio el nombre actual. Nació cuando los operadores de **DSL** (*Digital Subscriber Line*, línea digital de abonado: Internet por el cobre del teléfono) pasaron a Ethernet, y definió la arquitectura que todavía se usa: un **nodo de acceso** (*Access Node*), que en ese entonces era el equipo de DSL de la central, una red de agregación Ethernet y un BNG. Ahí están definidos los modelos N:1 y 1:1, el uso de dos etiquetas para escalar el espacio de VLAN «a unos 16 millones», la identificación de la línea en los pedidos del cliente y el manejo de **IGMP** (*Internet Group Management Protocol*, protocolo de gestión de grupos de Internet), con el que los decodificadores piden los canales de TV, en el nodo de acceso. También nombra los dos bordes del nodo de acceso: el **punto U**, del lado del cliente, y el **punto V**, del lado de la red.

**TR-156** (*Using GPON Access in the context of TR-101*, uso del acceso GPON en el contexto de TR-101) es de 2008, y su cuarta edición, de 2017, suma **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica de 10 gigabits). Su idea central cabe en una frase: **en GPON, el nodo de acceso de TR-101 está repartido entre la OLT y la ONT**. La ONT se encarga del punto U, donde se enchufa la casa, y la OLT del punto V, el enlace de subida. TR-156 dice qué le toca a cada una: la ONT etiqueta o traduce lo que entra de la casa, la OLT agrega o pasa la etiqueta de afuera, las C-VLAN de cada S-VLAN tienen que ser únicas, la OLT tiene que poder apagar el aprendizaje de MAC en las VLAN 1:1 y la TV se manda por un único canal multicast compartido.

Sirven para algo concreto: cuando dos marcas usan palabras distintas para lo mismo, o un proveedor promete que su equipo «cumple TR-156», hay un documento público con el que comparar.

## Elegir un modelo: costo, seguridad y facilidad de diagnóstico

No hay un modelo correcto para todo. Cada servicio tiene sus necesidades, y por eso lo común es mezclar.

| Criterio | N:1 | 1:1 con una etiqueta | Doble etiqueta |
|---|---|---|---|
| VLAN que hay que crear | una por servicio | una por cliente | una por zona, más una por cliente dentro |
| Clientes que caben | sin límite de VLAN | hasta 4.094 | más de 16 millones |
| Separación entre vecinos | hay que configurarla | viene sola | viene sola |
| El BNG reconoce al cliente por la etiqueta | no: necesita la identificación de línea | sí | sí |
| Diagnóstico desde la red | buscar entre todas las direcciones de la VLAN | la etiqueta dice el cliente | la etiqueta dice la zona y el cliente |
| Sirve para TV multicast | sí: una copia para todos | no: haría una copia por cliente | no, por la misma razón |
| Trabajo en el BNG | poco | mucho, y con techo | mucho, pero ordenado por zona |

Con esa tabla, la decisión de Fibra Ejemplo se explica sola:

- **Internet, doble etiqueta 1:1.** Es el servicio donde más importa saber de quién es cada trama: el BNG reconoce al cliente por la pareja de etiquetas, cada casa queda aislada sin configuración extra y el NOC encuentra un problema leyendo dos números. La S-VLAN por zona deja que la agregación no se entere de cada cliente.
- **Voz, N:1 en la VLAN 30.** Todos los teléfonos hablan con una misma plataforma de voz, que tiene sus propias claves para reconocer a cada línea. Una VLAN compartida es más simple, y la prioridad 5 de la etiqueta la protege.
- **TV, N:1 en la VLAN 40.** No hay otra forma razonable: el multicast funciona porque todos comparten el mismo canal. Es el tema del capítulo 8.
- **Gestión de las ONT, N:1 en la VLAN 50.** Todas las ONT hablan con el mismo servidor de gestión, el ACS, y conviene que esa red esté apartada de la del cliente. Cómo trabaja el ACS está en [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html).

Como cada servicio sale por su VLAN hacia un equipo distinto, una VLAN equivocada no rompe la luz ni los otros servicios: manda ese servicio a la puerta equivocada. El cliente lo vive como «tengo Internet pero no tono» o «el técnico dice que todo está bien, pero no navego». Pruébalo.

> **Laboratorio interactivo: El cruce**
>
> Una casa de Las Acacias, la de la ONT 12 del puerto 3 (0/5/3/12), tiene sus tres servicios bien configurados, y su vecina de puerto, la de la ONT 13 (0/5/3/13), también. Cambia la VLAN de red de cualquiera de los servicios, por ejemplo pon la voz en la VLAN de Internet o la gestión en la VLAN de voz, o dale a la vecina la misma C-VLAN que a la casa. Mira a qué equipo llega cada servicio, qué ve el BNG y qué siente el cliente.
>
> Cada VLAN de red lleva a un equipo distinto: el par 2010/C al BNG, la 30 a la plataforma de voz y la 50 al ACS. Las consecuencias son las típicas; cada marca y cada BNG tienen sus matices.
>
> Se usa en la página: https://aaramirez.github.io/olt/07-vlan-y-servicios.html#07-lab-2

> **Un caso real.** Un operador FTTH de la región habilitó una tarjeta nueva para un barrio y, para ganar tiempo, copió la plantilla de puertos de servicio de otra zona. La plantilla traía la S-VLAN de esa otra zona. Los clientes nuevos navegaban sin problema, porque el BNG aceptaba esa S-VLAN, pero sus sesiones aparecían registradas con la ubicación del otro barrio. El error salió a la luz semanas después, cuando un corte programado en la otra zona generó reclamos de clientes que, según los sistemas, no deberían haberse enterado. La corrección fue cambiar la plantilla y volver a aplicarla al barrio nuevo en una ventana de madrugada; la lección fue revisar la S-VLAN en cada alta de tarjeta, y dejar que el sistema de aprovisionamiento la calcule a partir de la zona en lugar de copiarla.

> **En la práctica.** Cuando un cliente tiene un servicio y no otro, la pregunta útil es qué VLAN lleva cada uno. Si la OLT ve la ONT en línea, la luz está bien; si Internet funciona y la voz no, lo primero es mirar el puerto de servicio de la voz de esa ONT: que exista, que use el GEM 2 y que salga por la VLAN 30. Para el NOC, la doble etiqueta tiene una ventaja diaria: una alarma o un registro del BNG que diga «2010/1312» ya dice la zona y el puerto donde buscar.

La idea con la que cierra este capítulo es la que vuelve a aparecer en todo el aprovisionamiento: **cada servicio y cada cliente salen de la OLT con una etiqueta que dice quién es; un error de etiqueta es un servicio que no llega.**

### Pruébate

- **¿Por qué la OLT tiene que traducir entre canales GEM y VLAN?**
  Respuesta: Porque dentro de la PON los servicios se separan por puertos GEM, pero en el enlace de subida solo hay tramas Ethernet; la etiqueta VLAN es lo único que dice de quién es cada trama y qué servicio lleva.
- **¿Cuántas VLAN útiles da una etiqueta 802.1Q y cuántas combinaciones dan dos?**
  Respuesta: 4.094 (del 1 al 4094, porque el 0 y el 4095 están reservados); con dos etiquetas, 4.094 × 4.094, unos 16,7 millones.
- **¿Qué gana un operador con el modelo 1:1 frente al N:1, y qué pierde?**
  Respuesta: Gana separación total entre clientes e identificación por la etiqueta, sin configuración extra; pierde simplicidad y, con una sola etiqueta, se queda sin VLAN a partir de 4.094 clientes.
- **En la doble etiqueta de Fibra Ejemplo, ¿qué dice la S-VLAN 2010 y qué dice la C-VLAN 1312?**
  Respuesta: La S-VLAN 2010 dice que la trama es de la zona Las Acacias; la C-VLAN 1312, que es del cliente de la ONT 12 del puerto 0/5/3.
- **¿Qué une un puerto de servicio?**
  Respuesta: Una ONT (marco/ranura/puerto/ONT), un puerto GEM y la VLAN de la casa con la VLAN de la red, en los dos sentidos, normalmente con un perfil de tráfico.
- **¿Por qué todas las ONT de Fibra Ejemplo usan la VLAN 100 para Internet si el BNG recibe otra?**
  Respuesta: Para que todas se configuren igual; la OLT traduce la 100 a la VLAN de la red de cada cliente y zona, que el área de red puede numerar y cambiar sin tocar las casas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué en muchas redes se evita usar la VLAN 1?
   Pista: busca «VLAN 1 default VLAN best practices».
2. ¿Por qué algunos equipos usan el TPID 0x9100 para la etiqueta de afuera, en lugar del 0x88A8?
   Pista: busca «QinQ TPID 0x9100».
3. ¿Qué es la MTU y cómo se configura en los equipos de una red?
   Pista: busca «MTU baby giant frames QinQ».
4. ¿Qué negocia LACP en un LAG y quién decide por qué enlace va cada flujo?
   Pista: busca «IEEE 802.1AX LACP hashing».
5. ¿Qué es IEEE 802.1ah (PBB, *MAC-in-MAC*) y en qué se diferencia de la doble etiqueta?
   Pista: busca «Provider Backbone Bridges 802.1ah».

### Para saber más

- [Ethernet y switching, capítulo 4 de Cómo funciona un telco](https://aaramirez.github.io/telco/04-ethernet-y-switching.html) · lectura
- [TR-101: Migration to Ethernet-Based Broadband Aggregation, edición 2 (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-101-2-0-0.pdf) · norma
- [TR-156: Using GPON Access in the context of TR-101, edición 4 (Broadband Forum, inglés)](https://www.broadband-forum.org/pdfs/tr-156-4-0-0.pdf) · norma
- [IEEE 802.1ad (Wikipedia, inglés)](https://en.wikipedia.org/wiki/IEEE_802.1ad) · lectura
- [VLAN en la wiki de Wireshark (inglés)](https://wiki.wireshark.org/VLAN) · referencia
