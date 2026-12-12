---
titulo: "Qué es una OLT y dónde vive"
curso: "OLT: la cabecera de la red de fibra"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/olt/01-que-es-una-olt.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es una OLT y dónde vive

*En la central hay un equipo que enciende la fibra de miles de casas, les reparte los turnos para hablar y entrega su tráfico al resto de la red. Este capítulo dice qué hace, qué no hace, qué formas tiene y dónde se instala.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/olt/01-que-es-una-olt.html.

Fibra Ejemplo, un operador de fibra inventado para este curso, acaba de ganar un barrio nuevo: **Las Acacias**, 512 casas a unos tres kilómetros de su central Norte. El área de ventas ya imprimió los volantes con los planes de 200 y 500 **Mbps** (*megabits per second*, megabits por segundo, la unidad de velocidad de una conexión). El área de planta ya tendió la fibra por los postes y dejó los **splitters** (divisores ópticos) en sus cajas. Falta una pieza, y sin ella nada de eso enciende: el equipo de la central que manda la luz hacia el barrio, decide cuándo puede hablar cada casa y entrega todo ese tráfico al resto de la red.

Ese equipo es la **OLT** (*Optical Line Terminal*, terminal de línea óptica). Este curso la abre por dentro y sigue a Fibra Ejemplo mientras la pone en marcha: en este capítulo decide qué OLT le conviene y dónde ponerla; en los siguientes arma el chasis, define los perfiles de sus planes, separa los servicios, autoriza a sus primeros clientes y sobrevive a la falla de una tarjeta.

*Diagrama: **Dónde estamos.** Tres franjas: la casa del cliente a la izquierda, la red del operador en el medio e Internet a la derecha. La línea naranja gruesa es la fibra, que sale de la OLT, pasa por los splitters de la calle y llega a la caja de fibra de cada casa. De la OLT hacia la derecha el tráfico ya viaja por cables o fibras comunes de red: pasa por los equipos que juntan el tráfico de muchas OLT, llega al equipo que reconoce a cada cliente y sale a Internet por el núcleo de la red. Las siglas de la figura se explican en la sección siguiente. La OLT está resaltada; lo demás va atenuado porque es tema de otros cursos. Este curso vive en el recuadro de la central.* ([ver el diagrama](https://aaramirez.github.io/olt/01-que-es-una-olt.html#01-diagrama-1))

## El mapa en un minuto: la OLT entre la fibra y el BNG

Si ya leíste «La PON por dentro» y «De la casa al core», los capítulos [18](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html) y [19](https://aaramirez.github.io/telco/19-de-la-casa-al-core.html) de *Cómo funciona un telco*, este resumen te sonará conocido. Si no, basta con él para seguir el curso.

La fibra hasta el hogar se arma casi siempre con una **PON** (*Passive Optical Network*, red óptica pasiva): una sola fibra sale de la central, se divide en la calle con splitters y llega a decenas de casas. Tiene tres piezas. En la casa está la **ONT** (*Optical Network Terminal*, terminal de red óptica), la caja donde termina la fibra. En el medio está la **ODN** (*Optical Distribution Network*, red de distribución óptica), que es todo el vidrio, los splitters y las cajas, sin electricidad. Y en la central está la OLT, la única pieza activa del lado del operador.

La variante más instalada en la región es **GPON** (*Gigabit-capable PON*, PON con capacidad de gigabits): cada puerto de la OLT manda 2,5 Gbps (gigabits por segundo) de bajada, que llegan a todas las casas de ese puerto, y recibe 1,25 Gbps de subida, por turnos. Su sucesora, **XGS-PON** (*10-Gigabit-capable Symmetric PON*, PON simétrica de 10 gigabits), sube los dos sentidos a 10 Gbps. La fibra, la luz y la norma a fondo están en el curso [GPON: la red óptica pasiva](https://aaramirez.github.io/gpon/temario.html).

Del otro lado de la OLT empieza la red común del operador. La OLT entrega el tráfico de todas sus casas por unos pocos **enlaces de subida** (*uplinks*), cables o fibras que hablan **Ethernet**, la norma de las redes cableadas IEEE 802.3. Esos enlaces llegan a la **red de agregación** (*aggregation network*), que junta el tráfico de muchas OLT, y de ahí al **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), el equipo que reconoce a cada cliente, le da su dirección y le aplica su plan. El BNG tiene su propio curso: [BNG: la puerta de banda ancha](https://aaramirez.github.io/bng/temario.html).

Dicho en una línea: **la OLT es la frontera entre el mundo óptico y compartido de la PON y el mundo Ethernet del resto del operador.** Hacia abajo habla luz, turnos y canales; hacia arriba habla tramas etiquetadas.

## La analogía de la central de autobuses

> **Imagínalo así.** Piensa en la terminal de una línea de autobuses que atiende a varios barrios. Cada andén es una ruta hacia un barrio distinto. Hacia el barrio, la terminal despacha: los buses salen llenos de encomiendas y en cada parada cada vecino recoge solo las que llevan su nombre. Desde el barrio, los buses de regreso no pueden salir todos a la vez porque el camino es de un solo carril: la terminal publica un horario, minuto a minuto, que dice qué parada sube en qué momento y por cuánto tiempo. Y en su oficina, la terminal lleva la cuenta de todo: qué parada tiene vecinos registrados, qué bus no llegó, qué andén está lleno. Lo que la terminal no hace es vender pasajes a otras ciudades ni revisar documentos: eso pasa en la estación central, más adelante.

La analogía se traduce casi palabra por palabra:

| En la terminal | En la OLT |
|---|---|
| Cada andén y su ruta | Cada **puerto PON** (*PON port*), con su fibra y su grupo de casas |
| Las encomiendas con nombre | La bajada: la OLT manda todo a todas las casas del puerto y cada ONT se queda con lo suyo |
| El horario de regreso | La subida por turnos: la OLT dice a cada ONT cuándo transmitir y cuánto tiempo |
| Ajustar el horario según cuántos pasajeros esperan | El **DBA** (*Dynamic Bandwidth Allocation*, asignación dinámica de ancho de banda), que reparte los turnos según la demanda |
| La oficina que lleva la cuenta | Las alarmas, las potencias y los contadores de cada puerto y de cada ONT |
| La estación central, con taquilla y control de documentos | El BNG, que reconoce al cliente y le aplica su plan |

La palabra clave es **ordenar**. La fibra de un puerto es compartida y no tiene inteligencia: el splitter copia la luz en todas sus ramas. Toda la inteligencia de la PON está en la OLT, que es la que decide quién habla, cuándo y por qué canal.

## Lo que hace la OLT y lo que no

En la conversación diaria de un operador se le atribuyen a la OLT cosas que no hace, y al revés. Ordenarlo ahorra muchas llamadas mal derivadas.

### Lo que sí hace

- **Encender la PON.** Cada puerto tiene un láser que emite la luz de bajada y un receptor que escucha las ráfagas de subida.
- **Reconocer y autorizar las ONT.** Cuando una ONT nueva aparece en el puerto, la OLT le pregunta su **número de serie** (*serial number*), lo compara con su lista y, si está autorizada, le asigna un número dentro del puerto. Es el tema del capítulo 9.
- **Medir la distancia de cada ONT** para que los turnos encajen, lo que se llama **ranging** (medición de distancia), y explicarlo a fondo es tarea del curso de GPON.
- **Repartir los turnos de subida** con el DBA (capítulo 5).
- **Cifrar la bajada** de cada cliente con una clave propia, para que el vecino que recibe la misma luz no pueda leerla.
- **Separar los servicios.** Internet, voz, televisión y gestión viajan por canales distintos dentro de la PON, los **puertos GEM** (de *GPON Encapsulation Method*, método de encapsulado de GPON) y los **T-CONT** (*Transmission Container*, contenedor de transmisión), que son el tema del capítulo 4.
- **Configurar la ONT** por dentro de la fibra con **OMCI** (*ONT Management and Control Interface*, interfaz de gestión y control de la ONT). La OLT es la que habla, pero el detalle de lo que dice está en el curso [ONT: el equipo en casa del cliente](https://aaramirez.github.io/ont/temario.html).
- **Etiquetar y entregar.** Pone a cada trama la etiqueta de su **VLAN** (*Virtual Local Area Network*, red de área local virtual), que dice de qué servicio y de qué zona es, y la manda por el enlace de subida (capítulo 7).
- **Copiar la televisión** solo hacia los puertos donde alguien está mirando un canal (capítulo 8).
- **Cuidar el acceso**: aislar a los vecinos entre sí y agregar a los pedidos de cada cliente la dirección de su puerto (capítulo 10).
- **Vigilar**: sabe en todo momento qué ONT están en línea, con qué potencia llega su luz y cuándo se cayó cada una (capítulo 11).

### Lo que no hace

- **No reconoce al cliente por su nombre ni sabe si pagó.** Para la OLT, un cliente es un número de serie en un puerto. Quien pregunta «¿este usuario existe y está al día?» es el BNG, con ayuda de un servidor de autenticación.
- **No da direcciones IP.** La **dirección IP** (*Internet Protocol address*, dirección del protocolo de Internet), el número con el que el cliente navega, la entrega el BNG. En una red residencial típica la OLT trabaja por debajo de IP, con tramas Ethernet.
- **No aplica la velocidad del plan.** La OLT pone límites dentro de la PON, que el capítulo 6 explica, pero el límite de 200 o 500 Mbps que el cliente pagó lo aplica el BNG.
- **No maneja el Wi-Fi** ni la red de la casa: eso es de la ONT, y se gestiona a distancia con un servidor que se ve en [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html).
- **No sale a Internet ni traduce direcciones.** Eso pasa más adentro, en el BNG y en el **core** (núcleo de la red), los routers grandes que conectan al operador con Internet.

Una regla práctica para atención y para el **NOC** (*Network Operations Center*, centro de operaciones de red): si la OLT ve la ONT en línea con buena potencia, **la luz está bien**; si aun así el cliente no navega, el problema está más arriba, en la sesión del BNG, o más abajo, en la red de la casa.

### Un paquete atraviesa la OLT

Para ver todo junto, sigue lo que le pasa a un pedido de una casa de Las Acacias cuando alguien abre una página web.

*Diagrama: **Lo que hace la OLT con un pedido y su respuesta.** Cuatro participantes: la ONT de la casa, la OLT, la agregación y el BNG; el tiempo corre hacia abajo. En la subida (① a ④), la OLT publica el mapa de turnos, la ONT manda su trama en el turno que le tocó, por su canal GEM de Internet, con la VLAN 100, la que usan todas las casas para Internet; la OLT reconoce el canal, cambia esa etiqueta por las de Internet de esa casa (2010/1307, el capítulo 7 explica de dónde salen esos números) y la manda por el enlace de subida hasta el BNG. En la bajada (⑤ a ⑦), la respuesta vuelve con esas etiquetas; la OLT busca a qué ONT pertenecen, le devuelve la VLAN 100, la cifra con la clave de esa ONT y la difunde por el puerto, donde solo esa ONT la puede leer. Las flechas verdes son la capa de enlace (PON y Ethernet); la naranja, la capa física, la luz. A la derecha, la fase de cada tramo.* ([ver el diagrama](https://aaramirez.github.io/olt/01-que-es-una-olt.html#01-diagrama-3))

En ningún paso la OLT miró la dirección IP de destino: la trama entró por un canal de la PON y salió con una etiqueta, y la respuesta volvió con esa etiqueta y entró al canal correcto. Esa es la esencia del trabajo de la OLT, y casi todo el curso consiste en explicar cómo se configuran esos canales, esos turnos y esas etiquetas para miles de casas a la vez.

### Práctica (en la terminal): Busca la OLT en el camino de tus paquetes (y no la encuentres)

Si tienes fibra en tu casa, entre tu computadora y el BNG de tu operador hay una OLT. Vas a pedir la lista de equipos que atraviesa un paquete hacia un servidor público. Solo se mide: no se cambia nada.

```
# Windows
tracert -d -h 4 1.1.1.1

# macOS y Linux
traceroute -n -m 4 1.1.1.1
```

1. Mira el primer salto: es tu router o tu ONT, con una dirección privada como `192.168.1.1` o `192.168.0.1`.
2. Mira el segundo salto: suele ser el primer router del operador, muchas veces el propio BNG. Anota su dirección.
3. Cuenta cuántos equipos del operador hay entre tu casa y ese segundo salto según la traza.

**Qué observar:** entre tu router y el segundo salto no aparece nada, aunque físicamente tu tráfico pasó por la fibra, por los splitters y por la OLT. La traza solo muestra los equipos que trabajan con direcciones IP y bajan el contador de saltos de cada paquete; la OLT y los switches de agregación trabajan por debajo, con tramas Ethernet, y son invisibles para esta herramienta. Algunos saltos pueden responder con asteriscos (`*`): hay equipos que no contestan, y es normal. Si usas una **VPN** (*Virtual Private Network*, red privada virtual), verás el camino de la VPN, y si tu conexión no es de fibra, tampoco habrá OLT.

## OLT de chasis, compacta y mini OLT

Las OLT del mercado vienen en tres tamaños, y la diferencia no es solo cuántos clientes atienden: cambia cuánta energía piden, dónde caben, qué tan fácil es crecer y qué pasa cuando algo falla.

**La OLT de chasis** (*chassis-based OLT*) es una caja grande, del tamaño de un horno, con ranuras donde se insertan tarjetas: dos de control, varias de servicio con puertos PON, tarjetas de subida, fuentes y ventiladores. Ocupa buena parte de un **rack** (bastidor), el armario metálico estándar de 19 pulgadas donde se montan los equipos. Su ventaja es crecer por partes: se compra el chasis con dos tarjetas y se agregan más a medida que llegan clientes. Un chasis grande con 16 ranuras de servicio llenas de tarjetas de 16 puertos tiene 256 puertos PON: a 64 casas por puerto, más de 16.000 clientes. Casi todas sus piezas pueden ir duplicadas. El capítulo 2 la abre por dentro.

**La OLT compacta** (*compact OLT*) es un chasis chico, de 2 a 4 ranuras de servicio, que ocupa unos pocos espacios del rack. Atiende de unos cientos a unos pocos miles de clientes y suele mantener la redundancia de control y de fuentes. Sirve para nodos chicos, pueblos y edificios grandes.

**La mini OLT** es una caja fija, del tamaño de un switch de oficina, con 4, 8 o 16 puertos PON soldados y sus puertos de subida al frente. No tiene tarjetas que cambiar: si falla, se cambia la caja entera. Consume poco, muchas veces acepta corriente alterna directa y cabe en un gabinete de pared. Es la favorita de los operadores chicos y de las zonas rurales. En el extremo más pequeño existen incluso OLT del tamaño de un módulo óptico, que se enchufan en un puerto de un switch y lo convierten en un puerto PON.

*Diagrama: **Tres tamaños de OLT.** Tres columnas, de la más grande a la más chica: chasis, compacta y mini OLT. Arriba, el dibujo de cada una a la misma escala sobre un rack; debajo, en filas, los puertos PON típicos, cuántos clientes atiende a 64 por puerto, si tiene piezas redundantes, qué energía usa y dónde se instala. Las cifras son de ejemplo, en el orden de magnitud del mercado; cada modelo tiene las suyas en su hoja de datos.* ([ver el diagrama](https://aaramirez.github.io/olt/01-que-es-una-olt.html#01-diagrama-4))

Hay una tensión que conviene entender: **cuanto más grande la OLT, más barato cada puerto, pero más grande el daño cuando falla algo que no está duplicado.** Una mini OLT de 8 puertos que se apaga deja sin servicio a 500 casas; un chasis cuya única tarjeta de control falla puede dejar sin servicio a diez mil. Por eso los chasis grandes llevan todo duplicado, y por eso un operador no pone todo un distrito en una sola caja aunque le alcancen los puertos. El capítulo 2 mide ese «radio de daño» pieza por pieza, y el capítulo 12 lo convierte en diseño.

Fibra Ejemplo tiene que elegir. En la central Norte ya funciona un chasis con ranuras libres; en Las Acacias podría poner, en cambio, una compacta en un gabinete del barrio. Prueba tú con sus números y con otros.

> **Laboratorio interactivo: Elige la OLT**
>
> Mueve cuántos clientes hay que atender, en cuántas zonas separadas por más de 20 km están repartidos y cuántas casas van por puerto, y elige el espacio que hay para instalar. Mira qué tipo de OLT conviene en cada zona, cuántas hacen falta, cuántos puertos quedan libres para crecer y a cuántos clientes deja sin servicio la falla de una caja entera. Prueba con 512 clientes en una zona, como Las Acacias, con y sin la casilla del chasis existente en la central; luego, con 3.000 clientes repartidos en seis pueblos y gabinetes en la calle.
>
> Tamaños de ejemplo: mini OLT de hasta 16 puertos, compacta de 4 ranuras de 16 puertos (64) y chasis de 16 ranuras de 16 puertos (256). Cada modelo del mercado tiene los suyos.
>
> Se usa en la página: https://aaramirez.github.io/olt/01-que-es-una-olt.html#01-lab-1

## Dónde se instala: central, nodo o gabinete en la calle

La OLT no puede estar en cualquier lado. La manda una regla de distancia: en GPON, la norma admite hasta **20 km** de diferencia entre la ONT más cercana y la más lejana de un puerto, y en la práctica el **presupuesto óptico** (*optical budget*), la cuenta de cuánta luz se pierde por el camino, suele limitar el alcance a entre 10 y 20 km según cuánto se divida la fibra. Esa cuenta es del curso de GPON. Para este curso basta la consecuencia: **cada OLT atiende un círculo de unos 20 km a su alrededor, y lo que queda afuera necesita otra OLT.**

Dentro de ese límite hay tres lugares típicos.

**La central** (*central office*, CO). Un edificio del operador, con aire acondicionado, energía de respaldo con baterías y generador, seguridad, y racks llenos de equipos. Ahí viven los chasis grandes. Una central de ciudad puede atender, con varias OLT, a decenas de miles de casas en su círculo. Es el lugar más cómodo para operar: los técnicos llegan en minutos y hay repuestos.

**El nodo** (*node* o *hub*). Un local más chico, alquilado o propio, en un barrio o en un pueblo, con uno o dos racks, energía de respaldo y acceso controlado. Ahí van las compactas o un chasis mediano. Los nodos acercan la OLT a los clientes cuando la central está lejos.

**El gabinete en la calle** (*outdoor cabinet*). Un armario metálico sellado, en una vereda o junto a un poste, con ventilación o aire acondicionado propio y baterías. Ahí entran las mini OLT y algunas compactas **endurecidas** (*hardened*), preparadas para el calor, el frío, el polvo y la humedad. Son útiles en zonas rurales o en barrios lejanos donde no conviene alquilar un local.

*Diagrama: **Tres lugares para una OLT.** Un mapa esquemático con tres círculos de alcance. A la izquierda, la central de la ciudad, con un chasis, atiende un círculo grande y denso. Arriba a la derecha, un nodo de pueblo con una compacta, a más de 20 km de la central, tiene su propio círculo. Abajo, un gabinete en la calle con una mini OLT atiende a un caserío. Las líneas grises gruesas que unen los tres lugares son los enlaces de subida hacia la agregación: la OLT puede estar lejos del BNG, pero no lejos de sus casas.* ([ver el diagrama](https://aaramirez.github.io/olt/01-que-es-una-olt.html#01-diagrama-5))

Las tres opciones tienen costos que no se ven en la factura del equipo. La central tiene la energía y la seguridad ya pagadas, pero obliga a tender fibras troncales largas hasta el barrio. El gabinete acerca la OLT a las casas y acorta la fibra, pero agrega un punto con baterías que mantener, riesgo de robo o vandalismo, y una visita en camioneta cada vez que algo falla. Y en todos los casos hay que llevar el enlace de subida desde la OLT hasta la agregación, que puede estar a decenas de kilómetros sin problema: hacia arriba la distancia la resuelven los módulos ópticos de Ethernet, no la PON.

La energía merece una mención aparte. Las OLT de central se alimentan con corriente continua de **−48 V** (menos 48 voltios), la misma de las centrales telefónicas de siempre, porque se conecta directo a las baterías y no se corta cuando se va la luz de la calle; el capítulo [15 de *Cómo funciona un telco*](https://aaramirez.github.io/telco/15-energia-y-respaldo.html) explica por qué. Las mini OLT suelen aceptar también corriente alterna, con una batería o un sistema de respaldo aparte. **Una OLT sin respaldo de energía es un barrio entero que se apaga con cada corte de luz**, aunque las ONT de las casas tengan batería.

Fibra Ejemplo hace la cuenta para Las Acacias. El barrio está a unos 3 km de la central Norte, y su casa más lejana a 4,6 km de fibra: dentro del alcance; el chasis de esa central tiene ranuras libres, energía con respaldo y técnicos en el edificio. Un gabinete en el barrio ahorraría troncal, pero sumaría un sitio más que vigilar. Decide usar el chasis de la central y agregarle una tarjeta. El capítulo 2 la pone en su ranura.

> **Un caso real.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región creció comprando proveedores chicos de pueblos vecinos. Cada uno traía su red: mini OLT de distintas marcas en casas alquiladas, gabinetes improvisados y hasta una OLT en la trastienda de un comercio, conectada a un enchufe común. Los cortes de luz de la temporada de lluvias se convertían en cortes de servicio de pueblos enteros. El plan de integración no empezó por cambiar equipos, sino por ordenar los sitios: llevó cada OLT a un nodo con baterías o a un gabinete con respaldo, y concentró en compactas los pueblos que tenían varias mini OLT a pocos kilómetros entre sí. Los cortes por energía bajaron mucho, y recién entonces empezó la migración de marcas.

## Fabricantes del mercado y por qué un operador suele tener más de una marca

Las OLT las fabrican pocas empresas grandes y un grupo creciente de marcas más chicas. Como ejemplos públicos del mercado: **Huawei** (familia MA5800), **ZTE** (familia TITAN, como la C600), **Nokia** (familias Lightspan e ISAM FX), **FiberHome** (familia AN6000), y en otros mercados **Calix** y **Adtran**. Para operadores chicos y medianos abundan marcas de mini OLT y compactas de menor costo, como **VSOL**, **C-Data** o la línea UFiber de **Ubiquiti**, y en Brasil fabricantes locales como **Parks** o **Intelbras**. La lista cambia año a año, y ninguna es una recomendación.

Todas cumplen las mismas normas de la **UIT-T** (*International Telecommunication Union – Telecommunication Standardization Sector*, sector de normalización de las telecomunicaciones de la Unión Internacional de Telecomunicaciones): la serie G.984 para GPON y la G.9807.1 para XGS-PON. Por eso la luz y los turnos son iguales en todas. Lo que cambia es todo lo demás: la forma de las tarjetas, los nombres de los comandos, cómo se escriben los perfiles, la numeración de los puertos y el sistema de gestión de cada fabricante.

Hay una tendencia que vale la pena nombrar: la **OLT desagregada** (*disaggregated OLT*). En lugar de comprar caja y software al mismo fabricante, el operador compra un equipo de hardware genérico, una «caja blanca» (*white box*), y lo controla con software abierto. El proyecto de código abierto más conocido es **VOLTHA** (*Virtual OLT Hardware Abstraction*, abstracción de hardware de OLT virtual), que presenta cualquier OLT compatible como si fuera un switch programable. Todavía es minoría en la región, pero empuja a los fabricantes a abrir sus interfaces.

Casi todos los operadores medianos terminan con **más de una marca**, por varias razones:

- **Para no depender de un solo proveedor.** Con dos marcas, el operador negocia precios y no queda atado a los plazos de entrega de uno. Cuando faltaron chips en el mundo, entre 2021 y 2022, los que tenían una segunda marca siguieron instalando.
- **Por historia.** Las compras de otros operadores traen las OLT que esos operadores tenían, y reemplazarlas de golpe cuesta más que convivir.
- **Por tamaño.** La marca de los chasis grandes de la ciudad no siempre tiene una mini OLT barata para el pueblo.
- **Por reglas del país o del cliente.** Algunos gobiernos y algunos clientes empresariales exigen o excluyen fabricantes.

Tener varias marcas tiene un costo diario: cada una tiene sus comandos, sus perfiles y su sistema de gestión, y hay que entrenar a la gente en todas. Por eso existen los **gestores de OLT multimarca**, sistemas que presentan las OLT de varios fabricantes con una sola pantalla. **SmartOLT** es un ejemplo conocido del mercado; los propios fabricantes tienen los suyos para sus equipos. El capítulo 9 los muestra autorizando clientes. Y hay un detalle que toca a la casa: no todas las ONT funcionan bien con todas las OLT, porque cada fabricante interpreta OMCI a su manera. Esa compatibilidad, que se llama **interoperabilidad** (*interoperability*), es tema del curso de ONT.

*Diagrama: **Lo mismo, dicho por tres marcas.** Una sola tarea, autorizar una ONT en la sexta ranura y el cuarto puerto con el plan de 500 Mbps, escrita como la verían tres marcas inventadas (A, B y C). Arriba, un gestor multimarca recibe una sola orden y la traduce. En el medio, cada marca la escribe a su manera: la A cuenta desde 0 y llama a ese puerto `0/5/3`; la B y la C cuentan desde 1 y lo llaman `1/6/4` o `1/1/6/4`; cambian también los nombres de los perfiles y la forma de los comandos. Abajo, lo que no cambia porque lo fija la norma: la luz, los turnos, el número de serie y OMCI. Los comandos son inventados: muestran la forma, no copian ningún producto.* ([ver el diagrama](https://aaramirez.github.io/olt/01-que-es-una-olt.html#01-diagrama-2))

> **En la práctica.** Cuando alguien de ventas o de finanzas pregunta «¿cuántos clientes más caben en esa zona?», la respuesta sale de la OLT: cuántos puertos PON tiene libres, cuántas casas hay ya en cada puerto y cuántas ranuras quedan para tarjetas nuevas. Cuando atención pregunta «¿es un problema de la red o del cliente?», también: si la OLT ve a la ONT en línea con buena potencia, la fibra está bien. Saber qué hace la OLT, y qué no, es saber a quién llamar.

### Fibra Ejemplo a lo largo del curso

Fibra Ejemplo es inventada, y sus datos están elegidos para que las cuentas sean fáciles: cien mil clientes de fibra en tres ciudades, planes de 200 y 500 Mbps, y una red GPON con algunas zonas que ya pasan a XGS-PON. En este curso la seguimos en un solo proyecto: encender Las Acacias. En la parte 1 arma el chasis y lo dimensiona; en la parte 2 convierte sus planes en perfiles; en la parte 3 separa los servicios y autoriza a los primeros vecinos; y en la parte 4 vigila la OLT y sobrevive a la falla de una tarjeta.

La idea con la que cierra este capítulo es la que ordena todo el curso: **la OLT es el punto donde la red óptica del barrio se convierte en tráfico Ethernet para el resto del operador.**

### Pruébate

- **¿Cuáles son las tres piezas de una PON y cuál de ellas está en la central?**
  Respuesta: La ONT en la casa, la red de distribución óptica (fibra y splitters, sin electricidad) en la calle y la OLT en la central o el nodo.
- **Un cliente tiene la ONT en línea con buena potencia según la OLT, pero no navega. ¿Dónde conviene buscar el problema?**
  Respuesta: Fuera de la parte óptica: en la sesión del cliente en el BNG (clave, suspensión, perfil) o en la red de la casa. La luz está bien.
- **¿Quién le aplica al cliente el límite de 500 Mbps de su plan, la OLT o el BNG?**
  Respuesta: El BNG. La OLT pone límites dentro de la PON, pero la velocidad del plan la aplica el BNG.
- **¿Por qué una mini OLT es atractiva para un pueblo y un chasis para una ciudad?**
  Respuesta: La mini OLT es barata, consume poco y cabe en un gabinete, ideal para pocos cientos de clientes; el chasis abarata cada puerto cuando hay miles de clientes, crece por tarjetas y permite duplicar las piezas críticas.
- **¿Por qué hace falta otra OLT para un pueblo a 30 km de la central?**
  Respuesta: Porque una PON GPON alcanza unos 20 km como máximo, y el presupuesto óptico suele dejarlo en menos. Las casas fuera de ese círculo necesitan una OLT más cerca.
- **Da dos razones por las que un operador tiene OLT de más de una marca.**
  Respuesta: Para no depender de un solo proveedor (precios y plazos de entrega), por la historia de compras de otros operadores, porque una marca no tiene todos los tamaños, o por exigencias regulatorias o de clientes.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un rack de 19 pulgadas y qué es una «unidad de rack» (1U)? ¿Cuánto mide?
   Pista: busca «rack unit EIA-310».
2. ¿Por qué las centrales de telecomunicaciones usan −48 V con el polo positivo conectado a tierra, y no +48 V?
   Pista: busca «−48 V positive ground corrosion».
3. ¿Qué es un switch programable y qué tiene que ver con las redes definidas por software (SDN)?
   Pista: busca «SDN OpenFlow» y «VOLTHA SEBA».
4. ¿Qué limitaciones tiene una OLT del tamaño de un módulo óptico (*OLT stick* u OLT en SFP) frente a una OLT normal: cuántas casas atiende, cómo se gestiona y qué pasa con el reparto de turnos?
   Pista: busca «SFP OLT stick limitations».
5. ¿Qué restricciones a fabricantes de equipos de telecomunicaciones se han aplicado en distintos países y por qué razones?
   Pista: busca «restricciones fabricantes 5G seguridad nacional».

### Para saber más

- [La PON por dentro, capítulo 18 de Cómo funciona un telco](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html) · lectura
- [De la casa al core, capítulo 19 de Cómo funciona un telco](https://aaramirez.github.io/telco/19-de-la-casa-al-core.html) · lectura
- [Optical line termination (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Optical_line_termination) · lectura
- [Recomendación UIT-T G.984.1: características generales de GPON](https://www.itu.int/rec/T-REC-G.984.1) · norma
- [VOLTHA: documentación del proyecto de OLT abierta (inglés)](https://docs.voltha.org/) · referencia
