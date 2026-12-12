---
titulo: "Vigilar la OLT: alarmas, potencias y estadísticas del puerto"
curso: "OLT: la cabecera de la red de fibra"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/olt/11-vigilar-la-olt.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
