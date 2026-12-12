---
titulo: "Consumo de energía y vida de la batería"
curso: "Sistemas embebidos e IoT"
posicion: "Capítulo 06 de 11"
url: https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Consumo de energía y vida de la batería

*El monitor ya mide, decide y reparte su trabajo en tareas con plazos. Falta lo que lo separa de un computador de escritorio: tiene que vivir meses con una celda de 18650. Este capítulo convierte miliamperios-hora en días, mira quién gasta la corriente (casi siempre la radio), recorre los modos de sueño del ESP32 con las cifras de su hoja de datos, deduce el ciclo de trabajo (despertar, medir, transmitir y dormir) y su promedio, explica por qué bajar la frecuencia del reloj no siempre ahorra, pasa por la cosecha de energía y deja al monitor durmiendo: 235 días con un ciclo cada 10 minutos, 4 días con uno cada 10 segundos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html.

El material de Computación está en proceso de curado: puede tener errores.

El hilo del curso: el monitor, estructurado en tareas en el [capítulo 5](https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html), pasa de la fuente del escritorio a **una celda 18650 de 2.500 mAh**. La pieza nueva es una **disciplina**: casi todo el tiempo está dormido, despierta, mide, publica y vuelve a dormir. Todas las cifras del capítulo salen de la hoja de datos del ESP32 y de un modelo simple del ciclo; el resultado se puede reproducir con una calculadora.

## Potencia, corriente y capacidad: de miliamperios-hora a días

> **Imagínalo así.** La batería es un tanque de agua y la corriente es el caudal con que lo vacías. Un tanque de 2.500 «mAh» es uno que entrega 2.500 mA durante una hora, o 250 mA durante diez, o 2,5 mA durante mil. Si el caudal no es constante, no importa: lo que cuenta es el **caudal promedio**. Un grifo que gotea siempre gasta menos que uno que se abre a chorro un rato cada hora, si el chorro es lo bastante fuerte.

Cuatro magnitudes bastan. La **corriente** $I$ se mide en amperios (A) o en miliamperios (mA); la **carga** $Q = I\,t$ que se mueve, en miliamperios-hora (mAh) o en miliamperios-segundo (mA·s); la **potencia** $P = V\,I$ en vatios (W); y la **energía** $E = P\,t$ en vatios-hora (Wh) o julios (J). La capacidad de una batería se anuncia en mAh, que es una **carga**: para comparar baterías de voltaje distinto conviene la energía. La celda del curso, de 3,7 V nominales y 2.500 mAh, guarda $3{,}7 \times 2{,}5 = 9{,}25$ Wh, unos 33 kJ.

Con una corriente promedio $I_{prom}$, la duración sale de dividir:

$$
t = \frac{\text{capacidad (mAh)}}{I_{prom}\ (\text{mA})}\ \text{horas}
$$

Y el promedio de un dispositivo que alterna fases con corrientes $I_k$ y duraciones $t_k$ en un periodo $T$ es

$$
I_{prom} = \frac{\sum_k I_k\,t_k}{T}
$$

Las cifras del curso, del modelo con la hoja de datos del ESP32: **medir** 0,5 s a 40 mA; **conectar el Wi-Fi y publicar** 2,0 s a 120 mA en promedio (con picos de 240 mA al transmitir); **dormir** a 10 µA = 0,010 mA el resto del ciclo. Con un ciclo cada 10 minutos (600 s):

$$
Q = 40 \cdot 0{,}5 + 120 \cdot 2{,}0 + 0{,}010 \cdot (600 - 2{,}5) = 20 + 240 + 5{,}975 = 266{,}0\ \text{mA·s}
$$

$$
I_{prom} = \frac{266{,}0}{600} = 0{,}443\ \text{mA} \qquad t = \frac{2.500}{0{,}443} = 5.640\ \text{h} \approx 235\ \text{días}
$$

Tres aprendizajes de una cuenta tan corta. Primero, la corriente dormida (10 µA) casi no pesa: son 6 de 266 mA·s. Segundo, **la radio manda**: 240 de 266, el 90 % de la carga, en solo 2 s de cada 600. Tercero, el periodo entre ciclos pesa mucho: la tabla repite la cuenta con otros periodos.

| Ciclo cada… | Promedio (mA) | Vida |
|---|---|---|
| 10 s | 26,01 | 4 días |
| 1 min | 4,343 | 24 días |
| 10 min | 0,443 | 235 días |
| 1 h | 0,082 | 1.267 días |
| Siempre despierto con Wi-Fi (120 mA) | 120 | **20,8 horas** |

*Diagrama: **Días de batería frente al periodo del ciclo**, en escala logarítmica en los dos ejes. De 10 s a 10 minutos la vida se multiplica por 59; a periodos largos la curva se aplana contra lo que aguanta la celda.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html#06-diagrama-6))

El valor de 1.267 días de la fila de una hora (más de tres años), hay que leerlo con desconfianza: es más de lo que una celda aguanta sin usarse, porque **se autodescarga** (unos pocos por ciento al mes, según la química y la temperatura) y envejece. A periodos largos el modelo se vuelve una cota superior y manda la batería real.

> **Laboratorio interactivo: Presupuesto de batería: ajusta cada cuánto mide y transmite el monitor, la potencia de la radio y la capacidad de la batería, y mira cuántos días dura**
>
> Mueve el periodo del ciclo, el tiempo y la corriente de la conexión Wi-Fi, la capacidad de la celda y el modo de sueño. La lectura da el promedio, los días de vida y cómo se reparte la carga entre medir, transmitir y dormir; la gráfica muestra los días contra el periodo con tu punto marcado. Pruebas guiadas: (1) con los valores iniciales, 235 días; (2) baja el periodo a 10 s: 4 días; (3) deja el periodo en 10 min y cambia el sueño profundo (10 µA) por «placa de desarrollo» (≈ 5 mA): la vida cae a unos 19 días, y el sueño pasa a ser lo que más gasta (más del 90 % de la carga); (4) con 10 µA, reduce la conexión a 1 s: la vida casi se duplica; (5) escoge «siempre despierto»: ya no hay ciclo de trabajo y vive horas.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html#06-lab-1

## Quién consume: CPU, radio, sensores y fugas

Un dispositivo gasta corriente en cuatro lugares, y casi nunca el que uno supone.

- **La CPU** (*Central Processing Unit*, unidad central de procesamiento). El consumo dinámico de un circuito **CMOS** (*Complementary Metal-Oxide-Semiconductor*, semiconductor complementario de metal-óxido, la tecnología de casi todos los chips) crece con la frecuencia y con el cuadrado del voltaje, $P \approx \alpha\,C\,V^2 f$, donde $\alpha$ es la fracción de transistores que conmutan y $C$ la capacidad de la lógica. Con la CPU despierta y la radio apagada, el ESP32 gasta de 20 a 68 mA según la frecuencia (de 80 a 240 MHz) y la carga.
- **La radio.** Es el consumidor dominante. La hoja de datos da 95 a 100 mA al recibir y de 180 a 240 mA al transmitir en Wi-Fi (240 mA en 802.11b a 19,5 dBm). Por eso el tiempo con el Wi-Fi encendido es la variable que más pesa.
- **Sensores y periféricos.** El sensor de humedad capacitivo consume unos mA mientras está alimentado, una pantalla **OLED** (*Organic Light-Emitting Diode*, diodo orgánico emisor de luz) encendida decenas de mA, un LED con una resistencia de 220 Ω, unos 6 mA, y la bobina del relé, unos 70 mA. La táctica es **energizar solo cuando se mide**: alimentar el sensor desde un **GPIO** (*General-Purpose Input/Output*, pin de entrada y salida de propósito general), apagar la pantalla antes de dormir, no dejar el relé activo.
- **Las fugas.** Corrientes pequeñas pero permanentes, que importan porque el sueño ya es de 10 µA. Un divisor de voltaje de 2 × 100 kΩ para medir la batería gasta 3,7 V / 200.000 Ω = 18 µA, **más que el chip dormido**. Una resistencia de *pull-up* de 10 kΩ con la línea en bajo, 3,3 V / 10.000 Ω = 0,33 mA. El regulador de voltaje tiene una **corriente de reposo** propia (*quiescent current*), y las placas de desarrollo traen además un LED de encendido y un chip **USB**-serie (*Universal Serial Bus*, bus serie universal). Resultado típico: **una placa de desarrollo en «sueño profundo» consume miliamperios, no los 10 µA del chip**. Un LED de encendido de 1 mA con un ciclo de 10 minutos baja la vida de 235 a unos 72 días.

Regla de oro: lo que no se mide no se optimiza. Un ajuste de 10 mA en una pantalla que se apaga a los 2 segundos importa menos que un microamperio perdido todo el día.

## Modos de bajo consumo: inactivo, sueño ligero y sueño profundo

> **Imagínalo así.** Los modos de sueño son como apagar la casa para salir. **Modem-sleep**: te vas a otra habitación, la luz del pasillo queda prendida. **Sueño ligero**: sales con la llave en la puerta y la estufa en mínimo; vuelves en un segundo y todo sigue donde estaba. **Sueño profundo**: cortas la corriente general y dejas solo el reloj de pared con pilas; al volver hay que prenderlo todo de nuevo, y solo te acuerdas de lo que dejaste anotado en la nevera.

La hoja de datos del ESP32 (v5.3) define cinco modos de energía:

| Modo | Qué queda encendido | Consumo | Despierta por |
|---|---|---|---|
| **Activo** | CPU y radio | Wi-Fi: de 95 a 240 mA | (es el modo normal) |
| **Modem-sleep** | CPU; radio apagada | de 20 a 68 mA | (la CPU sigue) |
| **Sueño ligero** (*light sleep*) | **RTC** (*Real-Time Clock*, reloj de tiempo real) y su memoria; CPU en pausa, **sin perder la RAM** (*Random-Access Memory*, memoria de acceso aleatorio) | 0,8 mA | temporizador, GPIO, **UART** (*Universal Asynchronous Receiver-Transmitter*, puerto serie asíncrono), Wi-Fi |
| **Sueño profundo** (*deep sleep*) | Solo el RTC, su memoria y los periféricos RTC | **10 µA** (temporizador y memoria RTC); 150 µA con el coprocesador **ULP** (*Ultra-Low-Power coprocessor*, coprocesador de ultra bajo consumo) | temporizador RTC, pines RTC, sensor táctil, ULP |
| **Hibernación** | Solo un temporizador RTC lento | 5 µA | temporizador o pin RTC |

*Diagrama: **Los modos van de cientos de mA a unos µA: un factor de unas 48.000 veces en total.** La escala es logarítmica: de 240 mA transmitiendo a 5 µA en hibernación. Entre un modo y el siguiente el salto es de unas 2 a 40 veces, no siempre un orden de magnitud (del sueño profundo a la hibernación, solo 2). La línea punteada vertical es el promedio del monitor de plantas con un ciclo de 10 minutos, 0,443 mA: más bajo que cualquier modo con la CPU encendida.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html#06-diagrama-1))

Lo que distingue al sueño ligero del profundo es qué se conserva. En el **ligero**, la CPU se detiene y la RAM sigue alimentada: al despertar el programa continúa en la línea siguiente. En el **profundo**, la CPU y la RAM se apagan: al despertar el chip **se reinicia** y el programa arranca desde `setup()`. Lo único que sobrevive es la **memoria RTC** (unos 8 KB lentos en el ESP32), donde se puede guardar un contador o las últimas lecturas con el atributo `RTC_DATA_ATTR`. Dos consecuencias: el sueño profundo sirve para ciclos largos (minutos), y el código ya no tiene un «bucle principal» sino una secuencia que corre de principio a fin.

Una trampa común: `delay(1000)` **no ahorra energía**. Durante el retardo la CPU sigue encendida (dentro de la tarea ociosa de FreeRTOS) y gasta del orden de decenas de mA. Para ahorrar de verdad hay que entrar a un modo de sueño.

## Ciclo de trabajo: despertar, medir, transmitir y dormir

El patrón de un dispositivo a batería es un **ciclo de trabajo** (*duty cycle*): una ráfaga corta de actividad y un largo sueño. La fracción de tiempo despierto es $d = t_{activo}/T$; en el monitor, $2{,}5/600 = 0{,}42\ \%$. La corriente promedio es la mezcla ponderada de las dos corrientes: $I_{prom} = d\,I_{activo} + (1-d)\,I_{sueño}$.

*Diagrama: **El ciclo del monitor con sueño profundo.** El temporizador RTC despierta el chip, que se reinicia; el programa mide 0,5 s a 40 mA, conecta el Wi-Fi y publica 2,0 s a 120 mA, y se duerme 597,5 s a 10 µA. La memoria RTC guarda el contador de ciclos; la RAM no.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html#06-diagrama-2))

La cantidad que importa es el **área bajo la curva de corriente**, porque es la carga (mA·s) que sale de la batería. En la figura, 20 mA·s de medir y 240 de transmitir son el 97,8 % del total en el 0,42 % del tiempo.

*Diagrama: **El perfil de corriente y su área.** A la izquierda, los 2,5 s despierto ampliados: cada rectángulo es corriente por tiempo, y la suma de áreas (260 mA·s) más el sueño (6 mA·s) es la carga de un ciclo. A la derecha, el ciclo completo de 600 s: casi toda la carga viene de menos del 1 % del tiempo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html#06-diagrama-3))

Con esa estructura se ve **qué optimizar**. Es preciso hacer la cuenta, porque la intuición falla:

| Cambio | Carga por ciclo | Vida (ciclo de 10 min) |
|---|---|---|
| Modelo base | 266,0 mA·s | 235 días |
| Sueño de 10 µA a 1 µA | 260,6 mA·s | 240 días (+2 %) |
| Conexión Wi-Fi de 2 s a 1 s | 146,0 mA·s | 428 días (+82 %) |
| Ciclo cada 20 min en vez de 10 | 272,0 mA·s | 460 días (+96 %) |
| Medir 0,25 s en vez de 0,5 s | 256,0 mA·s | 244 días (+4 %) |

Reducir el sueño a una décima casi no cambia nada; acortar el Wi-Fi a la mitad casi duplica la vida. De ahí las técnicas reales: **reconectar rápido** (guardar el canal y el **BSSID** (*Basic Service Set Identifier*, el identificador del punto de acceso concreto, parecido a una dirección MAC) del punto de acceso en la memoria RTC y usar una **IP** fija (*Internet Protocol*, la dirección del dispositivo en la red), lo que acorta la conexión de segundos a una fracción de segundo), **agrupar envíos** (medir cada 10 minutos pero publicar cada hora), **transmitir solo si cambió** el valor y bajar la potencia de transmisión si el alcance sobra. En el [capítulo 8](https://aaramirez.github.io/sistemas-embebidos/08-protocolos-de-iot.html) se verá que cambiar de Wi-Fi a **BLE** (*Bluetooth Low Energy*, Bluetooth de bajo consumo) o a LoRa (*Long Range*, radio de largo alcance y bajo consumo) puede cambiar ese 240 por un número mucho menor.

> **Laboratorio interactivo: Perfil de corriente: la gráfica de un ciclo de trabajo con sus picos al transmitir, y el área que es la energía gastada**
>
> La gráfica muestra la corriente durante los segundos despierto (arriba) y el ciclo completo en una barra (abajo, con su escala real). El área de cada fase es su carga en mA·s. Activa los picos de transmisión: el perfil se vuelve irregular, con picos de 240 mA, pero el **área no cambia**; sí cambia lo que debe soportar la batería (la corriente de pico). Cambia el sueño por «despierto sin Wi-Fi» (30 mA) y mira cómo el sueño pasa a dominar. Pruebas guiadas: (1) con los valores iniciales, 97,8 % de la carga en el 0,42 % del tiempo; (2) activa los picos: el área no cambia; (3) sube la conexión a 4 s: la carga de la radio casi se duplica; (4) escoge «despierto sin Wi-Fi»: el sueño gasta más del 98 % de la carga.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html#06-lab-2

### Práctica (en el navegador): Sueño profundo en Wokwi: despertar por temporizador cada 10 segundos y variables que sobreviven

Parte del proyecto de Wokwi del [capítulo 4](https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html), que ya trae el potenciómetro `humedad` en GPIO 34; basta el ESP32 y ese potenciómetro. Si abres uno nuevo (`https://wokwi.com/projects/new/esp32`), agrega a `diagram.json` esta pieza en `parts` y estas tres líneas en `connections`: `{ "type": "wokwi-potentiometer", "id": "humedad", "top": -120, "left": -160, "attrs": {} }`; `[ "humedad:VCC", "esp:3V3", "red", [] ]`, `[ "humedad:GND", "esp:GND.1", "black", [] ]` y `[ "humedad:SIG", "esp:34", "orange", [] ]`. (La documentación de Wokwi sobre el ESP32 dice que, en sueño profundo, solo se simulan las resistencias de *pull-up* y *pull-down* (las que fijan un pin en alto o en bajo) de los pines RTC, y no trae una guía de sueño profundo: si en tu simulación la placa no despierta, revisa que `sketch.ino` tenga exactamente lo de abajo y anota qué muestra la consola; esa observación también es parte de la práctica.)

1. Reemplaza `sketch.ino` por este programa:

```
// Capítulo 6: sueño profundo con despertar por temporizador
#include "esp_sleep.h"

const uint64_t SUENO_US = 10ULL * 1000000ULL;   // 10 s en microsegundos
RTC_DATA_ATTR int ciclos = 0;                   // vive en la memoria RTC: sobrevive al sueño
int ciclos_ram = 0;                             // vive en la RAM: se pierde

void setup() {
  Serial.begin(115200);
  delay(300);
  ciclos++;
  ciclos_ram++;
  esp_sleep_wakeup_cause_t causa = esp_sleep_get_wakeup_cause();
  Serial.printf("ciclo %d (RTC), %d (RAM) - causa: %s\n", ciclos, ciclos_ram,
                causa == ESP_SLEEP_WAKEUP_TIMER ? "temporizador" : "arranque en frío");
  Serial.printf("humedad cruda: %d\n", analogRead(34));
  Serial.println("durmiendo 10 s...");
  Serial.flush();                                // vacía el puerto antes de apagarse
  esp_sleep_enable_timer_wakeup(SUENO_US);
  esp_deep_sleep_start();                        // no regresa: al despertar, se reinicia
}

void loop() {}                                   // nunca se ejecuta
```

2. Inicia la simulación y espera unos 40 segundos. Mira la consola serie.
3. Cambia el potenciómetro entre dos ciclos y mira que `humedad cruda` refleja el cambio en el ciclo siguiente.
4. Cambia `ciclos_ram` a `RTC_DATA_ATTR int ciclos_ram = 0;` y reinicia la simulación. Mira qué pasa con el contador.

**Qué observar:** cada 10 segundos la consola vuelve a mostrar el mensaje de arranque del chip (un reinicio, con motivo de reinicio por sueño profundo) y la línea de «ciclo». El contador RTC crece (1, 2, 3, …) y el de la RAM vale siempre 1: la RAM no sobrevivió. La causa pasa de «arranque en frío» en el primer ciclo a «temporizador» en los siguientes. Con el paso 4 los dos contadores crecen: lo que se guarda en la memoria RTC sobrevive. Wokwi no mide corriente: el consumo se calcula con el modelo del capítulo, y en una placa real se mide con un multímetro en serie con la batería o con un perfilador de corriente (como el Power Profiler Kit II de Nordic).

## Reloj, voltaje y frecuencia: bajar la velocidad para ahorrar

La fórmula $P \approx \alpha\,C\,V^2 f$ sugiere ahorrar bajando la frecuencia $f$ y el voltaje $V$. En un teléfono o un procesador de servidor eso se hace en caliente (escalado dinámico de voltaje y frecuencia, **DVFS**, *Dynamic Voltage and Frequency Scaling*). En un ESP32 se puede escoger la frecuencia de la CPU en 80, 160 o 240 MHz con `setCpuFrequencyMhz()` en Arduino-ESP32; la documentación indica que con Wi-Fi o Bluetooth no conviene bajar de 80 MHz. El voltaje lo fija el regulador de la placa.

Pero **bajar la frecuencia no siempre ahorra energía**, porque la energía es potencia por tiempo y la tarea tarda más. Un modelo simple: la potencia tiene una parte fija (la lógica siempre activa, el regulador, la memoria) y una parte que crece con $f$; una tarea de $N$ ciclos de reloj dura $N/f$. La energía por tarea es $E = (P_{fija} + k f)\,N/f = P_{fija}\,N/f + kN$: el segundo término no depende de $f$ y el primero **baja al subir $f$**. Mientras la parte fija sea importante, conviene **correr rápido y dormir pronto** (*race to sleep*).

El ejemplo de la figura, con valores ilustrativos tomados a mitad de los rangos de la hoja de datos (80 MHz, unos 25 mA; 240 MHz, unos 50 mA): la misma tarea dura 0,3 s a 80 MHz y 0,1 s a 240 MHz, es decir 7,5 mA·s frente a 5 mA·s. La conclusión depende de **dormir después**: si el procesador no puede dormir, correr más rápido solo gasta más. Y cuando domina la radio, que es casi siempre, la frecuencia de la CPU casi no importa. Una regla práctica: mide con la frecuencia por omisión (240 MHz en el ESP32) y baja solo si el perfil de corriente demuestra que ayuda.

*Diagrama: **Correr rápido y dormir pronto.** La misma tarea a 80 MHz (arriba, 0,3 s a 25 mA, área de 7,5 mA·s) y a 240 MHz (abajo, 0,1 s a 50 mA, área de 5 mA·s). Con una parte fija importante en el consumo, terminar antes y dormir gasta menos. Valores ilustrativos.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html#06-diagrama-4))

Otras palancas del mismo tipo: elegir un regulador de baja corriente de reposo y, si la batería está cerca del voltaje de salida, **uno lineal** (**LDO**, *Low-DropOut regulator*, regulador lineal de baja caída) pierde poco; con una batería de 4,2 V y una salida de 3,3 V, un regulador lineal desperdicia al menos el 21 % (la eficiencia máxima es $3{,}3/4{,}2 = 79\ \%$), mientras que uno conmutado puede dar más del 90 % a cambio de más complejidad. Y apagar lo que no se usa: la pantalla, el sensor, el Bluetooth que nadie pidió.

## Cosecha de energía: paneles solares pequeños y supercondensadores

La **cosecha de energía** (*energy harvesting*) toma energía del entorno (luz, calor, vibración, radio) para recargar o reemplazar la batería. El caso más común es un **panel solar** pequeño. La cuenta es de potencia **promedio**: el panel no tiene que sostener los 240 mA del transmisor, solo igualar el promedio del día, porque la batería o un **supercondensador** (*supercapacitor*) guarda entre ráfagas.

Los órdenes de magnitud, a manera de guía: el monitor gasta en promedio $0{,}443\ \text{mA} \times 3{,}7\ \text{V} \approx 1{,}6$ mW. A pleno sol llegan unos 1.000 W/m², es decir 100 mW por cm²; un panel de silicio de 15 % de eficiencia entrega unos 15 mW por cm², así que **medio centímetro cuadrado** bastaría de sobra, y de noche nada. Con luz de oficina la potencia disponible es de decenas de µW por cm², y harían falta decenas de cm² de panel para igualar los 1,6 mW. Moraleja: lo que decide no es el panel sino la **luz del sitio**, y cada instalación se calcula con la luz medida.

*Diagrama: **La cadena de la cosecha.** El panel entrega potencia a un controlador de carga, que alimenta una batería 18650 o un supercondensador; el regulador de 3,3 V alimenta el ESP32, que duerme casi todo el tiempo. La energía de la cosecha solo tiene que igualar el promedio, no el pico.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html#06-diagrama-5))

Un **supercondensador** guarda energía como un condensador ($E = \tfrac{1}{2}CV^2$), soporta cientos de miles de ciclos de carga y descarga y entrega picos altos sin sufrir, pero guarda poca energía por tamaño y se **autodescarga** rápido. Uno de 1 F que opera entre 3,3 y 2,2 V guarda $\tfrac{1}{2}\cdot 1 \cdot (3{,}3^2 - 2{,}2^2) = 3{,}0$ J; un ciclo del monitor gasta unos 266 mA·s × 3,3 V $\approx$ 0,9 J. Alcanza para tres ciclos, no para una noche. Por eso la combinación habitual es una batería para guardar y un condensador para suavizar los picos de 240 mA.

## El monitor de plantas pasa a una batería

Con todo lo anterior, el monitor con batería es un programa que **no tiene bucle**: despierta, hace lo suyo y se duerme. Es el esqueleto, que cada capítulo siguiente rellena (el `publicar` real es de los capítulos 8 y 9):

```
RTC_DATA_ATTR int ciclo = 0;                       // memoria RTC

void setup() {
  ciclo++;
  pinMode(PIN_BOMBA, OUTPUT);                      // modo de salida y nivel bajo ANTES de soltar la retención
  digitalWrite(PIN_BOMBA, LOW);                    // la bomba, apagada antes de todo
  gpio_hold_dis((gpio_num_t)PIN_BOMBA);            // al despertar, libera el pin retenido
  gpio_deep_sleep_hold_dis();                      // y la retención global del sueño profundo
  Lectura l = leerSensores();                      // 0,5 s a 40 mA (capítulo 4)
  conectarWifi();                                  // con canal y BSSID guardados en RTC
  publicar(l);                                     // 2,0 s a 120 mA
  gpio_hold_en((gpio_num_t)PIN_BOMBA);             // mantiene el pin en bajo durante el sueño
  gpio_deep_sleep_hold_en();
  esp_sleep_enable_timer_wakeup(600ULL * 1000000ULL);   // cada 10 minutos
  esp_deep_sleep_start();
}
void loop() {}
```

Cuatro decisiones de diseño que salen de los capítulos anteriores. **Primera:** en sueño profundo los pines pierden su estado y quedan flotando; un relé conectado a GPIO 25 podría activarse solo. Por eso la bomba se apaga antes de dormir y el pin se **retiene** en bajo (`gpio_hold_en` con `gpio_deep_sleep_hold_en`). Al despertar la retención sigue activa hasta que el programa la suelta: por eso el esqueleto configura el pin como salida en bajo y recién entonces llama `gpio_hold_dis()` y `gpio_deep_sleep_hold_dis()`, como indica la documentación de **ESP-IDF** (*Espressif IoT Development Framework*, el entorno oficial de desarrollo de Espressif); si no, el pin cambiaría de nivel o no obedecería a `digitalWrite`. El riego del [capítulo 4](https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html) ocurre dentro de la ventana despierta y con su tiempo máximo; si hay que regar varios minutos, la bomba va con su propia fuente y el monitor se queda despierto ese rato. **Segunda:** el [capítulo 5](https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html) deja de importar entre ciclos: las tres tareas existen solo durante la ventana de 2,5 s, y los plazos de esa ventana son lo que acota el consumo. **Tercera:** medir la batería con un divisor de resistencias grandes o encenderlo solo al medir (un divisor de 2 × 100 kΩ fuga 18 µA, más que el chip dormido), en un pin **ADC1** libre (*Analog-to-Digital Converter*, conversor analógico-digital; el ESP32 tiene dos, y el ADC1 sigue disponible con el Wi-Fi encendido) (por ejemplo GPIO 33; el montaje de Wokwi no lo trae). **Cuarta:** un dispositivo real mide el consumo; el modelo da el orden de magnitud y la medición da el número.

Una aclaración de escalas con el capítulo 5: allí $C = 1$ ms es el tiempo de CPU de la tarea «medir» (leer el ADC y calcular), que es lo que importa para los plazos; aquí los 0,5 s a 40 mA son la fase completa de medición en el modelo de energía: alimentar el sensor, esperar a que se estabilice y convertir. Son dos modelos de la misma tarea, con dos preguntas distintas (¿llega a tiempo? y ¿cuánta carga gasta?).

Las cifras finales del monitor, para que los capítulos siguientes las citen: batería 18650 de 2.500 mAh; ciclo cada 10 minutos, **0,443 mA promedio y 235 días**; cada minuto, 4,343 mA y 24 días; cada 10 segundos, 4 días; cada hora, 1.267 días (más de lo que dura la autodescarga); siempre despierto con Wi-Fi, **20,8 horas**.

> **Un caso real.** **El sensor que vivía en un cajón con batería de moneda.** Un caso típico en sensores de ambiente que prometen «años con una pila»: el prototipo con una placa de desarrollo duraba días, y el producto, con el mismo chip y una placa propia sin regulador de uso general ni chip USB, años. El cambio no fue el programa sino lo que rodea al microcontrolador: el consumo dormido pasó de miliamperios a microamperios. Después se negociaron los otros 2 s de cada ciclo: reconexión rápida, menos envíos y radios de menor potencia. En esa secuencia (medir, quitar fugas, acortar la radio) está casi todo el trabajo de un diseño de baja energía.

> **En la práctica.** **Dónde vive esto hoy.** ESP-IDF ofrece los modos de sueño (`esp_light_sleep_start`, `esp_deep_sleep_start`), una API de administración de energía (`esp_pm_configure`) que ajusta la frecuencia y entra a sueño ligero automático, y el coprocesador ULP para vigilar sensores casi sin despertar la CPU. En Zephyr hay una administración de energía a nivel de sistema y de dispositivos. Los equipos reales de campo se miden con perfiladores de corriente (como el Power Profiler Kit II de Nordic Semiconductor) que dibujan la gráfica de este capítulo sobre el hardware. El [capítulo 8](https://aaramirez.github.io/sistemas-embebidos/08-protocolos-de-iot.html) compara con qué radios se logran vidas de años, y el [capítulo 9](https://aaramirez.github.io/sistemas-embebidos/09-de-la-placa-a-la-nube.html) decide qué conviene filtrar en el borde para transmitir menos.

## La idea clave

**Un dispositivo a batería pasa casi todo el tiempo dormido: el diseño se mide en energía por medición.** La energía es el área bajo la curva de corriente; el promedio, esa área dividida entre el periodo; la vida, la capacidad dividida entre el promedio. En el monitor, una ráfaga de 2,5 s cada 10 minutos (0,42 % del tiempo) gasta el 97,8 % de la carga, y por eso lo que se optimiza es la radio (cuánto tiempo y con qué potencia), no el sueño ni el reloj. El modelo da el orden de magnitud: 0,443 mA y 235 días; la medición sobre la placa real da el número. En el [capítulo 7](https://aaramirez.github.io/sistemas-embebidos/07-buses-de-la-placa.html) el monitor suma sus sensores y su pantalla por **I2C** (*Inter-Integrated Circuit*, circuito inter-integrado, de dos cables) y **SPI** (*Serial Peripheral Interface*, interfaz serie para periféricos, de cuatro cables).

## Pruébate

### Pruébate

- **Una batería de 1.000 mAh alimenta un dispositivo que gasta 2 mA en promedio. ¿Cuánto dura?**
  Respuesta: $1.000 / 2 = 500$ h, es decir 20,8 días.
- **Un ciclo de 60 s: 1 s despierto a 80 mA y 59 s dormido a 20 µA. ¿Cuál es el promedio y cuánto dura una batería de 2.500 mAh?**
  Respuesta: $I_{prom} = (80 \cdot 1 + 0{,}020 \cdot 59)/60 = 81{,}18/60 = 1{,}353$ mA, y $2.500/1{,}353 = 1.848$ h, unos 77 días.
- **En el monitor (ciclo de 10 min), si se baja la corriente dormida de 10 µA a 1 µA, ¿cuánto sube la vida?**
  Respuesta: Casi nada, un 2 %: la carga por ciclo pasa de 266,0 a 260,6 mA·s. El sueño es solo 6 de los 266 mA·s; lo que pesa es la radio (240).
- **Si la conexión Wi-Fi baja de 2 s a 1 s, ¿cuánto dura la batería en el ciclo de 10 minutos?**
  Respuesta: La carga pasa a $20 + 120 + 0{,}010 \cdot 598{,}5 = 146{,}0$ mA·s, el promedio es 0,243 mA y la batería dura unos 428 días, casi el doble.
- **¿Qué variable sobrevive al sueño profundo: `int a;`, `static int b;` o `RTC_DATA_ATTR int c;`?**
  Respuesta: Solo `c`, que vive en la memoria RTC. La RAM no se conserva en el sueño profundo, y las variables globales o estáticas normales están en la RAM: tras despertar, valen su valor inicial.
- **¿Por qué una placa de desarrollo en sueño profundo gasta mucho más que los 10 µA de la hoja de datos?**
  Respuesta: Porque la hoja de datos habla del **chip**; la placa suma el regulador (con su corriente de reposo), el LED de encendido y el chip USB-serie, que consumen miliamperios aunque el ESP32 esté dormido.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se programa el coprocesador ULP del ESP32 y qué límites tiene frente a la CPU principal (memoria, periféricos que alcanza, tipo de instrucciones)?
   Pista: busca «ESP32 ULP programming assembly RISC-V memory limits».
2. ¿Por qué una celda de iones de litio se degrada más rápido si se guarda cargada al 100 % y con calor, y qué nivel de carga se recomienda para un dispositivo que pasará meses sin cargarse?
   Pista: busca «lithium-ion storage state of charge calendar aging».
3. ¿Cómo mide un perfilador de corriente como el Power Profiler Kit II desde microamperios hasta amperios con buena precisión?
   Pista: busca «source measure unit shunt resistor ranges profiler».
4. ¿Qué es el seguimiento del punto de máxima potencia (MPPT) de un panel solar y por qué importa más cuando la potencia es muy pequeña?
5. ¿Qué son los intervalos DTIM y el ahorro de energía del Wi-Fi (*Wi-Fi power save*), y qué papel tienen en un dispositivo que debe permanecer conectado?

## Para saber más

### Para saber más

- [Hoja de datos del ESP32](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf) · las tablas de consumo por modos de energía y por modos de radio, en inglés
- [ESP-IDF: modos de sueño](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/system/sleep_modes.html) · el sueño ligero y el profundo, sus fuentes de despertar y la memoria RTC, en inglés
- [ESP-IDF: administración de energía](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/system/power_management.html) · el escalado de frecuencia y el sueño ligero automático, en inglés
- [Aplicación del Power Profiler Kit II de Nordic (GitHub)](https://github.com/NordicSemiconductor/pc-nrfconnect-ppk) · el programa del instrumento que mide el perfil de corriente de un dispositivo real, en inglés
- [Lee y Seshia, Introduction to Embedded Systems](https://ptolemy.berkeley.edu/books/leeseshia/) · el libro de referencia, gratis, en inglés
- [Escalado dinámico de voltaje y frecuencia (Wikipedia)](https://en.wikipedia.org/wiki/Dynamic_voltage_scaling) · por qué bajar la frecuencia ahorra potencia, pero no siempre energía, en inglés
- [Wokwi: guía del ESP32](https://docs.wokwi.com/guides/esp32) · qué periféricos simula Wokwi y cuáles solo en parte, en inglés
