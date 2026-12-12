---
titulo: "Perfiles y plantillas: del plan comercial a la configuración"
curso: "OLT: la cabecera de la red de fibra"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/olt/06-perfiles.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
