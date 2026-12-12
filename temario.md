---
titulo: "Tabla de contenido"
curso: "OLT: la cabecera de la red de fibra"
url: https://aaramirez.github.io/olt/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
