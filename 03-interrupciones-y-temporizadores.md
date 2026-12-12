---
titulo: "Interrupciones y temporizadores"
curso: "Sistemas embebidos e IoT"
posicion: "Capítulo 03 de 11"
url: https://aaramirez.github.io/sistemas-embebidos/03-interrupciones-y-temporizadores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Interrupciones y temporizadores

*Un programa que pregunta una y otra vez si pasó algo pierde lo que ocurre entre pregunta y pregunta. Este capítulo enseña la alternativa: dejar que el hardware avise. Veremos qué es una interrupción y qué sucede paso a paso en el ESP32, cómo se escribe una rutina de servicio (ISR) que haga lo mínimo, por qué una variable compartida con una interrupción necesita volatile y una sección crítica, cómo cuentan el tiempo los temporizadores de hardware y qué hace el perro guardián (watchdog) cuando el programa se cuelga. El monitor de plantas gana un botón atendido por interrupción, un tic de un segundo y su primera defensa contra los cuelgues.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-embebidos/03-interrupciones-y-temporizadores.html.

El material de Computación está en proceso de curado: puede tener errores.

**El hilo del curso.** En [el capítulo 2](https://aaramirez.github.io/sistemas-embebidos/02-entradas-y-salidas.html) el botón del GPIO 14 se leía con un `digitalRead` dentro del bucle. Funciona mientras el bucle sea rápido; si el programa se ocupa de otra cosa durante medio segundo, una pulsación breve se pierde. Aquí el monitor de plantas atiende el botón por **interrupción**, marca el paso de cada segundo con un **temporizador** de hardware y se protege de los cuelgues con el **perro guardián**. Parte de la carpeta `embebidos/cap02`.

## Sondeo frente a interrupción

> **Imagínalo así.** Esperas una visita. Puedes asomarte a la ventana cada diez minutos (sondeo), y si el repartidor pasó entre dos asomadas, no lo viste. O puedes dejar que el timbre te avise (interrupción): sigues con lo tuyo, el timbre suena, atiendes y vuelves a lo que hacías.

El **sondeo** (*polling*) es preguntar por turnos. Es simple y predecible, pero tiene dos costos: gasta la CPU (*central processing unit*, unidad central de proceso) preguntando aunque no pase nada, y puede perder un evento si ocurre y se va entre dos preguntas. Una **interrupción** (*interrupt*) invierte el orden: el hardware avisa y la CPU suspende lo que hace, ejecuta una pequeña función llamada **rutina de servicio** (*interrupt service routine*, ISR) y regresa al punto exacto donde iba.

*Diagrama: **Un pulso corto entre dos lecturas.** Arriba, el programa que sondea el pin cada 10 ms no ve un pulso de 2 ms que cae entre dos lecturas. Abajo, la interrupción detiene el trabajo principal en el instante del flanco (*edge*, el cambio de nivel de la señal), ejecuta la ISR en microsegundos y devuelve el control.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/03-interrupciones-y-temporizadores.html#03-diagrama-1))

El sondeo sigue siendo la mejor opción cuando el evento es lento y el bucle es rápido (como el botón del capítulo 2 con su filtro). La interrupción gana cuando el evento es breve, impredecible o debe atenderse con poca demora: un pulso de un sensor, un dato que llega por el puerto serie, la alarma de un temporizador.

## Qué sucede en una interrupción

*Diagrama: **La vida de una interrupción.** El periférico levanta una petición, la CPU termina la instrucción en curso, guarda su contexto, salta a la ISR a través de la tabla de vectores, la ISR hace lo mínimo y sale, la CPU restaura el contexto y el programa principal sigue; el dato se procesa después.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/03-interrupciones-y-temporizadores.html#03-diagrama-2))

El **contexto** es lo que la CPU necesita para reanudar: el contador de programa y los registros. La ISR debe devolverlo intacto, y el compilador se encarga de guardar y restaurar lo que la ISR use. El tiempo entre el flanco y la primera instrucción de la ISR es la **latencia de interrupción** (*interrupt latency*). En un ESP32 es del orden de unos pocos microsegundos con el código y los datos en la RAM interna; si la función está en la flash y la caché falla, puede crecer bastante. Por eso hay una regla: **la ISR va en la RAM de instrucciones** (IRAM, *instruction RAM*; se marca con `IRAM_ATTR`) y no llama a nada que viva en la flash.

Quién decide cuál interrupción se atiende primero depende del chip:

*Diagrama: **El controlador de interrupciones.** Un Cortex-M tiene un NVIC (*Nested Vectored Interrupt Controller*, controlador de interrupciones vectorizado y anidado) con prioridad programable por fuente. El ESP32 (Xtensa) no lo tiene: una **matriz de interrupciones** conecta unas setenta fuentes a las 32 interrupciones de cada núcleo, y cada interrupción de la CPU trae un nivel fijo. Abajo, una de nivel alto desplaza a una de nivel bajo; otra del mismo nivel espera su turno.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/03-interrupciones-y-temporizadores.html#03-diagrama-3))

En Arduino-ESP32 no se elige ese nivel a mano: el núcleo y ESP-IDF (*Espressif IoT Development Framework*, el entorno de desarrollo oficial del fabricante) asignan uno por omisión (nivel 1 casi siempre). Lo que sí debes recordar es la regla general: una interrupción de mayor prioridad interrumpe a una ISR de menor; una de igual o menor prioridad espera.

## La rutina de servicio: lo mínimo, y rápido

Una ISR no es un programa corriente. Corre con el programa principal congelado y, a veces, con otras interrupciones esperando; por eso hay reglas:

- **Corta**: unas pocas instrucciones. Nada de `delay()`, ni bucles largos, ni esperar a nadie.
- **Sin imprimir**: `Serial.print` puede bloquear y no se debe llamar desde una ISR. Si necesitas ver algo, la ISR anota un dato y el `loop()` lo imprime.
- **En IRAM**: la función lleva `IRAM_ATTR`.
- **Sin reservar memoria** ni llamar a funciones que usen bloqueos del sistema (en FreeRTOS existen variantes con sufijo `FromISR`, tema del capítulo [5](https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html)).
- **Anota y sal**: pone una bandera, cuenta, guarda un valor; el trabajo pesado lo hace el programa principal.

Así se registra la interrupción del botón del GPIO 14 con Arduino:

```
attachInterrupt(digitalPinToInterrupt(14), alBoton, FALLING);
```

`FALLING` es el flanco de bajada, que con `INPUT_PULLUP` es el momento de presionar. Otras opciones: `RISING` (subida), `CHANGE` (cualquiera) y niveles `LOW` y `HIGH`. Un detalle: el rebote del capítulo 2 no desaparece por usar interrupciones; **cada rebote es otra interrupción**. La ISR del capítulo filtra con el tiempo transcurrido, comparando `millis()` con la última aceptada.

## Variables compartidas: `volatile` y secciones críticas

Una variable que escriben la ISR y el programa principal tiene dos problemas.

**Primero, el compilador no sabe que hay otra fuente.** Si el `loop()` lee una variable en un bucle, el compilador puede decidir leerla una sola vez y guardarla en un registro, porque «nadie más la cambia». Se evita con `volatile`: le dice al compilador que el valor puede cambiar en cualquier momento y que debe leerlo de la memoria cada vez.

**Segundo, `volatile` no hace atómicas las operaciones**: una operación **atómica** (*atomic*) es la que ocurre de una sola vez, sin que nada pueda partirla en medio. Un `contador++` no es una instrucción: son tres pasos (leer, sumar, escribir). Si la interrupción cae entre «leer» y «escribir» y también suma, la tarea pisa el resultado con su copia vieja y **se pierde una cuenta**. Es una **condición de carrera** (*race condition*): el resultado depende del instante exacto en que ocurre la interrupción, de modo que falla de manera intermitente y es muy difícil de reproducir.

*Diagrama: **La interrupción que se mete en medio de `contador++`.** La tarea lee 5; llega la ISR, que suma uno y deja 6; la tarea, que sigue con su copia de 5, suma uno y escribe 6. Se esperaba 7.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/03-interrupciones-y-temporizadores.html#03-diagrama-4))

La solución es la **sección crítica** (*critical section*): un tramo de código durante el cual la interrupción no puede entrar. En el ESP32 se hace con un candado (*spinlock*) llamado `portMUX` de FreeRTOS:

```
portMUX_TYPE mux = portMUX_INITIALIZER_UNLOCKED;
volatile uint32_t pulsaciones = 0;

// En el programa principal: leer y poner a cero sin que la ISR se cuele
portENTER_CRITICAL(&mux);
uint32_t copia = pulsaciones;
pulsaciones = 0;
portEXIT_CRITICAL(&mux);

// Dentro de la ISR se usan las variantes con sufijo _ISR
portENTER_CRITICAL_ISR(&mux);
pulsaciones++;
portEXIT_CRITICAL_ISR(&mux);
```

La sección crítica debe ser **brevísima**: mientras dura, el chip no atiende interrupciones. Una alternativa para un dato simple es una variable atómica o pasar el dato por una cola, que verás con FreeRTOS.

> **Laboratorio interactivo: Condición de carrera: provoca la pérdida de una cuenta y arréglala con una sección crítica**
>
> Con «Un incremento paso a paso» ves los tres pasos de `contador++` de la tarea y dónde cae la interrupción (la posición se elige con el segundo deslizador: «tras leer» y «tras sumar» son los dos huecos peligrosos). Deja la sección crítica desmarcada, fija la posición en «tras leer» y pulsa el botón: la variable avanza de a uno en lugar de dos. Ahora pulsa «Ejecutar 1.000 incrementos» con 30 interrupciones por cada 100 incrementos y mira cuántas cuentas se perdieron (la cifra varía con la semilla, y siempre es mayor que cero). Marca la sección crítica y repite: cero pérdidas, porque la interrupción espera al final del incremento. Baja las interrupciones a 0 y verás por qué estos fallos escapan a las pruebas: sin interrupciones, el código parece correcto.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/03-interrupciones-y-temporizadores.html#03-lab-1

## Temporizadores de hardware: contar el tiempo sin la CPU

Un **temporizador** (*timer*) es un contador de hardware que sube con un reloj y puede avisar al llegar a un valor, sin que la CPU gaste ciclos. El ESP32 tiene cuatro temporizadores de propósito general de 64 bits con un divisor de frecuencia configurable. Sirven para tres cosas:

- **Periódico con recarga automática**: al llegar a la alarma genera una interrupción y vuelve a cero. Es el «tic» de un reloj.
- **De un disparo**: una sola interrupción, para un retardo o un tiempo de espera.
- **Lectura del contador**: el programa lee el valor (con `timerRead` en Arduino-ESP32) cuando quiere; la diferencia entre dos lecturas es el tiempo que pasó, por ejemplo lo que tardó una tarea.

Ojo con lo que **no** hacen: estos temporizadores no guardan el instante en que llega un flanco externo. Esa medida (la captura) la hacen otros periféricos del ESP32.

*Diagrama: **Tres usos de un temporizador.** Un contador que sube; la alarma lanza la ISR. A la izquierda se recarga solo y repite; al centro se detiene tras una vez; a la derecha, el programa lee el contador en dos instantes y la diferencia es el tiempo transcurrido.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/03-interrupciones-y-temporizadores.html#03-diagrama-5))

Un contador de 64 bits a 1 MHz (una cuenta por microsegundo) tarda unos **585.000 años** en desbordarse; uno de 32 bits, apenas **71,6 minutos**, y `millis()` (que cuenta milisegundos en 32 bits) se desborda a los **49,7 días**. Por eso el código que compara tiempos escribe `ahora - ultimo >= intervalo` con enteros sin signo y no `ahora >= ultimo + intervalo`: la resta da la respuesta correcta aunque el contador haya dado la vuelta.

Con Arduino-ESP32 3.x, un tic de un segundo se configura así (en el núcleo 2.x las funciones son otras; el programa de abajo cubre ambas):

```
hw_timer_t *tic = timerBegin(1000000);          // 1 MHz: una cuenta = 1 µs
timerAttachInterrupt(tic, &alTic);
timerAlarm(tic, 1000000, true, 0);              // alarma a 1.000.000 µs, con recarga
```

La ISR del temporizador solo sube una bandera; la rutina del `loop()` la baja y hace el trabajo (leer la humedad, por ejemplo).

> **Laboratorio interactivo: Temporizador y perro guardián: elige la alarma, mira la carga de la CPU y provoca un reinicio**
>
> En el primer panel, mueve la alarma del temporizador y la duración de la ISR: con 1.000 µs y 20 µs hay 1.000 interrupciones por segundo y la CPU gasta el 2 % en ellas; con una alarma de 50 µs y la misma ISR, el 40 %. En el segundo panel, un programa se cuelga a los 5 s. Con un plazo de 3 s y alimentación cada 1 s, la última alimentación ocurre a los 4 s y el chip se reinicia a los 7 s; vuelve a arrancar y se cuelga de nuevo a los 12 s. Sube los segundos entre alimentaciones hasta 3 o más sin colgar el programa: el perro vence igual porque se le alimentó tarde.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/03-interrupciones-y-temporizadores.html#03-lab-2

## El perro guardián (*watchdog*)

> **Imagínalo así.** Un vigilante nocturno debe pulsar un botón cada tres minutos para demostrar que está despierto. Si no lo pulsa, suena una alarma y alguien viene a ver qué pasó. El *watchdog* es ese botón: un contador regresivo que el programa debe **alimentar** (reiniciar) a tiempo; si llega a cero, el chip se reinicia.

Un dispositivo embebido no tiene a nadie que lo reinicie a mano: un cuelgue (un bucle infinito, un bloqueo, una interrupción que nunca termina) lo deja muerto en el campo. El **perro guardián** (*watchdog timer*, WDT) es un temporizador de hardware independiente del programa que lo reinicia si deja de ser alimentado.

*Diagrama: **El perro guardián.** Arriba, un programa sano alimenta al contador antes de que llegue a cero. Abajo, el programa se cuelga a los 5 s, deja de alimentarlo, llega a cero y el chip se reinicia. A la derecha, los tres vigilantes del ESP32.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/03-interrupciones-y-temporizadores.html#03-diagrama-6))

El ESP32 tiene varios vigilantes. El **de arranque** (RTC WDT, *real-time clock watchdog timer*, el perro guardián del bloque de reloj de tiempo real) cubre desde el encendido. El **de interrupciones** (*interrupt watchdog*, IWDT) reinicia el chip si las interrupciones quedan bloqueadas demasiado tiempo, por ejemplo por una sección crítica excesiva. El **de tareas** (*task watchdog*, TWDT) vigila que las tareas de FreeRTOS cedan la CPU y alimenten al perro. En Arduino-ESP32 el TWDT vigila por omisión la tarea de inactividad, y puedes sumar tu propio código con `esp_task_wdt_add` y `esp_task_wdt_reset`. La regla: **se alimenta al perro solo desde el código que prueba que todo funciona**, nunca desde una ISR ni desde un temporizador que sigue vivo aunque el programa esté colgado, porque eso lo vuelve inútil.

## El programa del capítulo

El monitor de plantas atiende el botón por interrupción, marca un tic de un segundo con un temporizador y alimenta al perro en cada vuelta del bucle. Conserva del capítulo 2 la lectura de la humedad (ahora una vez por tic) y deja de lado el brillo con PWM: el LED vuelve a ser digital para marcar el segundo. Para ver el watchdog actuar, a la quinta pulsación el programa se cuelga a propósito.

```
// embebidos/cap03/sketch.ino: el monitor de plantas, capitulo 3
#include <esp_task_wdt.h>

const int LED = 2;
const int BOTON = 14;
const int HUMEDAD = 34;          // el potenciometro del capitulo 2
const int CRUDO_SECO = 3200;     // calibracion del capitulo 2
const int CRUDO_MOJADO = 1400;
const unsigned long REBOTE_MS = 50;

portMUX_TYPE mux = portMUX_INITIALIZER_UNLOCKED;
volatile uint32_t flancos = 0;        // todos los flancos de bajada (con rebotes)
volatile uint32_t pulsaciones = 0;    // los que pasan el filtro de tiempo
volatile uint32_t ultimoMs = 0;
volatile bool ticListo = false;
hw_timer_t *tic = nullptr;

void IRAM_ATTR alBoton() {
  uint32_t ahora = millis();
  portENTER_CRITICAL_ISR(&mux);
  flancos++;
  if (ahora - ultimoMs > REBOTE_MS) { pulsaciones++; ultimoMs = ahora; }
  portEXIT_CRITICAL_ISR(&mux);
}

void IRAM_ATTR alTic() { ticListo = true; }   // solo sube una bandera

float humedadPct(int crudo) {
  float p = (CRUDO_SECO - crudo) * 100.0f / (CRUDO_SECO - CRUDO_MOJADO);
  return constrain(p, 0.0f, 100.0f);
}

void setup() {
  Serial.begin(115200);
  pinMode(LED, OUTPUT);
  pinMode(BOTON, INPUT_PULLUP);
  analogReadResolution(12);
  analogSetPinAttenuation(HUMEDAD, ADC_11db);
  attachInterrupt(digitalPinToInterrupt(BOTON), alBoton, FALLING);

#if ESP_ARDUINO_VERSION_MAJOR >= 3
  tic = timerBegin(1000000);                    // 1 MHz
  timerAttachInterrupt(tic, &alTic);
  timerAlarm(tic, 1000000, true, 0);            // cada 1 s, con recarga
  esp_task_wdt_config_t cfg = { .timeout_ms = 3000, .idle_core_mask = 0, .trigger_panic = true };
  if (esp_task_wdt_reconfigure(&cfg) != ESP_OK) esp_task_wdt_init(&cfg);
#else
  tic = timerBegin(0, 80, true);                // 80 MHz / 80 = 1 MHz
  timerAttachInterrupt(tic, &alTic, true);
  timerAlarmWrite(tic, 1000000, true);
  timerAlarmEnable(tic);
  esp_task_wdt_init(3, true);
#endif
  esp_task_wdt_add(NULL);                       // vigila esta tarea (loop)
  Serial.println("Monitor de plantas: capitulo 3");
}

void loop() {
  esp_task_wdt_reset();                         // el perro se alimenta aqui

  if (ticListo) {
    ticListo = false;
    digitalWrite(LED, !digitalRead(LED));       // el LED hace un tic por segundo
    portENTER_CRITICAL(&mux);
    uint32_t f = flancos, p = pulsaciones;
    portEXIT_CRITICAL(&mux);
    Serial.printf("flancos=%lu pulsaciones=%lu humedad=%.1f %%\n", (unsigned long)f, (unsigned long)p, humedadPct(analogRead(HUMEDAD)));
  }

  if (pulsaciones >= 5) {
    Serial.println("Me cuelgo a proposito: el watchdog me reiniciara en 3 s");
    while (true) { delay(100); }                // no vuelve a alimentar al perro
  }
}
```

### Práctica (en el navegador): Cuenta pulsaciones por interrupción, mira los rebotes que entran y provoca un reinicio del watchdog

Parte del proyecto de Wokwi del capítulo 2 (el botón `btn1` ya está en el GPIO 14).

1. Pega el programa del capítulo en `sketch.ino` y ejecútalo. El LED del GPIO 2 cambia cada segundo y la consola imprime una línea por segundo.
2. Gira un poco la perilla del potenciómetro y mira cómo cambia `humedad` en cada línea. Presiona el botón con el ratón una vez y mira `flancos` y `pulsaciones` en la siguiente línea. Repite unas cuantas veces: `flancos` crece más que `pulsaciones` porque el simulador genera rebotes y cada uno dispara la ISR; el filtro de 50 ms deja pasar uno por pulsación.
3. Agrega `"bounce": "0"` al botón en `diagram.json` y repite: ahora `flancos` y `pulsaciones` coinciden.
4. Presiona el botón cinco veces. El programa imprime «Me cuelgo a proposito», el LED deja de cambiar y, unos 3 s después, el watchdog reinicia el chip: en la consola aparece el mensaje de reinicio y el programa arranca de nuevo con los contadores en cero.
5. Cambia `REBOTE_MS` a 1 y repite el paso 2: más rebotes cuentan como pulsaciones.

**Qué observar:** el programa nunca pierde una pulsación aunque el `loop()` esté ocupado, y el reinicio por watchdog devuelve al sistema a un estado conocido. El número exacto de flancos extra varía de una ejecución a otra.

> **En la práctica.** **Dónde vive esto hoy.** Un teclado de computador avisa por interrupción cada tecla; una tarjeta de red avisa cuando llegó un paquete; un router reinicia solo cuando se cuelga gracias a su watchdog. En una ISR bien escrita, la única diferencia entre un sistema fiable y uno que «a veces falla» suele ser una variable compartida sin proteger o un perro guardián que nadie configuró.

## La idea clave

Una interrupción responde al mundo sin esperar: el hardware avisa, la CPU suspende lo que hace, ejecuta una rutina de servicio y vuelve. Esa rutina corre con el programa principal congelado, así que debe ser corta, estar en IRAM y limitarse a anotar un dato. Las variables que comparte con el programa principal son `volatile` y se protegen con secciones críticas, porque `contador++` son tres pasos y una interrupción puede caer en medio. Los temporizadores cuentan el tiempo en hardware, sin gastar CPU, y el perro guardián reinicia el chip si el programa deja de demostrar que está vivo. Una interrupción responde al mundo sin esperar; la ISR hace lo mínimo y deja el resto al programa principal.

## Pruébate

### Pruébate

- **Un pulso de 2 ms llega a un programa que lee el pin cada 10 ms. ¿Qué probabilidad tiene de ser visto y cómo se arregla?**
  Respuesta: Se ve solo si una lectura cae dentro de los 2 ms: 2 / 10 = 20 % de las veces. Se arregla con una interrupción por flanco.
- **¿Por qué una ISR no debe llamar a `Serial.print` ni a `delay`?**
  Respuesta: Porque pueden bloquear o esperar, y mientras la ISR corre el programa principal (y otras interrupciones) están detenidos. La ISR anota un dato y el `loop()` lo imprime.
- **¿Qué problema resuelve `volatile` y cuál no?**
  Respuesta: Evita que el compilador guarde en un registro una variable que cambia por fuera del flujo normal; no hace atómico un `contador++`, que sigue siendo leer, sumar y escribir.
- **La tarea lee `contador = 5`; antes de escribir, la ISR lo sube a 6. ¿Qué valor queda al final y qué debía quedar?**
  Respuesta: Queda 6 y debía quedar 7: la tarea escribe 5 + 1 = 6 con su lectura vieja.
- **Un temporizador a 1 MHz tiene la alarma en 500 y la ISR dura 20 µs. ¿Cuántas interrupciones por segundo y qué carga de CPU?**
  Respuesta: El periodo es 500 µs, así que 2.000 interrupciones por segundo; la carga es 20 / 500 = 4 %.
- **¿Cuándo se desborda `millis()` y por qué la resta `ahora - ultimo` sigue funcionando?**
  Respuesta: A los 49,7 días (32 bits en milisegundos); con enteros sin signo la resta da la diferencia correcta aunque el contador haya dado la vuelta.
- **Un programa se cuelga y el watchdog tiene un plazo de 3 s. Si la última alimentación fue a los 4 s, ¿cuándo se reinicia el chip?**
  Respuesta: A los 7 s.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la inversión de prioridades y cómo puede un mutex de FreeRTOS provocarla?
   Pista: busca «priority inversion Mars Pathfinder».
2. ¿Qué diferencia hay entre una sección crítica con spinlock y desactivar todas las interrupciones?
   Pista: busca «ESP32 portENTER_CRITICAL spinlock dual core».
3. ¿Cómo se hace una cola de eventos entre una ISR y una tarea con `xQueueSendFromISR`?
   Pista: busca «FreeRTOS xQueueSendFromISR ESP32».
4. ¿Qué periférico del ESP32 captura flancos externos con una marca de tiempo y cómo se mide con él la frecuencia de una señal?
   Pista: busca «ESP32 input capture timestamp edge frequency measurement».
5. ¿Qué causas de reinicio distingue el ESP32 y cómo se lee la razón del último reinicio?
   Pista: busca «esp_reset_reason ESP32».

## Para saber más

### Para saber más

- [Arduino-ESP32: interrupciones de GPIO y temporizadores](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/timer.html) · timerBegin y timerAlarm, en inglés
- [ESP-IDF: watchdogs](https://docs.espressif.com/projects/esp-idf/en/v5.3/esp32/api-reference/system/wdts.html) · IWDT, TWDT y su configuración, en inglés
- [ESP-IDF: manejo de interrupciones](https://docs.espressif.com/projects/esp-idf/en/v5.3/esp32/api-reference/system/intr_alloc.html) · niveles y la matriz de interrupciones, en inglés
- [Wokwi: ESP32](https://docs.wokwi.com/guides/esp32) · qué simula y qué no, en inglés
