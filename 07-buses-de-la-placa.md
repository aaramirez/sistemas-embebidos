---
titulo: "UART, I2C, SPI y CAN"
curso: "Sistemas embebidos e IoT"
posicion: "Capítulo 07 de 11"
url: https://aaramirez.github.io/sistemas-embebidos/07-buses-de-la-placa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# UART, I2C, SPI y CAN

*El monitor de plantas ya mide, duerme y cumple sus plazos, pero todavía habla solo consigo mismo. Este capítulo le agrega tres chips (un sensor de temperatura y presión, una pantalla y una tarjeta de memoria) y, con ellos, la pregunta de fondo: ¿cómo se conversan dos circuitos integrados con unos pocos cables? Parte de la diferencia entre serie y paralelo, síncrono y asíncrono; recorre la trama de la UART, las direcciones y los ACK de I2C, el intercambio de bytes de SPI y el arbitraje de CAN con sus cifras; enseña a leer una hoja de datos y un diagrama de tiempos, y termina conectando el BMP180 y la pantalla OLED por I2C y la microSD por SPI en Wokwi, con un analizador lógico para ver cada bit.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-embebidos/07-buses-de-la-placa.html.

El material de Computación está en proceso de curado: puede tener errores.

El hilo del curso: hasta el [capítulo 6](https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html) el monitor de plantas tenía un solo chip que importara, el ESP32, y todo lo que medía entraba por un pin analógico. Ahora se le suman tres pastillas: un sensor de **temperatura y presión**, el **BMP180** (de Bosch Sensortec), una **pantalla OLED** (*Organic Light-Emitting Diode*, diodo orgánico emisor de luz) con su controlador **SSD1306** (el chip que enciende sus puntos) y una **tarjeta microSD** (*Secure Digital* en formato micro, memoria de tarjeta) donde guardará un registro de lecturas. Ninguna cabe en un pin: cada una habla un protocolo, y los tres protocolos (más uno de automóviles, el **CAN**, *Controller Area Network*, red de área de controladores) son lo que un programador de sistemas embebidos usa todos los días.

## Serie y paralelo, síncrono y asíncrono

> **Imagínalo así.** Mandar un byte a otro chip es como mandar a ocho personas a otro edificio. **En paralelo**, salen ocho a la vez por ocho puertas: llegan juntas, pero necesitas ocho puertas y que todas se abran en el mismo instante. **En serie**, salen una detrás de otra por una sola puerta: se tarda más en pasar, pero solo hace falta una. Y hay dos formas de coordinar la fila: con un **director que marca el paso** (todos avanzan a su golpe de palmas, un reloj compartido) o con un **acuerdo previo de ritmo** («caminamos a un paso cada 8,68 µs») sin director.

Un bus **paralelo** (*parallel bus*) usa una línea por bit más una de reloj o de control: un byte por pulso, pero de 8 a 16 cables, y los bits deben llegar a la vez. A velocidades altas, que un cable sea un poco más largo que otro (el desfase, *skew*) basta para que un bit llegue tarde. Por eso casi todo lo que era paralelo pasó a **serie** (*serial*): un bit tras otro por pocos cables, y a más velocidad por cable.

La segunda decisión es cómo sabe el receptor **cuándo leer** cada bit:

- **Asíncrono** (*asynchronous*): no hay línea de reloj. Emisor y receptor acuerdan de antemano la velocidad y el receptor se sincroniza con cada byte por una marca de inicio. Dos cables bastan. Es la **UART** (*Universal Asynchronous Receiver-Transmitter*, receptor-transmisor asíncrono universal).
- **Síncrono** (*synchronous*): una línea de reloj dice cuándo está válido cada bit. Con reloj se puede ir más rápido y no hace falta que los relojes de los chips coincidan. Es **I2C** (*Inter-Integrated Circuit*, circuito inter-integrado) y **SPI** (*Serial Peripheral Interface*, interfaz serie de periféricos).

El ESP32 trae varios controladores de cada tipo en el chip: tres UART, dos I2C, cuatro SPI (dos reservados para la *flash* y la caché) y uno de CAN, que Espressif llama **TWAI** (*Two-Wire Automotive Interface*). Casi cualquier señal de esos controladores puede salir por casi cualquier pin gracias a la matriz de GPIO (*GPIO matrix*), pero cada uno tiene pines «por omisión», que son los que usa el montaje del curso:

*Diagrama: **Los buses del monitor de plantas.** A la izquierda, el bus I2C (SDA, *Serial Data*, datos, en el GPIO 21; SCL, *Serial Clock*, reloj, en el 22) con dos dispositivos colgados, cada uno con su dirección; arriba, las resistencias de elevación (*pull-up*, Rp) que suben cada línea a 3,3 V. A la derecha, el bus SPI de cuatro hilos con la microSD. Abajo, la consola serie (UART) y el analizador lógico, que se conecta en paralelo a los mismos pines para mirar sin tocar. El analizador del curso usa los canales D0 a D7 con la correspondencia que muestra el recuadro; la línea de datos del periférico, MISO (GPIO 19), no cabe entre los ocho.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/07-buses-de-la-placa.html#07-diagrama-1))

(En I2C y SPI el curso dice **controlador** y **objetivo** o **periférico**, como las especificaciones recientes; las hojas viejas dicen *master* y *slave*.)

## UART: bits de inicio y parada, velocidad en baudios y la consola serie

La **UART** es el protocolo más viejo y más simple: dos cables entre dos extremos, **TX** (transmitir) de uno a **RX** (recibir) del otro, y masa en común. Es la «consola serie» del monitor: lo que imprime `Serial.println` sale por ahí. En la placa de desarrollo, la UART0 (TX0 en el GPIO 1, RX0 en el 3) va a un puente USB-serie, el mismo canal por el que se carga el *firmware*.

Sin reloj, ¿cómo sabe el receptor dónde empieza un byte? Con un acuerdo y una marca. En **reposo** la línea está en 1. Para enviar, el emisor baja la línea a 0 durante un **bit de inicio** (*start bit*); ese flanco de bajada arranca el reloj interno del receptor. Siguen los **bits de datos** (8 en el formato habitual, con el menos significativo primero) y un **bit de parada** (*stop bit*) en 1 que devuelve la línea al reposo y deja un margen antes del siguiente byte. El formato se escribe «8N1»: 8 bits de datos, sin paridad (*None*), 1 bit de parada.

La **velocidad** se mide en **baudios** (*baud*, símbolos por segundo); aquí cada símbolo es un bit, así que 115200 baudios son 115.200 bits por segundo y cada bit dura $1/115200 = 8{,}68\ \mu s$. Una trama completa tiene 10 bits: de ahí que la letra «A» ($0x41 = 0100\,0001_2$) tarde $10 \times 8{,}68 = 86{,}81\ \mu s$ y que el máximo sea $115200/10 = 11.520$ bytes por segundo: 8 de cada 10 bits son dato.

*Diagrama: **La trama UART de la «A».** La línea reposa en 1, baja a 0 (inicio), manda los ocho bits de 0x41 empezando por el menos significativo (1, 0, 0, 0, 0, 0, 1, 0) y vuelve a 1 (parada). Los triángulos marcan dónde muestrea el receptor: a la mitad de cada bit. El conjunto dura 86,81 µs a 115200 baudios.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/07-buses-de-la-placa.html#07-diagrama-2))

El receptor muestrea cada bit **a la mitad**, para quedar lejos de los flancos. Como solo se sincroniza una vez por byte, lo que tolera es cuánto se desfasan los relojes en 10 bits. El último bit útil, el de parada, se muestrea 9,5 bits después del flanco de inicio; si el desfase acumulado llega a medio bit, lee mal. El error relativo máximo entre los dos relojes es entonces $0{,}5/9{,}5 = 5{,}26\,\%$ en teoría, y en la práctica se diseña con bastante menos, porque a ese error se le suman el ruido y la resolución del muestreo. Por eso dos placas con cristales de 20 ppm (partes por millón: 20 µs de error por segundo) hablan sin problema y un reloj interno RC con un error de 3 % ya es peligroso.

## I2C: dos hilos, direcciones, ACK y el bus compartido

> **Imagínalo así.** Una calle de un solo carril con dos hilos: uno de datos y otro de reloj. Todos los dispositivos conectados a esos dos cables comparten la calle, como vecinos en un pasillo. Antes de hablar, el controlador dice en voz alta el nombre de con quién quiere hablar («¡0x77!»); todos oyen, solo el dueño de ese nombre contesta «presente», y los demás callan hasta la próxima.

El **I2C** (se escribe «I²C» y se dice «i-dos-ce»; lo diseñó Philips en 1982) usa solo **dos líneas** para un número de dispositivos limitado por las direcciones y la capacitancia del cable. Las dos líneas son de **colector abierto** (*open-drain*): los chips solo pueden **bajarlas** a cero; para subirlas hay una **resistencia de *pull-up*** (Rp) a 3,3 V. Eso permite que varios chips compartan la línea sin cortocircuitarse y es la clave de que el dispositivo pueda contestar: **el ACK** (*acknowledge*, confirmación) **de la dirección y de las escrituras lo da el objetivo bajando SDA**; al leer, el que confirma cada byte es el controlador.

Una **transacción** (un intercambio completo por SDA y SCL) tiene este orden:

1. **Inicio** (*START*, S): SDA baja mientras SCL está alta. Es la única vez que SDA cambia con SCL en alto (junto con la parada), por eso se reconoce.
2. **Dirección de 7 bits** más un bit de **lectura o escritura** (R/W: 0 para escribir, 1 para leer). El BMP180 tiene la dirección 0x77; escribirle es mandar 0xEE ($0x77 \ll 1$, bit 0 en 0) y leerlo, 0xEF.
3. **ACK**: en el noveno pulso, el dueño de la dirección baja SDA. Si nadie contesta, SDA queda en alto (**NACK**, *not acknowledge*).
4. Los **bytes de datos**, de 8 bits (el más significativo primero), cada uno seguido de su ACK. Cuando el controlador lee, es el objetivo quien pone los bits y el controlador quien confirma; con el último byte envía un NACK para decir «basta».
5. **Parada** (*STOP*, P): SDA sube mientras SCL está en alto. O un **inicio repetido** (Sr) para encadenar una escritura y una lectura sin soltar el bus: así se lee un registro.

*Diagrama: **Una transacción I2C.** Arriba, la escritura del registro 0xD0 en el BMP180: inicio, dirección 0x77 con R/W = 0, ACK, el byte 0xD0, ACK y parada; los flancos de SDA caen cuando SCL está en bajo, salvo el inicio y la parada. Abajo, la lectura completa del registro de identidad: se escribe el número de registro, un inicio repetido cambia a lectura (0xEF) y el chip contesta 0x55. En naranja, lo que maneja el objetivo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/07-buses-de-la-placa.html#07-diagrama-3))

Cada byte cuesta 9 pulsos de reloj. Leer la identidad del BMP180 son cuatro bytes ($0xEE$, $0xD0$, $0xEF$, el dato): 36 pulsos, que a 100 kHz toman 360 µs y a 400 kHz, 90 µs, sin contar el inicio y la parada. La especificación define el **modo estándar** (*Standard-mode*, 100 kHz), el **rápido** (*Fast-mode*, 400 kHz), el **rápido plus** (*Fast-mode Plus*, 1 MHz) y el de alta velocidad (3,4 MHz). El ESP32 maneja los dos primeros, y `Wire` empieza a 100 kHz. Para refrescar los 1.024 bytes del búfer de la OLED hacen falta al menos $1024 \times 9 = 9.216$ pulsos: 92 ms a 100 kHz (unos 10 cuadros por segundo) y 23 ms a 400 kHz.

**¿Qué valor tiene la resistencia de *pull-up*?** Hay un compromiso que se puede calcular. La línea sube de 0 a 3,3 V cargando la capacitancia del bus (cable, pistas y entradas de los chips, $C_b$) a través de $R_p$, como un condensador que se llena. La especificación mide el **tiempo de subida** entre el 30 % y el 70 % de $V_{DD}$, que es $t_r = 0{,}8473\,R_p C_b$. Debe ser menor que 1.000 ns en modo estándar y 300 ns en el rápido. Despejando:

$$
R_{p,\max} = \frac{t_r}{0{,}8473\,C_b}
$$

Con $C_b = 100$ pF y modo estándar, $R_{p,\max} = 1000\ \text{ns}/(0{,}8473 \times 100\ \text{pF}) = 11{,}8\ \text{k}\Omega$. En el otro extremo, cuando un chip baja la línea tiene que poder absorber la corriente de la resistencia con un nivel bajo menor que 0,4 V y una corriente máxima de 3 mA: $R_{p,\min} = (3{,}3 - 0{,}4)\ \text{V}/3\ \text{mA} = 967\ \Omega$. Los 4,7 kΩ típicos de los módulos caen en medio: $t_r = 0{,}8473 \times 4700 \times 100\ \text{pF} = 398$ ns, bien dentro del modo estándar.

Tres cosas de I2C que conviene conocer. Las direcciones de 7 bits dejan 112 utilizables (las 16 de los extremos están reservadas), y la dirección de muchos chips es **fija**: dos BMP180 en el mismo bus chocarían, y la solución es un **multiplexor de I2C** o un segundo bus (el ESP32 tiene dos controladores). Y un objetivo lento puede mantener SCL en bajo para pedir más tiempo, el **estiramiento del reloj** (*clock stretching*). Y si un reinicio del controlador corta una transferencia a medias, el objetivo puede quedarse sujetando SDA en bajo: el **bus se traba** y nadie logra generar un inicio. Se recupera con hasta nueve pulsos de SCL, para que el objetivo termine su byte y suelte SDA, y una condición de parada.

## SPI: cuatro hilos, velocidad y selección de periférico

> **Imagínalo así.** SPI es una **tarjeta de baile** de dos personas, controlador y periférico, con un tambor que marca el paso. Cada vez que el tambor suena, cada uno dice un bit en voz alta **al mismo tiempo que** escucha el bit del otro. A una persona concreta del salón no la llamas por su nombre (como en I2C): le tocas el hombro con un cable propio, la línea **CS**.

El **SPI** (lo introdujo Motorola a mediados de los años ochenta y nunca tuvo un estándar formal) usa **cuatro líneas**:

- **SCK**: el reloj, que genera siempre el controlador.
- **MOSI** (*Master Out, Slave In*; hoy también COPI, *Controller Out, Peripheral In*): datos del controlador al periférico.
- **MISO** (*Master In, Slave Out*; también CIPO): datos del periférico al controlador.
- **CS** (*Chip Select*, selección de chip; también SS): el controlador la baja para dirigirse a **un** periférico. Cada periférico necesita su propia línea CS, así que con $N$ periféricos son $3 + N$ pines.

Lo que lo hace elegante es la ruta de los bits. Cada lado tiene un **registro de desplazamiento** (*shift register*) de 8 bits y los dos están unidos en anillo por MOSI y MISO: en cada pulso de SCK, cada registro saca un bit y mete el que le llega. Después de 8 pulsos los dos bytes **se han intercambiado**: SPI siempre transmite y recibe a la vez, aunque a veces uno de los dos bytes no importe (para leer, el controlador manda 0xFF «de relleno»).

*Diagrama: **El bus SPI.** A la izquierda, los dos registros de desplazamiento, el del controlador y el del periférico, con las cuatro líneas. A la derecha, un intercambio en el modo 0: CS baja, ocho pulsos de SCK, y en cada flanco de subida sale un bit por MOSI (0xA5) y entra otro por MISO (0x3C). Los puntos de lectura son los flancos de subida; los bits cambian en los de bajada.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/07-buses-de-la-placa.html#07-diagrama-4))

El único acuerdo previo es el **modo**, que combina dos bits: la **polaridad del reloj** (CPOL, *clock polarity*: 0 si SCK reposa en bajo, 1 si reposa en alto) y la **fase** (CPHA, *clock phase*: en qué flanco se lee el bit, el primero o el segundo de cada pulso). Los cuatro modos van de 0 a 3 y la hoja de datos de cada periférico dice cuál usa; la microSD usa el modo 0.

**Velocidad.** Sin dirección ni ACK, SPI es rápido: con una frecuencia de reloj de 4 MHz, un bloque de 512 bytes (la unidad de una tarjeta SD) cuesta $512 \times 8/4\ \text{MHz} = 1{,}02$ ms de pulsos, y a 20 MHz, 0,2 ms. La biblioteca `SD` del ESP32 arranca a 4 MHz; la tarjeta soporta hasta 25 MHz en su modo por omisión. Pero SPI no tiene ACK: si el periférico no está conectado, el controlador lee 0xFF (la línea MISO queda en alto) y no se entera. La inicialización de la SD manda al menos 74 pulsos con CS en alto antes del primer comando y empieza con un reloj lento (de 100 a 400 kHz) antes de subir a la velocidad de trabajo.

> **Laboratorio interactivo: Analizador lógico: envía un byte por UART, I2C y SPI y mira cada bit de la trama**
>
> Elige el protocolo, el byte (por omisión la «A», 0x41) y los parámetros. El lienzo reproduce lo que mostraría un analizador lógico conectado a los pines del monitor, con una banda superior que decodifica cada tramo. Pruebas guiadas: (1) en UART, cambia a 9.600 baudios y mide cuánto tarda el byte; mueve el cursor y comprueba que D0 es el primer bit tras el inicio. (2) En I2C, pon 0x55 y la dirección 0x77: cuenta los pulsos de SCL; pasa a 400 kHz; elige 0x50 y mira el NACK (así funciona un escáner I2C). (3) En SPI, cambia del modo 0 al 3 y mira cómo se mueven los flancos de lectura (los puntos); sube el reloj a 20 MHz y compara el tiempo con el de I2C. (4) En los tres, manda 0x00 y 0xFF: ¿qué señal se queda quieta?
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/07-buses-de-la-placa.html#07-lab-1

## CAN: arbitraje sin colisiones en el automóvil y la industria

Un automóvil moderno tiene decenas de módulos (motor, frenos, tablero, puertas) que necesitan hablar entre sí. Cablear cada par con su propio hilo es imposible: de ahí que Bosch desarrollara a mediados de los ochenta el **CAN**, presentado en 1986. Hoy está en autos, tractores, ascensores y automatización industrial.

CAN es un bus de **dos hilos** (un par trenzado, **CAN_H** y **CAN_L**, con una resistencia de terminación de 120 Ω en cada extremo) al que se conectan decenas de nodos. Tiene dos ideas notables:

1. **Mensajes, no nodos.** Una trama no lleva «dirección de destino»: lleva un **identificador** (*identifier*) de 11 bits que dice **qué** contiene («temperatura del motor»), y cada nodo decide por filtro si le interesa. Agregar un nodo no obliga a cambiar los demás.
2. **Arbitraje sin colisiones.** El bus tiene dos estados: **dominante** (0), un nodo lo fuerza con una diferencia de unos 2 V entre CAN_H y CAN_L, y **recesivo** (1), cuando nadie lo fuerza. Es una **Y cableada** (*wired-AND*): si **un solo** nodo pone un 0, el bus vale 0, sin importar cuántos pongan 1. Cuando dos nodos empiezan a transmitir a la vez, cada uno envía su identificador bit a bit **y lee el bus mientras tanto**. Si un nodo envía un 1 y lee un 0, sabe que otro con un identificador más bajo está transmitiendo: **se retira** y vuelve a intentar cuando el bus quede libre. Gana el **identificador numéricamente menor**, y lo notable es que su trama sigue sin perder un bit: no hubo colisión que destruir, solo una prioridad resuelta en el cable.

*Diagrama: **El arbitraje de CAN.** Tres nodos, A (0x123), B (0x12B) y C (0x1F0), empiezan a transmitir a la vez. El bus es la Y lógica de todos. C pone un 1 en el bit ID7 y lee un 0: pierde. B pone un 1 en ID3 y lee un 0: pierde. A llega al final y su trama sigue intacta. Debajo, los campos de una trama de datos estándar.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/07-buses-de-la-placa.html#07-diagrama-5))

La trama de datos estándar (*CAN 2.0A*) tiene: el bit de inicio (SOF, *start of frame*, 1 bit dominante), el identificador de 11 bits, el bit **RTR** (*remote transmission request*, solicitud de transmisión remota), dos bits de control (IDE, *identifier extension*, y r0, reservado), el **DLC** (*data length code*, 4 bits: cuántos bytes siguen, de 0 a 8), los datos, un **CRC** (*cyclic redundancy check*, verificación de redundancia cíclica) de 15 bits seguido de un delimitador, el **ACK** (dos bits: la casilla donde el receptor que recibió bien baja el bus, y su delimitador) y 7 bits recesivos de fin (EOF, *end of frame*); entre tramas van 3 bits más de espacio. Son $44 + 8n$ bits para $n$ bytes de dato, sin contar esos 3 de espacio ni el relleno: con 8 bytes, 108 bits, que a 500 kbit/s (un bit dura 2 µs) son 216 µs.

**El relleno de bits** (*bit stuffing*). CAN no manda un reloj y los nodos se resincronizan con los flancos de la señal. Para que haya flancos incluso con datos como 0x00, el emisor **inserta un bit de valor contrario tras cinco bits iguales seguidos** (desde el inicio hasta el CRC), y el receptor lo quita. Eso hace la trama de longitud variable: en el peor caso, una trama de 8 bytes llega a 135 bits con el espacio entre tramas incluido. El laboratorio dibuja los bits de relleno en naranja.

Otras propiedades: cada nodo cuenta sus errores y se desconecta solo si falla demasiado, y la velocidad máxima clásica es de **1 Mbit/s** con unos 40 m de cable (a menor velocidad, mayor largo: 125 kbit/s sirven para cientos de metros), porque el bit debe tener tiempo de viajar al nodo más lejano y volver antes de que se lea. **CAN FD** (*Flexible Data-rate*, Bosch, 2012) sube a 64 bytes por trama y cambia a velocidad mayor durante los datos. El ESP32 incluye un controlador **TWAI** compatible con CAN 2.0 (no con FD), pero necesita un **transceptor** externo (*transceiver*) que convierta sus pines de 3,3 V en los niveles diferenciales del bus: no se puede conectar CAN a un par trenzado directamente a un pin.

> **Laboratorio interactivo: Arbitraje de CAN: dos o tres nodos transmiten a la vez y mira cómo gana el identificador más bajo**
>
> Los nodos A, B y C empiezan juntos con los identificadores que escribas (en hexadecimal, hasta 7FF). El bus vale la Y lógica de lo que envían. Avanza el arbitraje bit a bit con el control o con Iniciar. Pruebas guiadas: (1) con los valores iniciales, mira en qué bit pierde cada nodo y por qué; (2) pon A en 0x000 y B en 0x001: gana A, pero fíjate en los bits de relleno que inserta tras cinco ceros; (3) apaga A: ¿gana B o C?; (4) escribe el mismo identificador en dos nodos y mira que ninguno pierde (en un bus real, es un error de diseño); (5) cambia los bytes de datos y la velocidad, y mira cómo cambia lo que dura la trama.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/07-buses-de-la-placa.html#07-lab-2

## Leer una hoja de datos y un diagrama de tiempos

Una hoja de datos (*datasheet*) tiene decenas de páginas, y un programador necesita solo cuatro cosas de ella. Se ve con el BMP180 (28 páginas):

1. **Alimentación y niveles**: el BMP180 se alimenta de 1,8 a 3,6 V. Los 3,3 V del ESP32 caben; 5 V lo quemarían. Es la primera tabla que se mira.
2. **Interfaz y dirección**: I2C hasta 3,4 MHz, dirección de 7 bits **0x77** (escritura 0xEE, lectura 0xEF), fija.
3. **El mapa de registros**: aquí está casi todo el protocolo. El registro de identidad **0xD0** contiene siempre 0x55 («si lo lees y es otro valor, la comunicación no funciona»); el de control **0xF4** recibe la orden (escribir 0x2E arranca una medición de temperatura); los de resultado, **0xF6 y 0xF7**, guardan la lectura cruda de 16 bits; y los **calibración**, de **0xAA a 0xBF** (11 coeficientes de 16 bits grabados en fábrica), sirven para convertir la lectura cruda en °C y Pa con las fórmulas de la hoja.
4. **Los tiempos**: después de escribir 0x2E hay que esperar a que termine la conversión antes de leer el resultado. La hoja da 4,5 ms para la temperatura, y para la presión 4,5; 7,5; 13,5 o 25,5 ms según la sobremuestra (*oversampling*, *oss* de 0 a 3): más sobremuestras, menos ruido y más espera.

Con eso, el programa del sensor es una secuencia: `escribir(0xF4, 0x2E)`, esperar 4,5 ms, `leer(0xF6, 2 bytes)`, aplicar la calibración. La biblioteca de Adafruit hace justo esto.

Un **diagrama de tiempos** (*timing diagram*) es una gráfica de varias señales contra el tiempo, con **flechas rotuladas** que acotan intervalos, y una tabla al lado con el valor mínimo o máximo de cada uno. La regla para leerlo: cada nombre con forma $t_{SU}$ (de *set-up*, preparación: la señal debe estar estable **antes** del flanco), $t_{HD}$ (*hold*, retención: debe seguir estable **después**) o $t_{LOW}$ y $t_{HIGH}$ (cuánto dura el reloj en bajo y en alto) es una promesa que el diseñador debe cumplir. Si el dato cambia menos de $t_{SU;DAT}$ antes de que suba SCL, el chip puede leer el bit anterior: una lectura intermitente que nadie reproduce.

*Diagrama: **Un diagrama de tiempos de I2C y su tabla.** Arriba, SCL y SDA en un inicio, dos pulsos y una parada, con los parámetros: $t_{HD;STA}$ (cuánto debe mantenerse SCL en alto tras bajar SDA), $t_{LOW}$ y $t_{HIGH}$ (duración del reloj), $t_{SU;DAT}$ y $t_{HD;DAT}$ (el dato estable antes y después del flanco), $t_{SU;STO}$ (preparación de la parada) y $t_{BUF}$ (tiempo libre entre una parada y el siguiente inicio). Abajo, los mínimos de la especificación para tres velocidades. El dibujo no está a escala.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/07-buses-de-la-placa.html#07-diagrama-6))

## El monitor de plantas suma un sensor de temperatura y una pantalla OLED por I2C, y una tarjeta microSD por SPI

El monitor ya usa los pines de los capítulos anteriores (LED en el 2, botón en el 14, humedad en el 34, luz en el 35, relé en el 25). Este capítulo ocupa los que faltaban:

| Chip | Bus | Pines del ESP32 | Dirección o línea |
|---|---|---|---|
| BMP180 (temperatura y presión) | I2C | SDA 21, SCL 22 | 0x77 |
| Pantalla OLED SSD1306 de 128 × 64 | I2C | SDA 21, SCL 22 | 0x3C |
| microSD | SPI (VSPI) | SCK 18, MISO 19, MOSI 23 | CS 5 |
| Consola | UART0 | TX 1, RX 3 | 115200 baudios, 8N1 |

Dos chips comparten los mismos dos pines de I2C, y la dirección es lo que los distingue. Una vez que están conectados, el *sketch* del monitor suma tres funciones: leer la temperatura (que irá en el **JSON**, texto con pares nombre-valor, de **MQTT**, el protocolo de mensajes del [capítulo 8](https://aaramirez.github.io/sistemas-embebidos/08-protocolos-de-iot.html)), mostrar la humedad y la temperatura en la pantalla, y **guardar una línea en `/lecturas.csv`** de la tarjeta por cada lectura. Este es el fragmento de la tarjeta; se agrega a lo que ya tiene el monitor:

```
#include <SD.h>

bool sdListo = false;

void iniciarSD() {
  sdListo = SD.begin(5);              // CS = GPIO 5; SCK 18, MISO 19 y MOSI 23 son los del SPI por omisión
  if (!sdListo) Serial.println("microSD no responde");
}

void registrar(float humedad, float temp, int luz) {
  if (!sdListo) return;
  File f = SD.open("/lecturas.csv", FILE_APPEND);
  if (!f) return;
  f.printf("%lu,%.0f,%.1f,%d\n", millis() / 1000, humedad, temp, luz);   // segundos, humedad %, °C, luz %
  f.close();
}
```

### Práctica (en el navegador): Conecta el BMP180 y la pantalla OLED por I2C en Wokwi, escanea el bus y mira las tramas en un analizador lógico

Necesitas un navegador y PulseView, el programa libre que decodifica las capturas. Todo corre en Wokwi sin cuenta; si quieres conservar el proyecto, guarda una copia en `embebidos/cap07/` (los archivos `sketch.ino` y `diagram.json`).

1. Instala PulseView (en macOS no hay paquete de Homebrew: descarga el instalador de [sigrok.org](https://sigrok.org/wiki/Downloads)):

```
# Windows
winget install Sigrok.PulseView

# Linux
sudo apt install pulseview
```

2. Abre `https://wokwi.com/projects/new/esp32`. En la pestaña `diagram.json`, reemplaza todo por este, que es el montaje del curso con el BMP180, la pantalla y un analizador lógico (`logic1`) conectado a SDA, SCL y GND:

```
{
  "version": 1,
  "author": "Curso Sistemas embebidos e IoT",
  "editor": "wokwi",
  "parts": [
    { "type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {} },
    { "type": "board-bmp180", "id": "bmp", "top": 60, "left": -200, "attrs": {} },
    { "type": "board-ssd1306", "id": "oled", "top": 150, "left": -220, "attrs": { "i2cAddress": "0x3c" } },
    { "type": "wokwi-logic-analyzer", "id": "logic1", "top": -140, "left": 160, "attrs": { "channelNames": "SDA,SCL,GPIO2,TX,SCK,MOSI,CS,BTN" } }
  ],
  "connections": [
    [ "esp:TX", "$serialMonitor:RX", "", [] ],
    [ "esp:RX", "$serialMonitor:TX", "", [] ],
    [ "bmp:VCC", "esp:3V3", "red", [] ],
    [ "bmp:GND", "esp:GND.1", "black", [] ],
    [ "bmp:SDA", "esp:21", "green", [] ],
    [ "bmp:SCL", "esp:22", "blue", [] ],
    [ "oled:VCC", "esp:3V3", "red", [] ],
    [ "oled:GND", "esp:GND.1", "black", [] ],
    [ "oled:SDA", "esp:21", "green", [] ],
    [ "oled:SCL", "esp:22", "blue", [] ],
    [ "logic1:D0", "esp:21", "green", [] ],
    [ "logic1:D1", "esp:22", "blue", [] ],
    [ "logic1:GND", "esp:GND.1", "black", [] ]
  ],
  "dependencies": {}
}
```

3. En el archivo `libraries.txt` del proyecto (si no aparece, créalo con el botón de archivo nuevo) escribe una biblioteca por línea:

```
Adafruit BMP085 Library
Adafruit SSD1306
Adafruit GFX Library
```

4. Pega este *sketch* en `sketch.ino`. Escanea las 126 direcciones posibles, lee el registro de identidad del BMP180 «a mano» y luego usa la biblioteca y la pantalla:

```
#include <Wire.h>
#include <Adafruit_BMP085.h>      // sirve para el BMP180
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

Adafruit_BMP085 bmp;
const uint32_t FREC = 100000UL;                 // reloj del bus: 100 kHz, modo estándar
Adafruit_SSD1306 oled(128, 64, &Wire, -1, FREC, FREC);   // reloj durante y después de cada transferencia

void escanear() {
  Serial.println("Escaneando el bus I2C...");
  int n = 0;
  for (uint8_t dir = 1; dir < 127; dir++) {
    Wire.beginTransmission(dir);
    if (Wire.endTransmission() == 0) {          // 0 = alguien contestó con ACK
      Serial.printf("  responde 0x%02X\n", dir);
      n++;
    }
  }
  Serial.printf("%d dispositivos\n", n);
}

uint8_t leerRegistro(uint8_t dir, uint8_t reg) {
  Wire.beginTransmission(dir);
  Wire.write(reg);
  Wire.endTransmission(false);                  // inicio repetido, sin parada
  Wire.requestFrom(dir, (uint8_t)1);
  return Wire.read();
}

void setup() {
  Serial.begin(115200);
  Wire.begin(21, 22);                           // SDA, SCL
  Wire.setClock(FREC);
  escanear();
  Serial.printf("Identidad del BMP180 (registro 0xD0): 0x%02X\n", leerRegistro(0x77, 0xD0));
  if (!bmp.begin()) { Serial.println("BMP180 no responde"); while (true) delay(1000); }
  if (!oled.begin(SSD1306_SWITCHCAPVCC, 0x3C)) { Serial.println("OLED no responde"); while (true) delay(1000); }
}

void loop() {
  float t = bmp.readTemperature();
  long p = bmp.readPressure();
  oled.clearDisplay();
  oled.setTextSize(1);
  oled.setTextColor(SSD1306_WHITE);
  oled.setCursor(0, 0);
  oled.printf("T %.1f C\nP %ld Pa", t, p);
  oled.display();
  Serial.printf("T = %.1f C   P = %ld Pa\n", t, p);
  delay(2000);
}
```

5. Pulsa el botón verde de simulación. Mira la consola serie y haz clic en el BMP180 para cambiar la temperatura con el control deslizante. Detén la simulación: Wokwi descarga `wokwi-logic.vcd` (VCD es *Value Change Dump*, un formato de texto con los cambios de cada señal).
6. Abre PulseView, usa la flecha junto a «Open», elige «Import Value Change Dump data...» y, en las opciones, un factor de submuestreo (*downsampling factor*) de 50, como recomienda la guía del analizador de Wokwi. Agrega el decodificador **I2C** con SCL y SDA en los canales que correspondan (los nombres que pusiste en el diagrama).
7. Cambia `FREC` a `400000UL`, repite y compara el periodo de SCL.

**Qué observar:** la consola debe mostrar exactamente dos direcciones, **0x3C** (la pantalla) y **0x77** (el BMP180), y la identidad **0x55**. En PulseView, el escaneo son 126 tramas cortas de «inicio, dirección, NACK, parada» y solo dos con ACK; son las del 0x3C y el 0x77. La lectura de la identidad aparece como «escribir 0x77: 0xD0», un inicio repetido y «leer 0x77: 0x55». Mide el periodo de SCL con los cursores: unos 10 µs a 100 kHz y unos 2,5 µs a 400 kHz. Y mira cada refresco de la pantalla: un bloque largo de tramas hacia 0x3C, de la duración que calculó la sección de I2C. La pantalla sigue `FREC` porque se creó con él en los dos relojes de su constructor: por omisión, `Adafruit_SSD1306` sube el bus a 400 kHz al transferir y lo devuelve a 100 kHz.

### Práctica (en el navegador): Mira la «A» de la UART y los bytes que el monitor escribe en la microSD por SPI

Parte del proyecto anterior (guárdalo antes como `embebidos/cap07/`). Agrega la tarjeta y tres canales más del analizador, y una letra por la consola.

1. En `diagram.json`, agrega estas piezas dentro de `"parts"` y estas conexiones dentro de `"connections"` (los demás elementos quedan igual):

```
{ "type": "wokwi-microsd-card", "id": "sd", "top": 260, "left": -180, "attrs": {} }

[ "sd:VCC", "esp:3V3", "red", [] ],
[ "sd:GND", "esp:GND.1", "black", [] ],
[ "sd:CS", "esp:5", "cyan", [] ],
[ "sd:SCK", "esp:18", "white", [] ],
[ "sd:DO", "esp:19", "yellow", [] ],
[ "sd:DI", "esp:23", "magenta", [] ],
[ "logic1:D3", "esp:TX", "orange", [] ],
[ "logic1:D4", "esp:18", "white", [] ],
[ "logic1:D5", "esp:23", "magenta", [] ],
[ "logic1:D6", "esp:5", "cyan", [] ]
```

2. En el *sketch*, agrega `#include <SD.h>` arriba, pega el fragmento `iniciarSD()` y `registrar()` de esta sección, llama a `iniciarSD()` al final de `setup()` y, dentro de `loop()`, antes del `delay`, agrega las dos líneas siguientes. `Serial.write('A')` manda un solo byte 0x41 sin formato:

```
Serial.write('A');
registrar(42, t, 61);
```

3. Simula unos segundos, detén y abre el VCD en PulseView. Agrega tres decodificadores: **UART** sobre el canal TX con 115200 baudios, 8 bits de datos, sin paridad y 1 bit de parada; **SPI** con CLK = SCK, MOSI = MOSI y CS = CS (modo 0, CPOL 0 y CPHA 0); y deja el I2C del paso anterior.
4. Con los cursores de PulseView, mide el ancho de un bit de la UART y el periodo de SCK en una escritura a la tarjeta.

**Qué observar:** la UART debe mostrar cada «A» (0x41) con un bit de inicio, ocho datos y una parada, con un bit de unos 8,68 µs y la trama completa de unos 86,8 µs (el resto de los caracteres de la consola, como las líneas de `Serial.printf`, aparecen entre una «A» y otra). El decodificador SPI debe ver, al arrancar, una ráfaga lenta (con CS en alto, los primeros pulsos de la inicialización) y, después, comandos y bloques de datos con un reloj más rápido; si la biblioteca de Wokwi usa 4 MHz, el periodo debe ser de 250 ns. Verifica en los bytes de MOSI, dentro del bloque que se escribe, el texto de tu línea de CSV (`42,...`).

> **Un caso real.** **El bus que sobrevive al ruido.** Un fabricante de equipos agrícolas de la región conecta con CAN el motor, la transmisión y la cabina de un tractor, con decenas de metros de cable junto a motores y bobinas. El mismo módulo habla por I2C con un sensor de temperatura a tres centímetros y por SPI con una memoria de eventos soldada al lado: cada bus se escoge según la distancia, el ruido y el número de nodos. En el puerto de diagnóstico, el técnico mira el tráfico de CAN: tramas con su identificador y sus ocho bytes.

> **En la práctica.** **Dónde vive esto hoy.** En Linux, `i2cdetect -y 1` (paquete `i2c-tools`) hace lo que el escáner del capítulo: prueba cada dirección y muestra las que contestan; las tarjetas SD, los sensores y las pantallas llegan al *kernel* (el núcleo del sistema operativo) por controladores de I2C y SPI; y **SocketCAN** (la parte del *kernel* que muestra el bus CAN como una interfaz de red, `can0`) trae `candump` y `cansend` para mirarla y escribirle. En el ESP32, **ESP-IDF** (el entorno oficial de desarrollo de Espressif) trae los controladores `i2c_master`, `spi_master`, `uart` y `twai`; en Zephyr, I2C y SPI se declaran en el **árbol de dispositivos** (*devicetree*, el archivo que describe el hardware de la placa). Los analizadores lógicos baratos de 8 canales y programas como PulseView, de **sigrok** (un proyecto libre de análisis de señales), decodifican I2C, SPI, UART y CAN con un clic.

## La idea clave

**Dentro de la placa se elige el bus por hilos, velocidad y número de dispositivos: I2C para muchos y lentos, SPI para pocos y rápidos.** La UART es punto a punto y sin reloj: se sincroniza con un bit de inicio (10 bits por byte, 86,81 µs para la «A» a 115200 baudios). I2C comparte dos hilos con direcciones de 7 bits y un ACK por byte, y obliga a un *pull-up* calculado entre 1 y 12 kΩ. SPI usa cuatro hilos, un CS por periférico y registros que se intercambian a cada pulso. CAN pone el arbitraje en el cable: gana el identificador menor sin perder un bit. Para elegir un chip nuevo se lee su hoja de datos: alimentación, dirección, registros y tiempos. El monitor ya tiene temperatura, pantalla y memoria; el [capítulo 8](https://aaramirez.github.io/sistemas-embebidos/08-protocolos-de-iot.html) le pone la radio a hablar con el mundo.

## Pruébate

### Pruébate

- **¿Cuánto tarda la «A» (0x41) a 9.600 baudios y cuáles son sus 10 bits en orden?**
  Respuesta: Cada bit dura $1/9600 = 104{,}2\ \mu s$ y la trama $10 \times 104{,}2 = 1{,}04$ ms. Los bits, con el menos significativo primero: 0 (inicio), 1, 0, 0, 0, 0, 0, 1, 0 (datos de 0x41) y 1 (parada).
- **Dos placas hablan por UART a 115200 baudios y el reloj de una va 4 % más lento que el de la otra. ¿Se leen bien los bytes?**
  Respuesta: Es probable que sí: el límite teórico es $0{,}5/9{,}5 = 5{,}26\,\%$ (medio bit tras 9,5 bits), pero con 4 % queda muy poco margen para el ruido y las diferencias de muestreo, y un error de unos puntos más ya produce bytes corruptos. Se diseña con mucha menos diferencia.
- **Un escáner I2C encuentra «0x77» y «0x3C». ¿Qué bytes envía el controlador para escribir en la pantalla y cuántos pulsos de SCL usa una transacción de dirección más un byte?**
  Respuesta: Para la pantalla, 0x3C con R/W = 0 es 0x78 ($0x3C \ll 1$). Una transacción de un byte son 9 pulsos para la dirección y su ACK y 9 más para el dato y su ACK: 18 pulsos, a los que se suman el inicio y la parada.
- **Un bus I2C de 100 pF a 100 kHz tiene un *pull-up* de 22 kΩ. ¿Cumple el tiempo de subida?**
  Respuesta: No: $t_r = 0{,}8473 \times 22.000 \times 100\ \text{pF} = 1{,}86\ \mu s$, y el modo estándar pide menos de 1 µs. El máximo para esa capacitancia es 11,8 kΩ; con 4,7 kΩ da 398 ns.
- **¿A cuánto tiempo equivale transferir un bloque de 512 bytes por SPI a 20 MHz, y por I2C a 400 kHz?**
  Respuesta: Por SPI, $512 \times 8 / 20\ \text{MHz} = 205\ \mu s$. Por I2C a 400 kHz, $512 \times 9 / 400\ \text{kHz} = 11{,}5$ ms, unas 56 veces más (sin contar la dirección y las esperas del objetivo).
- **Tres nodos CAN transmiten a la vez los identificadores 0x2A0, 0x1F5 y 0x7FF. ¿Cuál gana y en qué bit pierden los otros?**
  Respuesta: Gana 0x1F5 (001 1111 0101), el menor. En binario 0x2A0 es 010 1010 0000 y pierde en el segundo bit del identificador, ID9 (manda 1, lee 0); 0x7FF es 111 1111 1111 y pierde en el primero, ID10.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué CAN usa un par trenzado diferencial y qué pasa en el bus si falta una de las dos resistencias de terminación de 120 Ω?
   Pista: busca «CAN bus termination reflections 120 ohm».
2. ¿Qué es RS-485, por qué usa un par diferencial y cómo se evita que dos nodos hablen a la vez en un bus de «dos hilos»?
   Pista: busca «RS-485 half duplex direction control».
3. ¿Qué cambia en una trama de CAN FD durante la fase de datos y por qué no puede mezclarse con un nodo de CAN clásico?
   Pista: busca «CAN FD BRS bit rate switch».
4. I3C se presenta como el sucesor de I2C. ¿Qué agrega y por qué es compatible hacia atrás con muchos chips I2C?
   Pista: busca «MIPI I3C vs I2C».
5. Un bus SPI con varios periféricos a veces se arma en cadena (*daisy chain*) en vez de con un CS por chip. ¿Cómo funciona y para qué chips se usa?
   Pista: busca «SPI daisy chain 74HC595».

## Para saber más

### Para saber más

- [Especificación y manual de usuario de I2C, UM10204 (NXP)](https://www.pololu.com/file/0J435/UM10204.pdf) · el documento original con los tiempos y el cálculo del pull-up, en inglés
- [Hoja de datos del BMP180 (Bosch Sensortec)](https://cdn-shop.adafruit.com/datasheets/BST-BMP180-DS000-09.pdf) · un ejemplo de hoja de datos corta y completa, con su mapa de registros, en inglés
- [Kvaser, «CAN Protocol Tutorial»](https://www.kvaser.com/can-protocol-tutorial/) · el arbitraje, las tramas y la capa física de CAN, en inglés
- [Guía del analizador lógico de Wokwi](https://docs.wokwi.com/guides/logic-analyzer) · cómo capturar y abrir un VCD en PulseView, en inglés
- [Manual de PulseView (sigrok)](https://sigrok.org/doc/pulseview/unstable/manual.html) · los decodificadores de protocolos, en inglés
- [Lee y Seshia, Introduction to Embedded Systems](https://ptolemy.berkeley.edu/books/leeseshia/) · el libro de referencia del curso, gratis, en inglés
