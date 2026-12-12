---
titulo: "DBA: repartir los turnos según la demanda"
curso: "OLT: la cabecera de la red de fibra"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/olt/05-dba.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
