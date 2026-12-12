# OLT: la cabecera de la red de fibra

> El equipo de la central que enciende la fibra de miles de casas: el chasis y sus tarjetas, los puertos PON, los perfiles que reparten la capacidad (DBA, T-CONT y GEM), las VLAN de cada servicio, el aprovisionamiento de cada cliente, la seguridad del acceso y la alta disponibilidad.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/olt/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/olt/temario.html.

## Parte 1 · El equipo

Qué es una OLT, qué tiene adentro y cómo se conecta hacia las casas y hacia la red.

### 01. Qué es una OLT y dónde vive

El equipo que está en la punta de la central de cada PON: qué hace, qué no hace y qué formas tiene en el mercado.

- El mapa en un minuto: la OLT entre la fibra y el BNG (resumen de «Cómo funciona un telco», capítulos 18 y 19)
- La analogía de la central de una línea de autobuses: despacha, ordena los turnos y lleva la cuenta
- Lo que hace la OLT y lo que no: la sesión y la velocidad por cliente son del BNG, el Wi-Fi es de la ONT
- OLT de chasis, compacta y mini OLT
- Dónde se instala: central, nodo o gabinete en la calle
- Fabricantes del mercado, como ejemplos, y por qué un operador suele tener más de una marca

**Laboratorios**

- Elige la OLT: mueve el número de clientes, la densidad y el espacio disponible, y mira qué tipo de OLT conviene y cuántas hacen falta

**Lo que te llevas:** La OLT es el punto donde la red óptica del barrio se convierte en tráfico Ethernet para el resto del operador.

### 02. El chasis por dentro: tarjetas, fuentes y módulos

Las piezas de una OLT de chasis, cómo se numeran y cuál de ellas, si falla, apaga a cuántos clientes.

- El chasis y su placa de fondo
- La tarjeta de control: el cerebro del equipo
- Las tarjetas de servicio PON: 8 o 16 puertos cada una
- Las tarjetas de subida hacia la red
- Fuentes, ventiladores y energía de −48 V
- Módulos ópticos SFP: clase B+, C+ y combo
- Marco, ranura y puerto: la dirección de cada cliente

**Laboratorios**

- Arma el chasis: coloca tarjetas de control, PON, subida y fuentes, y mira cuántos clientes atiende y qué pasa si quitas cada pieza
- La dirección del cliente: haz clic en un puerto y mira cómo se escribe su ubicación (marco/ranura/puerto/ONT)

**Lo que te llevas:** Cada pieza del chasis tiene su radio de daño: una ONT es una casa, un puerto es un barrio, una tarjeta es varios.

### 03. Puertos PON y enlaces de subida: dimensionar la OLT

Cuántas ONT caben en un puerto, cuánta capacidad suman todas y qué tan grueso tiene que ser el enlace hacia la red.

- El puerto PON: una fibra, un splitter y hasta 64 o 128 ONT
- Ocupación de puertos: llenar sin desbordar
- Enlaces de subida de 10 y 100 Gbps y su agregación (LAG)
- Sobresuscripción en la OLT: la suma de los planes frente al enlace real
- Cuándo crecer: más puertos, más tarjetas o tarjetas XGS-PON (la convivencia en la fibra está en «GPON»)
- Lo que se ve en el tablero: puertos llenos, puertos calientes y enlaces al límite

**Laboratorios**

- Dimensiona la OLT: mueve clientes, mezcla de planes de 200 y 500 Mbps y enlaces de subida, y mira dónde aparece el cuello de botella

**Lo que te llevas:** La capacidad de una OLT se mide en tres lugares: el puerto PON, la tarjeta y el enlace de subida; el más angosto manda.

## Parte 2 · Los perfiles: cómo se reparte la capacidad

Canales, turnos y plantillas: la configuración que convierte un plan comercial en reglas dentro de la PON.

### 04. GEM y T-CONT: los canales de cada cliente dentro de la PON

Cómo la OLT abre, para cada casa, carriles separados para Internet, voz, TV y gestión sobre la misma fibra.

- La analogía de la autopista: el T-CONT es el carril de salida de la casa y los puertos GEM son los vehículos que viajan por él
- El puerto GEM: un canal lógico por servicio
- El T-CONT y su identificador: la cola de subida de cada ONT
- Un cliente típico: Internet, voz, TV y gestión, cada uno con su canal
- Cómo llega esta configuración a la ONT (OMCI): está en «ONT»
- Errores comunes: canales que faltan o que se cruzan

**Laboratorios**

- Arma los canales: crea los T-CONT y puertos GEM de un cliente con Internet, voz y TV, y mira qué servicio deja de funcionar si falta uno

**Lo que te llevas:** Cada servicio viaja por su propio canal dentro de la fibra, y por eso puede fallar uno sin que fallen los demás.

### 05. DBA: repartir los turnos según la demanda

La asignación dinámica de ancho de banda decide, mil veces por segundo, cuánto puede hablar cada casa en la subida.

- El turno que la OLT reparte (cómo funciona TDMA está en «GPON»): aquí, quién decide el tamaño
- La analogía del profesor que da la palabra según quién levanta más la mano
- Los tipos de T-CONT: fijo, asegurado, no asegurado y el que se lleva lo que sobra
- La voz primero: por qué el tráfico sensible tiene turno garantizado
- Preguntar o adivinar: DBA con reporte de la ONT y sin él
- Lo que siente el cliente: subida lenta en la hora pico

**Laboratorios**

- Simulador de DBA: pon a diez casas a subir video, voz y archivos, cambia el tipo de T-CONT de cada una y mira cómo se reparte la subida en la hora pico
- La llamada que se corta: quita el turno garantizado a la voz y mira qué pasa cuando el vecino sube un archivo grande

**Lo que te llevas:** Garantizar lo que no puede esperar y repartir el resto según la demanda: así se comparte la subida sin que nadie lo note.

### 06. Perfiles y plantillas: del plan comercial a la configuración

Perfiles de línea, de servicio y de tráfico: configurar una vez y aplicar a miles de clientes sin errores.

- Por qué perfiles: escribir la regla una vez y aplicarla mil
- Perfil de línea: los canales y los turnos
- Perfil de servicio: qué puertos de la ONT llevan qué
- Perfil de tráfico: los límites dentro de la PON
- Un plan de 200 Mbps y uno de 500 Mbps escritos en perfiles
- El límite de velocidad por cliente vive en el BNG: está en «BNG»; aquí, lo que se configura en la PON
- Perfiles distintos en marcas distintas

**Laboratorios**

- Del plan al perfil: elige un plan comercial y mira qué perfiles de línea, servicio y tráfico se le asignan; cambia el plan de 200 a 500 Mbps y mira qué perfil cambia
- El perfil equivocado: aplica a cien clientes un perfil con un error y mira cuántos reclamos llegan y cómo se corrige de una vez

**Lo que te llevas:** Los clientes no se configuran uno por uno: se les asigna un perfil, y corregir el perfil corrige a todos.

## Parte 3 · Los servicios: VLAN y aprovisionamiento

Separar el tráfico de cada servicio y de cada cliente, y dar de alta a un cliente nuevo sin errores.

### 07. VLAN y servicios: separar Internet, voz, TV y gestión

Cómo la OLT etiqueta el tráfico de cada cliente para que el resto de la red sepa de quién es y qué servicio lleva.

- Lo básico de las VLAN y QinQ está en «Cómo funciona un telco», capítulo 4: aquí, cómo los usa la OLT
- Una VLAN por servicio (N:1) frente a una por cliente (1:1)
- Doble etiqueta: la VLAN de afuera dice la zona, la de adentro el cliente
- El puerto de servicio: la regla que une un canal GEM con una VLAN
- Traducir etiquetas: la VLAN de la casa y la VLAN de la red no tienen por qué ser la misma
- Los modelos de referencia del Broadband Forum (TR-101 y TR-156)
- Elegir un modelo: costo, seguridad y facilidad de diagnóstico

**Laboratorios**

- Asignación de VLAN: elige el modelo N:1, 1:1 o doble etiqueta, da de alta a cinco clientes con tres servicios y mira las etiquetas que salen por el enlace de subida
- El cruce: asigna por error la misma VLAN a dos servicios y mira qué ve el BNG y qué siente el cliente

**Lo que te llevas:** Cada servicio y cada cliente salen de la OLT con una etiqueta que dice quién es; un error de etiqueta es un servicio que no llega.

### 08. La TV en la OLT: multicast, IGMP y el cambio de canal

Cómo la OLT copia un canal de TV solo hacia las casas que lo están viendo y por qué ahí se juega la velocidad del zapping.

- Multicast e IGMP en una línea (a fondo en «Cómo funciona un telco», capítulo 23)
- La VLAN de multicast
- La OLT que escucha (IGMP snooping) o que responde en nombre de la red (proxy)
- Copiar el canal solo hacia los puertos PON que lo piden
- Cuántos canales a la vez por puerto
- Los reclamos típicos: canal congelado o que tarda en cambiar

**Laboratorios**

- El partido en el barrio: enciende televisores en distintos puertos PON y mira cuántas copias del canal envía la OLT con y sin snooping

**Lo que te llevas:** La OLT copia el canal lo más cerca posible de quien lo ve: una sola copia por puerto, no una por casa.

### 09. Aprovisionamiento: dar de alta a un cliente en la OLT

Del equipo que aparece sin configurar al cliente navegando: los pasos, quién los hace y cómo se automatizan.

- La ONT que aparece sin configurar en el puerto
- Autorizar la ONT: el número de serie o el LOID (cómo se autentica la ONT está en «ONT»)
- Asignar perfiles, puertos de servicio y VLAN
- A mano, desde un gestor de OLT o desde el orquestador: tres formas de hacer lo mismo
- Gestores de OLT del mercado: SmartOLT y los sistemas de cada fabricante, como ejemplos
- Bajas, cambios de puerto y mudanzas
- Lo que sigue después: la sesión en el BNG y la configuración del equipo por el ACS (en «Gestión remota de equipos»)

**Laboratorios**

- Autoriza la ONT: mira la lista de ONT sin configurar, elige la correcta, asígnale perfil y VLAN y mírala pasar a en línea
- Alta automática: ordena los pasos que llegan desde la orden de servicio y mira dónde se detiene el flujo si el número de serie no coincide

**Lo que te llevas:** Una ONT queda en servicio cuando la OLT la reconoce, le asigna perfiles y la une a sus VLAN; automatizarlo elimina la mayoría de los errores de instalación.

### 10. Seguridad del acceso: vecinos aislados y líneas identificadas

Lo que hace la OLT para que un cliente no vea al otro, no se haga pasar por otro y siempre se sepa de qué puerto viene.

- Aislar a los vecinos: clientes en la misma VLAN que no se ven entre sí
- Límite de direcciones MAC por cliente y protección contra suplantación
- Identificar la línea: la OLT agrega el puerto del cliente a sus pedidos de DHCP y de PPPoE
- ONT robadas o clonadas: lo que la OLT puede detectar
- Proteger el acceso a la OLT misma: usuarios, roles, SSH y listas de acceso
- La seguridad de toda la red está en «Cómo funciona un telco», capítulo 32

**Laboratorios**

- Dos vecinos, una VLAN: activa y desactiva el aislamiento y mira qué puede ver cada casa de la otra
- ¿De dónde viene?: mira un pedido de sesión con y sin la identificación de línea y decide si el BNG puede saber de qué casa es

**Lo que te llevas:** La OLT es el primer guardia: aísla a cada cliente y le pone a su tráfico la dirección de su puerto.

## Parte 4 · Operar la OLT

Vigilarla, mantenerla encendida y actualizarla sin que el barrio lo note.

### 11. Vigilar la OLT: alarmas, potencias y estadísticas del puerto

Lo que la OLT sabe de cada puerto y de cada ONT, y cómo leerlo para encontrar un problema antes que el cliente.

- Las alarmas de la OLT: puerto sin luz, ONT caída, ONT sin energía y tarjeta en falla
- Potencias vistas desde la OLT: lo que llega de cada ONT
- Estadísticas por puerto y por ONT: tráfico, errores y caídas
- Umbrales: cuándo una potencia baja merece una alarma
- Los datos que la OLT entrega a otros sistemas; las alarmas de toda la red y el NOC están en «NMS»

**Laboratorios**

- Tablero del puerto PON: mira las ONT de un puerto con su potencia, estado y última caída, y encuentra la que está a punto de fallar
- Umbrales: mueve el umbral de alarma de potencia y mira cuántas alarmas útiles y cuántas falsas genera

**Lo que te llevas:** La OLT ve cada ONT todo el tiempo: leer sus datos con umbrales bien puestos adelanta las fallas.

### 12. Alta disponibilidad: que una falla no apague el barrio

Tarjetas dobles, enlaces dobles, fibras de respaldo, actualizaciones sin corte y respaldo de la configuración.

- Qué apaga a cuántos: el radio de daño de cada falla
- Control y fuentes redundantes
- Enlaces de subida dobles y hacia dos equipos distintos
- Protección de la PON: un puerto de respaldo para la misma fibra
- Actualizar el software de la OLT: ventanas, versiones y vuelta atrás
- Respaldar la configuración y reemplazar una OLT sin rehacer a mano a miles de clientes

**Laboratorios**

- Quita una pieza: falla la tarjeta de control, una fuente, un enlace o un puerto PON, con y sin redundancia, y mira cuántos clientes se quedan sin servicio y por cuánto tiempo
- La OLT de reemplazo: restaura la configuración desde un respaldo y mira cuántos clientes vuelven solos

**Lo que te llevas:** La OLT se diseña para que ninguna falla sola apague a muchos clientes, y su configuración vive también fuera del equipo.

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

---

# DBA: repartir los turnos según la demanda

*En la subida, 64 casas comparten una sola fibra y solo una puede hablar a la vez. La OLT decide cientos de veces por segundo cuánto tiempo le toca a cada una, y lo hace mirando quién tiene más para decir y qué servicio no puede esperar. Este capítulo abre ese reparto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/olt/05-dba.html.

Son las nueve de la noche en Las Acacias. En la casa de la esquina alguien está en una videollamada de trabajo; dos casas más allá, un adolescente transmite en vivo su partida de videojuegos; enfrente, una fotógrafa sube a la nube las fotos de una boda, varios gigabytes; y en la casa del fondo, una abuela habla por teléfono con su nieta. Las cuatro casas están en el mismo puerto **PON** (*Passive Optical Network*, red óptica pasiva), el 0/5/3, con otras 60. Y en la subida, por la fibra que sale del splitter (divisor óptico) hacia la central, **solo puede hablar una a la vez**.

En el capítulo 4 la **ONT** (*Optical Network Terminal*, terminal de red óptica) de cada casa recibió sus canales y sus filas de subida, los **T-CONT** (*Transmission Container*, contenedor de transmisión): el T-CONT 1 asegurado para la voz y la gestión, el T-CONT 2 de mejor esfuerzo para Internet. Este capítulo responde la pregunta que quedó abierta: **¿cuánto turno le toca a cada fila, y quién lo decide?** La respuesta es el **DBA** (*Dynamic Bandwidth Allocation*, asignación dinámica de ancho de banda), el reparto que hace la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central, según la demanda de cada momento.

*Diagrama: **Dónde estamos.** A la izquierda, cuatro casas del puerto 0/5/3, cada una con sus dos filas de subida, el T-CONT 1 de voz y gestión y el T-CONT 2 de Internet, más o menos llenas según lo que esté haciendo. En el medio, el splitter junta todas las subidas en una sola fibra. A la derecha, dentro de la OLT, el motor de DBA recibe lo que cada casa informa, decide el reparto y lo publica hacia abajo como mapa de turnos. Este capítulo vive en ese motor.* ([ver el diagrama](https://aaramirez.github.io/olt/05-dba.html#05-diagrama-1))

## El turno que la OLT reparte; aquí, quién decide el tamaño

En **GPON** (*Gigabit-capable PON*, PON con capacidad de gigabits, la tecnología de este curso) la subida de cada puerto es de 1,244 Gbps (gigabits por segundo), compartidos por todas las casas del puerto. Para que sus luces no choquen en el splitter, la OLT organiza la subida por turnos, una técnica que se llama **TDMA** (*Time Division Multiple Access*, acceso múltiple por división de tiempo): cada 125 microsegundos publica en la bajada un **mapa de ancho de banda** (*bandwidth map*, o BWmap) que dice qué T-CONT transmite, desde qué instante y durante cuánto. Cómo se mide la distancia de cada casa para que los turnos encajen sin chocar es materia del curso [GPON: la red óptica pasiva](https://aaramirez.github.io/gpon/temario.html). Este capítulo da por hecho que los turnos encajan y se ocupa de otra cosa: **de qué tamaño es cada turno.**

El mapa sale 8.000 veces por segundo, uno cada 125 microsegundos. El cálculo del reparto no hace falta rehacerlo en cada mapa: el motor de DBA de la OLT lo recalcula a su propio ritmo, cada pocos mapas o cada pocos milisegundos según el fabricante, cientos o miles de veces por segundo. Por eso se dice que el DBA decide «mil veces por segundo»: la cifra exacta cambia de un equipo a otro, pero el orden es ese, y es mucho más rápido de lo que una persona percibe.

¿Por qué no repartir la subida en partes iguales y olvidarse? Hagamos la cuenta. Si las 64 casas del puerto tuvieran siempre la misma porción, a cada una le tocarían unos 19 Mbps (megabits por segundo), aunque estuviera dormida. La fotógrafa, con sus gigabytes, quedaría limitada a esos 19 Mbps mientras la casa de al lado no usa nada. Un reparto fijo desperdicia casi toda la capacidad, porque **casi nunca todas las casas suben a la vez**. El DBA hace lo contrario: le da poco a quien no tiene nada para mandar y mucho a quien tiene mucho, sin dejar de cuidar lo que no puede esperar.

## La analogía del profesor que da la palabra

> **Imagínalo así.** Imagina un aula con sesenta y cuatro alumnos y un profesor que reparte la palabra. Solo uno puede hablar a la vez, y cada pocos segundos el profesor anota en el pizarrón el orden de los próximos turnos y cuánto dura cada uno. Antes de escribir mira quién levanta la mano y qué tan alto: el que la levanta apenas tiene una pregunta corta, el que la agita con las dos manos tiene mucho para decir. Pero el profesor también tiene reglas fijas. Al delegado del curso le guarda siempre un minuto, aunque no lo pida. A la alumna que está leyendo un aviso urgente le da la palabra en cuanto la pide, antes que a nadie. Al resto le reparte el tiempo que sobra según cuánto levantan la mano. Y hay profesores que no preguntan: miran quién aprovechó su último turno hablando sin parar y quién se quedó callado, y adivinan.

La traducción a la OLT:

| En el aula | En la PON |
|---|---|
| Los alumnos | Los T-CONT de todas las ONT del puerto |
| La mano levantada y su altura | El **reporte** de la ONT: cuántos datos tiene esperando en la fila de cada T-CONT |
| El pizarrón con el orden de los turnos | El mapa de ancho de banda, que baja cada 125 microsegundos |
| El minuto reservado al delegado, lo pida o no | El ancho de banda **fijo** |
| El aviso urgente que pasa primero cuando lo piden | El ancho de banda **asegurado** |
| El tiempo que sobra, repartido según las manos | El ancho de banda **no asegurado** y el de **mejor esfuerzo** |
| El profesor que mira y adivina | El DBA sin reporte, que observa el tráfico |

## Los tipos de T-CONT: fijo, asegurado, no asegurado y lo que sobra

Cada T-CONT tiene un **descriptor de tráfico** (*traffic descriptor*), su contrato con la OLT. La norma UIT-T G.984.3 de GPON lo arma con cuatro clases de ancho de banda, que el motor de DBA atiende en este orden de prioridad:

1. **Fijo** (*fixed bandwidth*). Una porción reservada en todos los ciclos, **la use o no**. Como el turno ya está garantizado, la ONT ni siquiera tiene que pedirlo: el retardo es el más bajo posible. El precio es el desperdicio: si la fila está vacía, ese tiempo se pierde y nadie más lo puede usar.
2. **Asegurado** (*assured bandwidth*). Una porción garantizada **mientras haya datos esperando**. Si la fila está vacía, la OLT le da ese tiempo a otro; en cuanto llegan datos, se los devuelve en el próximo reparto.
3. **No asegurado** (*non-assured bandwidth*). Lo que sobra después de los fijos y los asegurados, repartido entre los T-CONT que tienen derecho a él, hasta su máximo.
4. **Mejor esfuerzo** (*best effort*). Lo que sobra al final, después de todo lo anterior, hasta su máximo.

A esas clases se suma un **máximo** (*maximum bandwidth*), el techo de cada T-CONT aunque el puerto esté vacío. La suma de fijo y asegurado nunca puede pasar el máximo.

Con esas piezas se arman los cinco **tipos de T-CONT**, la forma en que se los nombra desde las primeras PON de la UIT-T y que todos los gestores de OLT siguen usando:

| Tipo | Contrato | Para qué se usa |
|---|---|---|
| **1** | Solo fijo | Tráfico constante que no tolera ni un retardo extra; servicios de circuito para empresas. Desperdicia lo que no usa |
| **2** | Solo asegurado | Voz y gestión: poco tráfico, garantizado cuando aparece |
| **3** | Asegurado más no asegurado, hasta un máximo | Planes con un mínimo garantizado y más si hay: empresas, video vigilancia |
| **4** | Solo mejor esfuerzo, hasta un máximo | Internet residencial |
| **5** | Combinación de todo lo anterior en un solo T-CONT | ONT con un único T-CONT para todos los servicios; poco usado |

*Diagrama: **Los cinco tipos de T-CONT.** Cinco barras horizontales, una por tipo, sobre una misma escala de ejemplo. Cada barra se pinta con las clases que el tipo tiene: fijo (rosa, reservado siempre), asegurado (verde, garantizado cuando hay datos), no asegurado (violeta, con borde a rayas) y mejor esfuerzo (azul, con borde punteado); la raya negra marca el máximo. Abajo, el orden en que el motor de DBA atiende las clases: primero lo fijo, después lo asegurado, después lo no asegurado y al final el mejor esfuerzo.* ([ver el diagrama](https://aaramirez.github.io/olt/05-dba.html#05-diagrama-3))

Dos detalles que confunden y conviene aclarar.

**El orden no es por casa, es por clase.** El DBA no atiende primero a la ONT 1 y después a la ONT 2. Primero atiende lo fijo de **todas**, después lo asegurado de **todas**, y recién con lo que queda reparte lo no asegurado y el mejor esfuerzo. Por eso el Internet de una casa nunca le quita turno a la voz de otra: la voz asegurada de todo el puerto se sirvió antes.

**La OLT no garantiza lo que no tiene.** Antes de aceptar un perfil, la OLT suma lo fijo y lo asegurado de todos los T-CONT del puerto y verifica que entre en la capacidad de subida. Si no entra, rechaza el alta. Es un **control de admisión** (*admission control*). Con 64 casas y los 2 Mbps asegurados para voz y gestión de cada una (el perfil DBA-VOZ-GEST del capítulo 6), la suma es de 128 Mbps, una fracción pequeña de los 1,244 Gbps; si alguien quisiera asegurar 50 Mbps a cada casa, el puerto no alcanzaría.

### En las normas nuevas los tipos desaparecen, pero las piezas no

En **XG-PON** (*10-Gigabit-capable PON*, PON de 10 gigabits de bajada y 2,5 de subida) y **XGS-PON** (*10-Gigabit-capable Symmetric PON*, su versión simétrica, con 10 gigabits en los dos sentidos), normas UIT-T G.987.3 y G.9807.1, los tipos numerados ya no aparecen como tales. Cada T-CONT se describe directamente con sus piezas: cuánto es fijo, cuánto asegurado, cuál es el máximo y si, por encima de lo garantizado, puede participar del reparto no asegurado, del de mejor esfuerzo o de ninguno. Los tipos 1 a 5 son simplemente combinaciones de esas piezas, y los gestores los siguen mostrando con sus números de siempre.

### Práctica (en la terminal): Lee el contrato de un T-CONT en un modelo de datos público

El **Broadband Forum**, el consorcio que escribe las normas de gestión de las redes de banda ancha, publica en GitHub los modelos de datos **YANG** (*Yet Another Next Generation*, un lenguaje para describir configuraciones) con los que se configuran las OLT modernas. Uno de ellos describe el perfil de tráfico de un T-CONT. Vas a descargarlo y listar sus campos. Solo se lee un archivo público.

```
# Windows (PowerShell)
curl.exe -s https://raw.githubusercontent.com/BroadbandForum/yang/master/standard/interface/bbf-xpongemtcont-traffic-descriptor-profile-body.yang | Select-String "leaf |enum "

# macOS y Linux
curl -s https://raw.githubusercontent.com/BroadbandForum/yang/master/standard/interface/bbf-xpongemtcont-traffic-descriptor-profile-body.yang | grep -E "leaf |enum "
```

1. Busca los tres anchos de banda del contrato: `fixed-bandwidth`, `assured-bandwidth` y `maximum-bandwidth`.
2. Busca el campo `additional-bw-eligibility-indicator` y sus tres valores posibles.
3. Arma en papel el tipo 3 y el tipo 4 con esos campos.

**Qué observar:** el modelo no tiene un campo «tipo»; tiene exactamente las piezas de este capítulo. Un tipo 4 es fijo 0, asegurado 0, un máximo y elegibilidad `best-effort-sharing`; un tipo 3 es un asegurado, un máximo mayor y elegibilidad `non-assured-sharing`; un tipo 2 tiene el máximo igual al asegurado y elegibilidad `none`. Si abres el archivo completo en el navegador, verás que cada campo cita la cláusula de la norma G.984.3 de la que sale. Los campos `priority` y `weight` sirven para desempatar entre T-CONT de la misma clase, y cada fabricante los usa a su manera.

> **Laboratorio interactivo: Simulador de DBA**
>
> Diez casas del puerto 0/5/3 en la hora pico. Elige qué hace cada una (videollamada, voz, subir archivos o nada) y con qué tipo de T-CONT sube, y mueve la capacidad de subida que queda libre para ellas. Mira en las barras cuánto recibe cada casa de cada clase y en la lectura quién queda satisfecho, quién no y cuánto se desperdicia. Prueba «Hora pico de Las Acacias», después pon a todas en tipo 1 y por último a todas en tipo 4.
>
> Simplificado: cada casa tiene un solo T-CONT para su actividad. Contratos de ejemplo: tipo 1, 20 Mbps fijos; tipo 2, 20 asegurados; tipo 3, 10 asegurados y hasta 100; tipo 4, hasta 100 de mejor esfuerzo. Lo no asegurado y el mejor esfuerzo se reparten en partes justas: nadie recibe más de lo que pide y lo que uno no usa pasa a los demás.
>
> Se usa en la página: https://aaramirez.github.io/olt/05-dba.html#05-lab-1

## La voz primero: por qué el tráfico sensible tiene turno garantizado

La voz es el caso de manual. Una llamada telefónica manda un paquete pequeño cada 20 milisegundos, y cada paquete lleva un pedacito de conversación. Con el **códec** (codificador y decodificador, el programa que convierte la voz en bits y de vuelta) más común, G.711, una llamada ocupa menos de 100 kbps (kilobits por segundo) contando las cabeceras: casi nada frente a los 1,244 Gbps del puerto. El problema de la voz no es la cantidad, es **el tiempo**. Un paquete de voz que llega 200 milisegundos tarde ya no sirve: el teléfono lo descarta, y en la llamada se oye un corte o una voz metálica. El teléfono tiene un pequeño colchón de espera, el **búfer de fluctuación** (*jitter buffer*), que absorbe diferencias de unas decenas de milisegundos, pero no más.

Ahora imagina la voz de la abuela en la misma fila que el Internet de su casa, un T-CONT de mejor esfuerzo, mientras la fotógrafa y el adolescente suben a todo lo que da el puerto. La fila de mejor esfuerzo recibe solo lo que sobra después de todo lo demás, y en la hora pico sobra poco. Los paquetes de voz esperan detrás de los paquetes de Internet de la propia casa y detrás del reparto de todo el barrio. Algunos llegan tarde, otros no llegan. La llamada se entrecorta, y solo en la hora pico.

Con la voz en el T-CONT 1 asegurado, todo cambia. El motor de DBA sirve lo asegurado de todas las casas **antes** que cualquier mejor esfuerzo, así que la fila de voz recibe su turno en cada reparto, sin importar lo que suban los vecinos. La voz de la abuela no compite con la fotógrafa: compite solo con la voz y la gestión de las otras casas, que es poca y está garantizada para todas.

En Las Acacias ese T-CONT 1 es de tipo 2 con 2 Mbps asegurados, de sobra para una o dos líneas de voz y la gestión, y el T-CONT 2 de Internet es de tipo 4 con un techo apenas por encima del plan: 220 Mbps en el de 200 y 550 Mbps en el de 500. El capítulo 6 escribe esos contratos en los perfiles DBA-VOZ-GEST, DBA-INET-200 y DBA-INET-500.

¿Por qué Fibra Ejemplo usa tipo 2 y no tipo 1 para la voz? Las dos opciones garantizan el turno. El tipo 1 reserva el tiempo aunque no haya llamada, y una casa habla por teléfono unos minutos al día: con 512 casas, el tipo 1 tendría reservada todo el día una porción que casi nunca se usa. El tipo 2 garantiza lo mismo cuando hay llamada y devuelve el tiempo cuando no la hay. El precio es mínimo: la ONT tiene que pedir el turno antes de usarlo, lo que agrega un retardo de muy pocos milisegundos, imperceptible en una llamada. Hay operadores que prefieren el tipo 1 para la voz porque es el más simple de razonar; los dos son correctos.

La gestión viaja en el mismo T-CONT 1 por una razón parecida: el día que el cliente llama diciendo «Internet anda lento», su conexión suele estar saturada, y es justo cuando atención quiere entrar al equipo a revisarlo. Si la gestión estuviera en la fila de Internet, el técnico no llegaría.

*Diagrama: **La misma llamada, con y sin turno garantizado.** Dos líneas de tiempo de un segundo, una arriba de la otra, con los paquetes de voz que salen cada 20 milisegundos. Arriba, la voz en el T-CONT asegurado: todos los paquetes llegan casi sin demora y a ritmo parejo. Abajo, la voz en el T-CONT de mejor esfuerzo mientras el barrio sube archivos: los paquetes llegan con demoras irregulares; los que pasan la línea punteada del búfer del teléfono, en naranja, se pierden y la llamada se entrecorta.* ([ver el diagrama](https://aaramirez.github.io/olt/05-dba.html#05-diagrama-5))

> **Laboratorio interactivo: La llamada que se corta**
>
> La abuela habla por teléfono mientras los vecinos de su puerto suben archivos. Elige si su voz va en el T-CONT 1 asegurado o en el T-CONT 2 de mejor esfuerzo, junto con su Internet, y mueve cuántos vecinos suben archivos grandes. Mira en la línea de tiempo cuánto tarda cada paquete de voz, cuántos se pierden y cómo suena la llamada. Empieza con la voz asegurada y 20 vecinos; luego quítale el turno garantizado.
>
> Modelo simplificado de un puerto GPON con unos 1.100 Mbps útiles de subida: cada vecino que sube archivos pide hasta 100 Mbps y el resto del barrio suma 150 Mbps. La voz manda un paquete cada 20 ms; el teléfono espera hasta 60 ms y descarta lo que llega más tarde. Las demoras son ilustrativas.
>
> Se usa en la página: https://aaramirez.github.io/olt/05-dba.html#05-lab-2

## Preguntar o adivinar: DBA con reporte de la ONT y sin él

El profesor de la analogía tiene dos estilos. Uno pregunta y el otro observa. La norma G.984.3 describe los dos, y los fabricantes los implementan con nombres parecidos.

**Con reporte** (*status reporting*, SR-DBA). La OLT, en el mismo mapa de turnos, le pide a la ONT que agregue un reporte al comienzo de su próxima ráfaga. La ONT responde con el **DBRu** (*Dynamic Bandwidth Report upstream*, reporte dinámico de ancho de banda de subida): un campo corto que dice cuántos datos tiene esperando en la fila de ese T-CONT. Con los reportes de todos, el motor de DBA hace el reparto del próximo ciclo. Es la mano levantada: la OLT sabe exactamente quién tiene cuánto.

*Diagrama: **Un ciclo de DBA con reporte.** Tres participantes: la ONT de la fotógrafa, la ONT de la abuela y la OLT con su motor de DBA; el tiempo corre hacia abajo. ① La OLT publica un mapa que da un turno a cada T-CONT y pide reporte. ② y ③ Cada ONT sube en su turno y agrega su reporte: «tengo 40 MB esperando en el T-CONT 2», «tengo 2 paquetes de voz en el T-CONT 1». ④ El motor de DBA sirve primero lo asegurado, la voz, y reparte lo que sobra entre los que tienen datos. ⑤ El mapa siguiente lo refleja: turno corto y puntual para la voz, turno largo para la fotógrafa. ⑥ La fotógrafa usa su turno largo y agrega un nuevo reporte: el ciclo vuelve a empezar. A la derecha, las fases: pedir, decidir y transmitir.* ([ver el diagrama](https://aaramirez.github.io/olt/05-dba.html#05-diagrama-2))

**Sin reporte** (*non-status reporting*, también llamado de **monitoreo del tráfico**, TR-DBA, de *traffic monitoring*). La OLT no pregunta: mira qué hizo cada T-CONT con su último turno. Si la ONT lo llenó entero de datos, probablemente tiene más, y la OLT le agranda el turno. Si lo llenó con **tramas de relleno** (*idle frames*), las tramas vacías que una ONT manda cuando no tiene nada que decir, le sobró, y la OLT se lo achica. Es el profesor que adivina.

*Diagrama: **Preguntar o adivinar.** Dos gráficos con la misma demanda de una ONT a lo largo de diez ciclos de reparto (la línea punteada): poca, luego mucha de golpe y después poca otra vez. Las barras verdes son el turno que da la OLT. A la izquierda, con reporte, el turno sigue a la demanda un ciclo después. A la derecha, por observación, el turno sube de a poco, como una escalera, mientras la ONT llena sus turnos, y baja de a poco cuando aparece relleno. Lo naranja es turno de más, que la ONT llena con relleno: capacidad desperdiciada.* ([ver el diagrama](https://aaramirez.github.io/olt/05-dba.html#05-diagrama-4))

|  | Con reporte (SR-DBA) | Sin reporte (TR-DBA) |
|---|---|---|
| Qué necesita de la ONT | Que sepa armar el reporte DBRu | Nada: funciona con cualquier ONT |
| Qué tan rápido reacciona | En uno o dos ciclos sabe la demanda real | Tantea: tarda más en llegar a la demanda real |
| Cuánto desperdicia | Poco: da lo que le piden | Más: da de más por las dudas, o de menos mientras tantea |
| Cuándo conviene | Casi siempre, con ONT que lo admiten | Con ONT viejas o de otra marca que no reportan bien |

En la práctica, las OLT actuales usan el DBA con reporte con casi todas las ONT y caen al de observación con las que no reportan. Es una de esas diferencias que no se ven en un perfil pero aparecen en la interoperabilidad entre marcas: una ONT que reporta mal puede recibir turnos más chicos de lo que necesita, y el cliente lo siente como una subida lenta sin motivo aparente. Ese tema es del curso [ONT: el equipo en casa del cliente](https://aaramirez.github.io/ont/temario.html).

## Lo que siente el cliente: subida lenta en la hora pico

Todo esto termina en una experiencia concreta. El cliente no ve T-CONT ni mapas; ve que la videollamada se pixela, que la subida a la nube tarda o que el juego en línea se pone lento. Para ordenar el diagnóstico conviene separar tres causas que se parecen.

**El techo de su propio plan.** El máximo del T-CONT de Internet y, más arriba, el límite del plan que aplica el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha) ponen un techo a la subida de cada casa, aunque el puerto esté vacío. Si el cliente sube siempre a la misma velocidad, de día y de noche, está en su techo; ese límite está en el curso [BNG: la puerta de banda ancha](https://aaramirez.github.io/bng/temario.html) y en los perfiles del capítulo 6.

**La congestión del puerto PON.** Si de día sube rápido y a las 21 horas sube lento, y lo mismo les pasa a los vecinos de su puerto, el puerto está lleno: la suma de lo que quieren subir todas las casas pasa los 1,244 Gbps y el mejor esfuerzo se reparte en porciones más chicas. La OLT lo muestra: el uso de subida del puerto cerca del 100 % en la hora pico, y los T-CONT de Internet recibiendo menos de lo que piden. La solución no es tocar el DBA sino crecer, con menos casas por puerto o con XGS-PON, como se vio en el capítulo 3.

**Todo lo demás.** Un Wi-Fi saturado, una computadora con una copia de respaldo andando o el router de la casa con una fila enorme en la subida producen los mismos síntomas. Por eso la regla del capítulo 1 sigue valiendo: si la OLT ve la ONT bien y el puerto descansado, el problema está en otro lado.

*Diagrama: **Un día en la subida del puerto 0/5/3.** Un gráfico de áreas de 0 a 24 horas. La franja baja y pareja, en verde, es lo asegurado de voz y gestión de las 64 casas, 128 Mbps, siempre servido primero (lo que no se usa se presta al resto). Encima, en azul, la demanda de mejor esfuerzo sube a la mañana, se mantiene a la tarde y se dispara entre las 20 y las 23 horas. La línea horizontal es la capacidad de subida del puerto: cuando la demanda la pasa, en naranja, cada casa recibe menos de lo que pide, pero la franja de voz no se toca. Las cifras son de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/olt/05-dba.html#05-diagrama-6))

### Práctica (en el navegador): Mide tu subida y tu demora con carga

Vas a medir tu conexión dos veces, en una hora tranquila y en la hora pico de tu barrio (entre las 20 y las 23 horas), y comparar la subida y la demora cuando la conexión está ocupada. No necesitas registrarte.

1. Si puedes, conecta la computadora al router con cable, para que el Wi-Fi no se meta en la medición.
2. Abre `https://speed.cloudflare.com/` y espera a que termine la prueba.
3. Anota la velocidad de subida (*Upload*) y la demora con carga en subida (*Loaded latency*, la latencia medida mientras la conexión está subiendo datos) junto a la demora sin carga (*Unloaded latency*).
4. Repite la prueba en la hora pico y compara.

**Qué observar:** si la subida en la hora pico es bastante menor que en la hora tranquila, parte de tu subida está compartida y en esos momentos te toca una porción más chica: puede ser el DBA de tu puerto PON o, más arriba, la red del operador. Si la subida es igual en los dos horarios, estás en el techo de tu plan. La diferencia entre la demora con carga y sin carga muestra cuánto esperan tus paquetes en las filas cuando la conexión está ocupada; esa espera es la que siente una llamada o un juego. Parte de ella está en el router de tu casa, y no en la PON: una medición no distingue dónde está la fila. Si tu conexión no es de fibra, verás los mismos efectos con otra tecnología de acceso.

> **Un caso real.** Un operador FTTH (*Fiber To The Home*, fibra hasta el hogar) de la región ofrecía un plan para pequeñas empresas «con subida garantizada». Al principio lo configuraba igual que el residencial, con un T-CONT de mejor esfuerzo, y solo cambiaba el máximo. Los reclamos llegaron de comercios que subían video de sus cámaras de seguridad: de noche, cuando el barrio residencial subía fotos y videos, sus cámaras se cortaban. El operador cambió el perfil del plan empresarial a un T-CONT tipo 3, con una porción asegurada igual a la subida garantizada del contrato y un máximo por encima. Antes de aplicarlo revisó, puerto por puerto, que la suma de lo asegurado entrara en la capacidad, y en dos puertos tuvo que mover clientes. Los cortes nocturnos de las cámaras desaparecieron.

> **En la práctica.** Cuando un cliente reclama «la subida es lenta», hay tres preguntas que ordenan el caso: ¿pasa siempre o solo de noche?, ¿le pasa a los vecinos del mismo puerto?, ¿qué tipo de T-CONT tiene ese servicio? Siempre y solo él: es su techo o su casa. Solo de noche y a todo el puerto: el puerto está lleno y hay que crecer. Solo un servicio sensible, como la voz o las cámaras, que se corta de noche: casi seguro está en un T-CONT sin garantía.

La idea con la que cierra este capítulo resume el oficio del DBA: **garantizar lo que no puede esperar y repartir el resto según la demanda: así se comparte la subida sin que nadie lo note.**

### Pruébate

- **¿Qué diferencia hay entre el ancho de banda fijo y el asegurado?**
  Respuesta: El fijo se reserva en todos los ciclos aunque no se use, y ese tiempo se pierde si la fila está vacía. El asegurado se garantiza solo mientras haya datos esperando; si no hay, la OLT lo presta a otros.
- **¿En qué orden atiende el motor de DBA las clases de ancho de banda?**
  Respuesta: Primero lo fijo, después lo asegurado, después lo no asegurado y al final el mejor esfuerzo, y cada clase para todos los T-CONT del puerto antes de pasar a la siguiente.
- **¿Por qué Fibra Ejemplo usa un T-CONT tipo 4 para el Internet residencial?**
  Respuesta: Porque no necesita un piso garantizado por casa y así puede usar todo lo que sobra en el puerto hasta su máximo; garantizarle un mínimo a cada casa reservaría capacidad que casi nunca se usa a la vez.
- **Un cliente dice que sus llamadas se cortan solo de noche, y que Internet anda bien. ¿Qué sospechas?**
  Respuesta: Que su voz viaja en un T-CONT sin garantía, como el de mejor esfuerzo, y en la hora pico espera detrás del tráfico del barrio. Hay que revisar que el canal de voz, su puerto GEM (*GPON Encapsulation Method*, método de encapsulado de GPON; capítulo 4), esté en el T-CONT asegurado.
- **¿Qué ventaja tiene el DBA por observación (TR-DBA) sobre el de reporte, si es menos preciso?**
  Respuesta: Que funciona con cualquier ONT, aunque no sepa armar el reporte DBRu.
- **¿Por qué la OLT rechaza un perfil que asegura 50 Mbps a cada una de 64 casas de un puerto GPON?**
  Respuesta: Porque la suma de lo asegurado, 3,2 Gbps, no entra en los 1,244 Gbps de subida del puerto. El control de admisión no deja garantizar lo que el puerto no tiene.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un microsegundo y cuántos caben en un milisegundo? ¿Por qué 125 microsegundos es una cifra que viene de la telefonía?
   Pista: busca «125 microsegundos 8 kHz muestreo telefonía».
2. ¿Qué es un códec de voz como G.711 y por qué hay otros que ocupan mucho menos ancho de banda?
   Pista: busca «G.711 G.729 ancho de banda».
3. ¿Qué es la puntuación MOS (*Mean Opinion Score*) con la que se mide la calidad de una llamada?
   Pista: busca «MOS calidad de voz UIT-T P.800».
4. ¿Qué es el *bufferbloat* y por qué el router de la casa puede agregar más demora que la red del operador?
   Pista: busca «bufferbloat».
5. ¿Cómo reparte los turnos de subida EPON, la familia de PON del IEEE, con sus mensajes GATE y REPORT?
   Pista: busca «EPON MPCP GATE REPORT».

### Para saber más

- [La PON por dentro, capítulo 18 de Cómo funciona un telco](https://aaramirez.github.io/telco/18-la-pon-por-dentro.html) · lectura
- [Calidad de servicio, capítulo 26 de Cómo funciona un telco](https://aaramirez.github.io/telco/26-calidad-de-servicio.html) · lectura
- [Recomendación UIT-T G.984.3: la capa de convergencia de transmisión de GPON, con el DBA](https://www.itu.int/rec/T-REC-G.984.3) · norma
- [Recomendación UIT-T G.9807.1: XGS-PON](https://www.itu.int/rec/T-REC-G.9807.1) · norma
- [Dynamic bandwidth allocation (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Dynamic_bandwidth_allocation) · lectura

---

# Perfiles y plantillas: del plan comercial a la configuración

*Fibra Ejemplo ya sabe qué canales y qué turnos necesita cada casa. Ahora tiene que escribirlos para 512 clientes sin equivocarse ni una vez. La respuesta no es teclear más rápido: es escribir la regla una sola vez, ponerle nombre y asignársela a todos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/olt/06-perfiles.html.

En los capítulos 4 y 5, Fibra Ejemplo decidió cómo viaja el tráfico de cada casa de Las Acacias dentro de la **PON** (*Passive Optical Network*, red óptica pasiva), que en este curso es **GPON** (*Gigabit-capable PON*, PON con capacidad de gigabits). Cada **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo de la casa, tiene dos colas de subida: el **T-CONT** (*Transmission Container*, contenedor de transmisión) 1, con turno asegurado, para la voz y la gestión, y el T-CONT 2, de mejor esfuerzo, para Internet. Y tiene tres canales, los **puertos GEM** (de *GPON Encapsulation Method*, método de encapsulado de GPON): el 1 para Internet, el 2 para la voz y el 3 para la gestión. La TV llega por un canal multicast que comparten todas las casas del puerto.

Eso, para una casa, son una docena de líneas de configuración. Para 512 casas son más de seis mil. Y el área de ventas no vende «T-CONT tipo 2 con un GEM mapeado a la VLAN 30» (la **VLAN**, *Virtual Local Area Network* o red local virtual, es la etiqueta que separa el tráfico de cada servicio): vende «Hogar 500», un plan con nombre, precio y velocidad. Este capítulo trata del puente entre los dos mundos: los **perfiles**, las plantillas con nombre donde la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central, guarda la configuración que comparten muchos clientes.

*Diagrama: **Sin perfiles y con perfiles.** A la izquierda, tres ONT configuradas una por una: cada una lleva su copia completa de T-CONT, GEM, turnos y límites, y en la tercera alguien tecleó mal un número (resaltado en rojo). A la derecha, las mismas tres ONT, y 509 más, guardan solo lo que es suyo (su número de serie y su lugar en el puerto) y apuntan con una flecha a tres perfiles con nombre: uno de línea, uno de servicio y uno de tráfico. Corregir o mejorar un perfil cambia a todas las ONT que lo usan.* ([ver el diagrama](https://aaramirez.github.io/olt/06-perfiles.html#06-diagrama-1))

## Por qué perfiles: escribir la regla una vez y aplicarla mil

> **Imagínalo así.** Piensa en una cadena de cafeterías con cien locales. La casa central no le explica a cada cajero, por teléfono y de memoria, cómo se prepara un capuchino grande: escribe la receta una vez, le pone nombre («capuchino grande») y la manda a todos los locales. El cajero solo anota el pedido: «un capuchino grande para la mesa 4». Si la casa central decide usar menos azúcar, cambia la receta y al día siguiente los cien locales lo preparan igual. Si la receta trae un error, los cien locales lo cometen a la vez; pero se corrige en un solo lugar.

La OLT funciona igual. Un **perfil** (*profile*), que algunas marcas llaman **plantilla** (*template*), es un conjunto de parámetros guardado en la OLT con un nombre o un número. A la ONT de cada casa no se le escribe la configuración completa: se le asigna el perfil por su nombre. La traducción de la analogía es directa:

| En la cafetería | En la OLT |
|---|---|
| La receta con nombre | El perfil: «LINEA-500», «SRV-HGU» |
| El pedido de cada mesa | Lo propio de cada cliente: número de serie, puerto y número de ONT, VLAN de cliente |
| Cambiar la receta | Modificar el perfil: cambia en todas las ONT que lo usan |
| El menú que ve el cliente | El plan comercial: «Hogar 500» |

La clave está en la segunda fila. Todo lo que se repite entre clientes va en un perfil; lo único que se escribe cliente por cliente es lo que lo hace único: su **número de serie** (*serial number*), su dirección marco/ranura/puerto/ONT, por ejemplo `0/5/3/12`, y su etiqueta de cliente en la VLAN, que es tema del capítulo 7. Con eso, dar de alta a un cliente pasa de doce líneas a dos o tres, y el capítulo 9 lo automatiza del todo.

Los perfiles traen cuatro ventajas:

- **Menos errores.** Quien instala no elige un número de turno ni un canal: elige un nombre de una lista corta.
- **Cambios masivos en un paso.** Si Fibra Ejemplo decide que la gestión necesita un poco más de turno asegurado, cambia un perfil y no 512 configuraciones.
- **Orden y auditoría.** Contar cuántos clientes tienen «LINEA-500» es una consulta; revisar 512 configuraciones sueltas para ver cuáles se parecen, no.
- **Un idioma común con los sistemas.** El **BSS** (*Business Support Systems*, sistemas de soporte del negocio), donde viven los clientes y sus planes, no necesita saber de T-CONT: le basta saber que el plan «Hogar 500» corresponde al perfil «LINEA-500». Ese catálogo es tema del curso [BSS](https://aaramirez.github.io/bss/temario.html).

Hay un detalle técnico que importa: la ONT **apunta** al perfil, no lo copia. En la mayoría de las marcas, cuando se modifica un perfil que ya usan muchas ONT, la OLT vuelve a configurar cada una de esas ONT por su canal de gestión, **OMCI** (*ONT Management and Control Interface*, interfaz de gestión y control de la ONT). Algunas marcas piden confirmar el cambio con un paso explícito y otras no dejan modificar un perfil en uso: obligan a crear uno nuevo y mover a los clientes. Las tres formas existen en el mercado, y conviene saber cuál tiene cada OLT antes de tocar un perfil con miles de clientes.

En GPON se usan tres familias de perfiles, que reparten la configuración de una casa en tres preguntas: **cómo viaja** el tráfico por la fibra (perfil de línea), **por qué puerto de la ONT** sale (perfil de servicio) y **cuánto y con qué prioridad** (perfil de tráfico). Los nombres cambian de marca en marca, pero la división en tres se repite en casi todas.

## Perfil de línea: los canales y los turnos

El **perfil de línea** (*line profile*) describe lo que pasa en la fibra entre la ONT y la OLT: cuántos T-CONT tiene la ONT, qué turnos recibe cada uno, qué puertos GEM viajan por cada T-CONT y qué tráfico entra a cada GEM. Es la receta de los capítulos 4 y 5 escrita una sola vez.

El perfil de línea casi nunca escribe los turnos directamente: los toma de otro perfil más chico, el **perfil de DBA** (*DBA profile*), que dice de qué tipo es el T-CONT y cuánto ancho de banda se le asegura y cuánto como máximo. **DBA** (*Dynamic Bandwidth Allocation*, asignación dinámica de ancho de banda) es el mecanismo del capítulo 5 que reparte los turnos de subida. Separarlos tiene una ventaja: el mismo perfil de DBA de la voz sirve para todos los planes.

Fibra Ejemplo define dos perfiles de DBA y los usa en sus dos perfiles de línea:

| Perfil de DBA | Tipo de T-CONT | Asegurado | Máximo | Para qué |
|---|---|---|---|---|
| DBA-VOZ-GEST | tipo 2, asegurado | 2 Mbps | 2 Mbps | voz y gestión, en los dos planes |
| DBA-INET-200 | tipo 4, mejor esfuerzo | 0 | 220 Mbps | Internet del plan de 200 |
| DBA-INET-500 | tipo 4, mejor esfuerzo | 0 | 550 Mbps | Internet del plan de 500 |

Dos Mbps alcanzan de sobra para dos llamadas telefónicas y el tráfico de gestión de una ONT. El techo de Internet va un poco por encima de la velocidad del plan, un 10 %, a propósito: Fibra Ejemplo quiere que la PON **nunca** sea la que frena al cliente. El que corta exacto en 200 o en 500 es el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), y la última sección de este capítulo explica por qué.

Con eso, el perfil de línea del plan de 500 queda así:

*Diagrama: **El perfil de línea «LINEA-500» por dentro.** A la izquierda, el tráfico que entra a la ONT, separado por servicio: Internet (VLAN 100), voz (VLAN 30) y gestión (VLAN 50). En el medio, la regla de reparto: cada servicio entra a su puerto GEM (GEM 1, 2 y 3). A la derecha, los dos T-CONT con su perfil de DBA: el T-CONT 1, asegurado, lleva los GEM de voz y gestión; el T-CONT 2, de mejor esfuerzo con techo de 550 Mbps, lleva el GEM de Internet. Abajo, en gris, lo que el perfil **no** dice porque es propio de cada cliente: el número de serie, la dirección `0/5/3/12` y la etiqueta de cliente. El perfil «LINEA-200» es idéntico salvo por la caja resaltada: el perfil de DBA del T-CONT 2.* ([ver el diagrama](https://aaramirez.github.io/olt/06-perfiles.html#06-diagrama-2))

Observa qué poco cambia entre un plan y otro: solo el perfil de DBA del T-CONT de Internet. Es una señal de buen diseño: cuanto más se parecen los perfiles entre sí, menos sorpresas hay al pasar a un cliente de uno a otro.

El reparto de tráfico entre los GEM, que algunas marcas llaman **mapeo** (*mapping*), se hace por la VLAN con que la ONT marca cada servicio: lo que llega marcado con la VLAN 100 va al GEM 1 (Internet), lo de la VLAN 30 al GEM 2 (voz) y lo de la VLAN 50 al GEM 3 (gestión). Son las VLAN de la casa, iguales en todas las ONT. Fíjate en lo que **no** está en el perfil: la etiqueta de cliente de Internet, distinta para cada casa, y la etiqueta de la zona, la **S-VLAN** (*Service VLAN*, la VLAN externa que agrupa a los clientes de una zona) 2010 de Las Acacias. Las pone la OLT del lado de la red, en el **puerto de servicio** (*service port*) de cada cliente, que es tema del capítulo 7.

## Perfil de servicio: qué puertos de la ONT llevan qué

El perfil de línea termina en la ONT. El **perfil de servicio** (*service profile*) sigue el camino un paso más, hasta la casa: dice cuántos puertos de cada tipo tiene la ONT y qué servicio sale por cada uno. Una ONT típica tiene puertos **Ethernet** (*ETH*), donde se enchufa una computadora o un televisor; puertos telefónicos **POTS** (*Plain Old Telephone Service*, servicio telefónico tradicional), donde se enchufa un teléfono común; y muchas veces Wi-Fi.

Aquí manda el tipo de ONT, y hay dos grandes familias:

- La **SFU** (*Single Family Unit*, unidad para una vivienda) es una ONT **puente** (*bridge*): no tiene router adentro. Lo que llega por el GEM de Internet sale tal cual por un puerto Ethernet hacia un router aparte, que es el que se conecta. El perfil de servicio tiene que decir por cuál puerto y con qué VLAN.
- La **HGU** (*Home Gateway Unit*, unidad de pasarela del hogar) es una ONT con router incorporado, con Wi-Fi y puertos para la casa. El tráfico de Internet no sale «crudo» por un puerto: entra al router interno, que se conecta con el BNG y reparte la red de la casa. El perfil de servicio de la OLT solo tiene que entregarle los canales; la configuración del router, el Wi-Fi y la clave la pone otro sistema, el servidor de gestión remota.

Fibra Ejemplo instala HGU en Las Acacias. Su perfil de servicio «SRV-HGU» dice tres cosas: que la ONT tiene 4 puertos Ethernet y 2 telefónicos; que Internet y gestión van al router interno, y que la voz sale por los puertos telefónicos. Para algunos edificios con router propio del cliente tiene además «SRV-SFU», y para los clientes con televisión, «SRV-HGU-TV» (o «SRV-SFU-TV» si la casa tiene SFU), que agrega a su perfil base la VLAN de multicast 40 y el permiso para que la ONT pida canales; el capítulo 8 explica cómo.

*Diagrama: **Dos perfiles de servicio para el mismo perfil de línea.** En las dos filas, a la izquierda, los mismos tres canales de «LINEA-500». Arriba, una HGU con el perfil «SRV-HGU»: los canales de Internet y gestión terminan en el router interno, que da Wi-Fi y cuatro puertos de la casa; el canal de voz termina en los dos puertos telefónicos. Abajo, una SFU con «SRV-SFU»: el canal de Internet sale por el puerto Ethernet 1 con su VLAN, hacia un router del cliente; la voz, por el puerto telefónico 1, y la gestión se queda en la propia ONT. Los canales son los mismos; lo que cambia es dónde terminan.* ([ver el diagrama](https://aaramirez.github.io/olt/06-perfiles.html#06-diagrama-3))

Un error clásico es asignar un perfil de servicio que no coincide con el equipo: un perfil que declara cuatro puertos telefónicos en una ONT que tiene uno, o un perfil de SFU en una HGU. Según la marca, la OLT rechaza la ONT, la deja en un estado de «configuración fallida» o la deja en línea con un servicio que no sale por ningún lado. Muchas OLT permiten declarar los puertos como **adaptativos** (*adaptive*): la OLT le pregunta a la ONT, por OMCI, cuántos tiene, y se ajusta. Lo que la ONT contesta, y cómo se gestiona por dentro, está en el curso [ONT: el equipo en casa del cliente](https://aaramirez.github.io/ont/temario.html).

## Perfil de tráfico: los límites dentro de la PON

El perfil de DBA pone límites a la subida, que es por turnos. Pero el tráfico de un cliente también baja, y también pasa por los enlaces de la OLT. El **perfil de tráfico** (*traffic profile*), que algunas marcas llaman **tabla de tráfico** (*traffic table*), pone reglas a cada canal en los dos sentidos. Se describe casi siempre con cuatro números:

- **CIR** (*Committed Information Rate*, velocidad comprometida): lo que el canal tiene garantizado aunque la PON esté llena.
- **PIR** (*Peak Information Rate*, velocidad pico): el techo; por encima de eso, el tráfico se descarta o se retrasa.
- El tamaño de la **ráfaga** (*burst*): cuánto puede pasarse del ritmo por un instante sin ser castigado, porque el tráfico real llega a borbotones.
- La **prioridad**: un número de 0 a 7 que va en la etiqueta VLAN de cada trama, definido por la norma IEEE 802.1p, y que dice qué trama sale primero cuando hay cola.

Fibra Ejemplo usa tres perfiles de tráfico, uno por servicio, y los mismos para todos los planes:

| Perfil de tráfico | CIR | PIR | Prioridad | Canal |
|---|---|---|---|---|
| TRF-GEST | 512 kbps | 1 Mbps | 6 | GEM 3, gestión |
| TRF-VOZ | 1 Mbps | 2 Mbps | 5 | GEM 2, voz |
| TRF-INET | 0 | sin techo propio | 0 | GEM 1, Internet |

La lógica es la del capítulo 5: **garantizar lo que no puede esperar** (la voz y la gestión, que son poco tráfico pero no admiten demora) y dejar a Internet el resto, sin prioridad y sin un techo propio en la PON. Si mañana una llamada y una descarga compiten por el mismo instante en el puerto, la llamada sale primero porque su trama dice prioridad 5 y la descarga dice 0.

¿Por qué Internet no lleva aquí su límite de 200 o 500 Mbps? Algunos operadores sí lo ponen; Fibra Ejemplo no, y la razón está dos secciones más abajo.

## Un plan de 200 Mbps y uno de 500 Mbps escritos en perfiles

Ahora sí se puede escribir el menú de Fibra Ejemplo. Cada plan comercial del BSS se traduce en una combinación de perfiles de la OLT, más un perfil en el BNG que no es de la OLT, pero que se incluye en la tabla para que se vea completo:

| Plan comercial | Perfil de línea | Perfil de servicio | Perfiles de tráfico | En el BNG |
|---|---|---|---|---|
| Hogar 200 | LINEA-200 | SRV-HGU | TRF-INET, TRF-VOZ, TRF-GEST | velocidad 200 Mbps |
| Hogar 500 | LINEA-500 | SRV-HGU | TRF-INET, TRF-VOZ, TRF-GEST | velocidad 500 Mbps |
| Hogar 500 + TV | LINEA-500 | SRV-HGU-TV | los mismos | velocidad 500 Mbps |

Siete perfiles de OLT, combinados, cubren todo el catálogo de Las Acacias con HGU: dos de línea, dos de servicio y tres de tráfico, más los tres de DBA que llevan por dentro los de línea. Y la tabla responde a una pregunta que a ventas y a atención les importa mucho: **¿qué cambia cuando un cliente sube de plan?** En la OLT, una sola cosa: el perfil de línea, y dentro de él, solo el techo de subida del T-CONT de Internet. El perfil de servicio no cambia porque la ONT es la misma; los de tráfico tampoco, porque son los mismos para todos. El cambio grande, la velocidad, ocurre en el BNG.

> **Laboratorio interactivo: Del plan al perfil**
>
> Elige un plan comercial y el tipo de ONT que tiene la casa, y mira qué perfiles de línea, de servicio y de tráfico le asigna la OLT y qué velocidad le pone el BNG. Después cambia el plan de Hogar 200 a Hogar 500 y mira qué perfil se resalta como cambiado: es el único que la OLT tiene que tocar. Prueba también a agregar la TV o a cambiar la HGU por una SFU.
>
> Perfiles y números de Fibra Ejemplo, un operador inventado. Cada operador y cada marca tienen los suyos.
>
> Se usa en la página: https://aaramirez.github.io/olt/06-perfiles.html#06-lab-1

### El cambio de plan, paso a paso

Cuando un cliente de Las Acacias pide pasar de 200 a 500 Mbps, nadie escribe configuración: el pedido sigue un flujo entre sistemas que tarda segundos, no días.

*Diagrama: **El cambio de plan de 200 a 500 Mbps.** Cinco participantes: el BSS, el orquestador (o el gestor de OLT), la OLT, la ONT de la casa y el BNG; el tiempo corre hacia abajo. ① El BSS registra la venta y manda la orden «Hogar 500 para la ONT 0/5/3/12». ② El orquestador busca en su catálogo qué perfiles corresponden y le pide a la OLT cambiar el perfil de línea de LINEA-200 a LINEA-500. ③ La OLT reconfigura el T-CONT 2 de la ONT por OMCI, sin cortar el servicio en la mayoría de los equipos. ④ La ONT confirma. ⑤ El orquestador avisa al BNG, a través de su sistema de autenticación, que la sesión de ese cliente pasa a 500 Mbps. ⑥ El BNG cambia el límite en caliente. ⑦ El orquestador cierra la orden en el BSS. A la derecha, las fases: la parte de la OLT y la parte del BNG.* ([ver el diagrama](https://aaramirez.github.io/olt/06-perfiles.html#06-diagrama-4))

El paso ⑤ merece una línea: el BNG puede cambiarle el límite a una sesión abierta sin desconectar al cliente, con un mensaje llamado **CoA** (*Change of Authorization*, cambio de autorización), que le manda el sistema de autenticación. Cómo funciona está en el curso [BNG: la puerta de banda ancha](https://aaramirez.github.io/bng/temario.html). El orquestador, el catálogo y la orden de servicio son tema del **OSS** (*Operations Support Systems*, sistemas de soporte de operaciones), que tiene su propio curso: [OSS](https://aaramirez.github.io/oss/temario.html).

### Cuando el perfil está mal

La fuerza de los perfiles es también su riesgo. Una receta con un error no lo comete un local: lo cometen los cien. Si alguien crea «LINEA-500» con el techo de Internet en 55 Mbps en lugar de 550, porque se le escapó un cero, cada cliente que reciba ese perfil sube lento, y el error no aparece en la primera instalación sino en los reclamos de la semana siguiente.

La buena noticia es la misma regla dicha al revés: **corregir el perfil corrige a todos**. Un error en 100 configuraciones copiadas a mano se arregla en 100 visitas remotas, una por una, y hay que encontrarlas primero. Un error en un perfil se arregla en un solo cambio, y en minutos la OLT lo lleva a todas las ONT que lo usan. Por eso los operadores ordenados prueban cada perfil nuevo, o cada cambio, en un grupo chico de clientes **piloto** antes de dárselo a todos.

> **Laboratorio interactivo: El perfil equivocado**
>
> Elige qué error tiene el perfil, cuántos clientes lo reciben y si se prueba antes en cinco clientes piloto. Pulsa «Aplicar el perfil» y mira cuántas casas quedan afectadas y cuántos reclamos llegan al centro de atención. Después compara las dos formas de arreglarlo: casa por casa o corrigiendo el perfil, y mira cuánto tarda cada una.
>
> Porcentajes y tiempos de ejemplo, inventados para mostrar el orden de magnitud: unos 10 minutos para corregir una ONT a mano y unos 8 minutos por llamada al centro de atención.
>
> Se usa en la página: https://aaramirez.github.io/olt/06-perfiles.html#06-lab-2

## El límite de velocidad por cliente vive en el BNG

Cuando Fibra Ejemplo vende «Hogar 200», promete que el cliente navegará hasta 200 Mbps, ni mucho más ni mucho menos. ¿Quién pone ese límite? En la mayoría de los operadores de fibra, el BNG, el equipo que abre la sesión de cada cliente. Sus razones son buenas:

- **El BNG ve todo el tráfico del cliente**, en los dos sentidos, como un solo paquete: Internet entero. La OLT lo ve partido en canales y en dos mitades, la subida por turnos y la bajada por difusión.
- **El BNG conoce al cliente.** Cuando el cliente se conecta, el sistema de autenticación le dice al BNG qué plan tiene y el BNG aplica el límite exacto. El plan vive en un solo lugar del lado de la red, junto con la suspensión por falta de pago o el bono de velocidad de una promoción.
- **Funciona igual para todas las tecnologías.** El mismo BNG atiende fibra, radio y cable. Un plan escrito en la OLT habría que repetirlo en cada tecnología y en cada marca de OLT.
- **Los cambios no tocan la OLT.** Una promoción de «doble velocidad por un mes» se resuelve en el BNG, sin crear ni mover perfiles de línea.

¿Entonces qué se configura en la PON? Lo que solo la PON puede hacer: **repartir los turnos y proteger los canales**. El T-CONT asegurado de la voz existe porque el BNG no puede darle a nadie un turno de subida en la fibra; eso solo lo hace la OLT. Los techos de la PON están ahí para que un cliente con una falla, o un equipo que se volvió loco, no se lleve la subida de todo el puerto, y por eso Fibra Ejemplo los pone un poco por encima del plan: son una baranda de seguridad, no el límite comercial.

*Diagrama: **Dónde vive cada límite.** De izquierda a derecha, el camino de la subida de una casa de Las Acacias con plan de 200 Mbps: la ONT, la fibra, la OLT y el BNG. Sobre cada tramo, el límite que aplica: en la fibra, el turno asegurado de 2 Mbps para voz y gestión y el techo de 220 Mbps del T-CONT de Internet, que reparte el DBA; en la OLT, las prioridades y los límites de cada canal; en el BNG, el límite comercial de 200 Mbps. Abajo, una regla de colores: lo de la OLT es una baranda que protege a los vecinos; lo del BNG es el plan que el cliente pagó.* ([ver el diagrama](https://aaramirez.github.io/olt/06-perfiles.html#06-diagrama-5))

Un error que se ve en operadores que crecieron de prisa es poner el límite del plan en los dos lugares y con números distintos: 200 en el BNG y 180 en la OLT, o al revés. El cliente mide 180 y reclama; el **NOC** (*Network Operations Center*, centro de operaciones de red) mira el BNG, ve 200 y no encuentra nada. La regla sana es que el límite comercial viva en un solo lugar y que todo lo demás esté por encima.

### Práctica (en la terminal): Mide tu velocidad de bajada sin abrir el navegador

Vas a descargar un archivo de prueba de 25 MB de un servidor público de medición y a pedirle a `curl` que te diga a qué velocidad bajó. Solo se descarga y se descarta; no se guarda nada.

```
# Windows (PowerShell)
curl.exe -s -o NUL -w "%{speed_download}\n" "https://speed.cloudflare.com/__down?bytes=25000000"

# macOS y Linux
curl -s -o /dev/null -w "%{speed_download}\n" "https://speed.cloudflare.com/__down?bytes=25000000"
```

1. El número que aparece está en bytes por segundo. Multiplícalo por 8 y divídelo por un millón para pasarlo a Mbps: 25.000.000 bytes por segundo son 200 Mbps.
2. Repite la medición tres veces y anota los resultados.
3. Si puedes, hazlo conectado por cable al router y luego por Wi-Fi, y compara.

**Qué observar:** si tu conexión es de fibra y mides por cable, el resultado suele quedar cerca de la velocidad de tu plan, pero rara vez por encima: ese techo lo pone el BNG de tu operador, no la fibra, que por un puerto GPON baja a 2,5 Gbps compartidos. Por Wi-Fi verás menos, porque ahí el límite es la radio de tu casa. Un archivo de 25 MB es chico para un plan rápido: en planes de 500 Mbps o más, la medición puede quedar por debajo de lo real porque la descarga termina antes de llegar a su ritmo. Si usas una **VPN** (*Virtual Private Network*, red privada virtual), mides la VPN.

## Perfiles distintos en marcas distintas

La división en perfiles de línea, de servicio y de tráfico es una idea casi universal, pero cada fabricante la corta y la nombra a su manera. Como ejemplos públicos del mercado, según la documentación y las guías de configuración que publican los propios fabricantes y sus integradores:

- En las OLT de **Huawei** se habla de **perfil de línea** (*ont-lineprofile*), **perfil de servicio** (*ont-srvprofile*), **perfil de DBA** (*dba-profile*) y **tabla de tráfico** (*traffic table*). Los perfiles de línea y de servicio se asignan a la ONT al darla de alta; la tabla de tráfico se asigna en el puerto de servicio de cada canal.
- En las OLT de **ZTE** de las familias C300 y C600 aparecen **perfiles de T-CONT** (*profile tcont*) y **perfiles de tráfico** (*profile traffic*) que se asignan a los T-CONT y a los GEM de cada ONT, y un **tipo de ONU** (*onu-type*) que describe cuántos puertos tiene el equipo y cumple parte del papel del perfil de servicio.
- Otras marcas agrupan todo en una sola **plantilla** por servicio o por plan, o separan aún más, con perfiles para la voz, para la TV o para la seguridad.

Que se llamen distinto no es solo un problema de vocabulario. Cambia **dónde vive cada número** y **cómo se propaga un cambio**, como muestra la tabla de abajo con tres marcas inventadas.

Por eso un operador con varias marcas no puede tener un solo «LINEA-500». Tiene una **tabla de equivalencias**: el plan Hogar 500 corresponde a tal perfil en la marca A, a tal combinación en la marca B y a tal plantilla en la marca C. Esa tabla vive en el gestor de OLT multimarca o en el orquestador, que recibe una sola orden y la traduce, como se vio en el capítulo 1.

|  | Marca A (inventada) | Marca B (inventada) | Marca C (inventada) |
|---|---|---|---|
| Turnos de subida | perfil `dba VOZ-GEST`, reutilizable | perfil `tcont T-VOZ` | dentro de la plantilla |
| Canales | perfil de línea `LINEA-500` | se escriben en cada ONT | dentro de la plantilla |
| Puertos de la ONT | perfil de servicio `SRV-HGU` | tipo de equipo `HGU-4E2P` | dentro de la plantilla |
| Límites por canal | perfil de tráfico, en el puerto de servicio | perfil de tráfico, en el GEM | dentro de la plantilla |
| Al cambiar de plan | se cambia el perfil de línea | se cambia el perfil del T-CONT 2 | se cambia la plantilla entera |
| Al modificar un perfil en uso | se aplica a todas al confirmar | no se permite: se crea otro | se aplica de nuevo a cada ONT |

### Práctica (en el navegador): Lee los perfiles de una configuración pública

La guía de configuración de OLT Huawei que publica Splynx, un sistema de gestión para proveedores de Internet, muestra un ejemplo completo de alta de un cliente en GPON. Vas a encontrar en ella los perfiles de este capítulo. Solo se lee.

1. Abre [la guía de configuración GPON de Huawei en el sitio de Splynx](https://splynx.com/4018/huawei-gpon-configuration/).
2. Busca las líneas que empiezan con `dba-profile add`: son los perfiles de DBA. Anota de qué tipo es cada uno (`type1 fix`, `type3 assure … max …`).
3. Busca `ont-lineprofile` y, debajo, las líneas `tcont`, `gem add` y `gem mapping`. Identifica qué perfil de DBA usa cada T-CONT y qué VLAN entra a cada GEM.
4. Busca `ont-srvprofile` y mira cómo declara los puertos de la ONT.
5. Busca `ont add`: es el alta de un cliente. Mira qué datos son propios de ese cliente y cuáles son solo el número de un perfil.
6. Busca `traffic table ip` y luego `service-port`: mira dónde se asigna cada tabla de tráfico.

**Qué observar:** el alta del cliente (`ont add`) es una sola línea con su número de serie, su descripción y dos números de perfil; todo lo demás se escribió una vez, antes, en los perfiles. Observa también una diferencia con Fibra Ejemplo: en ese ejemplo los nombres de los perfiles y de las tablas de tráfico llevan la velocidad del plan («FTTH-100», «INTERNET_100_DOWN»), es decir, el límite comercial se pone en la OLT. Es una decisión válida, sobre todo para operadores chicos sin un BNG que lo haga; Fibra Ejemplo lo deja en el BNG. La guía es de un tercero y de una versión concreta: los comandos exactos cambian entre modelos y versiones del software.

> **Un caso real.** Un operador FTTH (*Fiber To The Home*, fibra hasta el hogar) de la región revisó sus OLT después de varios años de crecimiento y encontró decenas de perfiles de línea para apenas cuatro planes comerciales. Había perfiles con el nombre de un plan que ya no se vendía, perfiles duplicados con un sufijo «-nuevo» o «-prueba», y algunos con el mismo nombre en dos OLT pero con números distintos adentro. Nadie se animaba a borrarlos porque no sabía quién los usaba. El orden empezó por una consulta: cuántos clientes tenía cada perfil. Los que no tenían ninguno se borraron; los parecidos se unificaron con un grupo piloto antes de mover al resto, y se dejó por escrito una regla de nombres y una tabla de equivalencias entre plan y perfil para cada marca. Desde entonces, un perfil nuevo pasa por una revisión antes de crearse en la red.

> **En la práctica.** Cuando atención recibe «subí de plan y sigo navegando igual», los perfiles dan un camino corto. Primero, el BNG: ¿la sesión del cliente ya tiene el nuevo límite? Si no, el cambio no llegó o el cliente necesita reconectarse. Si el BNG está bien, la OLT: ¿la ONT tiene el perfil de línea del plan nuevo? Si todos los clientes con un mismo perfil reclaman lo mismo, el problema no es de una casa: es del perfil, y se corrige una sola vez.

Fibra Ejemplo ya tiene sus perfiles escritos, de DBA, de línea, de servicio y de tráfico, probados en cinco casas piloto y listos para las 512 de Las Acacias. Falta decidir con qué etiqueta sale cada servicio de cada cliente hacia el resto de la red, que es el tema del capítulo 7. La idea de este capítulo cabe en una frase: **los clientes no se configuran uno por uno: se les asigna un perfil, y corregir el perfil corrige a todos.**

### Pruébate

- **¿Qué va en un perfil y qué se escribe cliente por cliente?**
  Respuesta: En el perfil va todo lo que se repite entre clientes (canales, turnos, puertos de la ONT, límites y prioridades). Por cliente solo va lo que lo hace único: su número de serie, su ubicación marco/ranura/puerto/ONT y su etiqueta de cliente en la VLAN.
- **¿Qué pregunta responde cada uno de los tres perfiles?**
  Respuesta: El de línea, cómo viaja el tráfico por la fibra (T-CONT, GEM y turnos); el de servicio, por qué puerto de la ONT sale cada servicio; el de tráfico, cuánto y con qué prioridad pasa cada canal.
- **Un cliente de Fibra Ejemplo pasa de Hogar 200 a Hogar 500. ¿Qué cambia en la OLT y qué en el BNG?**
  Respuesta: En la OLT, solo el perfil de línea (de LINEA-200 a LINEA-500, que cambia el techo de subida del T-CONT de Internet). En el BNG, el límite de velocidad de la sesión, de 200 a 500 Mbps.
- **¿Por qué Fibra Ejemplo pone el techo de Internet en la PON un 10 % por encima del plan?**
  Respuesta: Para que la PON nunca sea la que frena al cliente: el límite comercial exacto lo pone el BNG, y el techo de la PON solo protege a los vecinos de un equipo que se descontrola.
- **¿Qué pasa con una ONT HGU si se le asigna el perfil de servicio de una SFU?**
  Respuesta: Los canales no terminan donde deben: según la marca, la OLT rechaza la configuración o la ONT queda en línea pero el servicio no sale por el router interno.
- **¿Por qué conviene probar un perfil nuevo en unos pocos clientes piloto?**
  Respuesta: Porque un error en un perfil llega a todos los clientes que lo usan a la vez; con un piloto, el error afecta a unos pocos y se corrige en el perfil antes de dárselo al resto.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Además de los tres bits de prioridad, la etiqueta VLAN tiene un bit llamado DEI (*Drop Eligible Indicator*). ¿Para qué sirve marcar una trama como «descartable primero»?
   Pista: busca «IEEE 802.1Q DEI drop eligible indicator».
2. ¿Qué es un «cubo de fichas» (*token bucket*) y cómo se relacionan el CIR, el PIR y los tamaños de ráfaga (CBS y PBS) con él?
   Pista: busca «token bucket CIR CBS PIR PBS» y la [RFC 2698](https://www.rfc-editor.org/rfc/rfc2698).
3. ¿Qué son las «entidades gestionadas» (*managed entities*) de OMCI y cuál de ellas representa un T-CONT?
   Pista: busca la Recomendación UIT-T G.988.
4. ¿Qué significa que aplicar una configuración sea «idempotente» y por qué los sistemas que aplican perfiles a miles de equipos lo buscan?
   Pista: busca «idempotencia automatización de redes».
5. ¿Qué es RADIUS y con qué atributos le dice el sistema de autenticación al BNG la velocidad del plan de un cliente?
   Pista: busca «RADIUS atributos velocidad BNG» y la [RFC 2865](https://www.rfc-editor.org/rfc/rfc2865).

### Para saber más

- [Recomendación UIT-T G.984.3: la capa de convergencia de GPON, con T-CONT, GEM y DBA](https://www.itu.int/rec/T-REC-G.984.3) · norma
- [Recomendación UIT-T G.988: OMCI, la gestión de la ONT](https://www.itu.int/rec/T-REC-G.988) · norma
- [Huawei GPON configuration, guía pública de Splynx (inglés)](https://splynx.com/4018/huawei-gpon-configuration/) · ejemplo
- [Committed information rate (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Committed_information_rate) · lectura
- [RFC 5176: el mensaje de cambio de autorización (CoA) de RADIUS (inglés)](https://datatracker.ietf.org/doc/html/rfc5176) · norma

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

---

# Aprovisionamiento: dar de alta a un cliente en la OLT

*Un técnico enchufa la fibra en la casa y, en la central, aparece un equipo que nadie conoce. Este capítulo sigue ese equipo hasta que el cliente navega: cómo la OLT lo reconoce, qué se le asigna, quién lo hace y cómo se automatiza para que no haya errores.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/olt/09-aprovisionamiento.html.

Es lunes a las nueve de la mañana en Las Acacias. Una cuadrilla de Fibra Ejemplo llega a la casa 14 de la calle Los Sauces, el primer cliente del barrio que pidió el plan de 500 Mbps. El técnico tiende la fibra desde la caja del poste, la conecta a la **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo de fibra del cliente, enchufa la ONT a la corriente y mira la luz que dice «PON», por **PON** (*Passive Optical Network*, red óptica pasiva), la red de fibra. Parpadea. Llama a la central: «Ya conecté, ¿me la dan de alta?».

En la central Norte, en la tarjeta nueva de la ranura 5 de la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo que atiende las fibras del barrio, el puerto 3 acaba de ver aparecer un equipo que no estaba en su lista. La OLT sabe su número de serie, `EJMP0001A2B3`, y nada más: no sabe de quién es, qué plan tiene ni a qué **VLAN** (*Virtual Local Area Network*, red de área local virtual: la etiqueta que separa el tráfico de cada servicio) va su tráfico. Hasta que alguien, o algo, se lo diga, ese equipo no tendrá servicio.

Decirle todo eso a la OLT es el **aprovisionamiento** (*provisioning*): el conjunto de pasos que convierten un equipo desconocido en un cliente navegando. Este capítulo lo recorre de punta a punta con los capítulos anteriores en la mano: los canales del capítulo 4, los perfiles del capítulo 6 y las VLAN del capítulo 7. Al final verás que lo que hacía un técnico con veinte comandos lo puede hacer un sistema en segundos, y por qué eso elimina la mayoría de los errores de instalación.

*Diagrama: **El alta de punta a punta, en su versión automática.** Cinco participantes, de izquierda a derecha: el técnico con la aplicación de su celular, la ONT, la OLT, el gestor de OLT y el orquestador, que tiene la orden de servicio; el tiempo corre hacia abajo. Arriba, **reconocer** (① y ②): la ONT se presenta por la fibra con su número de serie y la OLT, que no la tiene en su lista, la anota como sin configurar. Luego, **verificar** (③ y ④): el técnico escanea el número de serie y lo manda con la orden, y el orquestador comprueba con el gestor que esa ONT espera en el puerto 0/5/3. Después, **autorizar** (⑤ a ⑦): el orquestador pide el alta con sus perfiles y su **C-VLAN** (*Customer VLAN*, la etiqueta de cliente del capítulo 7), el gestor la escribe en la OLT y la OLT le confirma a la ONT su número dentro del puerto; en **GPON** (*Gigabit-capable PON*, la PON de gigabits) eso va en un mensaje **PLOAM** (*Physical Layer Operations, Administration and Maintenance*, operación y mantenimiento de la capa física). Luego, **configurar** (⑧): la OLT le manda a la ONT sus canales y sus etiquetas por **OMCI** (*ONT Management and Control Interface*, interfaz de gestión y control de la ONT). Abajo, **avisar** (⑨ y ⑩): la ONT queda en línea y el aviso llega hasta el técnico. Después faltan la sesión en el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha) y la configuración por el **ACS** (*Auto Configuration Server*, servidor de autoconfiguración), al final del capítulo. Las flechas verdes viajan por la fibra; las rosadas, entre sistemas.* ([ver el diagrama](https://aaramirez.github.io/olt/09-aprovisionamiento.html#09-diagrama-1))

## La ONT que aparece sin configurar en el puerto

Una ONT nueva no espera instrucciones para hablar. Apenas recibe luz, escucha la bajada del puerto, aprende su ritmo y, cuando la OLT abre un turno para equipos nuevos, se presenta. Ese turno es la **ventana de descubrimiento** (*discovery window* o *serial number acquisition*), un hueco que la OLT deja cada tanto en la subida para que cualquier equipo que todavía no tiene número pueda decir quién es. Cómo se abre esa ventana y cómo la OLT mide la distancia de la ONT es tema del curso [GPON: la red óptica pasiva](https://aaramirez.github.io/gpon/temario.html); aquí importa lo que la OLT hace con lo que oye.

Lo que oye es el **número de serie** (*serial number*) de la ONT. En GPON lo fija la norma G.984.3 de la **UIT-T** (Unión Internacional de Telecomunicaciones, sector de normalización; en inglés, *ITU-T*): ocho bytes, de los cuales los cuatro primeros son el **identificador del fabricante** (*Vendor ID*), cuatro letras, y los cuatro siguientes un número propio de cada equipo, que se escribe con ocho dígitos hexadecimales. `EJMP0001A2B3` se lee así: `EJMP` es la marca, inventada para este curso, y `0001A2B3` es el equipo.

La OLT compara ese número con su lista de ONT autorizadas en el puerto. Si está, todo sigue solo. Si no está, la OLT no le da servicio, pero tampoco la ignora: la anota en una lista de **ONT sin configurar**, que los fabricantes llaman de muchas formas (*autofind*, *unconfigured*, *discovered*, *ONU pendientes*). **ONU** (*Optical Network Unit*, unidad de red óptica) es el nombre que usa la UIT-T para el mismo equipo que aquí llamamos ONT. Esa lista dice, para cada equipo nuevo, en qué marco, ranura y puerto apareció, su número de serie, a veces su modelo y su versión de software, y la hora en que se vio.

> **Imagínalo así.** Piensa en la portería de un edificio de oficinas. Un visitante llega y muestra su documento. El portero mira la lista del día: si su nombre está, le da una tarjeta con su piso y sus horarios, y lo deja pasar. Si no está, no lo echa: lo hace esperar en el vestíbulo y anota «llegó Fulano, documento tal, a tal hora», hasta que alguien de arriba confirme a quién viene a ver. La lista de ONT sin configurar es ese vestíbulo, y la tarjeta con piso y horarios son los perfiles y las VLAN.

En Las Acacias, la lista del puerto 0/5/3 muestra una sola línea: el número de serie `EJMP0001A2B3`, el modelo de la ONT y la hora. El vestíbulo puede tener más de un equipo a la vez: si dos cuadrillas trabajan en el mismo puerto, o si el vecino enchufó una ONT que trajo de otra ciudad, aparecen todas. Por eso el primer error clásico del aprovisionamiento a mano es **autorizar la ONT equivocada**: la del vecino de al lado, que también está en la lista, en lugar de la que se instaló.

### Práctica (en la terminal): Las dos caras del número de serie

Algunas OLT muestran el número de serie con sus cuatro letras (`EJMP0001A2B3`) y otras con los ocho bytes en hexadecimal (`454A4D500001A2B3`). Vas a convertir las letras del fabricante a hexadecimal y de vuelta, para reconocer el mismo equipo en las dos pantallas. Solo se hacen cuentas en tu computadora.

```
# Windows (PowerShell)
[BitConverter]::ToString([Text.Encoding]::ASCII.GetBytes("EJMP")) -replace "-",""
-join ("454A4D50" -split "(..)" -ne "" | ForEach-Object {[char][Convert]::ToByte($_,16)})

# macOS y Linux
printf 'EJMP' | od -An -tx1
printf '\x45\x4A\x4D\x50\n'
```

1. Ejecuta la primera línea: verás `454A4D50` (o `45 4a 4d 50`), los cuatro bytes de las letras E, J, M y P en el código ASCII.
2. Ejecuta la segunda: vuelve a aparecer `EJMP`.
3. Si tienes fibra en tu casa, busca en la etiqueta de tu ONT un campo llamado *GPON SN*, *SN* o *PON SN*. Cambia `EJMP` por sus cuatro primeras letras y conviértelas.

**Qué observar:** el número de serie hexadecimal completo es `454A4D50` seguido de `0001A2B3`: las cuatro letras se convierten, los ocho dígitos del final quedan iguales. Son el mismo equipo escrito de dos formas, y quien copia el número de una pantalla a otra tiene que saber cuál está viendo. En la etiqueta de tu ONT, las cuatro letras corresponden al fabricante, aunque a veces el operador o el revendedor pone las suyas; la dirección **MAC** (*Media Access Control*, control de acceso al medio: la dirección física de red) de la misma etiqueta es otro número, que no sirve para autorizar la ONT. No cambies nada en tu equipo: basta con mirar.

## Autorizar la ONT: el número de serie o el LOID

**Autorizar** (*authorize*, *confirm* o *add*, según la marca) es pasar la ONT del vestíbulo a la lista de autorizadas. La orden dice tres cosas: en qué puerto, con qué número de serie y con qué número de ONT dentro de ese puerto.

El **número de ONT** (*ONT ID* u *ONU ID*) es el último número de la dirección del cliente: marco, ranura, puerto y ONT, contados desde 0 en Fibra Ejemplo, como en el capítulo 2. En el puerto 0/5/3 ya está la ONT 0, que la cuadrilla instaló una hora antes en la casa de al lado, así que la de la calle Los Sauces recibe el 1 y su dirección completa queda **0/5/3/1**. Cada puerto admite una cantidad máxima de números, típicamente 128, aunque con splitters de 1:64 solo se usan la mitad.

Hay tres formas de decirle a la OLT qué equipo autorizar, y cada operador elige una:

- **Por número de serie** (*SN authentication*). La más común en la región. La orden de servicio trae el número de serie de la ONT, el que el técnico escanea al instalarla o, en algunos operadores, el que se anotó al sacarla de bodega, y la OLT solo acepta ese equipo en ese puerto. Es simple y rápido, pero exige que el número de la orden coincida con el de la ONT instalada: un dígito mal copiado y el alta no ocurre.
- **Por número de serie y clave** (*SN + password*). Además del número, la ONT tiene guardada una clave, que la OLT pide durante el registro. Agrega una barrera contra equipos clonados, a cambio de un dato más que cargar en cada ONT.
- **Por LOID** (*Logical ONU ID*, identificador lógico de la ONU). En lugar del número de serie, que viene de fábrica, se usa un texto que elige el operador, de hasta 24 caracteres, con una clave opcional, y que el técnico escribe en la ONT durante la instalación. Lo popularizaron grandes operadores asiáticos y lo recoge la norma de gestión de la ONT. Su ventaja es que el alta se prepara antes de saber qué equipo físico llevará el técnico: la orden dice «cliente 4471-0014» y cualquier ONT en la que se escriba ese texto queda autorizada. Su costo es otro paso manual en la casa.

Las tres tienen el mismo objetivo: que la OLT solo dé servicio a equipos que el operador conoce. Cómo se intercambian el número de serie, la clave o el LOID por la fibra, y qué tan difícil es falsificarlos, es tema del curso [ONT: el equipo en casa del cliente](https://aaramirez.github.io/ont/temario.html); el capítulo 10 vuelve sobre los equipos clonados desde el lado de la OLT.

Una decisión de diseño más: si la ONT se autoriza **atada a un puerto** o **en cualquier puerto**. Atada a un puerto, si el cliente se muda con su ONT, esa ONT aparece sin configurar en el puerto nuevo y alguien tiene que moverla. En cualquier puerto, la OLT la acepta donde aparezca, lo que es cómodo, pero también permite que una ONT robada funcione en otro barrio. La mayoría de los operadores la ata al puerto.

## Asignar perfiles, puertos de servicio y VLAN

Una ONT autorizada todavía no lleva tráfico de nadie. Le falta lo que la convierte en el servicio que el cliente compró, y aquí se ve por qué los capítulos 4 a 7 existen: todo se asigna por nombre, sin escribir un canal ni un turno a mano.

*Diagrama: **Las cuatro preguntas de un alta.** Una ficha con cuatro bloques, uno por pregunta, con las respuestas de la casa de la calle Los Sauces. **¿Dónde?**: marco 0, ranura 5, puerto 3, ONT 1. **¿Quién?**: el número de serie `EJMP0001A2B3`. **¿Qué?**: el perfil de línea «LINEA-500», que trae los **T-CONT** (*Transmission Containers*, contenedores de transmisión: los turnos de subida) y los puertos **GEM** (*GPON Encapsulation Method*, método de encapsulado de GPON: los canales dentro de la fibra), y el perfil de servicio «SRV-HGU», que dice qué hace cada puerto de la ONT. **¿Por dónde?**: los tres puertos de servicio que unen cada canal GEM, con la VLAN de la casa, con su VLAN de subida, y el canal de TV del puerto. Abajo, qué parte viene de la orden de servicio y qué parte la decide la red.* ([ver el diagrama](https://aaramirez.github.io/olt/09-aprovisionamiento.html#09-diagrama-2))

En orden, la OLT necesita:

1. **El perfil de línea** (*line profile*), del capítulo 6. Para el plan de 500 Mbps es «LINEA-500»: el T-CONT 1 asegurado para voz y gestión (perfil de **DBA**, *Dynamic Bandwidth Assignment* o asignación dinámica de ancho de banda, «DBA-VOZ-GEST»), el T-CONT 2 de mejor esfuerzo para Internet, con techo de 550 Mbps («DBA-INET-500»), y los puertos GEM 1 de Internet, 2 de voz y 3 de gestión.
2. **El perfil de servicio** (*service profile*), también del capítulo 6. «SRV-HGU» dice que la ONT es un equipo con router, de los que se llaman **HGU** (*Home Gateway Unit*, unidad de pasarela del hogar), con sus puertos de red y su línea de teléfono.
3. **Los puertos de servicio** (*service ports*), del capítulo 7: la regla que une cada canal GEM de esta ONT, y la VLAN con que la ONT marca ese servicio en la casa, con una VLAN del enlace de subida. De cada puerto de servicio cuelga además su **perfil de tráfico** (*traffic profile*) del capítulo 6. A diferencia de los perfiles, que se comparten, los puertos de servicio son de cada cliente.

Para la casa de la calle Los Sauces, los puertos de servicio quedan así:

| Canal GEM | Servicio | VLAN de la casa | Sale por el enlace de subida con | Perfil de tráfico |
|---|---|---|---|---|
| GEM 1 | Internet | 100 | **S-VLAN** (*Service VLAN*, la etiqueta de la zona) 2010, de Las Acacias, y C-VLAN 1301 (este cliente) | TRF-INET |
| GEM 2 | Voz | 30 | VLAN 30, compartida por todo el barrio | TRF-VOZ |
| GEM 3 | Gestión | 50 | VLAN 50, hacia el ACS | TRF-GEST |

La televisión no lleva un puerto de servicio por cliente: el canal multicast de la VLAN 40 se configura una vez por puerto PON (capítulo 8), y a un cliente con TV solo le cambia el perfil de servicio, «SRV-HGU-TV» en lugar de «SRV-HGU».

Lo único verdaderamente propio de este cliente en esa tabla es la **C-VLAN 1301**, la etiqueta interna que lo distingue de los demás vecinos de Las Acacias dentro de la S-VLAN 2010. Ese número no lo inventa el técnico: sale de la regla que Fibra Ejemplo eligió en el capítulo 7, mil más cien por el número de puerto más el número de ONT, y para 0/5/3/1 da 1301. Otros operadores lo toman de un sistema de inventario que sabe cuáles están libres. Si dos clientes reciben la misma C-VLAN, el BNG los verá como uno solo, y el capítulo 7 mostró cómo termina eso.

Con todo asignado, la OLT hace dos cosas casi a la vez. Por la fibra le manda a la ONT, con OMCI, la lista de sus T-CONT, sus puertos GEM y las etiquetas que tiene que poner en cada puerto de la casa. Y hacia arriba, instala los puertos de servicio en su propia tabla, para saber qué etiqueta poner a lo que sale de cada canal. Cuando la ONT termina de aplicar todo, la OLT la marca **en línea** (*online*) y el gestor lo informa. La casa 14 de la calle Los Sauces tiene luz, canales y etiquetas. Todavía no navega: eso es del BNG, al final del capítulo.

Prueba tú. En la lista de la OLT hay más de un equipo esperando, y la orden trae el número de serie correcto.

> **Laboratorio interactivo: Autoriza la ONT**
>
> Mira la lista de ONT sin configurar del puerto 0/5/3 y compárala con la orden de servicio. Elige la ONT correcta, asígnale un perfil de línea, un perfil de servicio y su C-VLAN, y aprieta «Autorizar». Mira cómo pasa de «sin configurar» a «en línea». Después prueba a equivocarte: autoriza la ONT del vecino, elige el perfil de 200 Mbps o deja la C-VLAN de otro cliente, y mira qué le pasaría a cada casa.
>
> La C-VLAN 1300 ya es de la ONT 0 (casa 12), instalada una hora antes. Las demás casas del puerto no se dibujan. Ni la casa 12 ni la 14 contrataron TV, que pediría el perfil SRV-HGU-TV.
>
> Se usa en la página: https://aaramirez.github.io/olt/09-aprovisionamiento.html#09-lab-1

## A mano, desde un gestor de OLT o desde el orquestador

Todo lo anterior se puede hacer de tres maneras. El resultado en la OLT es el mismo; cambian quién lo hace, cuánto tarda y cuántos errores se cuelan.

**A mano, en la línea de comandos.** Un técnico del centro de aprovisionamiento entra a la OLT con **SSH** (*Secure Shell*, intérprete de comandos seguro), una conexión cifrada a la consola del equipo, y escribe los comandos de la marca: autorizar la ONT, asignarle perfiles y crear sus puertos de servicio. Son entre diez y veinte líneas por cliente, con números que se copian de la orden. Funciona para pocos clientes y es indispensable para diagnosticar, pero cada línea es una oportunidad de error, y cada marca tiene su propio idioma.

**Desde un gestor de OLT.** Un **gestor de OLT** (*OLT manager*) es un sistema con pantallas que habla con las OLT por el técnico. Muestra la lista de ONT sin configurar de todas las OLT a la vez, deja elegir el plan de una lista desplegable y escribe los comandos por debajo. Corta los errores de tipeo y el problema de las marcas distintas, pero alguien sigue mirando la orden en un sistema y haciendo clics en otro.

**Desde el orquestador.** Un **orquestador** (*orchestrator*) es el sistema que coordina, en orden, los pasos que una orden de servicio necesita en varios sistemas: el inventario, la OLT, el BNG, el ACS. Recibe la orden del **OSS** (*Operations Support Systems*, sistemas de soporte a la operación), que maneja las órdenes técnicas, y le habla al gestor de OLT o directo a la OLT por una **API** (*Application Programming Interface*, interfaz de programación), una puerta pensada para que hablen las máquinas. Nadie copia números: el número de serie que el técnico escaneó con su celular en la casa viaja solo hasta la OLT. Las órdenes de servicio son tema de los cursos [OSS](https://aaramirez.github.io/oss/temario.html) y [BSS](https://aaramirez.github.io/bss/temario.html) (*Business Support Systems*, sistemas de soporte al negocio, donde viven la venta y la factura).

*Diagrama: **Tres formas de dar el mismo alta.** Tres columnas: a mano por línea de comandos, desde un gestor de OLT y desde el orquestador. En filas: quién lo hace, por dónde le habla a la OLT, cuánto tarda un alta, de dónde salen los números y qué error es el típico. Abajo, una barra por columna con la parte del trabajo que hace una persona (naranja) y la que hace un sistema (azul). Las cifras de tiempo son de orden de magnitud, de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/olt/09-aprovisionamiento.html#09-diagrama-3))

Por dentro, un sistema puede hablarle a la OLT de varias maneras: escribiendo los mismos comandos que escribiría una persona por SSH, la forma más antigua y frágil porque depende de cómo responde cada versión; con **SNMP** (*Simple Network Management Protocol*, protocolo simple de gestión de red), que muchas OLT aceptan también para configurar; con **NETCONF** (*Network Configuration Protocol*, protocolo de configuración de red, [RFC 6241](https://www.rfc-editor.org/rfc/rfc6241)), que intercambia configuraciones completas en un formato estructurado y permite confirmarlas o deshacerlas de una vez; o con la API que expone el gestor del fabricante. El Broadband Forum publica modelos de datos comunes para las OLT, en el lenguaje **YANG** (un lenguaje para describir configuraciones), para que la misma orden sirva para cualquier marca, aunque en la región todavía conviven con los comandos de siempre.

La automatización no vale por ser rápida, sino por lo que **comprueba** antes de tocar la OLT. Un flujo bien hecho pregunta, en orden: ¿la orden está completa?, ¿el puerto tiene lugar?, ¿la C-VLAN está libre?, ¿la ONT con ese número de serie está en el vestíbulo de ese puerto? Si una respuesta es no, se detiene y avisa, en lugar de dejar un alta a medias. Y cuando algo falla después de empezar, deshace lo que hizo, para no dejar en la OLT una ONT autorizada sin puertos de servicio, que es la peor combinación: la luz está bien, el gestor la muestra en línea, y el cliente no navega.

> **Laboratorio interactivo: Alta automática**
>
> Los pasos que dispara una orden de servicio llegaron desordenados. Ponlos en el orden correcto con las flechas y aprieta «Ejecutar». Mira cómo avanza el flujo paso a paso. Después cambia el número de serie de la orden por uno con un dígito mal copiado y mira dónde se detiene el flujo, qué deja hecho y qué deshace.
>
> Cada paso necesita que otros se hayan cumplido antes. El flujo se detiene en el primero que no puede hacer, y deshace lo que ya había tocado en la OLT o en el inventario.
>
> Se usa en la página: https://aaramirez.github.io/olt/09-aprovisionamiento.html#09-lab-2

## Gestores de OLT del mercado

Los gestores de OLT se agrupan en dos familias, y un operador mediano suele tener de las dos.

**Los del fabricante.** Cada marca grande de OLT vende o incluye su propio sistema de gestión, pensado para sus equipos: Huawei tiene su familia iMaster NCE, Nokia su Altiplano y ZTE su NetNumen, como ejemplos públicos del mercado. Conocen cada detalle de sus OLT, incluidas las funciones nuevas antes que nadie, pero solo hablan con su marca. Sirven también para vigilar alarmas y potencias, que el capítulo 11 trata.

**Los multimarca.** Presentan las OLT de varios fabricantes con una sola pantalla y un solo idioma. **SmartOLT** es un ejemplo conocido en la región, que funciona como servicio en la nube y se conecta a las OLT de varias marcas; hay otros comerciales, y operadores grandes que desarrollan el suyo. Para mundos abiertos, el proyecto **VOLTHA** (*Virtual OLT Hardware Abstraction*, abstracción virtual del hardware de la OLT), que se vio en el capítulo 1, presenta las OLT compatibles como un solo sistema controlable por software.

Lo que tienen en común los buenos gestores, sea cual sea su marca, es útil para elegir uno o para pedirle cosas al que ya se tiene:

- **Lista de ONT sin configurar de toda la red**, con su puerto, su modelo y su potencia, para que se vea en un solo lugar qué equipos esperan.
- **Plantillas por plan** que reúnen los perfiles y los puertos de servicio, de modo que «plan de 500» se traduzca siempre igual.
- **Una API** para que el orquestador no tenga que pasar por las pantallas.
- **Registro de quién hizo qué y cuándo**, que el capítulo 10 retoma desde la seguridad.
- **Respaldo de la configuración** de cada OLT, que el capítulo 12 necesita para reemplazar una OLT sin rehacer a miles de clientes.

> **Un caso real.** Un operador FTTH de la región daba de alta a sus clientes desde el gestor de cada fabricante, con un equipo de personas que copiaba los números de serie desde la orden impresa. Los lunes, después de un fin de semana de ventas fuertes, había colas de técnicos en las casas esperando que alguien los atendiera por teléfono, y una parte de las altas terminaba con la ONT del vecino autorizada o con la C-VLAN de otro cliente. El cambio no empezó por comprar un sistema nuevo, sino por dos decisiones: que el técnico escaneara el código de barras de la ONT con una aplicación en su celular, y que un orquestador tomara ese dato y diera el alta solo. Los reclamos de «el técnico se fue y no tengo Internet» bajaron de forma notoria, y el equipo de aprovisionamiento pasó a ocuparse de las excepciones.

## Bajas, cambios de puerto y mudanzas

Un cliente no se da de alta una sola vez. A lo largo de su vida en Fibra Ejemplo cambia de plan, se muda, cambia de ONT y algún día se va. Cada uno de esos momentos es otro aprovisionamiento, y la OLT tiene que quedar limpia después de cada uno.

*Diagrama: **La vida de una ONT en la OLT.** Cinco estados en cajas, unidos por flechas con la acción que los cambia. Una ONT nueva aparece **sin configurar**; al autorizarla pasa a **configurándose** y, cuando aplica sus perfiles, a **en línea**. Desde ahí puede caer a **fuera de línea** (sin luz o sin energía) y volver sola, o pasar a **desactivada** si se suspende el servicio, y volver al reactivarse. La baja la **borra** de la OLT. Abajo, cuatro cambios frecuentes y qué tocan: el cambio de plan solo cambia el perfil, sin salir de en línea; el cambio de ONT cambia el número de serie; la mudanza borra en un puerto y autoriza en otro; la baja borra todo.* ([ver el diagrama](https://aaramirez.github.io/olt/09-aprovisionamiento.html#09-diagrama-4))

**Cambio de plan.** La vecina de la ONT 0, que contrató 200 Mbps, pide pasar a 500. El límite de velocidad del plan lo aplica el BNG, como se vio en el capítulo 6, así que el cambio grande ocurre allá. En la OLT solo se reemplaza el perfil de línea, de «LINEA-200» a «LINEA-500», que sube el techo del T-CONT de Internet de 220 a 550 Mbps; en la mayoría de los equipos el servicio no se corta. El puerto, el número de ONT y las VLAN no cambian. El caso completo, con la factura y el BNG, está en [Cambio de plan, capítulo 43 de Cómo funciona un telco](https://aaramirez.github.io/telco/43-cambio-de-plan.html).

**Cambio de ONT.** La ONT se quemó con una tormenta y el técnico lleva otra. El puerto, el número de ONT, los perfiles y las VLAN siguen iguales; solo cambia el número de serie. En la OLT es **reemplazar el número de serie** de la ONT 0/5/3/1, no borrar y crear de nuevo. Bien hecho, el cliente conserva su C-VLAN y todo lo demás.

**Cambio de puerto y mudanza.** Si el cliente se muda a otra casa, o si planta reorganiza los splitters y el cliente cae en otro puerto, la ONT aparece sin configurar en el puerto nuevo. Hay que **borrarla del puerto viejo** y **autorizarla en el nuevo**, con un número de ONT libre allí y, muchas veces, una C-VLAN nueva. Si se autoriza en el nuevo sin borrar del viejo, el número de serie queda en dos lugares y algunas OLT avisan de un conflicto.

**Suspensión.** Cuando un cliente no paga, la OLT puede **desactivar** su ONT: la deja en la lista, pero le ordena dejar de transmitir. Es una forma dura de cortar, porque la casa se queda sin nada y sin aviso; muchos operadores prefieren suspender en la sesión del BNG y reservar la OLT para casos de fraude o contratos terminados, como explica [Corte y reconexión, capítulo 44 de Cómo funciona un telco](https://aaramirez.github.io/telco/44-corte-y-reconexion.html).

**Baja.** El cliente se va. Hay que **borrar** sus puertos de servicio y su ONT de la OLT, y devolver al inventario su número de ONT y su C-VLAN. La baja olvidada es un problema silencioso: el puerto parece lleno, la C-VLAN parece ocupada y, si la ONT vieja vuelve a enchufarse en otro lado, puede seguir teniendo servicio. Por eso las altas, los cambios y las bajas tienen que salir de la misma orden de servicio y pasar por el mismo flujo, y por eso conviene comparar de vez en cuando lo que dice el inventario con lo que hay de verdad en la OLT.

## Lo que sigue después: la sesión en el BNG y el ACS

Cuando el gestor dice «en línea», la OLT terminó su trabajo. La casa de la calle Los Sauces tiene sus canales y sus etiquetas, pero todavía le faltan dos cosas que no dependen de la OLT.

La primera es **la sesión en el BNG**. El router de la ONT pide su conexión a Internet, con usuario y clave por **PPPoE** (*Point-to-Point Protocol over Ethernet*, protocolo punto a punto sobre Ethernet) o pidiendo una dirección por **DHCP** (*Dynamic Host Configuration Protocol*, protocolo de configuración dinámica de equipos). El pedido viaja por el GEM 1, sale de la OLT con las etiquetas 2010 y 1301 y llega al BNG, que reconoce al cliente, le da su dirección IP y le aplica los 500 Mbps. El capítulo 10 muestra cómo la OLT ayuda a reconocerlo, agregando al pedido la dirección de su puerto; la sesión a fondo está en el curso [BNG: la puerta de banda ancha](https://aaramirez.github.io/bng/temario.html).

La segunda es **la configuración del equipo de la casa**: el nombre y la clave del Wi-Fi, la cuenta de la línea de voz y la versión de software. La OLT se encarga de los canales de la fibra, pero lo que pasa dentro del router lo maneja el ACS, al que la ONT llega por la VLAN 50 de gestión. Esa conversación está en el curso [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html), y la instalación completa, con todos los sistemas juntos, en [Una instalación sin tocar nada, capítulo 40 de Cómo funciona un telco](https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html).

Si cualquiera de las dos falla, el gestor de OLT sigue diciendo «en línea» y el cliente sigue sin navegar. Por eso un alta no se da por cumplida cuando la OLT termina, sino cuando el orquestador confirma que la sesión está abierta y que el ACS configuró el equipo.

> **En la práctica.** Cuando un técnico llama desde una casa diciendo «no me levanta», la primera pregunta es en qué parte del alta está. Si la ONT no aparece ni en la lista de sin configurar, el problema es de luz: fibra, conector o potencia. Si aparece sin configurar, el alta no se hizo o el número de serie de la orden no coincide. Si aparece en línea y el cliente no navega, la OLT cumplió y hay que mirar la sesión en el BNG o el ACS. Tres preguntas, tres equipos distintos a quien llamar.

La idea con la que cierra este capítulo es la que lo resume: **una ONT queda en servicio cuando la OLT la reconoce, le asigna perfiles y la une a sus VLAN; automatizarlo elimina la mayoría de los errores de instalación.**

### Pruébate

- **¿Qué significa que una ONT aparezca en la lista de «sin configurar»?**
  Respuesta: Que la ONT tiene luz y se presentó con su número de serie, pero la OLT no la tiene en su lista de autorizadas en ese puerto: está esperando que alguien la autorice.
- **¿Cómo se lee el número de serie `EJMP0001A2B3`?**
  Respuesta: Las cuatro letras `EJMP` identifican al fabricante y los ocho dígitos hexadecimales `0001A2B3` son el número propio del equipo. En hexadecimal completo se escribe `454A4D500001A2B3`.
- **¿Qué ventaja tiene el LOID frente al número de serie, y qué costo?**
  Respuesta: El alta se puede preparar sin saber qué ONT física llevará el técnico, porque el identificador lo elige el operador; a cambio, el técnico tiene que escribirlo en la ONT durante la instalación.
- **¿Qué de un alta es propio de cada cliente y qué se comparte?**
  Respuesta: Se comparten los perfiles de línea y de servicio (por ejemplo «LINEA-500» y «SRV-HGU») y las VLAN de voz, TV y gestión; es propio del cliente su dirección en la OLT (0/5/3/1), su número de serie, sus puertos de servicio y su C-VLAN de Internet.
- **Una ONT se quemó y el técnico pone otra. ¿Qué se cambia en la OLT?**
  Respuesta: Solo el número de serie de esa ONT. El puerto, el número de ONT, los perfiles y las VLAN siguen iguales.
- **El gestor muestra la ONT en línea, pero el cliente no navega. ¿La OLT terminó su parte?**
  Respuesta: Sí. Lo que falta está después: la sesión en el BNG (usuario, perfil, dirección) o la configuración del equipo por el ACS.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el código ASCII y por qué cada letra ocupa exactamente un byte?
   Pista: busca «tabla ASCII» y «codificación de caracteres».
2. ¿Quién asigna las cuatro letras del fabricante del número de serie GPON y dónde se publica la lista?
   Pista: busca «ATIS-0300220 vendor ID».
3. ¿Qué es un código de barras en dos dimensiones (QR o Data Matrix) y por qué las ONT lo traen en la etiqueta?
   Pista: busca «Data Matrix etiquetas de equipos».
4. ¿Qué es un modelo de datos YANG por dentro: cómo se escribe un módulo y qué aspecto tiene?
   Pista: busca «YANG [RFC 7950](https://www.rfc-editor.org/rfc/rfc7950)» y «modelos YANG Broadband Forum».
5. ¿Qué significa que una operación sea «idempotente» y por qué importa cuando un sistema reintenta una orden que falló a medias?
   Pista: busca «idempotencia en APIs».

### Para saber más

- [Una instalación sin tocar nada, capítulo 40 de Cómo funciona un telco](https://aaramirez.github.io/telco/40-una-instalacion-sin-tocar-nada.html) · lectura
- [Recomendación UIT-T G.984.3: la capa de convergencia de transmisión de GPON](https://www.itu.int/rec/T-REC-G.984.3) · norma
- [RFC 6241: NETCONF (inglés)](https://www.rfc-editor.org/rfc/rfc6241) · norma
- [VOLTHA: documentación del proyecto de OLT abierta (inglés)](https://docs.voltha.org/) · referencia
- [SmartOLT: un gestor de OLT multimarca del mercado (inglés)](https://smartolt.com/) · ejemplo del mercado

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

---

# Vigilar la OLT: alarmas, potencias y estadísticas del puerto

*La OLT ve a cada ONT miles de veces por segundo: sabe si llega su luz, con cuánta fuerza, cuántos errores trae y cuándo se apagó. Este capítulo enseña a leer esos datos para encontrar una falla antes de que el cliente llame.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/olt/11-vigilar-la-olt.html.

Las Acacias lleva tres semanas encendido. Fibra Ejemplo ya tiene 214 casas en servicio, repartidas en los ocho puertos de la tarjeta de la ranura 5, del `0/5/0` al `0/5/7`. Un martes a las siete de la mañana, la supervisora del **NOC** (*Network Operations Center*, centro de operaciones de red) abre el tablero de la **OLT** (*Optical Line Terminal*, terminal de línea óptica, el equipo de la central donde terminan las fibras del barrio) de la central Norte. No hay ningún cliente quejándose. Y, sin embargo, en el puerto `0/5/3` hay algo raro: una **ONT** (*Optical Network Terminal*, terminal de red óptica, la caja de fibra de cada casa) que hace diez días recibía la luz a −20 **dBm** (decibelios referidos a un milivatio, la unidad con que se mide la fuerza de la luz) hoy la recibe a −25,6, y cada día un poco peor.

Nadie la llamó. La OLT lo sabía desde hace días, porque mide la luz de cada casa todo el tiempo. Lo que faltaba era alguien, o algo, que leyera ese dato a tiempo. Este capítulo es sobre eso: qué sabe la OLT de cada puerto y de cada ONT, cómo lo dice y cómo poner los límites para que avise lo justo.

> **Imagínalo así.** Piensa en la enfermera de guardia de una sala de hospital. Cada paciente tiene su monitor: pulso, presión, temperatura. Algunos avisos son urgentes y suenan solos: un paciente sin pulso. Otros son tendencias que solo se ven mirando la hoja: la fiebre que sube medio grado cada tarde. Si el monitor pita por cada décima, la enfermera deja de escucharlo; si solo pita cuando el paciente ya está grave, llega tarde. Su oficio es saber qué mirar y dónde poner el límite.

La OLT es esa sala con 64 camas por puerto. Sus «monitores» son de tres tipos: las **alarmas**, que suenan solas; las **potencias ópticas**, que son la presión y la temperatura de cada casa; y las **estadísticas**, los contadores de tráfico y de errores que se leen como una hoja de evolución. Se ven en ese orden.

## Las alarmas de la OLT: puerto sin luz, ONT caída, ONT sin energía y tarjeta en falla

Una **alarma** (*alarm*) es un aviso que la OLT levanta sola cuando detecta una condición anormal, y que baja sola cuando la condición desaparece. Cada alarma tiene un nombre, un lugar (el chasis, una tarjeta, un puerto o una ONT), una **severidad** (*severity*), que dice qué tan grave es, y dos horas: cuándo se levantó y cuándo se **despejó** (*cleared*).

Las alarmas de la parte óptica no las inventa cada fabricante: la Recomendación **UIT-T G.984.3**, la que define cómo conversan la OLT y las ONT en **GPON** (*Gigabit-capable Passive Optical Network*, red óptica pasiva con capacidad de gigabits; una **PON** es la fibra compartida que sale de cada puerto de la OLT y se reparte entre las casas), trae la lista de lo que la OLT debe detectar de cada ONT y de lo que la ONT detecta por su lado. Los nombres que aparecen en los gestores del mercado salen casi siempre de ahí, aunque cada marca les ponga su propia etiqueta.

Las que más se ven, ordenadas por cuántos clientes tocan:

| Alarma | Qué dice | A quién afecta | Causa típica |
|---|---|---|---|
| **LOS de una ONT** (*Loss of Signal*, pérdida de señal) | La OLT esperaba la ráfaga de esa ONT en su turno y no llegó luz | Una casa | Fibra cortada o doblada en la acometida, conector suelto, ONT desconectada de la fibra |
| **Dying gasp** (último aliento) | La ONT avisó «me quedo sin energía» antes de apagarse | Una casa | Corte de luz en la casa, equipo desenchufado |
| **LOF de una ONT** (*Loss of Frame*, pérdida de trama) | Llega luz, pero la OLT no logra reconocer el comienzo de las ráfagas | Una casa | Señal demasiado débil o deformada, ONT defectuosa |
| **SD y SF** (*Signal Degraded*, señal degradada, y *Signal Fail*, señal en falla) | Llegan demasiados bits con error | Una casa, todavía con servicio (SD) o ya sin él (SF) | Conector sucio, curva, empalme malo |
| **ONT que transmite fuera de turno** (*rogue ONT*, ONT rebelde) | Hay luz donde no le toca a nadie | Todo el puerto | Láser de una ONT dañado que no se apaga |
| **LOS del puerto PON** | No llega luz de ninguna ONT del puerto | Todo el puerto (hasta 64 casas) | Corte de la fibra troncal o del splitter de primera etapa, módulo óptico **SFP** (*Small Form-factor Pluggable*, enchufable de formato pequeño) dañado |
| **Falla de tarjeta** | Una tarjeta no responde, se reinicia o fue retirada | Todos los puertos de la tarjeta | Falla de hardware, temperatura, retiro sin aviso |
| **Fuente, ventilador o temperatura** | Una pieza del chasis falla o se calienta | Nadie todavía, si hay respaldo | Fuente dañada, filtro sucio, aire acondicionado caído |

Hay más alarmas en la norma (de desfase de turnos, de errores de mensajes, de claves de cifrado), pero esta tabla cubre casi todo lo que ve un turno del NOC.

### Dos maneras de desaparecer

La pareja que más se repite es **dying gasp** y **LOS**, y vale la pena entender por qué son distintas, porque separan dos mundos con arreglos muy diferentes. El capítulo [45 de *Cómo funciona un telco*](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html) la cuenta desde el monitoreo de toda la red; aquí se ve desde adentro de la OLT.

La ONT tiene un pequeño **condensador** (*capacitor*), una reserva de energía que le alcanza para unos milisegundos después de que se corta la luz de la casa. Con esa reserva manda un último mensaje por el canal de mantenimiento de la PON, el **PLOAM** (*Physical Layer Operations, Administration and Maintenance*, operación, administración y mantenimiento de la capa física): «me apago». La OLT lo recibe y, cuando la ONT deja de transmitir, ya sabe por qué: es electricidad, no fibra.

Si en cambio se corta la fibra, la ONT no alcanza a decir nada: sigue encendida, pero su luz no llega. La OLT simplemente nota que, en los turnos que le asignó, no aparece ninguna ráfaga, y después de unos pocos turnos seguidos vacíos levanta el LOS de esa ONT.

*Diagrama: **Cómo nace una alarma en la OLT.** Tres participantes: la ONT de una casa, la OLT y el gestor que recibe los avisos; el tiempo corre hacia abajo. Arriba, el caso de un corte de luz en la casa: la ONT manda su último aliento por el PLOAM (①), deja de transmitir (②), la OLT levanta la alarma de dying gasp (③) y la envía al gestor como un aviso **SNMP** (*Simple Network Management Protocol*, protocolo simple de gestión de red) o una línea de **syslog**, el registro de eventos en texto de los equipos de red (④). Abajo, un corte de fibra: la OLT sigue dando turnos a la ONT (⑤), los turnos llegan vacíos (⑥), la OLT levanta el LOS de esa ONT (⑦) y avisa al gestor (⑧). Cuando la ONT vuelve, la OLT despeja la alarma y manda otro aviso (⑨). A la derecha, cuánto sabe la OLT de la causa en cada caso.* ([ver el diagrama](https://aaramirez.github.io/olt/11-vigilar-la-olt.html#11-diagrama-1))

La regla para atención y para el NOC es sencilla: **dying gasp en una casa sola, casi siempre es el cliente; dying gasp en muchas casas a la vez, es un corte de luz en el barrio; LOS en muchas casas del mismo puerto a la vez, es un corte de fibra.** Que muchas alarmas apunten a una sola causa, y cómo los sistemas las juntan, es tarea de la **correlación** (*correlation*), que hace el **NMS** (*Network Management System*, sistema de gestión de red) y se ve a fondo en el curso [NMS: el sistema de gestión de red](https://aaramirez.github.io/nms/temario.html).

### El radio de la alarma

La tabla tiene un orden a propósito. Cada alarma lleva escrito, en su lugar, a cuántos clientes afecta: una ONT es una casa; un puerto de Las Acacias son hasta 64; la tarjeta de la ranura 5 son todo el barrio. Por eso las alarmas de puerto y de tarjeta se tratan como **críticas** (*critical*) y las de una ONT, como **menores** (*minor*) o **de aviso** (*warning*): no porque una casa no importe, sino porque el NOC no puede atender diez mil casas una por una y necesita ver primero lo que toca a muchas. El capítulo 12 mide ese radio pieza por pieza.

*Diagrama: **Las alarmas según su radio.** Círculos anidados, del más chico al más grande: una ONT (una casa), un splitter de segunda etapa (8 casas en Las Acacias), un puerto PON con su splitter de primera etapa (64 casas), la tarjeta de la ranura 5 (los 8 puertos del barrio, 512 casas) y el chasis entero. En cada anillo, las alarmas que nacen ahí y su severidad habitual. A la derecha, la pista de lectura: cuantas más alarmas de anillos chicos aparecen juntas dentro de un mismo anillo grande, más probable es que la causa esté en el anillo grande.* ([ver el diagrama](https://aaramirez.github.io/olt/11-vigilar-la-olt.html#11-diagrama-2))

### Práctica (en la terminal): Lee el diario de alarmas de tu propia computadora

Tu computadora, como la OLT, registra eventos con fecha, origen y severidad. Vas a mirar los más recientes y filtrar solo los graves. Solo se lee: no se borra ni se cambia nada.

```
# Windows (PowerShell)
Get-WinEvent -LogName System -MaxEvents 15
Get-WinEvent -FilterHashtable @{LogName='System'; Level=1,2,3} -MaxEvents 15

# macOS
log show --last 10m --predicate 'messageType == error' --style compact

# Linux
journalctl -n 15
journalctl -p warning -n 15
```

1. Corre el primer comando y mira las columnas: hora, nivel (información, advertencia, error) y quién lo generó.
2. Corre el segundo, que filtra por severidad, y compara cuántas líneas quedan.
3. Busca un evento que se repita muchas veces con el mismo número o el mismo texto.

**Qué observar:** la mayoría de los eventos son informativos y nadie los mira; los que importan son pocos y se encuentran filtrando por severidad. Lo que se repite muchas veces suele ser el mismo problema avisando una y otra vez, y es justo lo que una buena configuración de alarmas agrupa o silencia. Una OLT hace lo mismo con su registro: lo envía con syslog, con niveles de severidad del 0 (emergencia) al 7 (depuración). La lista de eventos cambia de una computadora a otra.

## Potencias vistas desde la OLT: lo que llega de cada ONT

Una alarma avisa cuando algo ya se rompió. La **potencia óptica** (*optical power*), en cambio, avisa mientras se está rompiendo. Es el dato más valioso de toda la OLT.

La potencia de la luz se mide en dBm. No hace falta la cuenta: basta saber que es una escala donde **0 dBm es un milivatio, los números negativos son luz más débil y cada 3 dB menos es la mitad de la luz.** Una ONT que recibe −20 dBm está bien; una que recibe −27 está en el borde; una que recibe −30 casi no ve nada.

Hay dos potencias por cada casa, una en cada sentido, y conviene no confundirlas:

- **La que recibe la ONT** (*ONT Rx*), la luz de bajada que manda la OLT. La mide la propia ONT y se la informa a la OLT cuando esta se la pide por **OMCI** (*ONT Management and Control Interface*, interfaz de gestión y control de la ONT). La norma **UIT-T G.984.2**, la de la capa física de GPON, fija para una ONT de **clase B+** una ventana de **−8 a −27 dBm**: con menos de −27 puede perder la señal, y con más de −8 su receptor se encandila.
- **La que recibe la OLT** (*OLT Rx*), la luz de subida que manda cada ONT. La mide el módulo óptico del puerto, ráfaga por ráfaga, y por eso la OLT sabe la potencia de cada ONT por separado aunque todas compartan la misma fibra. Para un receptor de OLT de clase B+, la norma pide que entienda señales de hasta −28 dBm; para uno de clase C+, como el de Las Acacias, hasta −32 dBm. Por eso una ONT cuya luz llega a la OLT a −29 o −30 dBm sigue dentro de la ventana en este barrio.

La OLT de Las Acacias usa módulos SFP de **clase C+**, que la enmienda 2 de G.984.2 agregó para dar **4 dB más de presupuesto óptico** que la clase B+: 32 dB en vez de 28. Ese margen extra es la razón por la que el barrio, con dos etapas de splitters y su casa más lejana a 4,6 km de fibra, queda cómodo: 7 dB de margen en vez de 3. La cuenta completa es del curso [GPON: la red óptica pasiva](https://aaramirez.github.io/gpon/temario.html); aquí basta con el resultado.

*Diagrama: **Dónde se pierde la luz en Las Acacias.** Una escalera de potencia en cada sentido, de izquierda a derecha en la bajada y de derecha a izquierda en la subida. Bajada, hasta la casa más lejana: la OLT emite unos +3 dBm; 4,6 km de fibra restan unos 1,2 dB, el splitter 1:8 de primera etapa 10,5 dB, el de segunda etapa otros 10,5 dB y los cuatro conectores y ocho empalmes 2,4 dB; a la ONT llegan unos −21,6 dBm, dentro de la ventana de −8 a −27 dBm (franja verde). Subida: la ONT emite unos +2 dBm, la fibra resta 1,6 dB a 1310 nm y a la OLT llegan unos −23 dBm. Abajo, la franja de alerta entre −25 y −27 dBm, donde todavía hay servicio pero el margen se acaba. Los valores de emisión y de pérdida por kilómetro son de ejemplo, en el orden de las hojas de datos públicas.* ([ver el diagrama](https://aaramirez.github.io/olt/11-vigilar-la-olt.html#11-diagrama-3))

En un puerto sano, las ONT de un mismo splitter reciben potencias parecidas, con uno o dos dB de diferencia. Por eso el dato más elocuente no es el valor de una ONT sola, sino **la ONT que se aparta de sus vecinas** o **la que baja con los días**. Una ONT a −24 que siempre estuvo a −24 no preocupa; una que estaba a −20 y hoy está a −24 tiene un conector que se ensucia, una curva que se cierra o un empalme que se moja.

Las dos potencias juntas también ayudan a ubicar el problema. Si bajan las dos, el daño está en la fibra, que pierde en ambos sentidos. Si baja solo la que mide la OLT, puede ser el láser de la ONT que se gasta. Si bajan todas las ONT de un splitter a la vez, el problema es del splitter o de la fibra que lo alimenta, no de ningún cliente.

> **Laboratorio interactivo: Tablero del puerto PON**
>
> Es el puerto `0/5/3` de Las Acacias, con sus ONT en servicio. Cada cuadro es una ONT, con el color de la potencia que recibe. Haz clic en una para ver sus dos potencias, su estado, su última caída y su historia de diez días. Ordena por potencia o por tendencia y encuentra la ONT que está a punto de fallar: hay una que todavía funciona, pero no por mucho.
>
> Verde: dentro de la ventana con margen. Naranja: entre −25 y −27 dBm, o con muchos errores. Gris oscuro: fuera de línea. Las filas son los splitters de segunda etapa (8 casas cada uno). Datos de ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/olt/11-vigilar-la-olt.html#11-lab-1

## Estadísticas por puerto y por ONT: tráfico, errores y caídas

La tercera fuente de datos son los **contadores** (*counters*): números que la OLT va sumando sin parar, como el cuentakilómetros de un auto. Ninguno dice mucho en un momento dado; lo que habla es **cuánto creció entre dos lecturas**.

Por cada puerto PON, por cada enlace de subida y por cada ONT, la OLT cuenta tres familias de cosas:

- **Tráfico**: bytes y tramas que entraron y salieron, en cada sentido. Divididos por el tiempo entre dos lecturas dan la velocidad promedio: si en cinco minutos el puerto `0/5/3` sumó 300 gigabytes de bajada, eso es un promedio de 8 Gbps... que no puede ser, porque un puerto GPON baja a 2,5 Gbps. Un número imposible como ese delata un error de lectura, no un récord, y es buena costumbre desconfiar de él.
- **Errores**: tramas con errores de verificación y, en la PON, los **errores BIP** (*Bit Interleaved Parity*, paridad de bits entrelazados), una suma de control que GPON agrega a cada trama para que el receptor cuente cuántos bits llegaron dañados. Pocos errores aislados son normales; un contador de errores que crece todos los días en una sola ONT es la señal de una fibra que empeora, a veces antes de que la potencia lo muestre.
- **Descartes** (*discards*): tramas buenas que la OLT tuvo que tirar porque una cola estaba llena. No son fallas de la fibra sino de capacidad: un enlace de subida al límite o una ONT que pide más de lo que su perfil le deja, temas de los capítulos 3, 5 y 6.

Hay un cuarto dato que no es un contador de bytes pero se lee igual: **las caídas**. La OLT anota cada vez que una ONT se desconecta y se vuelve a conectar, con la hora y la causa (LOS, dying gasp, reinicio ordenado). Una ONT que se cayó una vez en un mes no dice nada. Una que se cae y vuelve doce veces por noche, cada vez con LOS, tiene un problema físico intermitente, como un conector flojo que el viento mueve; a eso se le dice que la ONT **parpadea** (*flapping*), y es una de las causas de reclamo más difíciles de diagnosticar por teléfono, porque cuando el técnico llega todo funciona.

### Práctica (en la terminal): Mira los contadores de tu propia tarjeta de red

Tu computadora lleva los mismos contadores que la OLT lleva por cada puerto: bytes, tramas, errores y descartes. Vas a leerlos dos veces y calcular cuánto tráfico pasó entre las dos lecturas. Solo se lee.

```
# Windows (PowerShell)
Get-NetAdapterStatistics | Format-List Name,ReceivedBytes,SentBytes,ReceivedPacketErrors,ReceivedDiscardedPackets

# macOS
netstat -ib

# Linux
ip -s link
```

1. Corre el comando y anota, para tu interfaz principal, los bytes recibidos y los errores.
2. Abre un video unos 60 segundos y vuelve a correr el comando.
3. Resta: bytes de la segunda lectura menos bytes de la primera, multiplicado por 8 y dividido por 60. Ese es tu promedio de bits por segundo en ese minuto.

**Qué observar:** los contadores nunca bajan, solo suben (salvo que se reinicie el equipo o la interfaz); el dato útil es la diferencia entre dos lecturas, igual que en la OLT. Los errores casi siempre están en cero en un cable sano, y los descartes pueden no estarlo: son tramas que el equipo decidió no procesar, no daños del medio. En macOS las columnas `Ierrs` y `Oerrs` son los errores de entrada y salida. Los nombres de las interfaces cambian de una computadora a otra.

## Umbrales: cuándo una potencia baja merece una alarma

Las alarmas de la norma, como LOS o dying gasp, se levantan solas. Las de potencia, en cambio, las define el operador: la OLT o el sistema que la vigila comparan cada medición con un **umbral** (*threshold*), un valor límite fijado de antemano, y avisan cuando se cruza. Elegir ese número es más difícil de lo que parece, porque hay dos errores posibles y se tiran en direcciones opuestas.

- **Umbral muy estricto**, por ejemplo −22 dBm. Avisa de todo lo que se degrada, pero también de las ONT que siempre estuvieron a −23 y están perfectamente: son las **falsas alarmas** (*false positives*). El NOC recibe cien avisos por día, aprende que casi todos son ruido y deja de mirarlos. El día que llega el aviso de verdad, nadie lo ve.
- **Umbral muy flojo**, por ejemplo −27,5 dBm. Casi no hay falsas alarmas, pero cuando suena la ONT ya está fuera de la ventana y el cliente ya llamó: es una **falla no avisada** (*false negative*), aunque la alarma llegue.

El punto justo depende del puerto. Con la ventana de −8 a −27 dBm de la clase B+, muchos operadores ponen una alerta temprana unos 2 dB antes del borde, alrededor de −25, y una alarma mayor en −27. Pero el número no es lo único que se ajusta. Hay dos herramientas más que bajan las falsas alarmas sin llegar tarde:

- **La persistencia** (*persistence*): el valor tiene que quedarse bajo el umbral durante varias lecturas seguidas antes de que suene la alarma. Así no suena por una medición suelta, ni por una ONT que oscila medio dB alrededor del límite.
- **La histéresis** (*hysteresis*): la alarma se levanta al cruzar el umbral, pero solo se despeja cuando la potencia vuelve uno o dos dB por encima. Sin histéresis, una ONT que oscila alrededor de −25 levanta y despeja la alarma cada pocos minutos: otro tipo de parpadeo, esta vez del sistema y no de la fibra.

> **Laboratorio interactivo: Umbrales: útiles, falsas y tardías**
>
> Hay 512 ONT de ejemplo con una lectura de potencia cada seis horas durante un mes. Dieciséis de ellas, en naranja, se degradan y van a fallar. Mueve el umbral de alarma y las lecturas seguidas que exige la persistencia, y mira cuántas alarmas útiles, cuántas falsas y cuántas fallas sin aviso genera cada combinación. Busca el punto en que el NOC recibe pocas alarmas y casi todas valen la pena.
>
> 512 ONT de ejemplo, una lectura de potencia cada 6 horas durante 30 días. En naranja, las 16 que se degradan este mes; en gris, una muestra de las sanas, incluidas las de acometida larga que viven cerca de −25 dBm. Punto verde: alarma útil; negro: tardía; rojo: falsa. Sin servicio por debajo de −27,5 dBm.
>
> Se usa en la página: https://aaramirez.github.io/olt/11-vigilar-la-olt.html#11-lab-2

Hay una tercera forma de alertar que no mira el valor sino el cambio: **la alerta por tendencia**, que suena cuando una ONT pierde varios dB en pocos días aunque siga lejos del umbral. Es la que habría encontrado la ONT del martes en el puerto `0/5/3` una semana antes. Pero necesita guardar la historia de cada ONT, y eso ya no lo hace la OLT sola.

> **Un caso real.** Un operador FTTH (*Fiber to the Home*, fibra hasta la casa) de la región tenía configurada la alarma de potencia baja en el mismo valor que el borde de la ventana del receptor. Cada alarma de potencia llegaba junto con el reclamo del cliente: avisaba, pero tarde. Al revisar el historial vio que la mayoría de las fallas por conectores sucios y curvas habían pasado semanas entre −24 y −27 dBm antes de caerse. Agregó una alerta temprana unos dB antes del borde, con persistencia de varias lecturas, y una alerta por caída brusca. Las alertas tempranas se convirtieron en visitas programadas de limpieza de conectores, en horario normal, y los reclamos por cortes intermitentes en esas zonas bajaron de forma notoria en los meses siguientes.

## Los datos que la OLT entrega a otros sistemas

Todo lo anterior vive dentro de la OLT, y una OLT sola no es un sistema de monitoreo: guarda poca historia, no compara con otras OLT y no sabe a quién llamar. Por eso entrega sus datos a otros sistemas, por cuatro caminos que el operador elige según la marca y la edad del equipo:

- **SNMP**. El sistema de gestión pregunta los contadores y las potencias cada pocos minutos (consulta, en el puerto 161 de **UDP**, *User Datagram Protocol*, protocolo de datagramas de usuario, que manda mensajes sueltos sin confirmar la entrega), y la OLT le avisa por su cuenta cada vez que levanta o despeja una alarma (un **trap**, aviso, en el puerto UDP 162). Cada dato tiene un número fijo en un catálogo llamado **MIB** (*Management Information Base*, base de información de gestión); las de interfaces son comunes a todos los equipos, y las de la PON suelen ser de cada fabricante.
- **Syslog**: el registro de eventos en texto, una línea por suceso, enviado a un servidor que los guarda (puerto UDP 514; formato en la [RFC 5424](https://www.rfc-editor.org/rfc/rfc5424)).
- **NETCONF y YANG**: la forma más nueva de leer y configurar, con datos estructurados en lugar de números sueltos. **NETCONF** (*Network Configuration Protocol*, protocolo de configuración de red) es el mensajero y **YANG** (*Yet Another Next Generation*, el nombre del lenguaje) describe los datos; el Broadband Forum publicó modelos YANG para las PON de la UIT-T (TR-385), para que distintas marcas hablen igual.
- **Telemetría** (*streaming telemetry*): en lugar de esperar a que le pregunten, la OLT empuja sus contadores cada pocos segundos a un colector. Es lo que permite ver un pico de tráfico de diez segundos que una consulta cada cinco minutos promedia y esconde.

*Diagrama: **Adónde van los datos de la OLT.** A la izquierda, el chasis de la central Norte, con su puerto de gestión en la **VLAN** (*Virtual Local Area Network*, red de área local virtual) 50. De él salen cuatro flechas: consultas y avisos SNMP, líneas de syslog, NETCONF con modelos YANG y telemetría. Llegan a la franja de sistemas: el gestor del fabricante o el gestor multimarca, que guarda la historia de cada ONT; el NMS, que junta las alarmas de toda la red y las correlaciona; y, más a la derecha, los sistemas de tickets y de atención, que reciben solo lo que ya fue filtrado. Todo lo que está a la derecha de la OLT va atenuado: es tema del curso de NMS.* ([ver el diagrama](https://aaramirez.github.io/olt/11-vigilar-la-olt.html#11-diagrama-4))

Todos estos caminos viajan por la **red de gestión** del operador, separada del tráfico de los clientes: en Fibra Ejemplo, la VLAN 50. Así, un cliente no puede ver ni tocar la gestión de la OLT, y la gestión sigue funcionando aunque el tráfico de clientes esté saturado. El capítulo 10 cuenta cómo se protege ese acceso.

¿Quién recibe esos datos? Primero, el **gestor de OLT**: el sistema de gestión de cada fabricante o un gestor multimarca como SmartOLT, como ejemplos del mercado, que guardan la historia de potencias de cada ONT y dibujan los tableros. Después, el NMS, que junta las alarmas de todas las OLT, routers y switches, las correlaciona y las convierte en incidentes para el NOC; plataformas como Zabbix o LibreNMS son ejemplos públicos. Ese mundo, con SNMP, syslog, telemetría, severidades y guardias, es entero del curso [NMS](https://aaramirez.github.io/nms/temario.html), y el resumen está en los capítulos [27](https://aaramirez.github.io/telco/27-gestion-de-red.html) y [31](https://aaramirez.github.io/telco/31-el-noc.html) de *Cómo funciona un telco*. Lo que toca a este curso es saber qué sabe la OLT y qué puede entregar.

### Práctica (en el navegador): Busca un contador en el catálogo de SNMP

Cada contador que entrega un equipo por SNMP tiene un número fijo, el mismo en todos los equipos del mundo. Vas a buscar en un catálogo público el contador de errores de entrada de una interfaz, el mismo que la OLT entrega por cada enlace de subida.

1. Abre [oidref.com/1.3.6.1.2.1.2.2.1.14](https://oidref.com/1.3.6.1.2.1.2.2.1.14), que es el contador `ifInErrors` de la MIB de interfaces ([RFC 2863](https://www.rfc-editor.org/rfc/rfc2863)).
2. Lee su descripción y su tipo (`Counter32`).
3. Sube un nivel en el árbol, a `ifEntry` (`1.3.6.1.2.1.2.2.1`), y busca los contadores de bytes (`ifInOctets`, `ifOutOctets`), de descartes (`ifInDiscards`) y el estado de la interfaz (`ifOperStatus`).

**Qué observar:** cada dato de la tarjeta de red de tu computadora en la práctica anterior tiene su equivalente aquí, con un número que cualquier sistema de gestión entiende. Fíjate en que `ifInOctets` es un contador de 32 bits: en un enlace de 10 Gbps da la vuelta y vuelve a cero en pocos segundos, y por eso existen versiones de 64 bits (`ifHCInOctets`). Los datos propios de la PON, como la potencia de cada ONT, no están en esta MIB común: están en las MIB privadas de cada fabricante.

> **En la práctica.** Cuando un cliente de Las Acacias llama diciendo «se me corta Internet», el agente que puede ver el tablero de la OLT responde tres preguntas en un minuto: ¿la ONT está en línea?, ¿con qué potencia?, ¿cuántas veces se cayó esta semana y por qué? Con dying gasp repetidos, se habla de la energía de la casa. Con LOS repetidos y potencia baja, se agenda una visita a la fibra. Con todo normal, el problema no es la luz: está en la sesión o en el Wi-Fi, la red inalámbrica de la casa. Ninguna de las tres respuestas requiere reiniciar nada.

Volviendo al martes: la supervisora abrió el historial de la ONT del puerto `0/5/3`, vio que su potencia bajaba más de medio dB por día y que la de sus vecinas del mismo splitter de segunda etapa estaba estable. El problema era solo de esa acometida. Agendó la visita para la tarde; el técnico encontró el conector de la roseta de la casa con polvo, lo limpió, y la potencia volvió a −20 dBm. El cliente nunca supo que estuvo a pocos días de quedarse sin servicio.

La idea con la que cierra este capítulo es la que ordena toda la vigilancia: **la OLT ve cada ONT todo el tiempo: leer sus datos con umbrales bien puestos adelanta las fallas.**

### Pruébate

- **Una ONT desaparece con un dying gasp. ¿Qué indica sobre la fibra?**
  Respuesta: Que la fibra probablemente está bien: la ONT avisó que se quedaba sin energía. Si es una casa sola, el equipo se desenchufó o se cortó la luz en la casa; si son muchas a la vez, hay un corte de luz en la zona.
- **Treinta ONT del mismo puerto levantan LOS en el mismo minuto. ¿Dónde buscas el problema?**
  Respuesta: Aguas arriba de todas ellas: la fibra troncal del puerto o el splitter de primera etapa. Que muchas alarmas chicas aparezcan juntas en un mismo anillo grande apunta a ese anillo.
- **¿Qué potencia mide la ONT y cuál mide la OLT?**
  Respuesta: La ONT mide la luz de bajada que recibe y la informa por OMCI; la OLT mide, ráfaga por ráfaga, la luz de subida de cada ONT.
- **Una ONT recibe −24 dBm. ¿Es un problema?**
  Respuesta: Depende de su historia: si siempre estuvo en −24, está dentro de la ventana de −8 a −27 dBm de la clase B+ y no preocupa; si hace diez días estaba en −20, algo se degrada y conviene revisarla.
- **¿Para qué sirven la persistencia y la histéresis en una alarma de potencia?**
  Respuesta: La persistencia exige varias lecturas seguidas bajo el umbral, para no alarmar por una medición suelta; la histéresis exige que la potencia vuelva claramente por encima antes de despejar, para que la alarma no parpadee.
- **¿Por qué un contador de bytes solo sirve comparando dos lecturas?**
  Respuesta: Porque acumula desde que se encendió el equipo: lo que dice algo es cuánto creció en un intervalo, que dividido por el tiempo da la velocidad promedio.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un decibelio y por qué restar 3 dB equivale a quedarse con la mitad de la potencia?
   Pista: busca «decibel logaritmo potencia mitad 3 dB».
2. ¿Cómo funciona una paridad de bits entrelazados (BIP) y qué tipo de errores no detecta?
   Pista: busca «bit interleaved parity BIP-8».
3. ¿Qué diferencias hay entre SNMP v2c y SNMP v3 en seguridad?
   Pista: busca «SNMPv3 USM autenticación cifrado».
4. ¿Cómo aísla la OLT a una ONT rebelde sin cortar el puerto entero: a cuáles apaga, en qué orden y cómo confirma que encontró a la culpable?
   Pista: busca «rogue ONU detection isolation».
5. ¿Qué es un OTDR y por qué sirve para ubicar el punto de un corte de fibra?
   Pista: busca «reflectómetro óptico en el dominio del tiempo».

### Para saber más

- [Cuando se corta la fibra, capítulo 45 de Cómo funciona un telco](https://aaramirez.github.io/telco/45-cuando-se-corta-la-fibra.html) · lectura
- [Recomendación UIT-T G.984.2: capa física de GPON, con las clases B+ y C+ (inglés)](https://www.itu.int/rec/T-REC-G.984.2) · norma
- [Recomendación UIT-T G.984.3: convergencia de transmisión de GPON, con la lista de alarmas (inglés)](https://www.itu.int/rec/T-REC-G.984.3) · norma
- [RFC 5424: el protocolo syslog (inglés)](https://www.rfc-editor.org/rfc/rfc5424) · norma
- [TR-385: modelos YANG para las PON de la UIT-T, Broadband Forum (inglés)](https://www.broadband-forum.org/pdfs/tr-385-2-0-0.pdf) · norma

---

# Alta disponibilidad: que una falla no apague el barrio

*Toda pieza de una OLT puede fallar, y alguna va a fallar. Este capítulo mide cuántas casas apaga cada falla y muestra cómo se diseña la OLT para que ninguna falla sola deje a oscuras a un barrio: piezas dobles, caminos dobles, actualizaciones con vuelta atrás y una copia de la configuración fuera del equipo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/olt/12-alta-disponibilidad.html.

Son las 3:12 de la madrugada de un domingo. En la central Norte, la tarjeta de control activa del chasis de Fibra Ejemplo se reinicia sola por una falla de memoria. Hace un año, en una **OLT** (*Optical Line Terminal*, terminal de línea óptica, el equipo de la central donde terminan las fibras de los barrios) vieja con una sola tarjeta de control, eso habría apagado a varios barrios hasta que llegara el técnico de guardia. Esta vez, en Las Acacias, una persona que está viendo una película no nota nada. En el **NOC** (*Network Operations Center*, centro de operaciones de red) aparecen dos alarmas: «tarjeta de control en falla» y «conmutación de control realizada». A las nueve, un técnico cambia la tarjeta dañada sin apagar el chasis, y a las nueve y cuarto el equipo vuelve a tener su reserva.

Lo que pasó esa madrugada no fue suerte: fue diseño. Este capítulo primero mide cuánto daño hace cada falla; después muestra cómo se duplican el control, la energía, los enlaces y la fibra; y termina con dos tareas que no son fallas pero apagan igual si se hacen mal: actualizar el software y reemplazar una OLT entera.

> **Imagínalo así.** Piensa en un hospital. Tiene dos acometidas eléctricas de dos subestaciones distintas y un generador. El quirófano tiene dos equipos de anestesia, y si uno falla el otro sigue sin que el paciente lo note. Las historias clínicas no viven solo en la computadora del consultorio: hay una copia en otro edificio. Y cuando hay que cambiar el sistema informático, se hace un domingo de madrugada, un piso por vez, con un plan para volver atrás. Nada de eso evita que algo falle; evita que una sola falla deje a todo el hospital a oscuras.

## Qué apaga a cuántos: el radio de daño de cada falla

La **alta disponibilidad** (*high availability*) es la capacidad de un sistema de seguir dando servicio aunque fallen algunas de sus piezas. La meta no es comprar piezas que no fallan, que no existen, sino que **la falla de una pieza sola no apague a muchos clientes**.

La primera herramienta es el **radio de daño** (*blast radius*), que el capítulo 11 usó para ordenar las alarmas: cuántos clientes se quedan sin servicio si falla una pieza dada. En el chasis de la central Norte, con Las Acacias en la ranura 5:

| Si falla… | Sin redundancia, se apagan | Lo que lo evita |
|---|---|---|
| Una **ONT** (*Optical Network Terminal*, terminal de red óptica, la caja de fibra de la casa) o su acometida | 1 casa | Nada en la OLT: se repara en la casa |
| Un splitter de segunda etapa | 8 casas | Nada en la OLT: se repara en la calle |
| La fibra troncal o el splitter de primera etapa de un puerto | 64 casas | Protección de la **PON** (*Passive Optical Network*, red óptica pasiva, la fibra compartida de cada puerto), tipo B |
| Un puerto PON o su módulo óptico **SFP** (*Small Form-factor Pluggable*, enchufable de formato pequeño) | 64 casas | Protección tipo B con el puerto de reserva en otra tarjeta |
| La tarjeta PON de la ranura 5 | 512 casas (todo el barrio) | Protección tipo B en otra tarjeta, o una tarjeta de repuesto en la central |
| La tarjeta de control | Todo el chasis | Una segunda tarjeta de control en espera |
| La fuente de energía | Todo el chasis | Dos fuentes, cada una de un circuito de −48 V distinto |
| El enlace de subida o su tarjeta | Todo el chasis | Dos enlaces en un **LAG** (*Link Aggregation Group*, grupo de agregación de enlaces), en dos tarjetas de subida distintas |
| El switch de agregación | Todo el chasis | Enlaces hacia dos switches distintos |

La tabla dice algo incómodo: **las piezas que apagan más casas no son las que más fallan, sino las que todo el chasis comparte.** Una ONT falla mucho más seguido que una tarjeta de control, pero apaga una casa. Una tarjeta de control falla rara vez, pero apaga a miles. Por eso la redundancia empieza por arriba: control, energía y subida. Las tres ya vienen dobles en el chasis de Fibra Ejemplo.

*Diagrama: **El radio de daño de cada falla.** Barras horizontales en escala que crece de diez en diez: cuántas casas apaga cada falla en el chasis de la central Norte, de la ONT (1) al chasis entero (miles, de ejemplo). Cada falla lleva dos barras: la de arriba, en gris, dice cuántas apaga sin redundancia; la de abajo, cuántas con la redundancia que tiene Fibra Ejemplo, en naranja si sigue igual y en verde si baja a cero. El control, las fuentes y la subida bajan a cero; la tarjeta PON y el puerto siguen apagando 512 y 64 casas, porque Las Acacias no tiene protección de la PON. A la derecha, el tiempo típico que dura cada corte: segundos si hay reserva, horas si hay que mandar a alguien.* ([ver el diagrama](https://aaramirez.github.io/olt/12-alta-disponibilidad.html#12-diagrama-1))

### Cuánto es «disponible»

El radio dice a cuántos; falta el **cuánto tiempo**. La **disponibilidad** (*availability*) es el porcentaje del tiempo en que el servicio funciona, y se suele expresar en «nueves»: 99,9 % («tres nueves») permite unas 8,8 horas sin servicio al año; 99,99 %, unos 53 minutos; 99,999 % («cinco nueves»), unos 5 minutos. Cada nueve más cuesta bastante más que el anterior.

La disponibilidad de una cadena de piezas en fila se multiplica: si la ONT, la fibra, la OLT y la agregación están cada una disponibles el 99,9 % del tiempo, el servicio completo queda en 99,9 % × 99,9 % × 99,9 % × 99,9 % ≈ 99,6 %. En cambio, dos piezas iguales en paralelo, donde basta que funcione una, solo fallan cuando fallan las dos a la vez, algo mucho más raro. Ese es el principio de toda la redundancia del capítulo.

Para el negocio hay una medida más útil que el porcentaje: los **minutos-cliente perdidos**, que multiplican cuántos clientes se quedan sin servicio por cuántos minutos. Una ONT caída un día entero son 1.440 minutos-cliente; una tarjeta de control caída diez minutos en el chasis de la central Norte, con 3.812 clientes, son 38.120. Así se comparan fallas de tamaños muy distintos para decidir dónde invertir.

### Práctica (en el navegador): Traduce nueves a minutos

Vas a usar una calculadora pública de disponibilidad para ver cuánto tiempo sin servicio permite cada porcentaje. No necesitas registrarte.

1. Abre [uptime.is/99.99](https://uptime.is/99.99) y mira cuánto tiempo sin servicio permite el 99,99 % por día, por semana, por mes y por año.
2. Cambia el número de la dirección por `99.9` y luego por `99.999`, y anota el tiempo anual de cada uno.
3. Calcula a mano: si las cuatro piezas de la cadena (ONT, fibra, OLT y agregación) tienen cada una 99,99 %, ¿cuál es la disponibilidad del conjunto? Pon el resultado en la calculadora.

**Qué observar:** cada nueve más divide el tiempo permitido por diez: de casi nueve horas al año a menos de una hora, y de ahí a unos cinco minutos. Con cuatro piezas en fila de 99,99 % cada una, el conjunto queda cerca de 99,96 %, unas tres horas y media al año: cuantas más piezas en fila, peor. Una sola visita de un técnico, que tarda horas, consume el año entero de un servicio de cinco nueves: ahí solo sirve una reserva automática.

## Control y fuentes redundantes

### Dos tarjetas de control: una trabaja, la otra mira

La **tarjeta de control** (*control card* o *main control board*) es el cerebro del chasis: guarda la configuración, habla con el sistema de gestión, lleva la tabla de qué ONT está en qué puerto y, en muchas arquitecturas, también conmuta el tráfico entre las tarjetas PON y las de subida. El chasis de la central Norte tiene dos, en un esquema **activa-en espera** (*active-standby*).

La tarjeta activa hace todo el trabajo. La tarjeta **en espera** (*standby*) está encendida y no hace nada visible, pero recibe en todo momento una copia de lo que la activa sabe: cada cambio de configuración, cada ONT que se autoriza, cada perfil nuevo. A eso se le dice **sincronización** (*synchronization*). Además, las dos se mandan cada poco tiempo un mensaje de «sigo viva», el **latido** (*heartbeat*). Cuando la de reserva deja de escuchar el latido, o la activa avisa que está fallando, la de reserva se declara activa y toma el control: eso es la **conmutación** (*switchover*).

*Diagrama: **La conmutación de la tarjeta de control.** Cuatro participantes: la tarjeta de control activa, la de reserva, la tarjeta PON de la ranura 5 y el gestor; el tiempo corre hacia abajo. En operación normal (① y ②), la activa le manda a la de reserva cada cambio de configuración y un latido periódico. Llega la falla: la activa se reinicia y los latidos dejan de llegar (③). La reserva espera un plazo corto, se declara activa (④), toma el control de las tarjetas PON y de subida (⑤) y avisa al gestor (⑥). Las tarjetas PON siguen pasando tráfico durante toda la escena (la barra verde a la derecha), porque sus ONT y sus perfiles ya estaban cargados. A la derecha, las fases: sincronizado, sin latido, conmutación y sin reserva hasta que se cambia la tarjeta dañada.* ([ver el diagrama](https://aaramirez.github.io/olt/12-alta-disponibilidad.html#12-diagrama-2))

¿Cuánto nota el cliente? Depende de la arquitectura del chasis. En muchos chasis del mercado las tarjetas PON siguen reenviando el tráfico por su cuenta mientras el control cambia de mano, y el cliente no ve nada o ve una pausa de un segundo. En otros, el tráfico pasa por la tarjeta de control y la conmutación cuesta unos segundos de corte. En ningún caso son las horas que costaría esperar a un técnico.

Dos detalles deciden si la conmutación funciona el día que hace falta:

- **La sincronización tiene que estar al día.** Si la de reserva quedó con una configuración vieja, al tomar el control «olvida» las ONT autorizadas desde entonces. Los gestores muestran el estado de sincronización, y una alarma de «reserva no sincronizada» es tan importante como una de falla.
- **La conmutación hay que probarla.** Una reserva que nunca se probó es una apuesta. Muchos operadores fuerzan una conmutación ordenada en una ventana de mantenimiento cada cierto tiempo.

Después de la conmutación, el chasis sigue funcionando pero **sin reserva**: si ahora falla la que quedó, ya no hay quién la reemplace. Por eso la tarjeta dañada se cambia en horas, no en semanas. Las tarjetas de un chasis se pueden sacar y poner con el equipo encendido, lo que se llama **cambio en caliente** (*hot swap*); la nueva arranca como reserva, copia la configuración de la activa y el chasis vuelve a estar protegido.

### Dos fuentes, dos circuitos

El chasis se alimenta con corriente continua de −48 V, la de las centrales telefónicas, que llega desde un sistema de **rectificadores** (*rectifiers*), los equipos que convierten la corriente alterna de la red eléctrica en continua, y de **bancos de baterías** que sostienen todo cuando se corta la luz de la calle. El capítulo [15 de *Cómo funciona un telco*](https://aaramirez.github.io/telco/15-energia-y-respaldo.html) explica ese sistema completo; aquí importa cómo entra al chasis.

El chasis de la central Norte tiene **dos fuentes** (*power modules*), y cada una puede alimentar sola al chasis entero. La clave está en de dónde viene cada una: la fuente A se conecta a un circuito de distribución de −48 V y la fuente B a otro distinto, con su propio **disyuntor** (*breaker*), el interruptor que corta el circuito si hay un cortocircuito. A eso se le dice **alimentación A y B** (*A/B feeds*). Si un técnico desconecta por error un circuito, o salta un disyuntor, el chasis sigue con el otro.

Dos fuentes conectadas al mismo circuito son una redundancia de mentira: protegen contra la falla de la fuente, pero no contra la del circuito, que es más común. Lo mismo vale para los **ventiladores** (*fans*): el chasis lleva más de los que necesita, de modo que si uno se detiene los demás aceleran y la temperatura no sube.

## Enlaces de subida dobles y hacia dos equipos distintos

Todo el tráfico de los miles de clientes del chasis sale por los **enlaces de subida** (*uplinks*) hacia la red de agregación. Si ese camino se corta, la OLT puede estar perfecta y todas sus ONT en línea, pero nadie navega.

Fibra Ejemplo usa dos enlaces de 10 Gbps agrupados en un LAG: para el resto de la red, los dos cables se comportan como uno solo de 20 Gbps. El tráfico se reparte entre los dos según una cuenta que mira las direcciones de cada conversación, de modo que cada conversación viaja siempre por el mismo cable y sus tramas no llegan desordenadas. El capítulo 3 usó el LAG para sumar capacidad; aquí importa la otra mitad de su utilidad: **si un enlace se cae, el tráfico se reparte entre los que quedan**, en menos de un segundo, sin que nadie toque nada.

Para darse cuenta de que un enlace se cayó, los dos extremos usan **LACP** (*Link Aggregation Control Protocol*, protocolo de control de la agregación de enlaces), definido en la norma **IEEE 802.1AX**. Cada extremo manda por cada enlace un mensaje pequeño, cada segundo en el modo rápido o cada 30 segundos en el lento, que dice «soy este equipo y este enlace pertenece a este grupo». Si dejan de llegar tres mensajes seguidos, ese enlace sale del grupo.

Pero un LAG solo protege de verdad si sus enlaces no comparten nada que pueda fallar junto. Por eso el diseño de Fibra Ejemplo cuida tres cosas:

1. **Dos tarjetas de subida distintas.** Los dos enlaces de 10 Gbps salen de dos tarjetas diferentes del chasis, para que la falla de una tarjeta no los corte a los dos.
2. **Dos caminos de fibra.** Los dos cables van por bandejas o ductos distintos dentro de la central, para que un mismo accidente no corte ambos.
3. **Dos switches de agregación.** Del otro lado, cada enlace llega a un switch distinto. Para que dos switches se presenten ante la OLT como si fueran uno solo y acepten el LAG, se usan técnicas que los fabricantes llaman **MC-LAG** (*Multi-Chassis LAG*, LAG de varios chasis), en general propias de cada marca; la norma 802.1AX agregó una versión estándar, **DRNI** (*Distributed Resilient Network Interconnect*, interconexión de red distribuida y resiliente).

*Diagrama: **El chasis de la central Norte, con todo lo que tiene doble.** En el centro, el chasis: dos tarjetas de control (activa y en espera, unidas por la línea de sincronización), dos fuentes conectadas a los circuitos A y B de −48 V, la tarjeta PON de la ranura 5 con sus ocho puertos hacia Las Acacias y dos tarjetas de subida. De cada tarjeta de subida sale un enlace de 10 Gbps; los dos forman un LAG (el óvalo) y llegan a dos switches de agregación distintos, unidos entre sí. En verde, lo que tiene reserva; en naranja, lo que no la tiene: la tarjeta PON, sus puertos y la fibra del barrio.* ([ver el diagrama](https://aaramirez.github.io/olt/12-alta-disponibilidad.html#12-diagrama-3))

Hay un costo escondido que conviene ver. Con un enlace caído, el LAG sigue funcionando, pero con **la mitad de la capacidad**: 10 Gbps en vez de 20. Con los 8 Gbps de hora pico del capítulo 3, el enlace que queda va al 80 %: aguanta, pero sin ningún margen. Si el tráfico crece, todos navegan más lento: el servicio no se cae, pero se **degrada** (*degraded*). Por eso la regla de diseño es que **un solo enlace tiene que poder con el tráfico de la hora pico**, o, si no puede, que el operador lo sepa y cambie el enlace caído antes de la noche.

## Protección de la PON: un puerto de respaldo para la misma fibra

Control, fuentes y subida ya están dobles. Lo que queda sin reserva en Las Acacias es la parte óptica: la tarjeta PON, sus puertos y las fibras troncales que llevan cada puerto hasta el splitter de primera etapa. Para eso existe la **protección de la PON** (*PON protection*), y la variante más usada es la que la Recomendación **UIT-T G.984.1**, la de características generales de **GPON** (*Gigabit-capable PON*, PON con capacidad de gigabits), describe como **tipo B** (*type B protection*).

En la protección tipo B se duplican dos cosas: **el puerto de la OLT y la fibra troncal**. El splitter de primera etapa ya no es 1:8 sino **2:8**: tiene dos entradas, cada una conectada por su propia fibra a un puerto distinto de la OLT. Uno de esos puertos está **activo** y el otro, de **reserva**, con su láser apagado. Si la fibra troncal del activo se corta, o el puerto, o la tarjeta, la OLT enciende el de reserva, las ONT ven aparecer la luz por la otra entrada del splitter, y vuelven a registrarse.

*Diagrama: **La protección tipo B en acción.** Cuatro participantes: el puerto activo de la OLT (en la ranura 5), el puerto de reserva (en otra tarjeta), el splitter 2:8 de primera etapa y las ONT de ese puerto; el tiempo corre hacia abajo. En operación normal (①), solo el puerto activo emite y las ONT le responden por su fibra. Una excavadora corta la fibra troncal activa (②): las ONT dejan de recibir luz y la OLT pierde todas sus ráfagas, lo que levanta el LOS (*Loss of Signal*, pérdida de señal) del puerto (③). La OLT decide conmutar (④) y enciende el láser del puerto de reserva (⑤); la luz llega por la otra entrada del splitter y las ONT se vuelven a registrar y a medir su distancia, porque la fibra de reserva es más larga (⑥). Con las ONT de vuelta, el servicio se restablece (⑦). A la derecha, la duración de cada fase: el registro de nuevo es lo que más tarda.* ([ver el diagrama](https://aaramirez.github.io/olt/12-alta-disponibilidad.html#12-diagrama-4))

La conmutación no es instantánea: las ONT tienen que volver a medir su distancia, porque la fibra de reserva casi nunca mide lo mismo que la activa, y la OLT tiene que reponer sus canales. Según el equipo, el corte dura desde menos de un segundo hasta algunos segundos.

La protección tipo B tiene tres condiciones para servir de verdad:

- **Que el puerto de reserva esté en otra tarjeta.** Si el activo y la reserva están en la misma tarjeta, la falla de la tarjeta los apaga a los dos.
- **Que la fibra de reserva vaya por otro camino.** Si las dos troncales comparten el mismo poste o el mismo ducto, la misma excavadora corta las dos. A eso se le dice **diversidad de ruta** (*route diversity*), y es lo más caro del esquema.
- **Que se sepa lo que no protege.** Del splitter de primera etapa hacia las casas no hay nada doble: un corte en la calle de un splitter de segunda etapa, o en una acometida, sigue apagando a esas casas.

Por su costo (el doble de puertos y una segunda fibra por otra ruta), la protección tipo B casi no se usa en zonas residenciales: se reserva para clientes empresariales, hospitales, antenas de telefonía móvil o barrios grandes con fibras troncales expuestas. Existe también una protección más completa, en la que hasta la ONT está duplicada (la norma la describe como **tipo C**), pero es todavía más cara y solo se ve en clientes muy críticos.

Para Las Acacias, Fibra Ejemplo decidió no usar protección tipo B: su riesgo principal son las tarjetas y no las troncales, que van por ducto subterráneo. En su lugar guarda **una tarjeta PON de repuesto** en la central Norte. Si la tarjeta de la ranura 5 falla, el técnico de guardia la cambia en caliente por la de repuesto; como la configuración del barrio vive en la tarjeta de control, la tarjeta nueva la recibe sola y las 512 casas vuelven a registrarse en minutos.

> **Laboratorio interactivo: Quita una pieza**
>
> Elige qué falla en el chasis de la central Norte: la tarjeta de control activa, una fuente, una tarjeta de subida, un switch de agregación, la fibra troncal del puerto 0/5/3 o la tarjeta PON de la ranura 5. Activa y desactiva cada redundancia y mira cuántos clientes se quedan sin servicio, por cuánto tiempo y cuántos minutos-cliente se pierden. Busca la combinación en la que ninguna falla sola apaga a más de 64 casas.
>
> Chasis de ejemplo con 3.812 clientes: 3.300 de otros barrios en las ranuras 0 a 4 y 512 de Las Acacias en la ranura 5. Los tiempos son de ejemplo, en el orden de lo que tarda cada reparación en la práctica.
>
> Se usa en la página: https://aaramirez.github.io/olt/12-alta-disponibilidad.html#12-lab-1

## Actualizar el software de la OLT: ventanas, versiones y vuelta atrás

No todo lo que apaga una OLT es una falla. El **software** (*firmware* o *software release*) de la OLT, el programa que corre en sus tarjetas, se actualiza varias veces al año: para corregir errores, cerrar huecos de seguridad o habilitar funciones nuevas. Y cada actualización implica reiniciar tarjetas, lo que, mal hecho, apaga clientes igual que una falla.

### Dos bancos y un plan para volver

Las tarjetas de control guardan **dos imágenes** del software, en dos espacios de memoria llamados **bancos** (*banks*): la que está corriendo y otra. La versión nueva se carga en el banco libre, mientras la vieja sigue funcionando; al reiniciar, la tarjeta arranca desde el banco nuevo. Si algo sale mal, se le indica que arranque otra vez desde el banco viejo y el equipo vuelve a donde estaba. Esa **vuelta atrás** (*rollback*) es la red de seguridad de toda actualización, y se decide antes de empezar: qué se va a mirar para saber que todo salió bien, y en qué momento, si algo no cuadra, se vuelve.

Antes de cargar una imagen se comprueba que llegó entera y que es la que publicó el fabricante, comparando su **suma de verificación** (*checksum* o *hash*), una huella digital de pocas decenas de caracteres que cambia por completo si cambia un solo bit del archivo. Si la huella del archivo no coincide con la que publica el fabricante, no se instala.

### Práctica (en la terminal): Saca la huella digital de un archivo

Vas a crear un archivo pequeño, calcular su huella **SHA-256** (*Secure Hash Algorithm*, algoritmo de huella segura, de 256 bits), cambiar un solo carácter y volver a calcularla. Es lo mismo que se hace con una imagen de software antes de instalarla en una OLT. Todo ocurre en un archivo tuyo.

```
# Windows (PowerShell)
Set-Content -Path respaldo.txt -Value "perfil plan-500 velocidad 500"
Get-FileHash respaldo.txt -Algorithm SHA256
Set-Content -Path respaldo.txt -Value "perfil plan-500 velocidad 501"
Get-FileHash respaldo.txt -Algorithm SHA256

# macOS
echo "perfil plan-500 velocidad 500" > respaldo.txt
shasum -a 256 respaldo.txt
echo "perfil plan-500 velocidad 501" > respaldo.txt
shasum -a 256 respaldo.txt

# Linux
echo "perfil plan-500 velocidad 500" > respaldo.txt
sha256sum respaldo.txt
echo "perfil plan-500 velocidad 501" > respaldo.txt
sha256sum respaldo.txt
```

1. Anota las primeras ocho letras de la primera huella.
2. Compáralas con las de la segunda, después de cambiar un solo dígito.
3. Al terminar, borra el archivo `respaldo.txt`.

**Qué observar:** cambiar un solo carácter cambia la huella entera, no solo una parte. Por eso basta comparar la huella publicada por el fabricante con la del archivo descargado para saber si la imagen llegó intacta. La misma idea sirve para los respaldos de configuración: si la huella del respaldo de hoy es igual a la de ayer, nadie cambió nada; si es distinta, alguien cambió algo, y vale la pena ver qué.

### La ventana y el orden

Las actualizaciones se hacen en una **ventana de mantenimiento** (*maintenance window*), un horario acordado de poco tráfico, típicamente de madrugada entre semana, avisado de antemano al NOC, a atención y, si corresponde, a los clientes empresariales. Y se hacen por partes, nunca todas las OLT a la vez:

1. **Primero en el laboratorio**, con una OLT de pruebas, para ver que la versión nueva se lleva bien con los perfiles y los modelos de ONT de la red.
2. **Después en una OLT piloto**, con clientes reales pero pocos, y unos días de observación.
3. **Después, por grupos**, de las OLT menos críticas a las más críticas.

Dentro de un chasis con dos tarjetas de control, el orden también importa: se actualiza primero la de **reserva**; se fuerza una conmutación ordenada para que la de reserva, ya actualizada, pase a activa; y recién entonces se actualiza la otra. Algunos fabricantes llaman a este procedimiento **ISSU** (*In-Service Software Upgrade*, actualización de software en servicio). El control cambia de versión sin dejar a nadie sin servicio.

Las tarjetas PON son otra historia. Cuando una tarjeta PON se actualiza y se reinicia, sus ONT pierden la luz durante unos minutos y se vuelven a registrar al volver. Por eso las tarjetas PON se actualizan de a una, dentro de la ventana, y el corte de cada barrio se cuenta en minutos. La actualización del software de las propias ONT es otro proceso, que se hace a distancia y por lotes: lo cuentan los cursos de [ONT](https://aaramirez.github.io/ont/temario.html) y de [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html).

*Diagrama: **Una actualización del chasis en la ventana.** Cuatro participantes: el técnico desde el gestor, la tarjeta de control A (activa al empezar), la tarjeta de control B (en espera) y las tarjetas PON; el tiempo corre hacia abajo. Primero, respaldar la configuración y verificar la huella de la imagen (①). Después, cargar la imagen en el banco libre de las dos tarjetas de control (②). Se actualiza y reinicia B, la de reserva (③); se fuerza la conmutación y B pasa a activa (④); se actualiza y reinicia A, que queda en espera (⑤). Al final, las tarjetas PON se actualizan de a una (⑥), con unos minutos de corte para las casas de cada tarjeta. Se verifica (⑦): ONT en línea, alarmas y tráfico iguales que antes. A la derecha, cuánto cuesta volver atrás: hasta el paso ④ es fácil, porque A sigue con la versión vieja; después, hay que reiniciar las tarjetas desde el banco viejo.* ([ver el diagrama](https://aaramirez.github.io/olt/12-alta-disponibilidad.html#12-diagrama-5))

## Respaldar la configuración y reemplazar una OLT sin rehacer a mano a miles de clientes

La última pieza de la alta disponibilidad no es de hierro: es un archivo. La **configuración** (*configuration*) de la OLT guarda todo lo que los capítulos anteriores construyeron: los perfiles de línea, de servicio y de tráfico; qué número de serie está autorizado en qué puerto y con qué número de ONT; los puertos de servicio que unen cada canal **GEM** (*GPON Encapsulation Method*, método de encapsulado de GPON) con su **VLAN** (*Virtual Local Area Network*, red de área local virtual); las reglas de **multicast** (un mismo flujo enviado a muchas casas a la vez, como la televisión) y de seguridad. Si se pierde, la OLT nueva enciende vacía: reconoce que hay ONT en sus puertos, pero no sabe de quién es cada una ni qué servicio lleva.

### El respaldo automático

Por eso la configuración vive también **fuera del equipo**. Cada noche, de forma automática, el sistema de gestión le pide a cada OLT su configuración y la guarda en un servidor de respaldos, con fecha y hora, por un canal cifrado como **SFTP** (*SSH File Transfer Protocol*, protocolo de transferencia de archivos sobre **SSH**, *Secure Shell*, intérprete de comandos seguro). Un buen sistema de respaldos hace además tres cosas:

- **Guarda varias versiones**, no solo la última: si hoy alguien borró un perfil por error, el respaldo de anoche lo tiene, pero el de dentro de una semana ya no.
- **Compara** cada respaldo con el anterior y muestra qué cambió. Así se detecta un cambio que nadie anunció.
- **Avisa si un respaldo falla.** Un respaldo roto sin que nadie lo sepa da una falsa tranquilidad.

Y hay una segunda copia, más completa todavía, que no está en ninguna OLT: el **inventario** del operador, en sus sistemas de **OSS** (*Operations Support Systems*, sistemas de soporte a la operación), que sabe qué cliente tiene qué ONT, en qué puerto y con qué plan. Cuando el alta se hace desde un orquestador, como en el capítulo 9, ese inventario es la **fuente de verdad** (*source of truth*): si la OLT y el inventario no coinciden, se corrige la OLT.

### El día que hay que cambiar la OLT entera

Si un chasis se quema, se moja o queda inservible, se reemplaza por otro igual. Con el respaldo, el procedimiento es corto:

1. Se instala el chasis nuevo con **las mismas tarjetas en las mismas ranuras** y la misma versión de software que tenía el viejo.
2. Se carga el respaldo más reciente.
3. Se pasan las fibras de cada puerto al puerto con el mismo número.

Y entonces **las ONT vuelven solas.** Cada ONT de Las Acacias ve aparecer la luz, se presenta con su número de serie, y la OLT nueva la reconoce porque el respaldo dice que ese número de serie está autorizado en ese puerto con esa posición. Le asigna su número, le manda por **OMCI** (*ONT Management and Control Interface*, interfaz de gestión y control de la ONT) sus canales y sus VLAN, y el cliente navega otra vez. Nadie tuvo que ir a ninguna casa: la configuración de la ONT vive en la OLT, y la OLT se la vuelve a dar.

Las que no vuelven solas son, justamente, las que el respaldo no conoce: las altas hechas **después** del último respaldo. Esas aparecen como ONT sin configurar, igual que en el capítulo 9, y hay que darlas de alta de nuevo, idealmente reenviando las órdenes desde el inventario. Por eso la frecuencia del respaldo importa: con un respaldo diario se pierden, a lo sumo, las altas de un día.

> **Laboratorio interactivo: La OLT de reemplazo**
>
> El chasis de la central Norte quedó inservible y hay uno nuevo en el rack. Elige qué respaldo cargar (de anoche, de hace una semana, de hace un mes o ninguno), si la tarjeta PON quedó en la misma ranura y si el software es la misma versión. Aprieta «Restaurar y encender» y mira cuántas casas de Las Acacias vuelven solas, cuántas quedan sin configurar y cuánto trabajo a mano queda.
>
> 300 casas en servicio al momento de la falla, repartidas en los puertos 0/5/0 a 0/5/7. Fibra Ejemplo hace unas 25 altas por semana en el barrio; hoy hubo 3 después del respaldo de anoche. Cada alta rehecha a mano toma unos 5 minutos de técnico. Datos de ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/olt/12-alta-disponibilidad.html#12-lab-2

> **Un caso real.** Un operador FTTH (*Fiber to the Home*, fibra hasta la casa) de la región perdió una OLT compacta en un nodo inundado durante una tormenta. Tenía el equipo de reemplazo en bodega, pero el respaldo automático de esa OLT había dejado de funcionar meses antes por un cambio de clave que nadie actualizó en el servidor de respaldos. La OLT nueva encendió vacía, y un equipo de técnicos pasó dos días reconstruyendo a mano los perfiles y las altas a partir del inventario, con los clientes del pueblo sin servicio. Después del incidente, el operador agregó una alarma de «respaldo fallido» al NOC y una prueba trimestral de restauración en una OLT de laboratorio: un respaldo no se considera válido hasta que se lo restauró una vez.

> **En la práctica.** Cuando un cliente de Las Acacias pregunta en atención «¿qué pasa si se daña el equipo de la central?», la respuesta honesta tiene tres partes. El control, la energía y la conexión hacia Internet están duplicados: si fallan, el cambio a la reserva es automático y casi nadie lo nota. La tarjeta de fibra del barrio no está duplicada, pero hay una de repuesto en la central y la configuración se recupera sola: el corte sería de minutos a pocas horas. Y si se corta la fibra en la calle, la reparación es de una cuadrilla, y el operador sabe dónde está el corte antes de que el cliente llame.

### Fibra Ejemplo, al final del curso

Fibra Ejemplo terminó el proyecto que empezó en el capítulo 1. Eligió la OLT y la puso en el chasis de la central Norte; armó la tarjeta de la ranura 5 y sus módulos C+; dimensionó los puertos y el LAG de subida; convirtió sus planes de 200 y 500 Mbps en perfiles; separó Internet, voz, televisión y gestión en sus VLAN; dio de alta a los vecinos de Las Acacias y los protegió entre sí; aprendió a vigilar la OLT, y una madrugada sobrevivió a la falla de una tarjeta sin que el barrio lo notara.

La idea con la que cierra este capítulo, y el curso, es la que ordena todo el diseño: **la OLT se diseña para que ninguna falla sola apague a muchos clientes, y su configuración vive también fuera del equipo.**

### Pruébate

- **¿Por qué la redundancia de una OLT empieza por el control, las fuentes y la subida, y no por las ONT?**
  Respuesta: Porque esas piezas las comparte todo el chasis: aunque fallan rara vez, cuando fallan apagan a miles de clientes. Una ONT falla más seguido, pero apaga una sola casa.
- **Las dos fuentes de un chasis están conectadas al mismo circuito de −48 V. ¿Qué protegen y qué no?**
  Respuesta: Protegen contra la falla de una fuente, pero no contra la falla del circuito, por ejemplo un disyuntor que salta. Por eso cada fuente va a un circuito distinto (A y B).
- **Un LAG de 2 × 10 Gbps pierde un enlace a la hora pico, cuando el chasis saca 8 Gbps. ¿Qué siente el cliente?**
  Respuesta: Casi nada: el tráfico pasa al enlace que queda, que va al 80 %. Pero ya no hay margen: si el tráfico crece antes de reparar el enlace, el servicio se degrada y todos navegan más lento.
- **¿Qué protege la protección tipo B y qué no?**
  Respuesta: Protege el puerto de la OLT y la fibra troncal hasta el splitter de primera etapa (y la tarjeta, si el puerto de reserva está en otra). No protege nada del splitter hacia las casas.
- **¿Por qué en un chasis con dos tarjetas de control se actualiza primero la de reserva?**
  Respuesta: Para que la activa siga dando servicio mientras tanto; después se conmuta a la ya actualizada y recién entonces se actualiza la otra. Si algo sale mal con la primera, la activa vieja sigue funcionando.
- **Se reemplaza una OLT con el respaldo de anoche. ¿Qué ONT no vuelven solas?**
  Respuesta: Las dadas de alta después del respaldo: la OLT nueva no conoce su número de serie y aparecen como ONT sin configurar. Hay que darlas de alta otra vez, idealmente desde el inventario.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son el MTBF y el MTTR, y cómo se calcula con ellos la disponibilidad de un equipo?
   Pista: busca «MTBF MTTR disponibilidad fórmula».
2. ¿Qué es un «cerebro dividido» (split brain) en un sistema con dos controladores y cómo se evita?
   Pista: busca «split brain alta disponibilidad quórum».
3. ¿Por qué a veces un enlace de un LAG va lleno y el otro casi vacío, y qué se puede hacer?
   Pista: busca «LAG hashing polarización».
4. ¿En qué consiste la protección tipo A de G.984.1, que duplica solo la fibra troncal, y por qué se usa menos que la tipo B?
   Pista: busca «G.984.1 duplex system type A trunk fibre».
5. ¿Por qué las imágenes de software se firman digitalmente además de publicar su huella, y qué protege cada cosa?
   Pista: busca «firma digital de firmware arranque seguro».

### Para saber más

- [Energía y respaldo, capítulo 15 de Cómo funciona un telco](https://aaramirez.github.io/telco/15-energia-y-respaldo.html) · lectura
- [Recomendación UIT-T G.984.1: características generales de GPON, con la protección de la PON (inglés)](https://www.itu.int/rec/T-REC-G.984.1) · norma
- [Agregación de enlaces y LACP (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Link_aggregation) · lectura
- [Alta disponibilidad (Wikipedia, inglés)](https://en.wikipedia.org/wiki/High_availability) · lectura
- [Calculadora de disponibilidad: uptime.is](https://uptime.is/99.99) · herramienta
