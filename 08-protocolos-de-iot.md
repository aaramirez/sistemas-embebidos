---
titulo: "Protocolos de IoT: MQTT, CoAP, BLE y LoRa"
curso: "Sistemas embebidos e IoT"
posicion: "Capítulo 08 de 11"
url: https://aaramirez.github.io/sistemas-embebidos/08-protocolos-de-iot.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Protocolos de IoT: MQTT, CoAP, BLE y LoRa

*El monitor de plantas ya mide, guarda y dibuja en su pantalla, pero sigue siendo una isla. Este capítulo le pone voz hacia afuera: por qué HTTP no siempre conviene en un aparato de pila, cómo MQTT lo resuelve con un intermediario (el broker), con temas, comodines, tres niveles de garantía, mensajes retenidos y una última voluntad, y qué lugar ocupan CoAP, BLE, LoRaWAN, NB-IoT, LTE-M, Zigbee, Thread y Matter. Termina con un criterio para elegir y con el monitor publicando su telemetría en un broker público, que tú escuchas desde la terminal.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-embebidos/08-protocolos-de-iot.html.

El material de Computación está en proceso de curado: puede tener errores.

El hilo del curso: en el [capítulo 7](https://aaramirez.github.io/sistemas-embebidos/07-buses-de-la-placa.html) el monitor aprendió a hablar con tres chips a pocos centímetros. Ahora le toca hablar con el mundo, y el problema cambia de escala: ya no son dos hilos entre pastillas sino una radio, una red que se cae, un servidor que no controlas y una pila que no puede gastarse en cortesías.

## Por qué HTTP no siempre conviene

> **Imagínalo así.** Imagina que cada vez que quieres decirle a un vecino «la planta tiene sed» tuvieras que llamar a su puerta, presentarte con nombre y apellido, esperar a que abra, dar el mensaje, esperar que te diga «recibido» y despedirte formalmente. El protocolo de la web funciona así: cada petición lleva su carta de presentación (los encabezados) y espera una respuesta. Otro protocolo, pensado para aparatos, es dejar una nota en un tablón compartido, de un renglón, que quien esté interesado lee cuando pasa por ahí.

**HTTP** (*HyperText Transfer Protocol*, protocolo de transferencia de hipertexto) funciona muy bien para la web: el navegador pide, el servidor responde, y cada petición es independiente. Para un dispositivo de pila tiene tres costos. **Encabezados pesados**: una petición **POST** (enviar datos) mínima con el **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript: texto con pares nombre-valor) de la telemetría ocupa unos 108 bytes de encabezados más los 73 de la carga, 181 bytes, frente a los 115 de un mensaje de **MQTT** (*Message Queuing Telemetry Transport*, transporte de mensajes en cola para telemetría) con la misma carga (lo dibuja la figura de abajo). **Conexión por petición**: cada POST abre (o reutiliza, si el servidor lo permite) una conexión **TCP** (*Transmission Control Protocol*, protocolo de control de transmisión; ver [Redes, capítulo 8](https://aaramirez.github.io/redes-de-computadoras/08-tcp.html)), con su saludo de tres pasos, y cada milisegundo con la radio encendida cuesta energía (el [capítulo 6](https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html) la cuenta). **Dirección única**: el cliente pide, el servidor responde; para que el servidor le **avise** algo al dispositivo, el dispositivo debe preguntar cada tanto (*polling*) o mantener una conexión abierta.

El otro problema es de **acoplamiento**. Con HTTP, el monitor tiene que conocer la dirección de cada sistema que quiere sus datos: el panel, la base de datos, la aplicación del teléfono. Si mañana agregas uno, hay que reprogramar el monitor. El **IoT** (*Internet of Things*, Internet de las cosas) necesita lo contrario: que el dispositivo diga lo que sabe **una sola vez** y que quien lo necesite lo tome.

*Diagrama: **Un mensaje de telemetría: MQTT frente a HTTP.** La misma carga JSON de 73 bytes. En MQTT el mensaje PUBLISH (publicar) de QoS (*Quality of Service*, calidad de servicio) 0, el nivel sin confirmación, suma 2 bytes de encabezado fijo, 2 de longitud del tema, 38 del tema y 73 de carga: 115 bytes. En HTTP, una petición POST mínima añade unos 108 bytes de encabezados, 181 en total, y además necesita abrir o reutilizar una conexión TCP y esperar una respuesta. En MQTT la conexión se abre una vez (CONNECT, conectar, 81 bytes con última voluntad) y se mantiene con latidos de 2 bytes.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/08-protocolos-de-iot.html#08-diagrama-4))

## MQTT: broker, temas, comodines, QoS, retenidos y última voluntad

**MQTT** nació en 1999 en IBM para vigilar oleoductos por satélite, una situación con ancho de banda caro y enlaces inestables, y es hoy un estándar abierto de **OASIS** (*Organization for the Advancement of Structured Information Standards*, organización para el avance de estándares de información estructurada) y de la **ISO** (*International Organization for Standardization*, Organización Internacional de Normalización). Se sostiene sobre una conexión TCP (por el puerto 1883, o el 8883 con **TLS**, *Transport Layer Security*, seguridad de la capa de transporte) que el cliente abre una vez y **mantiene**. Tiene tres piezas.

**El *broker*** (*broker*, intermediario; literalmente «corredor») es un servidor que recibe mensajes y los reparte. Los clientes no se hablan entre sí: cada uno solo conoce al *broker*. **Publicar** (*publish*) es mandarle un mensaje con un **tema** (*topic*); **suscribirse** (*subscribe*) es pedirle «mándame todo lo que llegue a este tema». Quien publica no sabe quién escucha, y quien escucha no sabe quién publicó.

*Diagrama: **Publicar y suscribir con un *broker*.** El monitor de plantas publica un mensaje en `curso-iot/abc123/monitor-01/telemetria`. El *broker* lo entrega a cada suscriptor cuyo filtro coincide: el panel de Node-RED, una base de datos y el teléfono de quien cuida la planta, cada uno con su propio filtro. El monitor no conoce a ninguno y ninguno conoce al monitor.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/08-protocolos-de-iot.html#08-diagrama-1))

**Los temas** son cadenas jerárquicas separadas por «/», como carpetas: `curso-iot/abc123/monitor-01/telemetria`. El curso usa un árbol fijo, con un sufijo de seis letras que cada lector elige (aquí `abc123`) para no chocar con otros que usan el mismo *broker* público:

| Tema | Qué lleva | Retenido |
|---|---|---|
| `curso-iot/<sufijo>/monitor-01/telemetria` | las lecturas, en JSON | no |
| `…/monitor-01/estado` | `en linea` o `desconectado` | sí |
| `…/monitor-01/comando` | la nube le manda `{"regar": 30}` (segundos) | no |
| `…/monitor-01/deseado` y `…/reportado` | la sombra del capítulo 9 | sí |

La telemetría es un JSON corto con las cinco magnitudes del monitor:

```
{"humedad": 42, "temp": 23.5, "luz": 61, "bateria": 3.92, "bomba": false}
```

Al suscribirse se usa un **filtro**, que puede llevar dos **comodines** (*wildcards*): **`+`** reemplaza exactamente **un nivel**, y **`#`** reemplaza **todos los niveles restantes** y solo puede ir al final. Con la figura:

*Diagrama: **El árbol de temas y los comodines.** Del tema raíz `curso-iot` cuelga el sufijo del lector, luego el dispositivo y de él, los cinco temas del monitor. Tres filtros: uno exacto, uno con `+` que reemplaza el nombre del dispositivo (la telemetría de todos tus dispositivos) y uno con `#` que recoge los cinco temas de `monitor-01`.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/08-protocolos-de-iot.html#08-diagrama-2))

Los comodines solo valen al **suscribirse**; al publicar se escribe un tema completo. Y los temas que empiezan con `$` (como `$SYS/#`) los reserva el *broker* para sus propias estadísticas, y no los reparten los filtros que empiezan con comodín.

### Calidad de servicio (QoS)

TCP garantiza que los bytes llegan, pero no que **el mensaje** llegó si la conexión se cae a medio camino. MQTT agrega tres niveles de promesa, que se eligen por mensaje:

- **QoS 0, «a lo sumo una vez»** (*fire and forget*): un solo PUBLISH, sin confirmación. Si la red falla, se pierde. Es lo adecuado para una lectura que se repite cada pocos segundos.
- **QoS 1, «al menos una vez»**: el receptor responde con **PUBACK** (*publish acknowledgement*, confirmación de publicación); si el emisor no lo recibe, reenvía con la marca **DUP** (*duplicate*, duplicado). Puede llegar **duplicado**, y el que procesa debe tolerarlo (una lectura de humedad duplicada no hace daño; «regar 30 s» duplicado, sí; el capítulo 9 vuelve a esto).
- **QoS 2, «exactamente una vez»**: un intercambio de cuatro mensajes (PUBLISH; PUBREC, *received*, recibido; PUBREL, *release*, liberar; y PUBCOMP, *complete*, completo). Es el más lento y se reserva para lo que no tolera ni pérdida ni duplicado.

*Diagrama: **Los tres niveles de QoS.** QoS 0 manda un mensaje y no espera nada; QoS 1 agrega un PUBACK y reenvía si no llega; QoS 2 intercambia cuatro mensajes para que el receptor procese el original una sola vez.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/08-protocolos-de-iot.html#08-diagrama-3))

Hay dos **QoS en juego**: el de **quien publica** y el de **quien se suscribe**. El *broker* entrega el mensaje con el **menor** de los dos. Si el monitor publica con QoS 1 pero el panel se suscribió con QoS 0, el panel lo recibe con QoS 0, sin reintentos. El *PubSubClient* del ESP32, la biblioteca más usada con Arduino, **publica solo con QoS 0** (puede suscribirse con 0 o 1); para publicar con QoS 1 o 2 hay que usar otra biblioteca, como el cliente MQTT de **ESP-IDF** (*Espressif IoT Development Framework*, el entorno oficial de desarrollo de Espressif).

**Sesión persistente.** Al conectarse, el cliente elige si el *broker* debe **recordarlo** (*clean session* desactivada, que en MQTT 5 se llama *clean start* más un tiempo de vida de la sesión). Con sesión persistente y QoS 1 o 2, los mensajes que llegan mientras el cliente está desconectado se **guardan** y se entregan al reconectar. Con sesión limpia, el *broker* olvida todo al cortarse la conexión. Es la diferencia entre un dispositivo que duerme y no se entera, y uno que al despertar recibe lo que se perdió.

> **Laboratorio interactivo: Simulador MQTT: comodines, QoS y corte de red**
>
> Ocho mensajes llegan al *broker* en ocho instantes, con distintos temas. Escribe un filtro de suscripción, elige los QoS del publicador y del suscriptor, y corta la red del suscriptor un rato. Pruebas guiadas: (1) con el filtro inicial, ¿cuáles de los ocho temas coinciden y por qué no el segundo, el quinto ni el séptimo? (2) cambia el filtro a `curso-iot/abc123/#`, a `curso-iot/+/monitor-01/telemetria` y a `#/telemetria` (este último no es válido: ¿por qué?); (3) baja el QoS de la suscripción a 0 durante el corte y mira qué se pierde; (4) con QoS 1, sesión persistente y sin ella, y compara; (5) activa «se pierde el PUBACK del mensaje 4» con QoS 1 y con QoS 2.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/08-protocolos-de-iot.html#08-lab-1

### Mensajes retenidos

Un mensaje **retenido** (*retained*) es uno que el *broker* **guarda** como último valor de su tema y entrega de inmediato a todo suscriptor nuevo, aunque lo haya publicado hace horas. Se marca con la bandera *retain* al publicar y se borra publicando uno vacío, también retenido. Es la respuesta al problema del suscriptor nuevo: el panel que se abre hoy a las nueve no esperará a que el monitor despierte para saber el estado; el `estado` retenido le dice enseguida `en linea` o `desconectado`. Sirve para **estados**, no para lecturas que se repiten (retener cada telemetría es inútil: la siguiente reemplaza a la anterior).

### Última voluntad

¿Cómo sabe el *broker* que el monitor se quedó sin batería o sin red? El dispositivo no puede avisar, porque está muerto. Por eso, **al conectarse** le deja al *broker* un mensaje de despedida preparado: la **última voluntad** (*last will and testament*, LWT). Si la conexión termina sin el DISCONNECT normal (se cortó el enlace o el dispositivo dejó de mandar latidos), el *broker* publica ese mensaje por él. El patrón del curso: al conectarse, el monitor registra una voluntad `desconectado` (retenida) en el tema `estado` y, ya conectado, publica `en linea` (retenida) en el mismo tema. Cualquier panel que se suscriba sabrá en qué estado está, y sin tener que adivinarlo a partir del silencio.

*Diagrama: **Una conexión con última voluntad, paso a paso.** ① El monitor manda CONNECT (conectar) con la voluntad `desconectado` retenida y ② el *broker* contesta CONNACK (*connect acknowledgement*, confirmación de la conexión). ③ El monitor publica `en linea` retenido y ④ el *broker* se lo entrega al panel, que ya estaba suscrito a `estado`. ⑤⑥ Mientras no hay otro mensaje, un PINGREQ (*ping request*, petición de latido) cada 15 s y su PINGRESP (*ping response*, respuesta). Si la conexión se corta sin DISCONNECT (desconectar), el *broker* ⑦ publica la voluntad en nombre del monitor: casi al instante si el sistema cierra el socket, o tras 1,5 veces el tiempo de latido (el *keep alive*, que se explica abajo) si la conexión simplemente muere.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/08-protocolos-de-iot.html#08-diagrama-6))

La detección no es instantánea: el cliente promete un **latido** (*keep alive*, por ejemplo 15 s) y el *broker* espera una vez y media ese tiempo sin recibir nada antes de declarar muerto al cliente, unos 22 segundos con ese valor. Si el socket se corta limpiamente (un cable desenchufado y el sistema operativo avisa), la detección es casi inmediata. Esto hace que el *keep alive* sea un compromiso más entre detectar rápido y gastar pila en latidos de 2 bytes.

**Cifras del protocolo.** Con el tema de 38 bytes y los 73 bytes de JSON, un PUBLISH de QoS 0 mide 115 bytes y uno de QoS 1 mide 117; el CONNECT del monitor con su voluntad (identificador `monitor-01-abc123`, de 17 bytes, tema de voluntad de 34 y carga `desconectado`) mide 81; el CONNACK, 4; el SUBSCRIBE (suscribir) a un tema, 45, y su SUBACK (*subscribe acknowledgement*), 5; el PUBACK, 4; el PINGREQ y el PINGRESP, 2 cada uno; el DISCONNECT, 2.

**Seguridad.** El puerto 1883 manda todo en claro: tema, carga y, si las hay, usuario y contraseña. El 8883 usa TLS (el mismo protocolo de [Criptografía, capítulo 10](https://aaramirez.github.io/criptografia/10-tls-13.html)); el [capítulo 10](https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html) de este curso explica qué cifra y qué no. En un *broker* público como el de las prácticas, **todo lo que publicas lo lee cualquiera**: nada privado.

> **Un caso real.** **El estado de una flota sin preguntarle a nadie.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región monitorea los equipos de unos cientos de armarios en la calle con un sensor de puerta y de temperatura en cada uno. Cada sensor se conecta al *broker* con una voluntad `desconectado` retenida y publica `en linea` al arrancar; el tablero de operaciones solo se suscribe a `armarios/+/estado`. Al abrirlo, ve de inmediato el último estado de cada armario, y cuando uno pierde el enlace es el *broker*, no el sensor, quien avisa. El mismo patrón sirve para el monitor de plantas.

## CoAP: la web para dispositivos con poca memoria

**CoAP** (*Constrained Application Protocol*, protocolo de aplicación restringido; [RFC 7252](https://www.rfc-editor.org/rfc/rfc7252)) es el primo de HTTP para aparatos pequeños. Conserva la idea de **recurso y verbo** (GET, obtener; PUT, reemplazar; POST, crear o enviar; y DELETE, borrar, sobre una dirección como `coap://monitor-01/humedad`), pero va sobre **UDP** (*User Datagram Protocol*, protocolo de datagramas de usuario: sin conexión) con un encabezado fijo de 4 bytes, y su confiabilidad es opcional: un mensaje puede marcarse «confirmable» (el receptor responde y el emisor reintenta) o no. A diferencia de MQTT, es **cliente-servidor**: el dispositivo expone recursos y alguien los consulta, y tiene una función de **observación** (*observe*) por la que el cliente pide ser avisado cuando un recurso cambia.

|  | MQTT | CoAP |
|---|---|---|
| Modelo | publicar y suscribir, con intermediario | petición y respuesta, directa |
| Transporte | TCP (conexión permanente) | UDP (sin conexión) |
| Quién espera a quién | el dispositivo sale al *broker* | el cliente busca al dispositivo |
| Tras un **NAT** (*Network Address Translation*, traducción de direcciones de red) o cortafuegos | funciona (la conexión sale hacia afuera) | difícil (el servidor es el dispositivo) |
| Se parece a | un chat | la web (HTTP) |

En la práctica, MQTT domina cuando los datos van del dispositivo hacia la nube, porque el dispositivo siempre puede salir; CoAP es frecuente **dentro** de redes locales de dispositivos de muy poca memoria (con Thread, por ejemplo) y en la gestión de dispositivos por **LwM2M** (*Lightweight Machine-to-Machine*, máquina a máquina ligero, de la Open Mobile Alliance). El Wi-Fi de Wokwi simula MQTT, HTTP/HTTPS y WebSockets; el curso no trae práctica de CoAP.

## BLE: de corto alcance y bajo consumo

**BLE** (*Bluetooth Low Energy*, Bluetooth de baja energía) es la rama de Bluetooth pensada para mandar pocos bytes cada tanto con pila de botón. Funciona en la banda de 2,4 GHz (gigahercios, miles de millones de ciclos por segundo), con alcance de decenas de metros y consumo de microamperios en reposo. Su modelo es distinto al de MQTT: un dispositivo **publica anuncios** (*advertising*) para que otros lo encuentren; uno que quiere conversar se **conecta** y expone un perfil **GATT** (*Generic Attribute Profile*), una tabla de **características** (valores con nombre: por ejemplo «humedad» y «temperatura»), que el otro lado puede **leer**, **escribir** o pedir que le **notifique** cuando cambian.

*Diagrama: **CoAP y BLE: dos conversaciones cortas.** A la izquierda, CoAP: ① el cliente pide `/humedad` con un GET **confirmable** (CON: el emisor repite si no llega el ACK, *acknowledgement*, confirmación); ② la respuesta viaja dentro del ACK; ③ con *observe* el cliente pide que le avisen, y ④⑤ el monitor manda un mensaje cada vez que el valor cambia. A la derecha, BLE: ① el monitor emite **anuncios** que cualquiera oye; ② el teléfono pide la conexión; ③④ lee la característica «humedad» del perfil GATT; ⑤⑥ activa las notificaciones y el monitor avisa cuando cambia.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/08-protocolos-de-iot.html#08-diagrama-7))

BLE casi nunca llega solo a Internet: suele hablar con un **teléfono** o una **pasarela** que lo traduce a Wi-Fi o a celular. Es la opción natural para *wearables*, balizas, cerraduras y para **configurar** otro dispositivo (el teléfono le entrega al monitor el nombre y clave de la red Wi-Fi, y a partir de ahí el monitor habla MQTT). El ESP32 tiene BLE además de Wi-Fi.

## LoRa y LoRaWAN, NB-IoT y LTE-M: redes de área amplia

Cuando el sensor está a kilómetros (un cultivo, un medidor de agua, una cisterna), ni Wi-Fi ni BLE sirven. Las redes de **bajo consumo y área amplia** (*LPWAN*, *low-power wide-area network*) cambian velocidad por alcance y por pila de años.

**LoRa** (*Long Range*) es una técnica de modulación de radio propiedad de Semtech, en bandas libres (en América, 915 MHz, megahercios: millones de ciclos por segundo), que reparte la señal en el tiempo y la frecuencia con un **factor de dispersión** (*spreading factor*, SF) de 7 a 12: más dispersión significa más alcance (kilómetros) y menos velocidad. **LoRaWAN** es la capa de red sobre LoRa: los dispositivos hablan con **pasarelas** (*gateways*) que las reenvían a un servidor de red. Es de **pocos bytes**, unos pocos mensajes por hora y un detalle regulatorio que depende de la región. En Europa (banda EU868, de 863 a 870 MHz) las bandas libres imponen un **ciclo de trabajo** (*duty cycle*) máximo del **1 %** del tiempo en el aire. En América (banda US915, de 902 a 928 MHz) no hay ciclo de trabajo, sino un tiempo máximo de ocupación de 400 ms por canal en cada transmisión, que impide usar SF12 con 125 kHz (un mensaje así dura más de un segundo). La tabla y el laboratorio suponen EU868, donde el 1 % obliga a calcular.

Eso se calcula. El tiempo que un mensaje ocupa el aire sale de la fórmula del fabricante: con 125 kHz (kilohercios) de ancho de banda, codificación 4/5, 8 símbolos de preámbulo y CRC (*cyclic redundancy check*, verificación de redundancia cíclica), un mensaje con 7 bytes de carga (más 13 de sobrecarga de la capa MAC, *Media Access Control*, control de acceso al medio, de LoRaWAN: dirección, contador y firma de integridad) dura, en EU868:

| Factor de dispersión | Tiempo en el aire (20 B) | Velocidad | Mensajes por día al 1 % |
|---|---|---|---|
| SF7 | 56,6 ms | 5.469 bit/s | 15.271 |
| SF8 | 102,9 ms |  |  |
| SF9 | 185,3 ms |  |  |
| SF10 | 370,7 ms |  |  |
| SF11 | 741,4 ms |  |  |
| SF12 | 1.318,9 ms | 293 bit/s | 655 |

Un día tiene 86.400 s y el 1 % son **864 s**. Los 144 mensajes diarios del monitor (uno cada 10 minutos) ocupan 8,1 s con SF7 (el 0,9 % del presupuesto) y 189,9 s con SF12 (el 22 %). Con la carga máxima de 51 bytes, un solo mensaje dura 118 ms en SF7 y **2,79 s** en SF12. El segundo laboratorio lo calcula.

**NB-IoT** (*Narrowband IoT*) y **LTE-M** (*LTE for Machines*, también *LTE Cat-M1*) son dos tecnologías **celulares** de IoT, estandarizadas por el **3GPP** (*3rd Generation Partnership Project*, proyecto de asociación de tercera generación), que se montan sobre la red del operador: no necesitas pasarelas propias, sino una **SIM** (*Subscriber Identity Module*, módulo de identidad del abonado: la tarjeta del operador) y cobertura (para la parte de la red celular, ver [Cómo funciona un telco](https://aaramirez.github.io/telco/)). **NB-IoT** ofrece menor velocidad, mejor penetración en interiores y mayor ahorro de energía, y está pensada para datos esporádicos y pequeños (medidores). **LTE-M** da más velocidad, admite movilidad (cambiar de celda en marcha) y voz, y consume algo más. Ambas tienen modos de ahorro (**PSM**, *power saving mode*, y **eDRX**, *extended discontinuous reception*) que permiten dormir durante horas con la red al tanto de que el aparato existe.

## Zigbee, Thread y Matter: la casa inteligente

**Zigbee** y **Thread** son redes de **malla** (*mesh*) de bajo consumo sobre la radio **IEEE 802.15.4** (norma del *Institute of Electrical and Electronics Engineers*, instituto de ingenieros eléctricos y electrónicos, para redes personales de baja velocidad): cada nodo de la casa retransmite lo que le llega de otro, de modo que la red se extiende y se repara sola si un nodo falla. Zigbee lleva años en bombillas y sensores; **Thread** es más reciente, usa direcciones **IPv6** (*Internet Protocol version 6*, protocolo de Internet versión 6) y por eso se conecta a una red IP sin traducciones de aplicación. Ambas necesitan una **pasarela** (en Thread, un *border router*) para salir a Internet.

**Matter** no es una radio sino una **capa de aplicación común** respaldada por la Connectivity Standards Alliance, que define cómo se llaman y se controlan los dispositivos de una casa (una luz, una cerradura, un sensor) para que funcionen entre fabricantes. Matter corre sobre Wi-Fi, Ethernet o Thread. Para el monitor de plantas, que habla con su propio *broker*, no es necesario; es el camino cuando el aparato debe entenderse con el ecosistema doméstico de otros.

## Cómo elegir

No hay un protocolo «mejor»: hay una pregunta de cinco partes. ¿A qué **distancia** está del punto de salida? ¿Cuántos **datos por día**? ¿De dónde saca la **energía**? ¿Hay **cobertura** donde se instala (Wi-Fi, celular, una pasarela propia)? ¿Y quién **opera** la red? Cada respuesta descarta opciones:

*Diagrama: **Mapa de protocolos por alcance y datos por día.** Wi-Fi permite mucho caudal en rango medio pero consume; BLE y Zigbee o Thread cubren decenas de metros con pila; LoRaWAN llega a kilómetros con muy pocos datos; NB-IoT y LTE-M usan la cobertura celular, con más datos en el caso de LTE-M. Las zonas son aproximadas y dependen de la antena y del entorno.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/08-protocolos-de-iot.html#08-diagrama-5))

Un invernadero con diez monitores a 30 metros del router de la casa elige Wi-Fi y MQTT sin pensarlo. Un cultivo de varias hectáreas sin red elige LoRaWAN con una pasarela propia, y acepta mandar poco. Un medidor de agua enterrado en la ciudad, con cobertura celular y diez años de pila, elige NB-IoT. Sobre cualquiera de ellos, la aplicación puede ser MQTT, CoAP o un formato propio; lo importante es no confundir capas: **BLE, LoRa, Zigbee y NB-IoT son radios y redes**; **MQTT y CoAP son protocolos de aplicación** que viajan por ellas.

> **Laboratorio interactivo: Mapa de protocolos: alcance, consumo y datos por día**
>
> Mueve el alcance, los datos por día y la alimentación para ver qué tecnologías sirven y por qué las demás no; abajo, el presupuesto del 1 % de LoRaWAN en EU868. Pruebas guiadas: (1) un cultivo a 10 km con pila de años y 1 kB por día: ¿qué queda? (2) sube los datos a 100 kB por día y mira qué se cae; (3) marca cobertura celular y compara NB-IoT con LTE-M; (4) con el presupuesto de LoRa, busca el mayor número de mensajes de 7 bytes por día que caben en SF12, y compara con SF7; (5) sube la carga a 51 bytes y mira cuánto se acorta ese número.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/08-protocolos-de-iot.html#08-lab-2

## El monitor de plantas publica por MQTT

Con la elección hecha (Wi-Fi y MQTT), el monitor suma tres cosas a su *sketch*: conectarse al Wi-Fi, conectarse al *broker* con su voluntad, y publicar la telemetría cada cierto tiempo. En Wokwi, el Wi-Fi se llama `Wokwi-GUEST` (sin clave) y sale a Internet de verdad. El *broker* de las prácticas es `test.mosquitto.org`, de la Eclipse Foundation, abierto a cualquiera:

| Puerto | Uso |
|---|---|
| 1883 | MQTT sin cifrar y sin autenticación |
| 8883 | MQTT con TLS y sin autenticación (el certificado de la CA se descarga en la misma página) |
| 8884 | MQTT con TLS y certificado de cliente |
| 8080 y 8081 | MQTT por WebSockets (el 8081 con TLS) |

Ese *broker* **avisa en su propia página** que no se debe depender de él: puede reiniciarse, cortarse o limitar el tráfico, y no es privado.

### Práctica (en la terminal): Escucha lo que publica el monitor con `mosquitto_sub`

Necesitas las herramientas de línea de comandos de Mosquitto y un sufijo propio de seis letras (aquí, `abc123`; elige otro para no chocar con quienes comparten el *broker*). La práctica es en dos terminales: una que escucha y otra que publica a mano, antes de poner el monitor.

1. Instala las herramientas:

```
# Windows
winget install EclipseFoundation.Mosquitto

# macOS
brew install mosquitto

# Linux
sudo apt install mosquitto-clients
```

2. En Windows las herramientas no quedan en el `PATH`: abre una terminal nueva y usa la ruta completa, `& "C:\Program Files\mosquitto\mosquitto_sub.exe"`. En los comandos siguientes, `mosquitto_sub` y `mosquitto_pub` representan esa ruta en Windows.
3. En la primera terminal, suscríbete a todo lo tuyo, mostrando la hora, el tema, si es retenido y la carga:

```
# Windows
& "C:\Program Files\mosquitto\mosquitto_sub.exe" -h test.mosquitto.org -t "curso-iot/abc123/#" -F "%I %t retenido=%r %p"

# macOS y Linux
mosquitto_sub -h test.mosquitto.org -t "curso-iot/abc123/#" -F "%I %t retenido=%r %p"
```

4. En la segunda, publica una lectura de prueba y un estado retenido (`-r`):

```
# Windows
& "C:\Program Files\mosquitto\mosquitto_pub.exe" -h test.mosquitto.org -t "curso-iot/abc123/monitor-01/telemetria" -m "{`"humedad`": 42, `"temp`": 23.5, `"luz`": 61, `"bateria`": 3.92, `"bomba`": false}"
& "C:\Program Files\mosquitto\mosquitto_pub.exe" -h test.mosquitto.org -t "curso-iot/abc123/monitor-01/estado" -m "en linea" -r

# macOS y Linux
mosquitto_pub -h test.mosquitto.org -t "curso-iot/abc123/monitor-01/telemetria" -m '{"humedad": 42, "temp": 23.5, "luz": 61, "bateria": 3.92, "bomba": false}'
mosquitto_pub -h test.mosquitto.org -t "curso-iot/abc123/monitor-01/estado" -m "en linea" -r
```

En PowerShell, el acento grave (`` ` ``) protege cada comilla doble del JSON: con comillas simples, Windows PowerShell 5.1 se las come y el *broker* recibiría `{humedad: 42, …}`, que no es un JSON válido. Se comprobó pasando el argumento a un programa que lo imprime.

5. Abre una **tercera** terminal y suscríbete otra vez al mismo filtro (paso 3). Mira qué recibe de inmediato, sin que nadie publique nada.
6. En la segunda terminal, prueba un tema que **no** coincide con el filtro (cambia `abc123` por `zzzzzz`) y mira que la primera no lo ve.
7. Borra el estado retenido publicando un mensaje vacío retenido (`-n -r`) y suscríbete de nuevo.
8. Si `test.mosquitto.org` no responde (es un servicio público y a veces cae), cambia `-h test.mosquitto.org` por `-h broker.hivemq.com`, que habla el mismo protocolo en el mismo puerto.

**Qué observar:** la primera terminal debe mostrar la telemetría y el estado con la hora; el estado marcado `retenido=1` y la telemetría `retenido=0`. La tercera terminal recibe **solo el estado**, y de inmediato: es el mensaje retenido (la telemetría no se guardó, así que el suscriptor nuevo no la ve hasta que llegue otra). El filtro con otro sufijo no muestra nada. Mide con las horas del `-F` la latencia entre publicar y recibir: lo normal son decenas de milisegundos a pocos cientos hacia un *broker* en otro continente, y es el costo de pasar por el intermediario.

### Práctica (en el navegador): El monitor de Wokwi publica su telemetría y su estado con última voluntad

Parte del proyecto del [capítulo 7](https://aaramirez.github.io/sistemas-embebidos/07-buses-de-la-placa.html) (ESP32 con el sensor de temperatura y presión BMP180), que todavía no trae la humedad ni la luz del montaje del curso. Mantén abierta la terminal de la práctica anterior, suscrita a `curso-iot/abc123/#`.

1. En `diagram.json`, agrega estas piezas dentro de `"parts"` y estas conexiones dentro de `"connections"`. El potenciómetro `humedad` hace de sensor de humedad del suelo (GPIO 34) y el módulo `luz`, de fotorresistencia (GPIO 35):

```
{ "type": "wokwi-potentiometer", "id": "humedad", "top": -120, "left": -160, "attrs": {} },
{ "type": "wokwi-photoresistor-sensor", "id": "luz", "top": -40, "left": -260, "attrs": {} }

[ "humedad:VCC", "esp:3V3", "red", [] ],
[ "humedad:GND", "esp:GND.1", "black", [] ],
[ "humedad:SIG", "esp:34", "orange", [] ],
[ "luz:VCC", "esp:3V3", "red", [] ],
[ "luz:GND", "esp:GND.1", "black", [] ],
[ "luz:AO", "esp:35", "yellow", [] ]
```

2. En `libraries.txt` agrega `PubSubClient` además de las del capítulo 7.
3. Pega este *sketch* en `sketch.ino`. Cambia `abc123` por tu sufijo:

```
#include <Wire.h>
#include <WiFi.h>
#include <PubSubClient.h>
#include <Adafruit_BMP085.h>

const char* SUFIJO  = "abc123";                 // el tuyo, de seis letras
const char* BROKER  = "test.mosquitto.org";

Adafruit_BMP085 bmp;
WiFiClient red;
PubSubClient mqtt(red);
char tTelemetria[64], tEstado[64];

float humedadPct() {                            // calibración del capítulo 4: 3200 = 0 %, 1400 = 100 %
  float h = (3200 - analogRead(34)) / 1800.0 * 100.0;
  return constrain(h, 0, 100);
}

void conectar() {
  while (!mqtt.connected()) {
    String id = String("monitor-01-") + SUFIJO;   // único en el broker público
    // identificador, usuario, clave, tema de la voluntad, QoS, retenida, mensaje de la voluntad
    if (mqtt.connect(id.c_str(), NULL, NULL, tEstado, 0, true, "desconectado")) {
      mqtt.publish(tEstado, "en linea", true);  // retenido
    } else {
      Serial.printf("MQTT falló (estado %d); reintento en 3 s\n", mqtt.state());
      delay(3000);
    }
  }
}

void setup() {
  Serial.begin(115200);
  Wire.begin(21, 22);
  bmp.begin();
  snprintf(tTelemetria, sizeof tTelemetria, "curso-iot/%s/monitor-01/telemetria", SUFIJO);
  snprintf(tEstado,     sizeof tEstado,     "curso-iot/%s/monitor-01/estado",     SUFIJO);
  WiFi.begin("Wokwi-GUEST", "", 6);             // la red de prueba de Wokwi
  while (WiFi.status() != WL_CONNECTED) delay(250);
  Serial.println("Wi-Fi conectado");
  mqtt.setServer(BROKER, 1883);
}

void loop() {
  conectar();
  mqtt.loop();
  char json[128];
  snprintf(json, sizeof json,
           "{\"humedad\": %.0f, \"temp\": %.1f, \"luz\": %d, \"bateria\": 3.92, \"bomba\": false}",
           humedadPct(), bmp.readTemperature(), analogRead(35) * 100 / 4095);
  bool ok = mqtt.publish(tTelemetria, json);
  Serial.printf("%s %s\n", ok ? "publicado:" : "falló:", json);
  delay(5000);
}
```

El identificador de cliente (`monitor-01-` más tu sufijo) debe ser único en el *broker*: si otro cliente se conecta con el mismo, el *broker* cierra la conexión del primero, y en un *broker* público otro lector podría usar `monitor-01` a secas.

4. Simula y mira la consola: debe decir `Wi-Fi conectado` y un `publicado:` cada 5 s. En tu terminal con `mosquitto_sub` deben llegar el estado `en linea` y las lecturas.
5. Mueve el potenciómetro de la humedad y la temperatura del BMP180 durante la simulación y mira cómo cambian los valores.
6. Detén la simulación: el *sketch* no se despide (no manda DISCONNECT) y Wokwi cierra el socket. Mira el tema `estado`.

**Qué observar:** al arrancar, tu terminal recibe `en linea` marcado como retenido, y cada 5 segundos la telemetría con el JSON exacto del capítulo. Al detener la simulación, Wokwi cierra el socket y el *broker* ve que la conexión terminó sin DISCONNECT: publica **`desconectado`** casi al instante. Es la última voluntad, entregada en nombre de un dispositivo que ya no está. Si alguna vez ves una espera de unos 22 s, es el *keep alive* (15 s por omisión en PubSubClient, y el *broker* espera una vez y media): ocurre cuando la conexión muere sin cerrarse, como al perder la red. Un suscriptor que llegue ahora recibe `desconectado` retenido, sin haber visto nunca al monitor. Si el *broker* no responde, el `mqtt.state()` de la consola dirá por qué (el `-2` significa que no se pudo abrir la conexión de red con el *broker*).

> **En la práctica.** **Dónde vive esto hoy.** Los grandes servicios de IoT en la nube (**AWS**, *Amazon Web Services*, IoT Core, Azure IoT Hub, Google y los operadores) ofrecen un *broker* MQTT gestionado, normalmente con TLS y certificado por dispositivo; mosquitto, EMQX y HiveMQ son los *brokers* libres o comerciales que se instalan en un servidor propio. En el ESP32, ESP-IDF trae un cliente MQTT con QoS 0, 1 y 2 y soporte de TLS. Para el tráfico de eventos entre sistemas de la empresa, una idea parecida pero de otra escala es el *streaming* (ver [Ingeniería de datos, capítulo 8](https://aaramirez.github.io/ingenieria-de-datos/08-streaming.html)).

## La idea clave

**Publicar y suscribir desacopla al dispositivo de quien usa sus datos: el *broker* hace de intermediario.** El monitor dice lo que sabe una vez y en un tema; cada interesado se suscribe con un filtro, con `+` y `#`. El QoS efectivo es el menor entre el del publicador y el de la suscripción; la sesión persistente guarda lo que llega mientras el cliente duerme; el mensaje retenido le da su último estado al suscriptor nuevo; y la última voluntad avisa de la muerte de quien no puede avisar. Para elegir radio hay cinco preguntas (alcance, datos, energía, cobertura, quién opera la red) y casi siempre las respuestas son MQTT sobre Wi-Fi en casa, LoRaWAN en el campo y NB-IoT o LTE-M en la ciudad. El [capítulo 9](https://aaramirez.github.io/sistemas-embebidos/09-de-la-placa-a-la-nube.html) usa estos mensajes para construir la sombra del dispositivo, un panel y los comandos a un aparato que duerme.

## Pruébate

### Pruébate

- **¿Qué mensajes recibe un suscriptor con el filtro `curso-iot/abc123/+/telemetria` entre estos: `curso-iot/abc123/monitor-01/telemetria`, `curso-iot/abc123/monitor-01/estado`, `curso-iot/abc123/telemetria`, `curso-iot/otro/monitor-01/telemetria`?**
  Respuesta: Solo el primero. El segundo termina en `estado`; el tercero tiene un nivel menos (el `+` exige exactamente uno); el cuarto tiene otro sufijo.
- **El monitor publica con QoS 2 y el panel se suscribe con QoS 0. ¿Con qué QoS recibe el panel y qué puede pasarle durante un corte de red?**
  Respuesta: Con QoS 0, el menor de los dos. Si la red del panel se corta mientras llega el mensaje, se pierde, y el *broker* no lo guarda ni lo reintenta.
- **¿Por qué un mensaje con QoS 1 puede llegar dos veces?**
  Respuesta: Porque el emisor reenvía (con la marca DUP) si no recibe el PUBACK a tiempo, y a veces el PUBACK se perdió aunque el mensaje original sí llegó. El receptor debe tolerar duplicados, por ejemplo con comandos idempotentes.
- **Un panel se abre a las 9:00 y el monitor publicó su `estado` a las 7:00. ¿Cómo sabe el panel el estado sin esperar?**
  Respuesta: Si el `estado` se publicó con la bandera *retain*, el *broker* lo guardó y se lo entrega apenas el panel se suscribe. Sin *retain*, tendría que esperar la siguiente publicación.
- **Con un *keep alive* de 30 segundos, ¿en cuánto tiempo, como máximo, publica el *broker* la última voluntad de un monitor al que se le fue la corriente?**
  Respuesta: El *broker* espera una vez y media el *keep alive*: 45 s, y el cliente promete mandar un mensaje (o un PINGREQ) al menos cada 30 s.
- **Un sensor de LoRa con SF12 manda 7 bytes de carga cada 5 minutos. ¿Cumple el 1 % de ciclo de trabajo de EU868?**
  Respuesta: Sí. Cada mensaje ocupa 1,319 s (la tabla); en un día son 288 mensajes, 379,9 s, que es el 44 % de los 864 s permitidos (el 0,44 % del día). Cumple, pero con poco margen para reintentos o mensajes adicionales.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. MQTT 5 agregó propiedades nuevas, como el tiempo de vida de un mensaje y las razones de error. ¿Qué problemas de MQTT 3.1.1 resuelven y qué biblioteca de ESP32 las soporta?
   Pista: busca «MQTT 5 message expiry interval session expiry».
2. ¿Qué es un *broker* en clúster y cómo reparte miles de conexiones entre varios servidores sin perder las suscripciones?
   Pista: busca «EMQX cluster shared subscription».
3. ¿Qué diferencia hay entre las clases A, B y C de LoRaWAN, y cuál elegirías para un dispositivo que recibe comandos?
   Pista: busca «LoRaWAN class A B C».
4. ¿Cómo se autentica un dispositivo ante un *broker* con certificados de cliente (el puerto 8884) y qué ventaja tiene sobre usuario y clave?
   Pista: busca «MQTT mutual TLS client certificate».
5. ¿Qué es un puente de MQTT (*bridge*) y para qué lo usarías entre un *broker* local y uno en la nube?
   Pista: busca «mosquitto bridge configuration».

## Para saber más

### Para saber más

- [mqtt.org](https://mqtt.org/) · el estándar y su historia, en inglés
- [Especificación de MQTT 3.1.1 (OASIS)](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html) · el documento oficial: formato de los paquetes, QoS, retenidos, última voluntad, en inglés
- [test.mosquitto.org](https://test.mosquitto.org/) · el broker de las prácticas: puertos, certificados y advertencias, en inglés
- [Manual de las herramientas de línea de comandos de Mosquitto](https://mosquitto.org/man/mosquitto_sub-1.html) · todas las opciones y el formato -F, en inglés
- [HiveMQ, «MQTT Essentials»](https://www.hivemq.com/mqtt/) · una serie ilustrada de MQTT, en inglés
- [RFC 7252, CoAP](https://datatracker.ietf.org/doc/html/rfc7252) · la especificación del protocolo, en inglés
- [The Things Network, factores de dispersión y ciclo de trabajo](https://www.thethingsnetwork.org/docs/lorawan/duty-cycle/) · el 1 % explicado con ejemplos, en inglés
- [PubSubClient](https://github.com/knolleary/pubsubclient) · la biblioteca MQTT de Arduino, sus límites y su API, en inglés
- [Guía del Wi-Fi de Wokwi](https://docs.wokwi.com/guides/esp32-wifi) · la red Wokwi-GUEST y lo que se puede simular, en inglés
