---
titulo: "Entradas y salidas: GPIO, ADC y PWM"
curso: "Sistemas embebidos e IoT"
posicion: "Capítulo 02 de 11"
url: https://aaramirez.github.io/sistemas-embebidos/02-entradas-y-salidas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Entradas y salidas: GPIO, ADC y PWM

*Para el programa, el mundo físico es un conjunto de direcciones de memoria: escribir en una sube un pin y leer otra mide un voltaje. Este capítulo baja desde digitalWrite hasta los registros del ESP32, y recorre las tres formas en que un microcontrolador toca el mundo: las entradas y salidas digitales (los GPIO) con sus resistencias de pull-up y el rebote de los botones, el conversor analógico-digital (ADC) que traduce un voltaje en un número, y la modulación por ancho de pulso (PWM) que simula un voltaje intermedio con pulsos. Cierra con los límites eléctricos de un pin y con la segunda pieza del monitor de plantas: el sensor de humedad del suelo, con su calibración.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-embebidos/02-entradas-y-salidas.html.

El material de Computación está en proceso de curado: puede tener errores.

**El hilo del curso.** El monitor de plantas de [el capítulo 1](https://aaramirez.github.io/sistemas-embebidos/01-que-es-un-sistema-embebido.html) solo parpadeaba. Aquí gana sus primeros sentidos y su primera forma de comunicarse sin pantalla: el **sensor de humedad del suelo** en el GPIO 34 (*General Purpose Input/Output*, pin de entrada y salida de propósito general), un **botón** en el GPIO 14 y el **LED de estado** del GPIO 2, que ahora puede regular su brillo con PWM. Parte del proyecto de Wokwi del capítulo 1 y de la carpeta `embebidos/cap01`.

## Registros mapeados en memoria: escribir en una dirección enciende un pin

> **Imagínalo así.** En la pared de una casa hay un panel con interruptores numerados. Quien lo usa no necesita saber cómo está hecha la instalación eléctrica: sube el interruptor 17 y la luz de la cocina se enciende. Para el procesador, los **registros de un periférico** son ese panel, y el número del interruptor es una dirección de memoria.

Un **registro** (*register*) es una posición de memoria con un efecto físico. Ya vimos en el capítulo 1 que el ESP32 reserva una región del espacio de direcciones para los periféricos. El bloque del GPIO empieza en `0x3FF44000` (según `soc/reg_base.h` de ESP-IDF, *Espressif IoT Development Framework*, el entorno de desarrollo oficial del fabricante). Los registros que más importan para los pines 0 a 31 son (según `soc/gpio_reg.h`):

| Registro | Dirección | Qué hace |
|---|---|---|
| `GPIO_OUT_REG` | `0x3FF44004` | Nivel de salida de cada pin: un bit por pin |
| `GPIO_OUT_W1TS_REG` | `0x3FF44008` | Escribir un 1 en un bit **pone** (*set*) ese bit de `GPIO_OUT_REG` en 1; los ceros no hacen nada |
| `GPIO_OUT_W1TC_REG` | `0x3FF4400C` | Escribir un 1 **limpia** (*clear*) ese bit; los ceros no hacen nada |
| `GPIO_ENABLE_REG` | `0x3FF44020` | Un 1 convierte el pin en salida |
| `GPIO_ENABLE_W1TS_REG` | `0x3FF44024` | Un 1 en un bit **habilita** ese pin como salida; los ceros no hacen nada |
| `GPIO_IN_REG` | `0x3FF4403C` | Nivel que el pin lee en este momento: un bit por pin |

Las siglas `W1TS` y `W1TC` significan *write 1 to set* y *write 1 to clear*: escribir uno. En C, el registro es un puntero a un entero `volatile` (la palabra la explica el capítulo [3](https://aaramirez.github.io/sistemas-embebidos/03-interrupciones-y-temporizadores.html); por ahora basta saber que le dice al compilador que no optimice ese acceso porque **escribir tiene un efecto**). Así se enciende el LED del GPIO 2 sin `digitalWrite`:

```
#define GPIO_ENABLE_REG    (*(volatile uint32_t *)0x3FF44020)
#define GPIO_OUT_W1TS_REG  (*(volatile uint32_t *)0x3FF44008)
#define GPIO_OUT_W1TC_REG  (*(volatile uint32_t *)0x3FF4400C)

GPIO_ENABLE_REG   |= (1u << 2);   // el GPIO 2 es una salida
GPIO_OUT_W1TS_REG  = (1u << 2);   // lo sube: el LED se enciende
GPIO_OUT_W1TC_REG  = (1u << 2);   // lo baja: el LED se apaga
```

Hay dos razones para tener registros de «poner» y de «limpiar» aparte de `GPIO_OUT_REG`. La primera es la **atomicidad**: cambiar un solo bit de un registro con `GPIO_OUT_REG |= (1u << 2)` son tres pasos (leer, modificar, escribir) y si una interrupción cambia otro bit entre el paso uno y el tres, ese cambio se pierde. Con `W1TS` basta **una sola escritura**, que nada puede partir. La segunda es la velocidad: una escritura, no tres. En el chip real hay un detalle más: el pin debe estar conectado a su función de GPIO (la matriz de entradas y salidas y el multiplexor, `IO_MUX`), cosa que `pinMode` hace por ti; este fragmento solo muestra qué registros cambian el nivel.

Las operaciones de bits que vas a ver por todas partes en código embebido:

| Operación | C | Para qué |  |
|---|---|---|---|
| Poner un bit en 1 | `r \ | = (1u << n)` | Activar el bit `n` sin tocar los demás |
| Poner un bit en 0 | `r &= ~(1u << n)` | Apagar el bit `n` |  |
| Invertir un bit | `r ^= (1u << n)` | Parpadear |  |
| Leer un bit | `(r >> n) & 1u` | Saber si el pin `n` está en alto |  |

> **Laboratorio interactivo: Un registro de GPIO interactivo: enciende bits y mira qué pines cambian en la placa**
>
> Cada botón numerado es un bit de una máscara de 32 bits (los pines del monitor llevan su nombre: GPIO 2 el LED, 14 el botón, 25 la bomba). Elige una máscara y escríbela en uno de los cinco registros con los botones de abajo. Prueba esto: con la máscara 0x00000004 (bit 2) escribe en `GPIO_OUT_W1TS_REG` y el LED sigue apagado, porque el pin no es una salida todavía; escribe esa máscara en `GPIO_ENABLE_W1TS_REG` y luego otra vez en `GPIO_OUT_W1TS_REG`: el LED enciende; en `GPIO_OUT_W1TC_REG`, apaga. Con la máscara de los bits 2 y 25 (0x02000004) habilitas y enciendes el LED y la bomba con una sola escritura por registro. Más abajo, `GPIO_IN_REG` muestra el nivel del GPIO 14: con el botón suelto y sin pull-up, el pin flota y su lectura es impredecible; con el pull-up, lee 1; con el botón presionado, 0.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/02-entradas-y-salidas.html#02-lab-1

`digitalWrite` agrega varias capas sobre esa única escritura (elegir el registro según el número de pin, comprobar el pin), así que en los casos donde cada microsegundo cuenta (un protocolo hecho a mano, por ejemplo) se escribe en los registros. Para todo lo demás se usa la biblioteca, que esconde las diferencias entre los modelos de chip.

## GPIO: entrada, salida, *pull-up* y *pull-down*

Un pin GPIO es **una salida** (el programa decide si entrega 3,3 V o 0 V) o **una entrada** (el programa lee si hay 3,3 V o 0 V). El modo se elige con `pinMode(pin, modo)` con `OUTPUT`, `INPUT`, `INPUT_PULLUP` o `INPUT_PULLDOWN`. Una salida normal es **push-pull** (*empujar y jalar*): el pin tiene un interruptor hacia 3,3 V y otro hacia GND (*ground*, tierra o 0 V), y activa uno u otro. Hay otra, la de **drenador abierto** (*open-drain*), que solo sabe conectar a GND; la usa el bus I2C (*Inter-Integrated Circuit*, bus de dos hilos entre chips) del capítulo [7](https://aaramirez.github.io/sistemas-embebidos/07-buses-de-la-placa.html).

> **Imagínalo así.** Una entrada sin nada conectado es como una bandera en un mástil sin cuerda: se mueve con el viento (el ruido eléctrico del aire, la mano que se acerca) y no sabes si está arriba o abajo. Una resistencia de **pull-up** es una cuerda débil que mantiene la bandera arriba; un botón es alguien que la jala hacia abajo cuando presiona. Si nadie jala, la bandera vuelve sola a su sitio.

Un botón conecta dos puntos o no. Si solo lo conectas entre el pin y GND, cuando está abierto el pin **flota** (*floating*): no está conectado a nada y lo que lee el programa es azar. La solución es una **resistencia de pull-up** (*pull-up resistor*, resistencia de tiro hacia arriba) que conecta el pin a 3,3 V a través de un valor grande, y deja el pin en alto cuando nadie lo jala. El ESP32 trae una resistencia interna de unos **45 kΩ** (según la hoja de datos) que se activa con `INPUT_PULLUP`. Con ella:

- botón **suelto**: no circula corriente, el pin está a 3,3 V y `digitalRead` da `HIGH`;
- botón **presionado**: el pin se conecta a GND y `digitalRead` da `LOW`; por la resistencia circula 3,3 V / 45 kΩ = 73 µA, una corriente despreciable.

El resultado es de **lógica invertida**: presionado es `LOW`. Un **pull-down** es lo simétrico (la resistencia va a GND y el botón a 3,3 V); en el ESP32 se pide con `INPUT_PULLDOWN`. Los GPIO 34 a 39 son **solo de entrada** y no tienen resistencias internas (la hoja de datos lo dice): por eso sirven para los sensores analógicos del monitor, pero no para un botón sin una resistencia externa.

*Diagrama: **Del registro al pin.** A la izquierda, cuatro de los registros del GPIO mostrando el bit 2 (la tabla agrega `GPIO_ENABLE_W1TS_REG`, la versión «poner» de la habilitación, que el laboratorio también usa): el de habilitación, los de «poner» y «limpiar» (que actúan solo con los bits en 1) y el de nivel de salida. A la derecha, la escritura de la CPU (*Central Processing Unit*, unidad central de proceso) recorre el camino hasta el LED: el bit 2 de `GPIO_OUT` en 1 con el pin habilitado sube el GPIO 2 a 3,3 V, y la corriente pasa por los 220 Ω y el LED hasta GND.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/02-entradas-y-salidas.html#02-diagrama-1))

*Diagrama: **Entrada flotante frente a *pull-up*.** A la izquierda, sin resistencia, el pin queda al aire cuando el botón está abierto y lee ruido. A la derecha, con el pull-up interno de 45 kΩ el pin lee 1 en reposo y 0 al presionar el botón.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/02-entradas-y-salidas.html#02-diagrama-2))

## El rebote de un botón y cómo filtrarlo

> **Imagínalo así.** Deja caer una pelota de goma al suelo: no se queda quieta al primer contacto, rebota varias veces cada vez más bajo hasta detenerse. Las láminas metálicas de un botón hacen lo mismo cuando se tocan: unas décimas o unos pocos milisegundos de contactos y separaciones antes de quedar firmes.

El **rebote** (*bounce*) es esa serie de transiciones rápidas que un contacto mecánico produce al cerrarse y al abrirse. Para el ojo humano hay una pulsación; para un microcontrolador que lee el pin millones de veces por segundo hay **varias**: contar los **flancos** (*edges*: cada paso de nivel alto a bajo o de bajo a alto) de bajada de la señal da más de una cuenta por pulsación. Los botones reales rebotan de uno a unos diez milisegundos según su calidad; Wokwi simula ese rebote y se puede desactivar con el atributo `"bounce": "0"` del botón.

*Diagrama: **Una pulsación, varios flancos.** Arriba, la señal cruda del pin con INPUT_PULLUP: bajada al presionar con tres flancos de bajada, y rebotes al soltar. En medio, la salida de un filtro que acepta el nivel solo cuando lleva 20 ms sin cambiar: una sola transición por pulsación, 20 ms después del último rebote. Abajo, qué cuenta cada método.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/02-entradas-y-salidas.html#02-diagrama-3))

Hay dos familias de soluciones:

- **En hardware**: un condensador con una resistencia (un filtro RC, de *resistor–capacitor*) que suaviza la señal, a veces con un disparador de Schmitt para que el cruce sea limpio. No gasta ciclos de CPU, pero agrega piezas.
- **En *software*** (es lo que haremos): aceptar un cambio solo cuando la señal lleva estable un tiempo mínimo, de 20 a 50 ms para un botón de mano. Hay que elegir bien ese tiempo. **Muy corto**, y el rebote se cuela; **muy largo**, y el botón se siente lento o ignora una pulsación rápida (si el filtro espera 50 ms y alguien pulsa durante 30 ms, la pulsación se pierde).

El patrón sin bloquear, con `millis()` (como en el capítulo 1), es una pequeña máquina de estados:

```
const int BOTON = 14;
const unsigned long REBOTE_MS = 20;
int estadoBoton = HIGH;       // el último nivel aceptado
int ultimaLectura = HIGH;     // la última lectura cruda
unsigned long cambioMs = 0;   // cuándo cambió la lectura cruda

void loop() {
  unsigned long ahora = millis();
  int lectura = digitalRead(BOTON);
  if (lectura != ultimaLectura) {          // la señal se movió: reinicia la espera
    cambioMs = ahora;
    ultimaLectura = lectura;
  }
  if ((ahora - cambioMs) >= REBOTE_MS && lectura != estadoBoton) {   // lleva 20 ms estable
    estadoBoton = lectura;
    if (estadoBoton == LOW) { /* pulsación aceptada */ }
  }
}
```

> **Laboratorio interactivo: Rebote: presiona un botón simulado, mira la señal en un osciloscopio y ajusta el filtro hasta contar una sola pulsación**
>
> Con «Presionar y soltar» la señal cruda (naranja) muestra los rebotes de una pulsación y la salida del filtro (verde) lo que el programa acepta; arriba aparecen los flancos de bajada que cuenta cada método. Con el filtro en 0 ms («sin filtro»), una pulsación suele contarse varias veces: pulsa 10 veces y compara los contadores. Sube la espera del filtro hasta que cada pulsación cuente una sola vez; con un rebote de 4 ms bastan unos 5 ms, y con uno de 10 ms, unos 11 ms (en el mundo real conviene dejar un margen: 20 ms). Ahora lleva la pulsación a 10 ms y el filtro a 20 ms: el filtro ignora la pulsación por completo. Mueve la duración del rebote y vuelve a pulsar: los sliders de rebote y de duración se aplican a la siguiente pulsación. «Otra semilla» cambia el azar de los rebotes.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/02-entradas-y-salidas.html#02-lab-2

### Práctica (en el navegador): Cuenta pulsaciones de un botón sin filtro y con filtro, y mira el rebote que simula Wokwi

Parte del proyecto de Wokwi del capítulo 1 (o abre uno nuevo en [wokwi.com/projects/new/esp32](https://wokwi.com/projects/new/esp32)). Agrega un botón conectado al GPIO 14.

1. En `diagram.json`, agrega esta pieza al arreglo `parts` y estas dos conexiones al arreglo `connections`, con los mismos identificadores que usará el curso entero:

```
{ "type": "wokwi-pushbutton", "id": "btn1", "top": 160, "left": 160, "attrs": { "color": "blue" } }

[ "btn1:1.l", "esp:14", "blue", [] ],
[ "btn1:2.l", "esp:GND.1", "black", [] ]
```

2. Reemplaza `sketch.ino` por este programa, que cuenta cada flanco de bajada **sin filtro**, y ejecútalo. Presiona el botón con el ratón diez veces:

```
const int BOTON = 14;
int anterior = HIGH;
unsigned long cuenta = 0;

void setup() {
  Serial.begin(115200);
  pinMode(BOTON, INPUT_PULLUP);
}

void loop() {
  int ahora = digitalRead(BOTON);
  if (anterior == HIGH && ahora == LOW) {
    cuenta++;
    Serial.printf("flanco %lu\n", cuenta);
  }
  anterior = ahora;
}
```

3. Detén la simulación y agrega `"bounce": "0"` a los atributos del botón (`"attrs": { "color": "blue", "bounce": "0" }`). Vuelve a presionar diez veces.
4. Quita `"bounce": "0"` y reemplaza el programa por uno que use el `loop()` del apartado anterior (con las variables `estadoBoton`, `ultimaLectura`, `cambioMs` y `REBOTE_MS = 20`), imprimiendo una línea en cada pulsación aceptada. Presiona diez veces.

**Qué observar:** sin `bounce: "0"` y sin filtro, cada pulsación del ratón puede sumar más de un flanco (el simulador agrega transiciones de rebote y tu bucle sin pausas alcanza a ver varias); los números del contador superan las 10 pulsaciones reales. Con `bounce: "0"`, la cuenta coincide con las pulsaciones. Con el filtro de 20 ms y el rebote activo, también: la cuenta coincide y el filtro hace en software lo que el botón ideal hacía por sí solo. El número exacto de flancos extra varía de una ejecución a otra.

## Del voltaje al número: el ADC, su resolución y su referencia

> **Imagínalo así.** Una regla con marcas cada milímetro no puede decirte que algo mide 3,4 milímetros: dice «3» o «4». Cuantas más marcas tiene, menos te equivocas, pero siempre hay una marca más cercana. Un **ADC** es una regla para voltajes: la **resolución** es cuántas marcas tiene y la **referencia** es el voltaje donde está la última.

Un **conversor analógico-digital** (*analog-to-digital converter*, ADC) mide un voltaje y entrega un número entero. Con $n$ bits tiene $2^n$ códigos, del 0 al $2^n - 1$, que reparten el rango de entrada entre 0 y el voltaje de referencia $V_{ref}$ en $2^n$ escalones iguales:

$$
\Delta = \frac{V_{ref}}{2^n}, \qquad \text{código} = \left\lfloor \frac{V_{in}}{V_{ref}}\, 2^n \right\rfloor
$$

El ADC del ESP32 tiene $n$ = 12 bits y, tomando $V_{ref}$ = 3,3 V, cada escalón vale $3{,}3 / 4096 = 0{,}806$ mV (la cifra del curso: es una idealización). Con $n$ = 10 bits son 3,22 mV y con 8 bits, 12,9 mV. Un voltaje no cae justo en un código sino **dentro de un escalón**: el **error de cuantización** (*quantization error*) es, como máximo, medio escalón: ±0,40 mV con 12 bits.

*Diagrama: **Cómo cuantiza un ADC.** La escalera azul es la salida digital de un conversor ideal de 3 bits (8 códigos) frente al voltaje de entrada; la recta punteada, lo que mediría un conversor perfecto. El punto marcado cae en el código 4. A la derecha, el tamaño del escalón según los bits para una referencia de 3,3 V.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/02-entradas-y-salidas.html#02-diagrama-4))

El ADC real del ESP32 es peor que esa escalera. Algunas advertencias que da la documentación de Espressif:

- **Atenuación.** Los 3,3 V no se miden «de frente»: el chip tiene cuatro atenuaciones que ajustan el rango medible. Con la de **11 dB** (la que usa el curso, `ADC_11db` en Arduino-ESP32; en ESP-IDF reciente la constante se llama `ADC_ATTEN_DB_12`) se miden de 0 hasta unos **3,1 V** según la documentación de Arduino-ESP32; por encima, la lectura se satura.
- **No linealidad.** La respuesta se aparta de la recta cerca de los extremos del rango.
- **Ruido.** Dos lecturas seguidas del mismo voltaje pueden diferir en varios códigos. El capítulo [4](https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html) lo filtra.
- **ADC1 y ADC2.** Con el Wi-Fi encendido, el ADC2 lo usa la radio y no se puede leer. Por eso los sensores analógicos del monitor van en el **ADC1** (GPIO 32 a 39): la humedad en el 34 y la luz en el 35.

`analogRead(pin)` devuelve el código entero de 0 a 4095. En el ESP32 la función se configura con `analogReadResolution(bits)` (de 9 a 12) y `analogSetPinAttenuation(pin, ADC_11db)`.

> **Laboratorio interactivo: ADC y PWM: mueve la resolución del ADC y el ciclo de trabajo del PWM y mira la señal y el valor leído**
>
> En el primer panel, mueve el voltaje de entrada y la resolución del ADC: la escalera muestra qué código sale y la curva de abajo, el error de cuantización (siempre dentro de ± ½ escalón). Con 12 bits y 1,650 V el código es 2048 (cada escalón mide 0,806 mV); con 3 bits, el mismo voltaje da el código 4, que representa 1,856 V: un error de −206 mV. En el segundo panel, cambia el código del PWM, su resolución y su frecuencia: con 8 bits y el código 128 el ciclo de trabajo es del 50 %, el periodo de 200 µs a 5 kHz y el voltaje promedio de 1,65 V; con el código 64, el 25 % (0,83 V); con 255, el 99,6 %. Sube la resolución a 10 bits y la frecuencia a unos 100 kHz (el máximo de 80 MHz / 1.024 es 78 kHz): el laboratorio avisa que esa combinación no existe. El deslizador de frecuencia es logarítmico: va de 0,5 a 200 kHz.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/02-entradas-y-salidas.html#02-lab-3

## PWM: simular un voltaje con pulsos; brillo de un LED y velocidad de un motor

> **Imagínalo así.** Enciende y apaga el interruptor de la lámpara de tu cuarto cien veces por segundo: nunca ves el parpadeo, solo una luz más tenue, tanto más tenue cuanto menos tiempo la dejas encendida. Es la regulación de la intensidad con interruptor: no hay un voltaje intermedio, solo el reparto del tiempo entre «todo» y «nada».

Un pin digital solo entrega 0 V o 3,3 V. La **modulación por ancho de pulso** (*pulse-width modulation*, PWM) simula una salida intermedia alternando entre los dos tan rápido que lo que está conectado (un LED, un motor con su inercia) solo «ve» el promedio. Se define con tres números:

- la **frecuencia** $f$ (cuántos ciclos por segundo) y su **periodo** $T = 1/f$;
- el **ciclo de trabajo** (*duty cycle*) $D$, la fracción del periodo en que la señal está en alto: $D = t_{alto}/T$;
- la **resolución**, cuántos valores de $D$ distingue: con $n$ bits, $2^n$ pasos.

El voltaje promedio es $V_{prom} = D \cdot V_{DD}$. Con $f$ = 5 kHz y 8 bits (los valores del curso): $T$ = 200 µs, el código va de 0 a 255 y cada paso mueve $D$ un 0,39 %. El código 64 es el 25 % (0,83 V de promedio), el 128, el 50 % (1,65 V), el 192, el 75 % (2,48 V). Y el **LEDC** (*LED Control*), el periférico del ESP32 que genera el PWM, se maneja así en Arduino-ESP32 (versión 3):

```
ledcAttach(2, 5000, 8);        // pin 2, 5 kHz, 8 bits: el código va de 0 a 255
ledcWrite(2, 64);              // 25 % de ciclo de trabajo
```

(En el núcleo 2.x, el mismo efecto es `ledcSetup(0, 5000, 8); ledcAttachPin(2, 0); ledcWrite(0, 64);`. `analogWrite` también existe en Arduino-ESP32 y usa LEDC por debajo.) La frecuencia y la resolución dependen una de otra: el temporizador cuenta con un reloj de 80 MHz, y la frecuencia máxima para $n$ bits es aproximadamente $80\ \text{MHz}/2^n$.

*Diagrama: **PWM a 5 kHz con 8 bits.** Cinco periodos de la señal para ciclos de trabajo del 25 %, 50 % y 75 % (códigos 64, 128 y 192). La línea punteada es el voltaje promedio y el círculo, el brillo del LED que resulta.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/02-entradas-y-salidas.html#02-diagrama-5))

La frecuencia debe ser **mucho más alta** que lo que el ojo (o la inercia del motor) puede seguir: a unas decenas de hercios un LED parpadea de verdad; a 5 kHz no. Y el brillo percibido **no es proporcional** al ciclo de trabajo, porque el ojo responde de forma casi logarítmica (para un efecto parejo se corrige con una curva llamada gamma). El PWM no sirve solo para LED: regula la velocidad de un motor de corriente continua, mueve un servo (con un pulso de 1 a 2 ms cada 20 ms) o hace sonar un zumbador. En todos esos casos hay una potencia que un pin **no** puede dar, y por eso entre el pin y la carga va un transistor o un módulo, tema del capítulo [4](https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html).

## Niveles lógicos, corriente máxima por pin y cómo no quemar la placa

Un 1 lógico no es exactamente 3,3 V ni un 0, exactamente 0 V. La hoja de datos del ESP32 alimentado a 3,3 V da estos umbrales:

| Qué | Condición | Con $V_{DD}$ = 3,3 V |
|---|---|---|
| Entrada reconocida como 1 ($V_{IH}$) | al menos 0,75 · $V_{DD}$ | 2,475 V |
| Entrada reconocida como 0 ($V_{IL}$) | como mucho 0,25 · $V_{DD}$ | 0,825 V |
| Salida en 1 ($V_{OH}$) | al menos 0,8 · $V_{DD}$ | 2,64 V |
| Salida en 0 ($V_{OL}$) | como mucho 0,1 · $V_{DD}$ | 0,33 V |
| Entrada, máximo | $V_{DD}$ + 0,3 V | unos 3,6 V |

Entre 0,825 V y 2,475 V la entrada está en la **zona prohibida**: el valor leído es impredecible. Una señal sana debe cruzarla rápido.

*Diagrama: **Niveles lógicos del ESP32 con 3,3 V.** A la izquierda, lo que el pin reconoce como entrada: 1 desde 2,475 V, 0 hasta 0,825 V y una zona prohibida entre los dos. A la derecha, lo que garantiza como salida: al menos 2,64 V para un 1 y como mucho 0,33 V para un 0.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/02-entradas-y-salidas.html#02-diagrama-6))

Los pines tienen límites que no se negocian:

- **No son tolerantes a 5 V.** La entrada admite $V_{DD}$ + 0,3 V, es decir, unos 3,6 V. Un módulo que entrega 5 V en su salida (como algunos sensores de ultrasonido) daña el pin: se necesita un divisor de voltaje o un adaptador de niveles.
- **Corriente por pin.** La hoja de datos da, como valor típico, 40 mA de corriente de salida por pin con la fuerza de salida al máximo, y 28 mA hacia GND. Eso es el límite de lo que el pin **puede**, no lo que **conviene**: un diseño sano se queda muy por debajo. El LED del monitor toma 5,9 mA.
- **Un pin no alimenta una carga de potencia.** Una bomba, un motor o un relé consumen decenas o cientos de miliamperios. El pin solo da la **señal**; la potencia sale de otra fuente por un transistor o un módulo de relé (capítulo 4).
- **Pines con papel especial.** Los GPIO 34 a 39 son solo de entrada. Los GPIO 6 a 11 están conectados a la flash del módulo y no se deben usar. Y el **GPIO 0 y el GPIO 2** son pines de arranque (*strapping pins*): el chip lee su nivel al reiniciar para decidir cómo arrancar. Conectar un LED con resistencia al GPIO 2, como hace el monitor, es seguro; forzar ese pin a un nivel contrario desde un circuito externo al encender puede impedir el arranque.

## El monitor de plantas lee el sensor de humedad del suelo

Un sensor capacitivo de humedad del suelo entrega un voltaje que **baja** cuando el suelo está más húmedo. Wokwi no tiene ese sensor, así que en el curso **un potenciómetro hace de sensor de humedad del suelo**: es una resistencia variable con tres terminales, y entre sus extremos conectados a 3,3 V y GND, su terminal central entrega un voltaje que depende de la posición de la perilla. Para el programa, es lo mismo: un voltaje entre 0 y 3,3 V en el GPIO 34 (el canal `ADC1_CH6`). Wokwi simula el potenciómetro de forma idealizada, como un valor entre 0 y 1: el simulador no resuelve el divisor de voltaje de verdad.

**Calibración.** El número crudo del ADC no es una humedad. La calibración del curso, que se mide una vez con el sensor al aire y metido en agua (el capítulo [4](https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html) la explica a fondo), es:

- lectura cruda en el aire: **3200** = 0 %;
- lectura cruda en agua: **1400** = 100 %;
- entre las dos, una recta (más agua, menos voltaje): $\text{humedad} = \dfrac{3200 - \text{crudo}}{3200 - 1400} \times 100\,\%$, recortada a 0–100 %.

Así, el crudo 2300 es el 50 %; 2660 es el 30 %, y 2120 es el 60 %, los dos umbrales de riego del capítulo 4. En voltios (con la escala idealizada de 0,806 mV por código), 3200 son 2,58 V, 2300 son 1,85 V y 1400 son 1,13 V. Esta calibración no debe depender del tamaño del ADC ni del sensor: queda en dos constantes y una función, para cambiarlas sin tocar el resto.

El programa del capítulo, que parte del anterior, lee la humedad cada 500 ms, mueve el brillo del LED con PWM y cuenta las pulsaciones del botón con el filtro de 20 ms:

```
// embebidos/cap02/sketch.ino: el monitor de plantas, capitulo 2
const int LED = 2;          // LED de estado, ahora con PWM
const int BOTON = 14;       // a GND, con INPUT_PULLUP
const int HUMEDAD = 34;     // ADC1_CH6: el potenciometro hace de sensor de humedad del suelo

const int CRUDO_SECO = 3200;     // lectura en el aire = 0 %
const int CRUDO_MOJADO = 1400;   // lectura en agua = 100 %
const unsigned long REBOTE_MS = 20;

int estadoBoton = HIGH;          // ultimo nivel aceptado
int ultimaLectura = HIGH;        // ultima lectura cruda
unsigned long cambioMs = 0;
unsigned long pulsaciones = 0;

float humedadPct(int crudo) {
  float p = (CRUDO_SECO - crudo) * 100.0f / (CRUDO_SECO - CRUDO_MOJADO);
  return constrain(p, 0.0f, 100.0f);
}

void setup() {
  Serial.begin(115200);
  pinMode(BOTON, INPUT_PULLUP);
  analogReadResolution(12);                      // 0 a 4095
  analogSetPinAttenuation(HUMEDAD, ADC_11db);    // rango hasta unos 3,1 V
  ledcAttach(LED, 5000, 8);                      // 5 kHz, 8 bits: codigo de 0 a 255
  Serial.println("Monitor de plantas: capitulo 2");
}

void loop() {
  unsigned long ahora = millis();

  // 1) Boton con antirrebote: se acepta un nivel cuando lleva 20 ms estable
  int lectura = digitalRead(BOTON);
  if (lectura != ultimaLectura) { cambioMs = ahora; ultimaLectura = lectura; }
  if ((ahora - cambioMs) >= REBOTE_MS && lectura != estadoBoton) {
    estadoBoton = lectura;
    if (estadoBoton == LOW) {
      pulsaciones++;
      Serial.printf("boton: %lu pulsaciones\n", pulsaciones);
    }
  }

  // 2) Cada 500 ms: leer la humedad y mover el brillo del LED
  static unsigned long ultimoMs = 0;
  if (ahora - ultimoMs >= 500) {
    ultimoMs = ahora;
    int crudo = analogRead(HUMEDAD);
    float h = humedadPct(crudo);
    int duty = map(crudo, 0, 4095, 0, 255);
    ledcWrite(LED, duty);
    Serial.printf("humedad: crudo=%d  %.1f %%  brillo=%d\n", crudo, h, duty);
  }
}
```

### Práctica (en el navegador): En Wokwi, conecta un potenciómetro a una entrada analógica y un LED a una salida PWM, y haz que el brillo siga al potenciómetro

Parte del proyecto del capítulo 1 (LED en el GPIO 2 con 220 Ω). Necesitas, además del botón de la práctica anterior, el potenciómetro y el analizador lógico.

1. En `diagram.json`, agrega estas piezas a `parts` y estas conexiones a `connections` (el botón del GPIO 14 ya está de la práctica anterior):

```
{ "type": "wokwi-potentiometer", "id": "humedad", "top": -120, "left": -160, "attrs": {} },
{ "type": "wokwi-logic-analyzer", "id": "la", "top": 120, "left": -100, "attrs": {} }

[ "humedad:VCC", "esp:3V3", "red", [] ],
[ "humedad:GND", "esp:GND.1", "black", [] ],
[ "humedad:SIG", "esp:34", "orange", [] ],
[ "la:D2", "esp:2", "green", [] ],
[ "la:GND", "esp:GND.1", "black", [] ]
```

2. Pega en `sketch.ino` el programa de «El monitor de plantas lee el sensor de humedad del suelo» y ejecútalo.
3. Gira la perilla del potenciómetro de un extremo al otro con el ratón. Anota el crudo en cada extremo y el crudo que da el 50 % de humedad (cerca de 2300).
4. Detén la simulación. El navegador descarga `wokwi-logic.vcd` (VCD, *Value Change Dump*, un archivo que guarda cuándo cambió cada señal). Ábrelo en [PulseView](https://sigrok.org/wiki/PulseView) (en el menú junto a «Open», «Import Value Change Dump data…»; en el cuadro de opciones sube el factor de submuestreo a 50, como recomienda la guía de Wokwi, para que no use tanta memoria), o en GTKWave.
5. Mide con los cursores el periodo de la señal del canal D2 y el tiempo que está en alto, con la perilla en dos posiciones distintas.

**Qué observar:** el brillo del LED sube y baja con la perilla; la consola imprime el crudo (de 0 a 4095 en el simulador, de forma lineal según el giro) con su porcentaje de humedad. En el analizador, la señal del GPIO 2 es un tren de pulsos de **periodo constante de 200 µs** (5 kHz) cuyo tiempo en alto cambia: con el crudo cerca de 2048 el ciclo de trabajo es de cerca del 50 % (unos 100 µs en alto), y con el crudo cerca de 0 o de 4095 el pin queda casi todo el tiempo en bajo o en alto. Eso es PWM: el voltaje no cambia, cambia el reparto del tiempo.

> **En la práctica.** **Dónde vive esto hoy.** Cada vez que atenúas la pantalla de un teléfono, una lámpara regulable o el ventilador de un computador, hay un PWM. Medir el nivel de una batería es leer un ADC a través de un divisor de voltaje; medir una temperatura con un termistor, también. Y los botones se limpian de rebote en software o con un circuito integrado dedicado. Las bibliotecas (`digitalWrite`, `analogRead`, `ledcWrite`) son una capa fina sobre los registros de esta sección.

## La idea clave

Para el programa, el mundo físico son direcciones: un registro de GPIO es un conjunto de interruptores donde una escritura sube o baja pines, y un botón con *pull-up* da un 0 al presionarlo y un 1 al soltarlo, con unos milisegundos de rebote que el *software* debe filtrar. El ADC traduce un voltaje en un código de $n$ bits, con un escalón de $V_{ref}/2^n$ y un error de medio escalón; el PWM simula un voltaje intermedio con un ciclo de trabajo, $V_{prom} = D\cdot V_{DD}$. Y los pines tienen límites: 3,3 V, pocas decenas de miliamperios y ninguna carga de potencia. Para el código, el mundo físico son direcciones de memoria: leer un registro es medir y escribirlo es actuar.

## Pruébate

### Pruébate

- **¿Qué valor escribes en `GPIO_OUT_W1TC_REG` para apagar solo el pin 25, y qué pasa con los demás pines?**
  Respuesta: `1u << 25` = `0x02000000`. Solo se limpia el bit 25; los demás, que se escriben con 0, no cambian. Por eso `W1TC` evita leer antes de escribir.
- **Un botón con `INPUT_PULLUP` está presionado. ¿Qué corriente circula por la resistencia de 45 kΩ y qué lee `digitalRead`?**
  Respuesta: 3,3 / 45.000 = 73 µA (0,073 mA); `digitalRead` da `LOW`.
- **Un ADC de 10 bits con $V_{ref}$ = 3,3 V mide 1,000 V. ¿Qué código entrega y cuánto vale un escalón?**
  Respuesta: El escalón es 3,3 / 1.024 = 3,22 mV y el código es ⌊1,000 / 3,3 · 1.024⌋ = ⌊310,3⌋ = 310.
- **Con PWM de 8 bits y 5 kHz, ¿qué código da un ciclo de trabajo del 75 % y cuánto dura el pulso en alto?**
  Respuesta: 0,75 · 256 = 192; el periodo es de 200 µs y el pulso en alto, de 150 µs; el voltaje promedio es 0,75 · 3,3 = 2,48 V.
- **Un filtro de rebote de 50 ms en un botón que alguien pulsa durante 30 ms, ¿qué hace?**
  Respuesta: Ignora la pulsación: la señal no llega a estar estable 50 ms en el nivel presionado.
- **Con la calibración del curso, ¿qué humedad corresponde a una lectura cruda de 2660?**
  Respuesta: (3200 − 2660) / 1800 · 100 = 30 %: es el umbral de encendido del riego del capítulo 4.
- **¿Por qué el sensor de humedad del monitor va en el GPIO 34 y no en uno del ADC2?**
  Respuesta: Porque con el Wi-Fi encendido la radio usa el ADC2 y no se puede leer; el ADC1 (GPIO 32 a 39) sí.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un disparador de Schmitt y por qué se usa junto a un filtro RC para limpiar el rebote?
   Pista: busca «Schmitt trigger hysteresis debounce RC».
2. ¿Por qué el ADC del ESP32 no es lineal y cómo mejora la calibración de fábrica guardada en las eFuses (`analogReadMilliVolts`)?
   Pista: busca «ESP32 ADC calibration eFuse Vref».
3. ¿Qué es el sobremuestreo (*oversampling*) y cómo permite ganar bits de resolución promediando lecturas?
   Pista: busca «oversampling and decimation ADC extra bits».
4. ¿Cómo se calcula una tabla de corrección gamma de 256 entradas para un PWM de 8 bits y qué exponente se usa de ordinario?
   Pista: busca «LED PWM gamma lookup table 2.2 Arduino».
5. ¿Qué decide el nivel de cada pin de arranque del ESP32 (GPIO 0, 2, 5, 12 y 15) y por qué conviene tener cuidado con el GPIO 12?
   Pista: busca «ESP32 strapping pins MTDI flash voltage».

## Para saber más

### Para saber más

- [Hoja de datos del ESP32](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf) · niveles lógicos, corrientes y pines con funciones especiales, en inglés
- [Arduino-ESP32: API del ADC](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/adc.html) · API (Application Programming Interface, interfaz de programación) con atenuación, resolución y calibración, en inglés
- [Arduino-ESP32: API de LEDC (PWM)](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/ledc.html) · ledcAttach y ledcWrite, en inglés
- [Wokwi: botón (wokwi-pushbutton) y su rebote](https://docs.wokwi.com/parts/wokwi-pushbutton) · cómo simula el simulador el rebote, en inglés
- [Wokwi: analizador lógico](https://docs.wokwi.com/guides/logic-analyzer) · del VCD a PulseView, en inglés
- [Ganssle, A Guide to Debouncing](http://www.ganssle.com/debouncing.htm) · la comparación clásica de métodos de antirrebote, en inglés
