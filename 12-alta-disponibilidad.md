---
titulo: "Alta disponibilidad: que una falla no apague el barrio"
curso: "OLT: la cabecera de la red de fibra"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/olt/12-alta-disponibilidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
