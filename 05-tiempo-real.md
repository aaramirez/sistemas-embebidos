---
titulo: "Sistemas de tiempo real y RTOS"
curso: "Sistemas embebidos e IoT"
posicion: "Capítulo 05 de 11"
url: https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Sistemas de tiempo real y RTOS

*Hasta aquí el monitor hace todo en un solo bucle: mide, muestra y comunica, una cosa después de otra. Basta que comunicar tarde un poco más para que la medición llegue tarde. Este capítulo le agrega lo que le faltaba para decir con seguridad que cada trabajo termina a tiempo: un sistema operativo de tiempo real (tareas con prioridad, colas y semáforos), el modelo de tareas periódicas, la planificación de tasa monotónica con la demostración de la cota de Liu y Layland, EDF con su utilización del 100 %, el análisis de tiempo de respuesta y la inversión de prioridad que reinició a la sonda Mars Pathfinder. Termina con el monitor repartido en tres tareas: medir, mostrar y comunicar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html.

El material de Computación está en proceso de curado: puede tener errores.

El hilo del curso: el monitor ya filtra, calibra y decide cuándo regar ([capítulo 4](https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html)), pero todo vive en un único bucle. Aquí gana una **estructura**: se parte en tres tareas, **medir**, **mostrar** y **comunicar**, cada una con su periodo y su prioridad, y se demuestra antes de ejecutar que ninguna pierde su plazo. Los sistemas operativos de uso general (planificación, sincronización, semáforos) están en [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/05-planificacion.html); aquí solo se usa lo mínimo y se agrega lo propio del tiempo real.

## Tiempo real no es rápido, es predecible: plazos duros, firmes y blandos

> **Imagínalo así.** Piensa en un tren de cercanías. No importa que sea el más veloz de la ciudad: importa que salga a las 7:42 **todos** los días. Un tren rapidísimo que a veces sale a las 7:42 y a veces a las 7:50 es inútil para quien tiene que tomar la conexión. Un sistema de tiempo real es el tren puntual, no el tren veloz.

Un **sistema de tiempo real** (*real-time system*) es uno donde la corrección depende no solo de **qué** resultado calcula, sino de **cuándo** lo entrega. El tiempo que importa es el **plazo** (*deadline*): el instante límite para terminar un trabajo. Lo que lo distingue de un sistema rápido es la **predecibilidad** (*predictability*): se puede afirmar, antes de ejecutar, cuánto tarda **en el peor caso**. Un procesador con memoria caché, interrupciones y un recolector de basura puede ser muy rápido en promedio y muy impredecible en el peor caso; el tiempo real se diseña mirando el peor caso, no el promedio.

Según qué pasa cuando un plazo se vence, se distinguen tres clases (Buttazzo las define así):

- **Plazo duro** (*hard deadline*): un solo plazo perdido es una falla grave del sistema. Para el monitor, apagar la bomba antes de que la maceta rebose.
- **Plazo firme** (*firm deadline*): un resultado tardío no sirve y se descarta, pero no hay daño. Publicar la lectura de la humedad cuando ya hay una lectura más nueva.
- **Plazo blando** (*soft deadline*): un resultado tardío todavía vale algo, menos cuanto más tarde. Refrescar la pantalla **OLED** (*Organic Light-Emitting Diode*, diodo orgánico emisor de luz).

*Diagrama: **Tres clases de plazo.** El eje vertical es el valor del resultado y el horizontal, cuándo se entrega. En el plazo duro, pasar la línea punteada cuesta un daño; en el firme, el valor cae a cero; en el blando, decae poco a poco.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html#05-diagrama-1))

Lo duro, lo firme y lo blando no son propiedades del sistema entero, sino de cada **tarea**: en el mismo monitor conviven las tres. Por eso el diseño empieza por escribir, para cada trabajo, su periodo, su plazo y qué pasa si se pierde.

## Un sistema operativo de tiempo real: tareas, colas, semáforos y *ticks*

En el *superloop* del [capítulo 1](https://aaramirez.github.io/sistemas-embebidos/01-que-es-un-sistema-embebido.html) todo corre en un bucle: si la comunicación tarda 300 ms, la medición espera 300 ms. Un **sistema operativo de tiempo real** (*Real-Time Operating System*, RTOS) cambia el modelo: cada trabajo es una **tarea** (*task*) con su propia pila y su **prioridad** (*priority*), y un **núcleo** (*kernel*) pequeño decide en cada momento cuál corre. Un microcontrolador casi nunca tiene memoria virtual, así que una tarea es como un hilo de un sistema operativo de escritorio, sin los procesos. La diferencia de fondo está en lo que se optimiza: un sistema de escritorio busca equidad y buen rendimiento promedio; un RTOS busca que el **peor caso** sea acotado.

El planificador típico es **expropiativo y de prioridad fija** (*preemptive fixed-priority*): corre siempre la tarea **lista** (*ready*) de mayor prioridad, y si una de mayor prioridad se vuelve lista, desaloja a la que corre en ese instante. Una tarea que espera un dato, un tiempo o un cerrojo no usa la **CPU** (*Central Processing Unit*, unidad central de procesamiento): está **bloqueada** (*blocked*). Las piezas de un RTOS son pocas:

- **Tareas** con estados (lista, en ejecución, bloqueada, suspendida) y una prioridad.
- El ***tick***: un temporizador del sistema (un periodo fijo, de 1 ms en Arduino-ESP32 y de 10 ms por omisión en **ESP-IDF**, *Espressif IoT Development Framework*, el entorno oficial de desarrollo de Espressif, donde se configura) que revisa cada vez si hay que cambiar de tarea. Las esperas con `vTaskDelay` se cuentan en ticks.
- **Colas** (*queues*): una tarea o una **ISR** (*Interrupt Service Routine*, rutina de servicio de interrupción) deja un dato, otra lo toma. Reemplazan las variables compartidas con `volatile` del [capítulo 3](https://aaramirez.github.io/sistemas-embebidos/03-interrupciones-y-temporizadores.html): el núcleo se ocupa de la exclusión.
- **Semáforos** (*semaphores*): un binario sirve de aviso («ya hay dato»), uno de conteo cuenta eventos, y un **mutex** (*mutual exclusion*) protege un recurso compartido, de modo que solo una tarea lo use a la vez. El mutex es el que sabe de prioridades, y la sección «Inversión de prioridad, herencia y techo de prioridad» explica por qué eso es vital.

*Diagrama: **Los estados de una tarea.** La que corre siempre es la lista de mayor prioridad. De lista a ejecución la elige el planificador; de ejecución a lista la desaloja una de mayor prioridad; de ejecución a bloqueada pasa cuando espera un tiempo, un dato o un cerrojo, y de bloqueada a lista cuando eso ocurre.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html#05-diagrama-2))

Una ISR, como se vio, debe ser corta; con un RTOS lo habitual es que la ISR solo **avise** a una tarea con una función `...FromISR()` (`xQueueSendFromISR`, `xSemaphoreGiveFromISR`) y que la tarea haga el trabajo largo. La planificación y la sincronización en general están en [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html); el [capítulo de semáforos y monitores](https://aaramirez.github.io/sistemas-operativos/07-semaforos-y-monitores.html) cubre la teoría de los semáforos. Aquí interesa lo que viene a continuación: **cuánto** tarda cada tarea y cuándo la interrumpe otra.

## FreeRTOS y Zephyr

Los dos RTOS más usados en microcontroladores abiertos son estos.

**FreeRTOS** lo creó Richard Barry en 2003; Amazon lo adoptó en 2017 y lo mantiene como proyecto de código abierto con licencia MIT. Es un núcleo muy pequeño (tareas, colas, semáforos, temporizadores por software) y por eso cabe en casi cualquier microcontrolador. En el ESP32 viene **dentro** de ESP-IDF, que es la base de Arduino-ESP32: el `setup()` y el `loop()` del curso corren en una tarea de FreeRTOS llamada `loopTask`, de prioridad 1 y fijada al núcleo 1, mientras la pila Wi-Fi corre en el núcleo 0. En FreeRTOS **un número mayor es una prioridad mayor** (la tarea ociosa tiene 0).

**Zephyr** es un RTOS de la Linux Foundation, que lo lanzó en 2016. Es más grande: trae una descripción del *hardware* con árboles de dispositivos (*devicetree*), configuración por **Kconfig** (el sistema de menús de opciones de compilación que Zephyr heredó del núcleo de Linux) y una pila de red y de Bluetooth. En Zephyr un **número menor es una prioridad mayor**, y los números negativos son hilos **cooperativos** que nunca son desalojados por otro hilo. Sus mutex tienen herencia de prioridad, y su planificador admite EDF entre hilos de igual prioridad como opción de configuración.

|  | FreeRTOS | Zephyr |
|---|---|---|
| Origen | Richard Barry (2003); Amazon (2017) | Linux Foundation (2016) |
| Prioridad mayor | número mayor | número menor |
| Crear una tarea | `xTaskCreate...()` | `K_THREAD_DEFINE` o `k_thread_create()` |
| Comunicar | cola: `xQueueSend`, `xQueueReceive` | cola de mensajes: `k_msgq_put`, `k_msgq_get` |
| Exclusión mutua | `xSemaphoreCreateMutex()` (con herencia) | `k_mutex` (con herencia) |
| Tamaño y alcance | núcleo mínimo | sistema completo con red y Bluetooth |

Una advertencia que sirve para el ESP32: **tiene dos núcleos**, y la teoría de este capítulo es de **un** procesador. Para que el análisis valga, las tres tareas del monitor se fijan al mismo núcleo (con `xTaskCreatePinnedToCore`). El análisis con varios procesadores es otro tema (hay una pregunta al final).

### Práctica (en el navegador): Dos tareas de FreeRTOS con prioridades distintas: una cede la CPU y la otra no

Abre un proyecto nuevo en Wokwi (`https://wokwi.com/projects/new/esp32`) o parte del proyecto del [capítulo 4](https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html), que ya trae el LED. Wokwi simula FreeRTOS del ESP32 sin nada especial; solo hace falta el LED del pin **GPIO** 2 (*General-Purpose Input/Output*, entrada y salida de propósito general) del montaje del curso. Un proyecto nuevo no lo trae: pega este `diagram.json` en su pestaña (el ESP32, el LED verde y su resistencia de 220 Ω, con los pines del curso):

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

1. Reemplaza `sketch.ino` por este programa:

```
// Capítulo 5: dos tareas con distinta prioridad, en el mismo núcleo
const int PIN_LED = 2;
#define ALTA_CEDE 1     // 1: la tarea alta se duerme; 0: la tarea alta nunca cede

void tareaAlta(void *p) {
  for (;;) {
    Serial.println("ALTA  trabaja");
    unsigned long t0 = millis();
    while (millis() - t0 < 100) { }          // 100 ms de trabajo (espera activa)
#if ALTA_CEDE
    vTaskDelay(pdMS_TO_TICKS(400));          // se bloquea: la CPU queda libre
#endif
  }
}

void tareaBaja(void *p) {
  for (;;) {
    Serial.println("baja  trabaja");
    digitalWrite(PIN_LED, !digitalRead(PIN_LED));
    unsigned long t0 = millis();
    while (millis() - t0 < 100) { }
    vTaskDelay(pdMS_TO_TICKS(100));
  }
}

void setup() {
  Serial.begin(115200);
  pinMode(PIN_LED, OUTPUT);
  xTaskCreatePinnedToCore(tareaBaja, "baja", 4096, NULL, 1, NULL, 1);   // prioridad 1, núcleo 1
  xTaskCreatePinnedToCore(tareaAlta, "alta", 4096, NULL, 2, NULL, 1);   // prioridad 2, núcleo 1
}

void loop() { vTaskDelay(portMAX_DELAY); }   // loopTask no tiene nada que hacer
```

2. Inicia la simulación y lee unas 15 líneas de la consola serie. Fíjate en el orden y en el LED verde.
3. Cambia `#define ALTA_CEDE 1` por `0` y reinicia la simulación. Mira la consola unos segundos.
4. Con `ALTA_CEDE` en 0, cambia la prioridad de la tarea alta de 2 a 1 (iguales) y reinicia.

**Qué observar:** con `ALTA_CEDE 1` el patrón se repite cada 500 ms: una línea «ALTA» y dos «baja» (la alta trabaja 100 ms, se duerme 400 ms y en ese hueco corre la baja), y el LED cambia de estado al ritmo de la baja. Con `ALTA_CEDE 0` la consola muestra solo «ALTA trabaja»: la baja **nunca** corre y el LED queda quieto, porque una tarea de mayor prioridad que no se bloquea deja sin CPU a todas las de menor prioridad (inanición, *starvation*). En Arduino-ESP32 no suele aparecer un aviso del perro guardián de tareas, porque su configuración no vigila la tarea ociosa del núcleo 1. Con prioridades iguales las dos avanzan otra vez: FreeRTOS reparte el tiempo entre tareas de igual prioridad en cada tick (*time slicing*). Moraleja: en un RTOS la tarea de mayor prioridad **debe** bloquearse; el plazo se cumple porque cada tarea hace lo suyo y se duerme.

## Tareas periódicas: periodo, tiempo de ejecución en el peor caso y plazo

El modelo que se usa para demostrar plazos es muy pequeño. Una **tarea periódica** (*periodic task*) $\tau_i$ se libera cada $T_i$ y cada liberación es un **trabajo** (*job*) que necesita $C_i$ de CPU y debe terminar antes de su **plazo** (*deadline*) $D_i$ contado desde que se liberó. En el curso el plazo es igual al periodo, $D_i = T_i$ (el trabajo debe terminar antes de que llegue el siguiente). Tres números por tarea, entonces: $(C_i, T_i)$ y la prioridad.

El número delicado es $C_i$: el **tiempo de ejecución en el peor caso** (*Worst-Case Execution Time*, WCET). No es el promedio. Se obtiene midiendo muchas ejecuciones con las peores entradas y sumando margen, o con herramientas de análisis estático que modelan el procesador; en un ESP32, la caché de la *flash*, las interrupciones del Wi-Fi y la velocidad del bus **I2C** (*Inter-Integrated Circuit*, circuito inter-integrado, de dos cables) hacen que el peor caso quede lejos del típico. La **utilización** (*utilization*) de una tarea es la fracción de la CPU que consume, $U_i = C_i/T_i$, y la del conjunto es $U = \sum_i C_i/T_i$. Si $U > 1$ ningún planificador del mundo puede cumplir todo: el trabajo pedido supera la CPU disponible.

El **hiperperiodo** (*hyperperiod*) es el mínimo común múltiplo de los periodos: pasado ese tiempo, el patrón de liberaciones se repite exacto. Y el **instante crítico** (*critical instant*) es el momento en que todas las tareas se liberan a la vez, que es el peor caso para prioridades fijas: si todas cumplen su plazo con esa coincidencia, lo cumplen siempre (Liu y Layland, 1973).

El monitor del curso tiene estas tres tareas, en milisegundos (cifras de modelo para poder hacer las cuentas a mano):

| Tarea | Qué hace | $C$ (ms) | $T = D$ (ms) | $U = C/T$ |
|---|---|---|---|---|
| medir | Lee el **ADC** (*Analog-to-Digital Converter*, conversor analógico-digital) y la temperatura | 1 | 4 | 0,25 |
| mostrar | Refresca la pantalla | 2 | 10 | 0,20 |
| comunicar | Arma y publica el mensaje | 4 | 20 | 0,20 |
| **Total** |  |  |  | **0,65** |

Una advertencia de honestidad: son cifras redondas del curso, no mediciones. Refrescar una pantalla OLED completa de 128 × 64 por I2C a 100 kHz son unos 1.024 bytes de datos y tarda del orden de 100 ms, mucho más que 2 ms; en un diseño real se actualiza solo lo que cambió o se sube la velocidad del bus. Aquí importa el método, y el método funciona igual con las cifras reales.

## Planificación de tasa monotónica y la cota de Liu y Layland, con su demostración

La **planificación de tasa monotónica** (*Rate-Monotonic Scheduling*, RM) es la regla más simple para asignar prioridades fijas: **a menor periodo, mayor prioridad**. Medir (periodo 4) tendrá la prioridad más alta; comunicar (periodo 20), la más baja. En 1973 Liu y Layland demostraron dos cosas. La primera, que **RM es óptima entre las asignaciones de prioridad fija** cuando el plazo es el periodo: si algún orden fijo cumple todos los plazos, RM también. La segunda, una prueba muy barata: un conjunto de $n$ tareas cumple todos sus plazos con RM si

$$
U \le n\left(2^{1/n} - 1\right)
$$

Es la **cota de Liu y Layland** (*Liu and Layland bound*). Vale 1 para una tarea, 0,8284 para dos, 0,7798 para tres y baja hasta $\ln 2 \approx 0{,}693$ cuando $n$ crece. Para el monitor, $U = 0{,}65 \le 0{,}7798$: **garantizado**, sin simular nada.

*Diagrama: **RM con las tres tareas del monitor.** En el instante crítico (t = 0) las tres se liberan: medir corre primero y termina en 1 ms; mostrar en 3 ms; comunicar, la de menor prioridad, es interrumpida por las liberaciones de medir (t = 4) y termina en 8 ms. Todo cumple su plazo con holgura.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html#05-diagrama-3))

> **Laboratorio interactivo: Planificador de tiempo real: define tareas con periodo y costo, elige tasa monotónica o EDF, y mira en el Gantt qué plazos se cumplen**
>
> Edita el costo $C$ y el periodo $T$ de hasta tres tareas (un costo de 0 desactiva la fila) y escoge la regla (tasa monotónica o EDF; EDF se explica en la sección siguiente, y conviene volver a probarla aquí). El diagrama de Gantt muestra una columna por milisegundo hasta el hiperperiodo (máximo 120 ms), con las liberaciones (flechas) y los plazos (rayitas); una cruz roja marca cada plazo perdido. La lectura da la utilización, la cota de Liu y Layland, el análisis de tiempo de respuesta y los plazos perdidos. Pruebas guiadas: (1) «El monitor» con RM: $U$ = 0,65, respuestas 1, 3 y 8; (2) «Comunicar con C = 8»: $U$ = 0,85, sobre la cota, y aun así cumple; (3) «A y B»: RM pierde el plazo de B en t = 7 y EDF cumple; (4) sube $C$ de comunicar hasta que $U$ > 1: ninguna regla cumple.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html#05-lab-1

**La demostración para dos tareas.** Sean $T_1 < T_2 < 2T_1$ y prioridad mayor para $\tau_1$ (periodo menor). Con el instante crítico en $t = 0$, durante el primer periodo de $\tau_2$ la tarea $\tau_1$ se libera dos veces (en 0 y en $T_1$). Se busca, para cada $C_1$, el **mayor** $C_2$ que todavía cumple el plazo, y se calcula la utilización de ese conjunto «saturado» (cualquier aumento de $C_2$ lo hace fallar). Hay dos casos:

- **Caso 1:** $C_1 \le T_2 - T_1$. La segunda ejecución de $\tau_1$ cabe entera antes de $T_2$, y a $\tau_2$ le queda $C_2 = T_2 - 2C_1$. Entonces $U = \dfrac{C_1}{T_1} + 1 - \dfrac{2C_1}{T_2} = 1 + C_1\,\dfrac{T_2 - 2T_1}{T_1T_2}$. Como $T_2 < 2T_1$, el coeficiente es negativo: $U$ **baja** al subir $C_1$, y su mínimo está en $C_1 = T_2 - T_1$.
- **Caso 2:** $C_1 > T_2 - T_1$. La segunda ejecución de $\tau_1$ se prolonga más allá de $T_2$, y a $\tau_2$ solo le queda el hueco del primer periodo: $C_2 = T_1 - C_1$. Entonces $U = \dfrac{C_1}{T_1} + \dfrac{T_1 - C_1}{T_2} = \dfrac{T_1}{T_2} + C_1\left(\dfrac{1}{T_1} - \dfrac{1}{T_2}\right)$, creciente en $C_1$: su mínimo también está en $C_1 = T_2 - T_1$.

En ambos casos el mínimo se alcanza en $C_1 = T_2 - T_1$. Con la razón $r = T_2/T_1$ resulta $U = (r - 1) + \dfrac{2 - r}{r} = r - 2 + \dfrac{2}{r}$. Se minimiza derivando: $1 - 2/r^2 = 0$, es decir $r = \sqrt{2}$, y de ahí

$$
U_{min} = \sqrt{2} - 2 + \frac{2}{\sqrt{2}} = 2(\sqrt{2} - 1) = 0{,}8284
$$

Cualquier par de tareas con $U$ por debajo de ese mínimo es planificable, porque el mínimo es la menor utilización de un conjunto saturado. (Cuando $T_2 \ge 2T_1$ el mismo razonamiento da cotas mayores; el caso de la figura es el peor.) Para $n$ tareas Liu y Layland repiten el argumento con periodos que crecen en razón $2^{1/n}$ y llegan a $n(2^{1/n} - 1)$. Que el límite sea $\ln 2$ sale de que $n(2^{1/n} - 1) = \dfrac{2^{x} - 1}{x}$ con $x = 1/n \to 0$, y esa fracción tiende a la derivada de $2^x$ en 0, que es $\ln 2$.

*Diagrama: **La cota, de dos a $n$ tareas.** A la izquierda, la utilización del conjunto saturado de dos tareas según la razón de periodos $r$; su mínimo, 0,8284, es la cota. A la derecha, la cota para $n$ tareas, que baja de 1 y se acerca a $\ln 2 \approx 0{,}693$.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html#05-diagrama-4))

**La cota es suficiente, no necesaria.** Si $U \le$ cota, todo cumple. Si $U >$ cota, **no hay garantía**, pero tampoco falla seguro. Los conjuntos de periodos armónicos (cada periodo múltiplo del anterior) son planificables con RM hasta $U = 1$. Y el propio monitor lo muestra: si comunicar sube a $C = 8$ ms, $U = 0{,}85$, sobre 0,7798, y sin embargo el análisis de la sección «Análisis de tiempo de respuesta» demuestra que cumple (tiempos de respuesta de 1, 3 y 16 ms).

> **Laboratorio interactivo: La cota de Liu y Layland: sube la utilización y mira dónde la tasa monotónica deja de garantizar los plazos**
>
> Elige el número de tareas $n$ y la utilización total $U$. El conjunto «peor caso» es el que construyó la demostración (periodos en razón $2^{1/n}$, con las $C$ ajustadas para que, con $U$ igual a la cota, la última tarea termine justo en su plazo); el «armónico» tiene periodos 100, 200, 400… con la misma carga en cada tarea. La gráfica de la izquierda sitúa el punto $(n, U)$ frente a la curva de la cota; las barras de la derecha comparan el tiempo de respuesta de cada tarea con su plazo. Pruebas guiadas: (1) $n$ = 3, peor caso, $U$ = 0,77: garantizado; (2) sube $U$ a 0,80: la última tarea pierde su plazo; (3) cambia a armónico con la misma $U$ = 0,80: cumple; (4) arrastra $U$ del conjunto armónico hasta 1,00 (cumple) y 1,02 (falla); (5) con el peor caso, sube $n$ a 8 y mira que la cota baja a 0,7241.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html#05-lab-2

## *Earliest Deadline First* y la utilización del 100 %

La planificación **primero el plazo más cercano** (*Earliest Deadline First*, EDF) usa prioridades **dinámicas**: en cada instante corre el trabajo listo cuyo **plazo absoluto** está más cerca. Liu y Layland demostraron también que, para tareas periódicas con plazo igual al periodo en un solo procesador, EDF es **óptima** y cumple todos los plazos si y solo si

$$
U \le 1
$$

La idea de la prueba es una cuenta de demanda: en cualquier intervalo de largo $L$, los trabajos que deben **empezar y terminar dentro** de él piden en total $\sum_i \lfloor L/T_i \rfloor C_i \le L \sum_i C_i/T_i = U\,L$ unidades de CPU. Si $U \le 1$ esa demanda cabe en $L$, y EDF, al no desperdiciar nunca la CPU mientras haya trabajo pendiente, los atiende todos a tiempo.

El caso clásico donde RM falla y EDF no es el de dos tareas **A** ($C = 2$, $T = 5$) y **B** ($C = 4$, $T = 7$). $U = 2/5 + 4/7 = 0{,}971$, sobre la cota de 0,8284, así que RM no da garantía. Con RM, A tiene siempre prioridad (periodo menor). En $t = 0$ corre A (0 a 2) y luego B (2 a 5, tres de sus cuatro unidades). En $t = 5$ A se libera otra vez y desaloja a B, que no reanuda hasta $t = 7$ y termina en $t = 8$: **un milisegundo después de su plazo en $t = 7$**. Con EDF, en $t = 5$ el plazo de B (7) está más cerca que el de la nueva A (10), así que B sigue, termina en $t = 6$ y todo cumple durante el hiperperiodo de 35 ms. Compruébalo en el planificador del laboratorio de la sección anterior: elige «A y B» y cambia de RM a EDF.

*Diagrama: **RM frente a EDF con A (2, 5) y B (4, 7).** Arriba, con tasa monotónica B termina en t = 8 y pierde su plazo en t = 7. Abajo, con EDF todos los plazos se cumplen. La diferencia es qué mira cada regla: el periodo (fijo) o el plazo (cambiante).* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html#05-diagrama-5))

¿Por qué entonces no se usa siempre EDF? Porque cuesta más: debe recalcular prioridades en cada liberación; su comportamiento en **sobrecarga** es peor (un plazo perdido puede arrastrar a otros, el «efecto dominó»), mientras con RM fallan primero las tareas de menor prioridad y las importantes siguen; y el análisis con cerrojos es menos directo. FreeRTOS no trae EDF; Zephyr lo ofrece entre hilos de igual prioridad, y Linux lo tiene como política `SCHED_DEADLINE`. En microcontroladores, la prioridad fija con RM es lo usual, y EDF es una herramienta de cuando se necesita la última fracción de utilización.

## Análisis de tiempo de respuesta

La cota es rápida pero conservadora. Cuando $U$ la rebasa, hay un análisis **exacto** para prioridades fijas: el **análisis de tiempo de respuesta** (*response-time analysis*, Joseph y Pandya, 1986). El **tiempo de respuesta** $R_i$ de una tarea es lo que tarda en terminar, contado desde su liberación en el peor caso (el instante crítico). Es su propio costo $C_i$ más todo lo que le roban las tareas de mayor prioridad $j$ mientras no ha terminado, que son $\lceil R_i/T_j\rceil$ liberaciones de cada una, cada una de costo $C_j$:

$$
R_i = C_i + \sum_{j < i} \left\lceil \frac{R_i}{T_j} \right\rceil C_j
$$

La ecuación tiene $R_i$ a los dos lados, y se resuelve **iterando**: se parte de $R_i^{(0)} = C_i$, se evalúa el lado derecho para obtener $R_i^{(1)}$, y así hasta que no cambie. La sucesión crece y se detiene, o supera $T_i$ (y entonces la tarea pierde su plazo). La tarea cumple si $R_i \le T_i$.

Para el monitor (medir, mostrar, comunicar en orden de prioridad):

- **medir:** $R = 1$ (nadie la interrumpe).
- **mostrar:** $R^{(0)} = 2$; $R^{(1)} = 2 + \lceil 2/4 \rceil \cdot 1 = 3$; $R^{(2)} = 2 + \lceil 3/4 \rceil \cdot 1 = 3$. Se detiene: **3** $\le 10$.
- **comunicar:** $R^{(0)} = 4$; $R^{(1)} = 4 + \lceil 4/4 \rceil \cdot 1 + \lceil 4/10 \rceil \cdot 2 = 7$; $R^{(2)} = 4 + \lceil 7/4 \rceil \cdot 1 + \lceil 7/10 \rceil \cdot 2 = 4 + 2 + 2 = 8$; $R^{(3)} = 4 + \lceil 8/4 \rceil + \lceil 8/10 \rceil \cdot 2 = 8$. Se detiene: **8** $\le 20$, que es lo que muestra el Gantt.

Y el caso sobre la cota, con comunicar en $C = 8$ ms ($U = 0{,}85$): $R^{(0)} = 8$; $R^{(1)} = 8 + 2 \cdot 1 + 1 \cdot 2 = 12$; $R^{(2)} = 8 + 3 + 2 \cdot 2 = 15$; $R^{(3)} = 8 + 4 + 2 \cdot 2 = 16$; $R^{(4)} = 8 + 4 + 2 \cdot 2 = 16$. **16 $\le$ 20**: cumple, aunque la cota no lo garantizaba. Con la pareja A y B, $R_B = 4 + \lceil R_B/5 \rceil \cdot 2$ da 4, 6, 8, 8: **8 > 7**, y no cumple, como mostró el Gantt.

El análisis se amplía para lo que ocurre en un sistema real: un **término de bloqueo** $B_i$ (el tiempo que una tarea de menor prioridad puede retenerla con un cerrojo, que es lo que trata la sección siguiente), la **fluctuación** (*jitter*) de las liberaciones o el costo del cambio de contexto. La forma es la misma: $R_i = C_i + B_i + \sum_{j<i}\lceil (R_i + J_j)/T_j \rceil C_j$.

## Inversión de prioridad, herencia y techo de prioridad: el caso de la Mars Pathfinder

> **Imagínalo así.** Eres el director y tienes una reunión urgente; la sala solo se abre con **una llave** que tiene un practicante, que salió a hacer un trámite largo. Mientras tanto, cualquier visitante aparece, lo atiende el practicante y se queda charlando horas. Tú, el más importante, esperas porque un trámite de menos importancia retiene la llave y otros menos importantes aún le quitan el tiempo al practicante. Eso es una inversión de prioridad: **el orden de importancia se ha invertido**.

La **inversión de prioridad** (*priority inversion*) ocurre cuando una tarea de alta prioridad espera un cerrojo que tiene una de baja prioridad, y una de **prioridad media**, que no necesita el cerrojo, desaloja a la de baja. Mientras la media corre, la baja no avanza, no suelta el cerrojo y la alta no puede continuar. El peor aspecto es que el **bloqueo no tiene cota**: depende de cuánto trabaje la media, algo que ni la alta ni la baja controlan.

Fue exactamente lo que ocurrió en la **Mars Pathfinder**, la sonda de la NASA que aterrizó en Marte el **4 de julio de 1997** y operaba con el sistema operativo de tiempo real **VxWorks** (un sistema operativo de tiempo real comercial). Glenn Reeves, quien dirigió el equipo de *software* de la misión en el JPL (*Jet Propulsion Laboratory*), lo contó él mismo en un mensaje público en diciembre de 1997. Los hechos:

- Una sola CPU controlaba la nave y un bus **MIL-STD-1553** (norma militar estadounidense de bus de datos para aviónica y naves) con ciclo de 8 Hz. Dos tareas lo manejaban: `bc_sched`, la de mayor prioridad del sistema (salvo la del propio VxWorks), que preparaba cada ciclo, y `bc_dist`, de prioridad alta, que recogía los datos. Otras tareas de ciencia, entre ellas la meteorológica `ASI/MET`, tenían prioridad baja, y varias de **prioridad media** corrían entre ambas.
- `ASI/MET` y `bc_dist` intercambiaban datos por una tubería (`pipe`) de VxWorks, cuyo manejo de `select()` usaba un **mutex** interno. `ASI/MET`, de baja prioridad, tomó el mutex y fue desalojada por tareas de prioridad media. `bc_dist` intentó escribir en la tubería y **se bloqueó** esperando ese mutex.
- Cuando `bc_sched` se activó, notó que `bc_dist` no había terminado su ciclo, un plazo duro del sistema, y **reinició el computador**. Los datos ya recogidos se conservaban y el sistema se recuperaba, pero la actividad del día se perdía.
- El equipo reprodujo el fallo en el laboratorio en menos de 18 horas con la herramienta de traza que dejaron activa en el *software* de vuelo. La corrección fue encender la opción de **herencia de prioridad** del mutex (en VxWorks, una opción al crear el semáforo), con un parche enviado a la nave. No se había detectado antes del lanzamiento porque solo aparecía con mucha carga de datos y tareas medias muy ocupadas, que resultó mayor en Marte que la imaginada. Reeves señala que no fue una decisión consciente dejarla apagada: «simplemente se nos pasó».

*Diagrama: **La inversión de prioridad con tres tareas y un cerrojo.** La baja toma el cerrojo; la alta llega y se bloquea; la media llega y desaloja a la baja. Arriba, sin herencia, la alta espera todo el trabajo de la media y termina en t = 17, con respuesta de 15. Abajo, con herencia, la baja corre con la prioridad de la alta hasta soltar el cerrojo y la alta termina en t = 7.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html#05-diagrama-6))

Hay dos protocolos clásicos para acotar el bloqueo (Sha, Rajkumar y Lehoczky, 1990):

- **Herencia de prioridad** (*priority inheritance*): mientras una tarea de alta prioridad espera un cerrojo, la tarea que lo tiene **hereda** su prioridad y ya nadie de prioridad intermedia puede desalojarla. Al soltar el cerrojo, recupera la suya. El bloqueo de la alta queda acotado por lo que le queda de **sección crítica** a la baja. Es lo que hacen los mutex de FreeRTOS y de Zephyr, y lo que le faltaba al de la Pathfinder.
- **Techo de prioridad** (*priority ceiling*): cada cerrojo tiene un **techo**, la mayor prioridad de las tareas que alguna vez lo usan. En la variante inmediata (la que usan **OSEK** (*Offene Systeme und deren Schnittstellen für die Elektronik in Kraftfahrzeugen*, sistemas abiertos para la electrónica del automóvil), **AUTOSAR** (*AUTomotive Open System ARchitecture*, arquitectura abierta de software para automóviles) y **POSIX** (*Portable Operating System Interface*, interfaz portátil de sistemas operativos) con `PTHREAD_PRIO_PROTECT`), apenas una tarea toma el cerrojo sube a ese techo. Así una tarea nunca puede quedar bloqueada **más de una vez** por una sección crítica y, de paso, el protocolo evita los interbloqueos entre cerrojos.

En el laboratorio, la baja arranca con el cerrojo, la alta llega en $t = 2$ y la media en $t = 3$; con herencia o techo, la alta termina en 5 unidades de tiempo desde que llegó, sin importar cuánto trabaje la media.

> **Laboratorio interactivo: Inversión de prioridad: tres tareas y un cerrojo, con y sin herencia de prioridad, como en la Mars Pathfinder**
>
> Un modelo en unidades de tiempo: la tarea baja toma el cerrojo en $t = 0$ y lo mantiene 4 unidades; la alta (se libera en $t = 2$) corre una unidad, pide el cerrojo y trabaja 2 más con él; la media (se libera en $t = 3$) no usa el cerrojo. Elige la política, el trabajo de la media y el plazo de la alta, y mira el Gantt. Pruebas guiadas: (1) sin herencia y media de 10: la alta responde en 15 y pierde su plazo de 8; (2) con herencia: responde en 5, sin importar la media; (3) con techo: también 5; (4) sin herencia y media de 2: **no se nota nada**, el defecto solo aparece con la carga adecuada, como en Marte; (5) sube la media a 14 y mira cómo crece el retraso.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html#05-lab-3

Reglas prácticas que salen de este caso: protege los datos compartidos con un **mutex** y nunca con un semáforo binario (en FreeRTOS solo el mutex hereda prioridad); haz las secciones críticas **cortas** y sin bloquear dentro de ellas (nada de `delay` ni de escritura a la red con el cerrojo tomado); prefiere pasar datos por **colas** en vez de compartir memoria; y si una tarea de alta prioridad usa un servicio que bloquea internamente, averigua qué cerrojos toma ese servicio.

## El monitor de plantas pasa a tres tareas: medir, mostrar y comunicar

Con la tabla de la sección «Tareas periódicas», las prioridades salen de RM: medir ($T = 4$) la mayor, mostrar ($T = 10$) la intermedia, comunicar ($T = 20$) la menor. La tarea que mide **no** entrega por una variable global, sino por una **cola de largo 1** que siempre guarda el último valor, y las otras dos la leen sin quitarlo. Es el esqueleto del monitor con las tres tareas fijas al núcleo 1, cada una periódica con `vTaskDelayUntil` (que cuenta el periodo desde la liberación anterior, sin acumular el retraso de la ejecución, a diferencia de `vTaskDelay`):

```
struct Lectura { float humedad, temp; int luz; };
QueueHandle_t colaLectura;               // largo 1: siempre el último valor

void tareaMedir(void *p) {                // prioridad 3, T = 4 ms en el modelo
  TickType_t t = xTaskGetTickCount();
  for (;;) {
    Lectura l = leerSensores();           // ADC, calibración, filtro (capítulo 4)
    xQueueOverwrite(colaLectura, &l);     // sobrescribe: nunca bloquea
    vTaskDelayUntil(&t, pdMS_TO_TICKS(4));
  }
}
void tareaMostrar(void *p) {              // prioridad 2, T = 10 ms
  TickType_t t = xTaskGetTickCount();
  for (;;) {
    Lectura l;
    if (xQueuePeek(colaLectura, &l, 0)) dibujarEnOled(l);   // copia sin quitar
    vTaskDelayUntil(&t, pdMS_TO_TICKS(10));
  }
}
void tareaComunicar(void *p) {            // prioridad 1, T = 20 ms
  TickType_t t = xTaskGetTickCount();
  for (;;) {
    Lectura l;
    if (xQueuePeek(colaLectura, &l, 0)) publicar(l);
    vTaskDelayUntil(&t, pdMS_TO_TICKS(20));
  }
}
void setup() {
  colaLectura = xQueueCreate(1, sizeof(Lectura));
  xTaskCreatePinnedToCore(tareaMedir, "medir", 4096, NULL, 3, NULL, 1);
  xTaskCreatePinnedToCore(tareaMostrar, "mostrar", 4096, NULL, 2, NULL, 1);
  xTaskCreatePinnedToCore(tareaComunicar, "comunicar", 4096, NULL, 1, NULL, 1);
}
void loop() { vTaskDelay(portMAX_DELAY); }
```

(`leerSensores`, `dibujarEnOled` y `publicar` son las funciones de los capítulos anteriores y de los siguientes; la sintaxis de FreeRTOS es la del ESP-IDF.) La sincronización queda resuelta sin cerrojos compartidos entre tareas de distinta prioridad: la cola lo hace el núcleo y `xQueueOverwrite` no bloquea nunca, así que el diseño evita de entrada la inversión de prioridad. Los números reales los pone el [capítulo 6](https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html), que duerme el monitor entre ciclos, y el [capítulo 9](https://aaramirez.github.io/sistemas-embebidos/09-de-la-placa-a-la-nube.html), donde `comunicar` habla con la nube y deja de ser una tarea de 4 ms.

> **Un caso real.** **Un reinicio que solo ocurría en el campo.** Un caso típico en un fabricante de medidores inteligentes: unidades que se reiniciaban una vez cada pocos días, nunca en el laboratorio. El perro guardián dejaba el motivo, «la tarea de lectura no se activó a tiempo», pero la tarea de lectura no hacía nada raro. La causa era un cerrojo, creado como semáforo binario, que compartían la tarea de comunicaciones (baja) y la de lectura (alta); cuando una tarea media, de registro a memoria, se cruzaba en un mal momento, la lectura esperaba más que su plazo. Se arregló en un día, cambiando el semáforo binario por un mutex con herencia. Lo que tomó semanas fue encontrar el escenario: ocurre justo lo que enseña la Pathfinder, la inversión solo se manifiesta con la combinación de carga adecuada.

> **En la práctica.** **Dónde vive esto hoy.** FreeRTOS está dentro de ESP-IDF y, por tanto, de todo programa de Arduino-ESP32; Zephyr es la base de muchos productos con Nordic, NXP y STMicroelectronics, y ambos traen mutex con herencia de prioridad. En el automóvil, AUTOSAR y OSEK usan un techo de prioridad inmediato y análisis de tiempo de respuesta para certificar que cada tarea cumple su plazo; Linux ofrece `SCHED_FIFO`, `SCHED_RR` y `SCHED_DEADLINE`, y el proyecto `PREEMPT_RT` vuelve expropiable casi todo su núcleo. Las herramientas de análisis de planificabilidad hacen las cuentas de este capítulo a escala, con cientos de tareas.

## La idea clave

**En tiempo real se demuestra, antes de ejecutar, que cada tarea cumple su plazo en el peor caso.** Para ello se modela cada tarea con su periodo y su tiempo de ejecución en el peor caso; se asignan prioridades por tasa monotónica; se verifica con la cota $n(2^{1/n}-1)$ (que es suficiente, no necesaria) o, mejor, con el análisis de tiempo de respuesta, que es exacto; y se acotan los bloqueos con herencia o techo de prioridad para que un cerrojo no invierta el orden de importancia, como pasó en la Mars Pathfinder. EDF llega al 100 % de utilización a cambio de prioridades dinámicas. Con el monitor ya estructurado en tareas, el [capítulo 6](https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html) le agrega la restricción que decide cuánto vive en el campo: la energía.

## Pruébate

### Pruébate

- **Tres tareas $(C, T)$ en ms: $(1, 5)$, $(2, 8)$ y $(3, 20)$. ¿Cuánto vale $U$ y garantiza la cota de Liu y Layland que RM cumple?**
  Respuesta: $U = 0{,}2 + 0{,}25 + 0{,}15 = 0{,}6$, y la cota para $n = 3$ es 0,7798: $0{,}6 \le 0{,}7798$, así que RM cumple todos los plazos sin más análisis.
- **Dos tareas, $(2, 4)$ y $(3, 8)$: $U = 0{,}875$ pasa la cota de 0,8284. ¿Significa que fallan?**
  Respuesta: No. La cota es suficiente, no necesaria. Con el análisis de tiempo de respuesta, la segunda tiene $R = 3 + \lceil R/4 \rceil \cdot 2$: 3, 5, 7, 7, y $7 \le 8$: cumple. Son periodos armónicos (8 es múltiplo de 4), por eso RM llega hasta $U = 1$.
- **¿Cuál es el hiperperiodo de tareas con periodos 4, 10 y 20 ms, y por qué se usa?**
  Respuesta: mcm(4, 10, 20) = 20 ms. Pasado ese tiempo el patrón de liberaciones se repite exacto, así que basta mirar un hiperperiodo para ver todo el comportamiento.
- **Con $U = 0{,}98$ y plazo igual al periodo, ¿cumple EDF? ¿Y RM?**
  Respuesta: EDF cumple, porque $U \le 1$. RM no tiene garantía por la cota (0,98 está sobre 0,7798 o 0,8284) y depende del conjunto: puede cumplir con periodos armónicos o fallar.
- **¿Por qué una tarea de prioridad media puede retrasar a una de prioridad alta sin tocar su cerrojo?**
  Respuesta: Porque desaloja a la tarea baja que tiene el cerrojo; mientras la media corre, la baja no avanza ni lo suelta, y la alta espera. Sin herencia, ese retraso no tiene cota.
- **Una tarea de FreeRTOS que protege una variable con un semáforo binario sufre inversión de prioridad. ¿Qué cambias y por qué ayuda?**
  Respuesta: Cambias el semáforo binario por un mutex (`xSemaphoreCreateMutex`): el mutex implementa herencia de prioridad, así que la tarea baja que lo tiene corre con la prioridad de la alta que espera y la media no la desaloja.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el efecto o anomalía de Dhall y por qué la tasa monotónica deja de ser óptima, o de tener una cota decente, cuando hay varios procesadores?
   Pista: busca «Dhall effect global rate monotonic multiprocessor».
2. ¿Qué es el análisis probabilístico del tiempo de ejecución (pWCET) y qué ventaja tiene sobre medir el peor caso a mano cuando el procesador es complejo?
   Pista: busca «measurement-based probabilistic timing analysis pWCET».
3. ¿Cómo se atienden tareas **aperiódicas** (un botón, un mensaje que llega cuando quiere) sin romper los plazos de las periódicas?
   Pista: busca «polling server deferrable server real-time».
4. ¿Qué cambia en el análisis cuando el plazo es menor que el periodo? ¿Qué es la planificación *Deadline Monotonic*?
5. ¿En qué se diferencia correr tareas de tiempo real con `PREEMPT_RT` de hacerlo con un hipervisor de particiones o con Xenomai (un núcleo de tiempo real que corre junto a Linux)?
   Pista: busca «PREEMPT_RT vs Xenomai dual kernel latency».

## Para saber más

### Para saber más

- [Glenn Reeves, «What really happened on Mars?» (1997)](https://www.cs.unc.edu/~anderson/teach/comp790/papers/mars_pathfinder_long_version.html) · el relato del jefe del equipo de software, en inglés
- [Mike Jones, «What really happened on Mars Rover Pathfinder», RISKS Digest 19.49](https://catless.ncl.ac.uk/Risks/19/49) · el resumen de la charla de David Wilner que desató la discusión, en inglés
- [Lee y Seshia, Introduction to Embedded Systems, capítulo 12 (planificación)](https://ptolemy.berkeley.edu/books/leeseshia/) · RM, EDF y la inversión de prioridad con ejemplos, gratis, en inglés
- [Buttazzo, Hard Real-Time Computing Systems](https://link.springer.com/book/10.1007/978-1-4614-0676-1) · el libro de referencia del área, en inglés
- [Liu y Layland, «Scheduling Algorithms for Multiprogramming in a Hard-Real-Time Environment» (JACM, 1973)](https://en.wikipedia.org/wiki/Rate-monotonic_scheduling) · el artículo original y la tasa monotónica en una página pública que lo cita, en inglés
- [Documentación de FreeRTOS en ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/system/freertos.html) · las diferencias del ESP32 con el FreeRTOS estándar, en inglés
- [Documentación de planificación de Zephyr](https://docs.zephyrproject.org/latest/kernel/services/scheduling/index.html) · prioridades, hilos cooperativos y EDF, en inglés
- [Wokwi: guía del ESP32](https://docs.wokwi.com/guides/esp32) · los ejemplos de FreeRTOS que corren en el simulador, en inglés
