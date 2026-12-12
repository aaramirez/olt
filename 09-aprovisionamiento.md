---
titulo: "Aprovisionamiento: dar de alta a un cliente en la OLT"
curso: "OLT: la cabecera de la red de fibra"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/olt/09-aprovisionamiento.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
