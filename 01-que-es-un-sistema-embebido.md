---
titulo: "Qué es un sistema embebido"
curso: "Sistemas embebidos e IoT"
posicion: "Capítulo 01 de 11"
url: https://aaramirez.github.io/sistemas-embebidos/01-que-es-un-sistema-embebido.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es un sistema embebido

*En una casa hay decenas de computadores que nadie llama computadores: el que decide cuándo dejar de calentar la plancha, el del control remoto, el del medidor de luz. Casi todos son un solo chip, el microcontrolador, con su memoria y sus puertos dentro, programado para hacer una cosa y vivir años con una batería o con unos pocos vatios. Este capítulo explica qué lo distingue de un computador de escritorio, qué familias de chips se usan hoy, cómo se ve su memoria desde el programa, cómo viaja el código desde tu laptop hasta la placa y por qué el programa corre sin sistema operativo, dentro de un bucle que no termina. Al final se enciende la primera pieza del monitor de plantas que recorre el curso: un ESP32 con un LED que parpadea.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-embebidos/01-que-es-un-sistema-embebido.html.

El material de Computación está en proceso de curado: puede tener errores.

**El hilo del curso.** Durante once capítulos vas a construir un solo aparato, un **monitor de plantas**: una placa con un sensor de humedad del suelo, uno de temperatura y otro de luz, una pantalla pequeña, una tarjeta de memoria y una bomba de riego que avisa a la nube cuándo regar. Todo corre en un simulador gratuito en el navegador, [Wokwi](https://wokwi.com), sin comprar nada. La pieza de este capítulo es la más pequeña posible: la placa y un LED de estado en el GPIO 2 (*General Purpose Input/Output*, entrada y salida de propósito general: un pin que el programa controla) que parpadea. Los capítulos [2](https://aaramirez.github.io/sistemas-embebidos/02-entradas-y-salidas.html) y [3](https://aaramirez.github.io/sistemas-embebidos/03-interrupciones-y-temporizadores.html) le agregan el sensor, el botón y las interrupciones.

Si ya programas en C o en Python, lo nuevo no es el lenguaje: es que ahora el programa vive dentro de una cosa, con una memoria contada en kilobytes, una batería y un plazo que cumplir.

## Un computador dentro de otra cosa: restricciones de costo, energía, tamaño y tiempo

> **Imagínalo así.** La caja de cambios de un auto no tiene pantalla ni teclado, pero decide en milisegundos cuándo cambiar de marcha, y el dueño del auto jamás la «programa». Un sistema embebido es eso: un pequeño cerebro escondido dentro de un producto, dedicado a una sola tarea, que el usuario ni sabe que existe.

Un **sistema embebido** (*embedded system*, sistema empotrado) es un computador dedicado a una función concreta dentro de un producto más grande: la lavadora, el control remoto, el medidor de luz, el sensor de la puerta del garaje, el router de la casa. Se llama *embebido* porque está metido dentro del objeto. Tiene procesador, memoria y programa, como cualquier computador, pero su diseño parte de cuatro restricciones que en un computador de escritorio casi no se sienten:

- **Costo.** Si el producto se vende por millones, un chip que cuesta unos centavos de dólar más ya es una decisión de negocio. Por eso se usa el chip más pequeño que cumpla.
- **Energía.** Muchos funcionan con una batería o con un panel solar pequeño y deben durar meses o años. Una pila de botón CR2032 guarda unos 225 mAh (el valor exacto depende del fabricante). Un dispositivo que gasta 10 µA (0,01 mA, el consumo en sueño profundo que da la hoja de datos del ESP32) la agotaría en 225 / 0,01 = 22.500 horas, unos 2,6 años, si no hubiera autodescarga. Con 1 mA, en 225 horas: nueve días. Por eso aquí cada miliamperio cuenta (el capítulo [6](https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html) lo mide con cuidado).
- **Tamaño.** Cabe en una placa del tamaño de un dedo, detrás de un botón o dentro de una etiqueta.
- **Tiempo.** El mundo no espera. Un control de frenos debe responder antes de un plazo, no «lo más rápido que pueda». Es el tema del capítulo [5](https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html).

A estas cuatro se suma una quinta, menos visible: **no hay quien lo arregle en persona**. Un microcontrolador instalado en el campo no tiene teclado, y si su programa falla alguien debe viajar a reiniciarlo. De ahí salen el perro guardián del capítulo 3 y las actualizaciones remotas del capítulo [10](https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html).

## Microcontrolador frente a microprocesador: todo en un chip

Un computador de escritorio es una colección de chips separados en una placa: el procesador (el **microprocesador**, *microprocessor*, MPU) hace las cuentas, pero la memoria RAM son otros chips, el almacenamiento es un disco aparte y cada cosa que se conecta pasa por un controlador propio. El sistema operativo (Linux, Windows) vive en el disco y se carga a la RAM cada vez que enciendes.

Un **microcontrolador** (*microcontroller unit*, MCU) mete casi todo eso dentro de **un solo chip**: uno o dos núcleos de procesador, memoria de programa, memoria de trabajo y los **periféricos** (*peripherals*), los bloques que hablan con el mundo exterior: pines de entrada y salida, convertidores analógico-digitales, generadores de pulsos, puertos serie, temporizadores, a veces la radio. Cuando además trae radio, memoria y varios procesadores se le suele llamar **sistema en un chip** (*system on a chip*, SoC); el ESP32 de este curso es de esos.

*Diagrama: **Dos formas de armar un computador.** A la izquierda, el microprocesador necesita chips de memoria, almacenamiento y controladores alrededor, unidos por buses en una placa. A la derecha, el microcontrolador ESP32 trae dentro de su chip los núcleos (CPU, *central processing unit*, unidad central de proceso), la ROM (*read-only memory*, memoria de solo lectura) de 448 KB, la SRAM (*static random-access memory*, memoria de acceso aleatorio estática) de 520 KB y los periféricos; solo la memoria flash va aparte, pero dentro del mismo módulo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/01-que-es-un-sistema-embebido.html#01-diagrama-1))

La diferencia se nota en cinco cosas:

|  | Microprocesador | Microcontrolador |
|---|---|---|
| Qué trae el chip | Solo la CPU y sus cachés | CPU, memoria y periféricos |
| Memoria | RAM externa de gigabytes | Kilobytes a unos cientos de kilobytes, dentro del chip |
| Sistema operativo | Casi siempre uno completo (Linux, Android) | Ninguno o uno mínimo (un RTOS, *real-time operating system*, sistema operativo de tiempo real) |
| Arranque | Segundos | Milisegundos |
| Gestión de memoria | Memoria virtual con MMU (*memory management unit*, unidad de gestión de memoria) | Normalmente sin MMU: las direcciones son físicas |

La memoria virtual y las cachés de un microprocesador son tema de [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html). Aquí importa lo que **falta** en un microcontrolador: sin memoria virtual, un puntero es una dirección real del chip, y un error de tu programa puede pisar el registro de un periférico. A cambio, el tiempo de cada instrucción es predecible.

Un poco de historia, para ubicarse. El Intel 4004 (1971) fue el primer microprocesador comercial. Poco después se empezó a poner CPU, memoria y puertos en un solo chip: el TMS1000 de Texas Instruments (1974) se cita a menudo como el primer microcontrolador, y el Intel 8051 (1980) fue tan popular que sigue vendiéndose, en versiones modernas, cuatro décadas después. Un microcontrolador de hoy es más potente que muchos computadores de escritorio de los años ochenta y puede costar menos que un café.

## Familias de hoy: AVR (Arduino), ARM Cortex-M, ESP32 y RISC-V

Hay miles de modelos, pero la mayoría cae en cuatro familias. Las cifras son órdenes de magnitud típicos; cada modelo varía.

| Familia | Nace | Bits y reloj típicos | Memoria típica | Se usa para |
|---|---|---|---|---|
| **AVR** (Atmel, hoy Microchip), en las placas Arduino clásicas | 1996 (Arduino, 2005) | 8 bits, 16 MHz | ATmega328P: 32 KB de flash y 2 KB de RAM | Aprender, proyectos pequeños |
| **ARM Cortex-M** (Cortex-M3: 2004) | 2004 | 32 bits, de decenas a unos cientos de MHz | Cientos de KB de flash y de decenas a cientos de KB de RAM | Industria, automóviles, electrodomésticos |
| **ESP32** (Espressif; el ESP8266 salió en 2014 y el ESP32 en 2016) | 2016 | 32 bits, hasta 240 MHz, uno o dos núcleos | 520 KB de SRAM y flash externa de 4 MB o más | IoT con Wi-Fi y Bluetooth |
| **RP2040** (Raspberry Pi) | 2021 | Dos núcleos Cortex-M0+, 133 MHz | 264 KB de SRAM, flash externa | Aficionados y productos de bajo costo |
| **RISC-V** (por ejemplo ESP32-C3) | 2010 (Berkeley) | 32 bits | Como un Cortex-M pequeño | Alternativa abierta a ARM |

**ARM** vende diseños de procesador con licencia, y los fabricantes de chips (STMicroelectronics, NXP, Texas Instruments, Nordic y otros) los rodean de sus periféricos. **RISC-V**, en cambio, es una arquitectura de instrucciones abierta: cualquiera puede fabricar un procesador sin pagar licencia, y Espressif ya la usa en varios chips (como el ESP32-C3). Para quien programa, la diferencia aparece poco: el compilador esconde el juego de instrucciones. Lo que sí cambia es qué periféricos trae el chip y cuánta memoria tiene.

Este curso usa el **ESP32 original** (dos núcleos Xtensa LX6 de hasta 240 MHz, 448 KB de ROM, 520 KB de SRAM, Wi-Fi 802.11 b/g/n y Bluetooth) por tres razones: trae Wi-Fi, que el monitor necesita desde el capítulo 8; es barato, y Wokwi lo simula muy bien. Todo lo que aprendas se traslada a otra familia cambiando nombres de registros y de bibliotecas.

## El mapa de memoria: flash, RAM y periféricos

> **Imagínalo así.** Imagina una calle larga donde cada casa tiene un número. Detrás de algunas puertas hay bodegas donde solo se lee (la memoria flash); detrás de otras, escritorios donde se anota y se borra (la RAM); y detrás de otras hay ventanillas de máquinas: si dejas una nota en la ventanilla número 17, una máquina se enciende. Para quien programa, todo es lo mismo: ir a una dirección. El **mapa de memoria** es el plano de esa calle.

El procesador solo sabe leer y escribir en direcciones. Un microcontrolador pone **memoria y periféricos en el mismo espacio de direcciones**: algunas direcciones son bytes de memoria y otras son **registros** (*registers*) de un periférico. A esto se le llama **entrada y salida mapeada en memoria** (*memory-mapped I/O*) y es la idea central del capítulo [2](https://aaramirez.github.io/sistemas-embebidos/02-entradas-y-salidas.html). En el ESP32 (según la hoja de datos y los encabezados de ESP-IDF) el mapa se parece al de la figura:

*Diagrama: **El mapa de memoria del ESP32, sin escala.** Cada fila es una región con su rango de direcciones: dos ventanas a la flash externa (constantes y código), los periféricos (aquí empieza el GPIO, en 0x3FF44000), la SRAM de datos y la de instrucciones, la ROM interna y las dos memorias RTC (*real-time clock*, reloj de tiempo real: la parte del chip que sigue viva durante el sueño profundo) que sobreviven a él.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/01-que-es-un-sistema-embebido.html#01-diagrama-2))

Dentro de tu programa compilado hay **secciones**, y cada una va a una región distinta:

- **`.text`**: las instrucciones. Viven en la flash y la CPU las ejecuta a través de una caché (o desde la IRAM (*instruction RAM*, la RAM de instrucciones), si las marcas para eso, como harás con las rutinas de servicio de interrupción, ISR por *interrupt service routine*, del capítulo 3).
- **`.rodata`**: las constantes y las cadenas de texto. También en la flash.
- **`.data`**: las variables globales con un valor inicial (`int contador = 5;`). Su valor inicial está guardado en la flash, dentro de la imagen, y al arrancar el cargador de segunda etapa lo copia a la RAM junto con los demás segmentos.
- **`.bss`**: las variables globales sin valor inicial (`int tabla[100];`). No ocupan flash: la aplicación, al arrancar, solo pone en cero esa zona de la RAM.
- **El montículo** (*heap*), de donde sale la memoria dinámica (`malloc`), y **las pilas** (*stacks*), una por cada tarea, donde viven las variables locales y las direcciones de retorno.

Así, `const char *msg = "riego";` guarda la cadena en la flash, y `int tabla[100];` consume 400 bytes de RAM aunque nada los llene. En un AVR de 2 KB de RAM, esa tabla sería la quinta parte de toda la memoria; en el ESP32 es una gota, pero la RAM sigue siendo el recurso escaso: los kilobytes que sobren después del enlace son todo lo que tienen el montículo y las pilas. Si `.data` más `.bss` no caben, el enlazador se detiene antes de grabar nada; si el montículo se agota **mientras corre**, nadie te avisa hasta que `malloc` devuelve `NULL`.

> **Laboratorio interactivo: Mapa de memoria de un microcontrolador: pasa el cursor por cada región y mira qué vive ahí y cuánto ocupa el programa**
>
> Toca (o recorre con el teclado) cada región del ESP32 para leer qué vive ahí: el rango de direcciones sale de ESP-IDF y de la hoja de datos, y los tamaños no están a escala. Debajo, mueve los cuatro deslizadores o elige un programa de ejemplo (sus tamaños son ilustrativos, no los de un programa real) para ver cuánto ocupa de la partición de la aplicación (1.280 KB, la de la configuración predeterminada de Arduino-ESP32) y de la SRAM de datos (320 KB en total, de los cuales las variables estáticas, `.data` y `.bss`, solo pueden usar unos 160 KB: el resto únicamente sirve de montículo). Con «Blink» usa 302 KB de flash (23,6 %) y 22 KB de RAM (6,9 %); con «Wi-Fi y MQTT», 1.078 KB (84,2 %) y 88 KB (27,5 %). El programa de la cámara no cabe en la flash: se pasa por 390 KB, aunque su RAM estática (150 KB) sí cabe y deja 170 KB para el montículo y las pilas. Sube `.bss` por encima de 160 KB menos `.data` y verás que el enlazador se detiene aunque la SRAM total tenga espacio.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/01-que-es-un-sistema-embebido.html#01-lab-1

Ese mismo mapa es el que describe el script de enlace de la sección siguiente. Y de él sale una advertencia que el capítulo 3 retoma: el código de una interrupción conviene dejarlo en la IRAM, porque la flash puede estar ocupada justo cuando hace falta.

## Compilación cruzada, el *firmware* y cómo llega a la placa

> **Imagínalo así.** Escribes una receta en tu cocina de casa, pero se va a cocinar en otra cocina, con otros utensilios y un idioma distinto. Alguien tiene que traducir la receta antes de mandarla. En esta analogía, tu laptop es la cocina donde escribes y traduces, y el chip es la cocina donde se «cocina». La traducción se llama compilación cruzada.

Un **compilador cruzado** (*cross-compiler*) corre en una máquina, el **anfitrión** (*host*: tu laptop, con procesador x86 o ARM), pero genera código para otra, el **destino** (*target*: aquí el procesador Xtensa del ESP32). Hace falta porque el chip es demasiado pequeño para compilar su propio programa. El recorrido completo, para el programa que parpadea un LED:

1. **Compilar.** El compilador (`xtensa-esp32-elf-g++`, de la familia GCC) traduce cada archivo fuente a un **archivo objeto** (*object file*, `.o`) con instrucciones del ESP32.
2. **Enlazar.** El **enlazador** (*linker*) junta tu objeto con el núcleo Arduino-ESP32, FreeRTOS y los controladores, y rellena las direcciones pendientes. Lo guía un **script de enlace** (*linker script*) que conoce el mapa de memoria: dónde empieza la flash y la SRAM, y qué sección va a cada una. Resultado: un archivo `.elf`, con los símbolos y las direcciones.
3. **Generar la imagen.** La herramienta `esptool` convierte el `.elf` en una **imagen** `.bin`: una cabecera, los segmentos que hay que copiar a cada dirección y una suma de verificación.
4. **Grabar.** Por el puerto USB-serie de la placa, el modo de descarga de la ROM recibe la imagen y la escribe en la flash externa. Los desplazamientos habituales en un ESP32 son: cargador en `0x1000`, tabla de particiones en `0x8000` y la aplicación en `0x10000`.
5. **Arrancar.** Al reiniciar, la ROM carga el **cargador de arranque** (*bootloader*); este lee la tabla de particiones, carga en la RAM los segmentos de la imagen (entre ellos `.data`) y salta a tu aplicación, que limpia `.bss`, inicia FreeRTOS y llama a `setup()`.

*Diagrama: **De tu código a la placa.** Arriba, la cadena de compilación cruzada, de `sketch.ino` a `firmware.bin`. En medio, cómo queda la memoria flash tras grabar: cargador, tabla de particiones, datos y aplicación, con sus desplazamientos. Abajo, el orden de arranque: ROM, cargador, aplicación, `setup()` y `loop()`.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/01-que-es-un-sistema-embebido.html#01-diagrama-3))

El resultado se llama ***firmware*** (*firmware*, programa residente): el software que vive en la memoria no volátil del producto y que forma parte de él. A diferencia de una aplicación, no se «instala» ni se cierra: es lo que el aparato **es** cada vez que se enciende. En Wokwi todo esto ocurre por ti: el simulador compila en la nube y carga el mismo `.bin` dentro de un ESP32 emulado, así que el recorrido se parece al real excepto el cable USB.

> **Laboratorio interactivo: Del código a la placa: sigue el *blink* del compilador cruzado al binario, a la *flash* y al pin que cambia**
>
> Recorre los siete pasos con los botones numerados o con «Anterior» y «Siguiente»: en cada uno se explica qué hace la etapa y se muestra el comando o el código que la representa. En el último paso, «Iniciar» anima el pin GPIO 2 y el LED; mueve el valor de `delay()` y mira el periodo y la frecuencia de parpadeo. Con `delay(500)` el pin cambia cada 500 ms, el periodo es de 1.000 ms y el LED parpadea a 1 Hz; con `delay(50)`, el periodo es de 100 ms y la frecuencia, 10 Hz.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/01-que-es-un-sistema-embebido.html#01-lab-2

## Programar sin sistema operativo: el bucle principal (*superloop*)

> **Imagínalo así.** Un vigilante hace su ronda sin parar: revisa la puerta 1, la puerta 2, la caldera, y vuelve a empezar. Si se queda diez minutos conversando en la puerta 1, nadie revisa las demás en ese tiempo. Un programa sin sistema operativo es ese vigilante, y cada conversación larga es un `delay()`.

Un programa embebido sencillo no tiene un sistema operativo que reparta el tiempo entre programas. Tiene **dos funciones**: una que corre una vez al arrancar (en Arduino, `setup()`) y un **bucle principal** (*main loop* o *superloop*, `loop()`) que corre para siempre: leer entradas, decidir, actuar y volver a empezar. En el ESP32 hay un detalle: el núcleo Arduino ya corre encima de FreeRTOS, y tu `loop()` es una tarea (llamada `loopTask`) que el sistema invoca una y otra vez; para ti, el efecto es el mismo que si fuera todo el programa.

El bucle principal es fácil de entender y de depurar, y alcanza para muchos aparatos. Su límite es el tiempo de **respuesta**: un evento que llega mientras el bucle está ocupado espera a que termine la pasada. El peor caso es la duración de la pasada más larga. Con un `delay(500)`, el botón se lee una vez cada 500 ms y una pulsación puede tardar casi 500 ms en atenderse. La solución sin salir del bucle es **no bloquear**: en lugar de esperar, consultar el reloj y actuar solo cuando toca.

```
const int LED = 2;
unsigned long ultimo = 0;
bool encendido = false;

void setup() {
  pinMode(LED, OUTPUT);
}

void loop() {
  unsigned long ahora = millis();
  if (ahora - ultimo >= 500) {   // ¿pasaron 500 ms? Funciona aunque millis() dé la vuelta
    ultimo = ahora;
    encendido = !encendido;
    digitalWrite(LED, encendido);
  }
  // aquí cabe leer el botón, medir un sensor, etc., sin esperar
}
```

*Diagrama: **Cuánto tarda el bucle en atender un botón.** Arriba, con `delay(500)` el procesador no hace nada útil durante la espera: una pulsación a los 120 ms se atiende a los 500 ms, tras 380 ms. Abajo, con pasadas cortas del bucle que consultan `millis()`, la misma pulsación se atiende en menos de 2 ms.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/01-que-es-un-sistema-embebido.html#01-diagrama-4))

El bucle principal sigue siendo secuencial: si una tarea tarda 20 ms, durante esos 20 ms nada más corre. Cuando eso no basta se agregan **interrupciones** (capítulo [3](https://aaramirez.github.io/sistemas-embebidos/03-interrupciones-y-temporizadores.html), el «primer plano» frente al «fondo» del bucle) y, cuando hay varias tareas con plazos, un sistema operativo de tiempo real (capítulo [5](https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html)). La planificación en general está en [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/05-planificacion.html); el capítulo 5 la lleva al tiempo real.

## Arduino, MicroPython, ESP-IDF y Zephyr: niveles de abstracción

El mismo parpadeo se puede escribir en capas distintas. Cuanto más arriba, más rápido se escribe y menos se controla.

| Nivel | Qué es | Lenguaje | Cuándo conviene |
|---|---|---|---|
| **Arduino-ESP32** | Biblioteca sencilla (`digitalWrite`, `delay`) encima de ESP-IDF | C++ | Aprender, prototipos; es lo que usa este curso |
| **MicroPython** | Intérprete de Python en el chip, con consola interactiva | Python | Probar ideas rápido; usa más memoria y es más lento |
| **ESP-IDF** | El *framework* oficial de Espressif: FreeRTOS, controladores y herramientas de configuración | C (y C++) | Productos; acceso a todo el chip |
| **Zephyr** | Sistema operativo de tiempo real de la Linux Foundation (2016) para cientos de placas | C | Productos que deben correr en muchos chips distintos |

Los cuatro hacen lo mismo con el pin 2. En Arduino:

```
void setup() { pinMode(2, OUTPUT); }
void loop()  { digitalWrite(2, HIGH); delay(500); digitalWrite(2, LOW); delay(500); }
```

En MicroPython:

```
from machine import Pin
import time

led = Pin(2, Pin.OUT)
while True:
    led.value(not led.value())
    time.sleep(0.5)
```

En ESP-IDF, donde el programa empieza en `app_main` y la espera es una tarea de FreeRTOS:

```
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/gpio.h"

void app_main(void) {
    gpio_set_direction(GPIO_NUM_2, GPIO_MODE_OUTPUT);
    int nivel = 0;
    while (1) {
        nivel = !nivel;
        gpio_set_level(GPIO_NUM_2, nivel);
        vTaskDelay(pdMS_TO_TICKS(500));
    }
}
```

Y en Zephyr, donde el LED no se nombra por su pin sino por un alias de una descripción de la placa (el árbol de dispositivos, *devicetree*):

```
#include <zephyr/kernel.h>
#include <zephyr/drivers/gpio.h>

static const struct gpio_dt_spec led = GPIO_DT_SPEC_GET(DT_ALIAS(led0), gpios);

int main(void) {
    gpio_pin_configure_dt(&led, GPIO_OUTPUT_ACTIVE);
    while (1) {
        gpio_pin_toggle_dt(&led);
        k_msleep(500);
    }
    return 0;
}
```

Fíjate en lo que cambia y en lo que no: la lógica (invertir, esperar, repetir) es idéntica. Lo que cambia es cuánta máquina ves: Arduino esconde la configuración del pin, ESP-IDF te la entrega, MicroPython la esconde dentro de un intérprete que gasta memoria y ciclos, y Zephyr te obliga a describir el hardware. El curso empieza en Arduino-ESP32 porque se ve en Wokwi sin instalar nada, y a lo largo de los capítulos baja a los registros y sube a FreeRTOS cuando hace falta.

## El monitor de plantas: el plan del curso y el primer LED que parpadea

El monitor crece una pieza por capítulo, y cada capítulo **parte del proyecto del anterior**:

*Diagrama: **El plan del curso y el primer montaje.** A la izquierda, el circuito de este capítulo: el GPIO 2 del ESP32 pasa por una resistencia de 220 Ω al LED verde y vuelve a GND. A la derecha, los once capítulos con la pieza que cada uno le agrega al monitor de plantas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/01-que-es-un-sistema-embebido.html#01-diagrama-5))

**Por qué 220 Ω.** Un LED no limita su propia corriente: sin resistencia, tomaría toda la que el pin pudiera dar y se quemaría, o dañaría el pin. Con una caída típica de unos 2 V en un LED verde (varía con el modelo), la resistencia debe absorber el resto de los 3,3 V del pin: $R = (3{,}3 - 2{,}0)/I$. Con 220 Ω, $I = 1{,}3 / 220 \approx 5{,}9$ mA: brilla bien y está muy por debajo de lo que un pin del ESP32 puede entregar (la hoja de datos da 40 mA como valor típico de corriente de salida con la salida a su máxima fuerza; el capítulo [2](https://aaramirez.github.io/sistemas-embebidos/02-entradas-y-salidas.html) detalla los límites).

**El archivo `diagram.json`.** Wokwi describe el circuito en un archivo de texto con las piezas y las conexiones. El de este capítulo, con los mismos identificadores que usará el curso entero:

```
{
  "version": 1,
  "author": "Curso Sistemas embebidos e IoT",
  "editor": "wokwi",
  "parts": [
    { "type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {} },
    { "type": "wokwi-led", "id": "led1", "top": -60, "left": 160, "attrs": { "color": "green" } },
    { "type": "wokwi-resistor", "id": "r1", "top": 20, "left": 150, "rotate": 90, "attrs": { "value": "220" } }
  ],
  "connections": [
    [ "esp:TX", "$serialMonitor:RX", "", [] ],
    [ "esp:RX", "$serialMonitor:TX", "", [] ],
    [ "esp:2", "r1:1", "green", [] ],
    [ "r1:2", "led1:A", "green", [] ],
    [ "led1:C", "esp:GND.1", "black", [] ]
  ],
  "dependencies": {}
}
```

### Práctica (en el navegador): Abre un proyecto ESP32 en Wokwi, conecta un LED con su resistencia y haz que parpadee

Necesitas un navegador; no hace falta cuenta ni instalar nada. El curso recomienda guardar una copia local de cada capítulo, porque sin cuenta lo que Wokwi guarda solo se encuentra en ese mismo navegador y equipo.

1. Abre [wokwi.com/projects/new/esp32](https://wokwi.com/projects/new/esp32). El proyecto nuevo trae un ESP32 y un programa de ejemplo.
2. En la pestaña `diagram.json`, reemplaza el contenido por el del apartado anterior. El LED y la resistencia aparecen conectados al pin 2.
3. En la pestaña `sketch.ino`, reemplaza el contenido por este programa y presiona el botón verde de iniciar:

```
// embebidos/cap01/sketch.ino: el monitor de plantas, capítulo 1
const int LED = 2;                       // LED de estado, con resistencia de 220 ohm

void setup() {
  Serial.begin(115200);
  pinMode(LED, OUTPUT);
  Serial.println("Monitor de plantas: capitulo 1");
  Serial.printf("Chip: %s, %u nucleo(s) a %lu MHz\n", ESP.getChipModel(), (unsigned)ESP.getChipCores(), (unsigned long)ESP.getCpuFreqMHz());
  Serial.printf("Flash del chip: %lu bytes\n", (unsigned long)ESP.getFlashChipSize());
  Serial.printf("Tamano del programa: %lu bytes\n", (unsigned long)ESP.getSketchSize());
  Serial.printf("Monticulo: %lu bytes en total, %lu libres\n", (unsigned long)ESP.getHeapSize(), (unsigned long)ESP.getFreeHeap());
}

void loop() {
  digitalWrite(LED, HIGH);
  delay(500);
  digitalWrite(LED, LOW);
  delay(500);
}
```

4. Crea la carpeta del curso y guarda ahí una copia de los dos archivos:

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force -Path "$HOME\embebidos\cap01"

# macOS y Linux
mkdir -p ~/embebidos/cap01
```

5. Cambia `delay(500)` por `delay(100)`, vuelve a ejecutar y observa el LED. Después deja `delay(500)`.

**Qué observar:** el LED verde parpadea una vez por segundo (500 ms encendido y 500 ms apagado). La consola serie (a 115200 baudios) imprime el modelo del chip, sus núcleos y su frecuencia, el tamaño de la flash, el **tamaño del programa** (unos cientos de miles de bytes, una fracción de los 1.310.720 bytes de la partición de la aplicación con la tabla predeterminada de Arduino-ESP32) y el montículo (total y libre). Anota esos números: el valor exacto depende de la versión del núcleo Arduino-ESP32 que use el simulador. Con `delay(100)` el periodo baja a 200 ms y la frecuencia sube a 5 Hz.

> **En la práctica.** **Dónde vive esto hoy.** El router de una casa y el decodificador de televisión llevan un microprocesador con Linux (la primera columna de la tabla); el sensor de la puerta del garaje, el control de la lavadora o el módulo que lee el medidor de energía, un microcontrolador (la segunda). En el ecosistema de IoT lo normal es mezclar: sensores con microcontroladores que hablan con una pasarela con Linux que habla con la nube. Para ver cómo un operador de telecomunicaciones pone su propio equipo en la casa del cliente, mira [Cómo funciona un telco](https://aaramirez.github.io/telco/).

## La idea clave

Un sistema embebido es un computador dedicado, metido dentro de un producto, y su diseño empieza por las restricciones: costo, energía, tamaño y tiempo. El microcontrolador pone la CPU, la memoria y los periféricos en un chip, y sus direcciones forman un solo mapa donde unas son memoria y otras, ventanillas de periféricos. El código se compila de forma cruzada en una laptop, se enlaza según ese mapa y se graba en la flash como *firmware*. En lo más sencillo, lo ejecuta un bucle que no termina, y todo lo que haga ese bucle debe caber en los kilobytes, los miliamperios y los milisegundos del presupuesto. Un sistema embebido se diseña desde sus restricciones: cada byte, cada miliamperio y cada milisegundo cuentan.

## Pruébate

### Pruébate

- **¿Por qué un microcontrolador puede arrancar en milisegundos, y un computador de escritorio tarda segundos?**
  Respuesta: El microcontrolador ya tiene su programa en la flash del propio chip y no necesita cargar un sistema operativo desde un disco a una RAM externa: la ROM salta al cargador y este a la aplicación.
- **En un programa para el ESP32, ¿dónde viven `int contador = 5;`, `int tabla[100];` y `const char *msg = "riego";`?**
  Respuesta: `contador` va en `.data` (su valor inicial se guarda en la flash y se copia a la RAM al arrancar); `tabla` va en `.bss` (400 bytes de RAM que el arranque pone en cero) y la cadena `"riego"` va en `.rodata`, en la flash.
- **Una pila de botón guarda 225 mAh y el dispositivo gasta 0,05 mA en promedio. ¿Cuánto dura, sin contar la autodescarga?**
  Respuesta: 225 / 0,05 = 4.500 horas, es decir, 187,5 días: unos seis meses.
- **Con un bucle que lee el botón y luego hace `delay(500)`, ¿cuánto puede tardar el sistema en atender una pulsación?**
  Respuesta: Casi 500 ms en el peor caso: si el botón se presiona justo después de leerlo, la siguiente lectura es 500 ms después.
- **¿Por qué se llama «cruzada» a la compilación del ESP32?**
  Respuesta: Porque el compilador corre en un procesador (el de tu laptop) y genera código para otro distinto (el Xtensa del chip).
- **Un LED verde cae 2 V y se conecta a un pin de 3,3 V con una resistencia de 330 Ω. ¿Qué corriente pasa?**
  Respuesta: (3,3 − 2,0) / 330 = 3,9 mA: más tenue que con 220 Ω (5,9 mA), pero suficiente para verse.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Para qué sirve el cristal de cuarzo o el oscilador que acompaña a todo microcontrolador, y de dónde sale el reloj de 240 MHz si el cristal de la placa suele ser de 40 MHz?
   Pista: busca «PLL phase-locked loop microcontroller clock».
2. ¿Qué hace el chip USB-serie (CP2102, CH340) que traen las placas de desarrollo y cómo sabe la herramienta de grabación cuándo poner al ESP32 en modo de descarga?
   Pista: busca «ESP32 auto program DTR RTS EN GPIO0».
3. ¿Qué diferencia hay entre una arquitectura Harvard y una von Neumann, y por qué en un AVR las constantes ocupan RAM salvo que uses `PROGMEM`?
   Pista: busca «Harvard architecture PROGMEM».
4. ¿Cómo funciona una memoria flash NOR y por qué soporta «solo» decenas de miles de ciclos de borrado?
   Pista: busca «NOR flash erase cycles endurance».
5. ¿Qué pasa si en un *linker script* dos secciones quedan solapadas en la misma región de memoria, y cómo lo detecta el enlazador?
   Pista: busca «GNU ld linker script MEMORY SECTIONS».

## Para saber más

### Para saber más

- [Lee y Seshia, Introduction to Embedded Systems: A Cyber-Physical Systems Approach](https://ptolemy.berkeley.edu/books/leeseshia/) · el libro de referencia, gratuito, en inglés
- [Hoja de datos del ESP32 (Espressif)](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf) · memoria, pines y consumo del chip del curso, en inglés
- [ESP-IDF: tipos de memoria](https://docs.espressif.com/projects/esp-idf/en/v5.3/esp32/api-guides/memory-types.html) · IRAM, DRAM, flash y RTC en el ESP32, en inglés
- [Wokwi: guía del simulador de ESP32](https://docs.wokwi.com/guides/esp32) · qué se simula y qué no, en inglés
- [Documentación de Arduino-ESP32](https://docs.espressif.com/projects/arduino-esp32/en/latest/) · la biblioteca que usa el curso, en inglés
