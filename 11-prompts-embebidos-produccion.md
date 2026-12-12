---
titulo: "Prompts para generar firmware de producción"
curso: "Sistemas embebidos e IoT"
posicion: "Capítulo 11 de 11"
url: https://aaramirez.github.io/sistemas-embebidos/11-prompts-embebidos-produccion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Prompts para generar firmware de producción

*Pídele a un asistente de inteligencia artificial «un programa que lea la humedad y la publique por MQTT» y en diez segundos tendrás un firmware que funciona en tu mesa. No dormirá, así que la batería durará 20,8 horas; no tendrá plazo para reconectar, así que el primer corte de red lo dejará esperando para siempre; llevará la clave del Wi-Fi escrita en el código, publicará sin cifrar y no habrá manera de arreglarlo sin un cable. Nada de eso falla en la demo, porque en la demo la red es perfecta y siempre hay un USB. Este capítulo convierte lo que enseñó el curso (interrupciones, tiempo real, energía, cifrado y actualizaciones) en instrucciones por escrito: un archivo de instrucciones del monitor, un prompt para cada pieza y una lista de criterios con pruebas en el simulador para revisar lo que el asistente entregue.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-embebidos/11-prompts-embebidos-produccion.html.

El material de Computación está en proceso de curado: puede tener errores.

**El hilo del curso.** El monitor ya mide, decide, duerme, habla por MQTT, se cuenta en un panel y sabe quién es y cómo actualizarse ([capítulos 1 a 10](https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html)). Falta una pregunta práctica: hoy buena parte del código inicial lo escribe un asistente de inteligencia artificial (IA), y un asistente solo produce lo que se le pide. Este capítulo recoge lo que aprendiste y lo deja por escrito, con los pines, las tareas, las cifras de energía, los temas y las versiones del monitor.

## La distancia entre una demo y un firmware en el campo: lo que el asistente omite si no se pide

> **Imagínalo así.** Un auto de exhibición y un auto de reparto arrancan igual, y en la feria se ven iguales. Pero el de reparto aguanta la lluvia, los baches, un conductor distraído y doce meses sin taller. Nadie lo diseña así por casualidad: alguien escribió, antes de construirlo, qué tenía que aguantar. Un asistente al que le pides «un auto» te entrega el de exhibición.

Pides: «escribe el firmware de un monitor de plantas con un ESP32 que lea la humedad y la publique por MQTT (*Message Queuing Telemetry Transport*, el protocolo de mensajes de los capítulos 8 y 9)». Recibes algo parecido a esto. Está escrito a mano, imitando lo que suele devolver un asistente con un pedido así; lo importante es el patrón:

```
#include <WiFi.h>
#include <PubSubClient.h>

const char *ssid = "MiCasa";
const char *clave = "miClave123";
WiFiClient red;
PubSubClient mqtt(red);

void setup() {
  Serial.begin(115200);
  pinMode(25, OUTPUT);
  WiFi.begin(ssid, clave);
  while (WiFi.status() != WL_CONNECTED) delay(500);
  mqtt.setServer("test.mosquitto.org", 1883);
}

void loop() {
  while (!mqtt.connected()) { mqtt.connect("monitor-01"); delay(1000); }
  int crudo = analogRead(34);
  float h = (3200 - crudo) * 100.0 / 1800;
  digitalWrite(25, h < 30);
  char js[64];
  sprintf(js, "{\"humedad\": %.0f}", h);
  mqtt.publish("curso-iot/abc123/monitor-01/telemetria", js);
  delay(5000);
}
```

En el simulador funciona: conecta, publica cada 5 segundos y riega cuando la perilla baja de 30 %. Es **correcto y no sirve para el campo**, y cada defecto es una lección de un capítulo anterior que el asistente no aplicó porque no se la pediste:

- **`delay()` en todas partes y la radio encendida.** El monitor no duerme: a 120 mA, la batería de 2.500 mAh dura **20,8 horas**, no los 235 días que prometía el [capítulo 6](https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html).
- **Reconexión que bloquea.** El `while` de `connect` no tiene plazo ni espera creciente y no alimenta a ningún perro guardián (*watchdog*, [capítulo 3](https://aaramirez.github.io/sistemas-embebidos/03-interrupciones-y-temporizadores.html)): un corte de red es un cuelgue, y el cuelgue nadie lo reinicia.
- **Credenciales en el código y sin cifrar** (sin seguridad de la capa de transporte, *Transport Layer Security*, TLS)**.** La clave del Wi-Fi queda en el repositorio, el puerto 1883 manda todo en claro y el identificador `monitor-01` es el mismo en todas las unidades ([capítulo 10](https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html)).
- **Una lectura cruda es una lectura creíble.** Con el cable del sensor suelto, `h` sale cerca de cero, el programa «ve» suelo seco y el relé riega sin fin, porque no hay histéresis, ni tiempo máximo, ni falla ([capítulo 4](https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html)).
- **Sin pensar en el tiempo real.** Todo va en un solo bucle; si mañana se agrega una interrupción, nadie decidió qué hace la ISR (rutina de servicio de interrupción, *interrupt service routine*) ni a quién protege el bus ([capítulos 3 y 5](https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html)).
- **Sin versión y sin OTA** (*over-the-air*, actualización remota)**.** Un error en una unidad colgada en un invernadero se arregla yendo con un cable USB ([capítulo 10](https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html)).

Nada de esto es un descuido del asistente: sale cuando el pedido no lo menciona. El patrón se vio en [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/14-prompts-distribuidos-produccion.html) y en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/13-prompts-seguridad-produccion.html). En un firmware hay una diferencia más: lo que no se pide **no se puede arreglar después** desde un escritorio, porque el aparato está colgado de una pared.

*Diagrama: **Lo que se ve y lo que falta.** Sobre la línea de flotación, lo que el asistente entrega y funciona en la mesa. Debajo, seis cosas que no se pidieron y que solo fallan en el campo: la radio siempre encendida, la reconexión que bloquea sin perro guardián, las credenciales, el identificador repetido y el puerto sin cifrar, la lectura cruda sin detección de fallas, un solo bucle sin plazos de tiempo real y la falta de actualización.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/11-prompts-embebidos-produccion.html#11-diagrama-1))

> **Laboratorio interactivo: Demo o producción: el monitor generado con un prompt corto y con uno completo, corriendo una semana**
>
> La línea de tiempo tiene 1.008 cuadros, uno por cada lectura de 10 minutos en una semana. La barra de arriba es el firmware de la demo y la de abajo, el de producción. Elige la alimentación, la carga de la batería, cuántos cortes de red hay y si el firmware se cuelga una vez; «Correr la semana» la reproduce y la tabla cuenta lecturas y criterios. Pruebas guiadas: (1) con la batería llena y la semilla 42, la demo se queda sin carga a las 20,8 horas y entrega 125 lecturas; (2) con USB, la demo vive pero pierde 217 lecturas, porque el primer corte o el cuelgue no tienen remedio; (3) con la batería casi vacía (300 mAh), el firmware de producción pasa al modo ahorro a las 114 horas, entrega 737 de las 738 lecturas que se propuso y llega al final de la semana; (4) sin cortes y sin cuelgue, mira cuántos de los cuatro criterios cumple todavía la demo con USB (tres).
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/11-prompts-embebidos-produccion.html#11-lab-1

## El archivo de instrucciones del proyecto: placa, tareas, presupuesto y reglas que no se negocian

Repetir en cada pedido «usa el ESP32, los pines son estos» cansa y se olvida. La solución es un **archivo de instrucciones del proyecto** (*project instructions file*) que la herramienta del asistente lee al empezar cada sesión: se llama `AGENTS.md` en el formato abierto que varias herramientas aceptan, o `CLAUDE.md` en Claude Code. Es una nota para un colega nuevo: no explica la teoría, dice **qué hay, qué se espera y qué no se toca**. El método general pertenece a Ingeniería de software; aquí va lo propio de un firmware, que un asistente suele ignorar: la plataforma exacta, los plazos y los presupuestos.

Este es el del monitor. Cada línea sale de un capítulo del curso:

```
# AGENTS.md: monitor-01 (firmware del monitor de plantas)

## Plataforma
- Placa: ESP32-DevKitC V4. Se simula en Wokwi. Núcleo Arduino-ESP32 (sobre ESP-IDF y FreeRTOS).
  Lee la versión instalada, no la supongas, y di qué API cambia entre la 2.x y la 3.x.
- Lenguaje: C++. Bibliotecas aprobadas: WiFi, WiFiClientSecure, PubSubClient, Wire, SD,
  Preferences, esp_task_wdt y esp_ota_ops. Cualquier otra, se pregunta.

## Hardware (no se cambia)
- LED 2 · botón 14 (INPUT_PULLUP, a GND) · humedad 34 (ADC1: 3200 = 0 %, 1400 = 100 %) · luz 35
- I2C: SDA 21, SCL 22 (BMP180 en 0x77, OLED en 0x3C) · SPI: SCK 18, MISO 19, MOSI 23, CS 5 (microSD)
- Bomba: relé en el 25, apagado al arrancar, al dormir y cuando el sensor falla.

## Tareas (FreeRTOS, fijadas al núcleo 1)
- medir: prioridad 3, T = 4 ms · mostrar: 2, T = 10 ms · comunicar: 1, T = 20 ms.
- Prioridades por tasa monotónica; U = 0,65 frente a la cota de 0,7798 para 3 tareas.
- ISR mínimas: IRAM_ATTR, sin Serial, sin memoria dinámica; solo banderas o colas FromISR.

## Presupuesto
- Batería 18650 de 2.500 mAh. Ciclo de 600 s: medir 0,5 s a 40 mA, publicar 2 s a 120 mA,
  dormir a 10 µA. Meta: 0,443 mA y 235 días; con TLS (+1 s por ciclo) 0,643 mA y 162 días.
- Ranuras A/B de 0x140000 bytes: el firmware compilado debe caber en una.

## Conectividad
- Broker test.mosquitto.org, puerto 8883 con TLS y la CA (Certificate Authority) mosquitto.org.crt.
- Identificador de cliente MQTT: monitor-01-<sufijo>.
- Temas: curso-iot/<sufijo>/monitor-01/{telemetria,estado,comando,deseado,reportado}.
- estado es retenido ("en linea") y su última voluntad es "desconectado".
- Telemetría: {"humedad": 42, "temp": 23.5, "luz": 61, "bateria": 3.92, "bomba": false}
  y, además, "t" (marca de tiempo) y "v" (la versión): la versión va en la telemetría.

## Reglas que no se negocian
- Ningún delay() de más de 10 ms fuera de una espera con plazo. Ninguna espera sin plazo.
- Perro guardián de tareas de 20 s; se alimenta solo desde el código que prueba que todo va bien.
- Cero secretos en el código: van en secretos.h (fuera del repositorio) o en la partición nvs.
- Nada de setInsecure(). Se valida la CA y se fija la hora antes del TLS.
- Una lectura imposible es una falla, no un dato.

## Terminado significa
- Compila sin advertencias, publica la versión (1.1.0) en el campo v y pasa las pruebas con la red
  cortada, el sensor desconectado y un reinicio a mitad del ciclo.
- Antes del código, el asistente lista los supuestos que hizo.
```

Mira lo que **no** está: la teoría, la historia y las preferencias de estilo. Está lo que un asistente no puede adivinar (los pines, las cifras de energía) y lo que cambia el diseño (las prioridades, el presupuesto). Tres reglas de oficio. **Se versiona**, como el código, porque si cambia la placa o el broker cambia el firmware que se genera. **Se lee entero al revisar un resultado**, porque revisar es compararlo con él. Y **se mantiene corto**: un archivo largo se ignora en parte.

*Diagrama: **Instrucciones de arriba abajo y comprobación al final.** El archivo de instrucciones fija la plataforma, los pines, las tareas, el presupuesto y las reglas. Cada pieza (controladores, tiempo real, energía, conectividad, seguridad y OTA) tiene su propio prompt, con «antes del código dime los supuestos» y «terminado significa». Lo que entrega el asistente lo comprueba una persona con la lista de criterios y las pruebas con fallas, no el propio asistente.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/11-prompts-embebidos-produccion.html#11-diagrama-2))

Cada prompt de las secciones siguientes tiene la misma forma, para que se pueda comparar y reutilizar: **contexto** (dónde vive, con una referencia al archivo), **objetivo** (una frase), **restricciones** (lo que no se negocia), **«antes del código, dime los supuestos»** y **«terminado significa»**. Esta última frase es la más importante: convierte un deseo en una prueba.

## Prompt para los controladores: I2C y SPI con tiempos de espera, reintentos y detección de fallas

Un controlador de sensor escrito para la demo asume que el chip siempre contesta. En el campo un chip se desconecta, el cable se afloja o un dispositivo deja SDA en bajo y el bus queda trabado (lo vio el [capítulo 7](https://aaramirez.github.io/sistemas-embebidos/07-buses-de-la-placa.html)). Hay tres cosas que un asistente no pondrá solo: un **plazo** en cada transacción (`Wire.setTimeOut`, para que `endTransmission` no espere para siempre), **reintentos acotados** y una **falla** distinta de un dato. Para liberar un bus trabado, el maestro da hasta **nueve pulsos de SCL**: con ellos el esclavo termina el byte que había dejado a medias, suelta SDA y una condición de parada cierra la transacción.

### Prompt para la IA: Prompt para los controladores del BMP180, la pantalla OLED y la microSD

```
Contexto: monitor-01, sigue AGENTS.md. BMP180 en 0x77 y OLED SSD1306 en 0x3C, ambos en el I2C de SDA 21 y SCL 22; microSD por SPI con CS 5. Núcleo Arduino-ESP32.
Objetivo: tres módulos (bmp, pantalla y tarjeta), cada uno con begin() y una función que devuelve un estado (OK, REINTENTO o FALLA) además del valor.
- Cada transacción I2C con plazo de 50 ms (Wire.setTimeOut). Si endTransmission devuelve un código distinto de 0, es una falla: ante un NACK reintenta hasta 2 veces con 5 ms de pausa; ante un plazo vencido, intenta liberar el bus con hasta 9 pulsos de SCL y reintenta una vez.
- Una lectura imposible (temperatura fuera de −20 a 60 °C, o humedad cruda menor de 300 o mayor de 3900) es una falla del sensor, no un dato: no se publica como medida y la bomba se apaga.
- Tres fallas seguidas marcan el sensor como caído y se reporta en el estado; el monitor sigue sin él.
- El bus I2C se comparte entre medir y mostrar: un mutex con herencia de prioridad y 20 ms de plazo en xSemaphoreTake. Nunca se bloquea sin plazo.
- La microSD es opcional: si SD.begin(5) falla, se sigue sin registro. Cada línea de /lecturas.csv se abre, escribe y cierra.
Restricciones: sin bibliotecas nuevas; ningún delay() de más de 10 ms fuera de los reintentos.
Antes del código, dime los supuestos (por ejemplo, qué versión de Wire usas) y espera mi respuesta.
Terminado: compila, y con el BMP180 quitado del diagrama el monitor reporta la falla en lugar de inventar un valor.
```

Quitar el sensor es una **falla inyectada**: la comprobación no es leer el código, es provocar la falla y ver qué hace el monitor.

## Prompt para las tareas de tiempo real: ISR mínimas, colas entre tareas, prioridades justificadas y *watchdog*

Un asistente reparte el trabajo en tareas si se lo pides, pero elige las prioridades «a ojo»: todas en 1, o la de la red sobre la que mide. Lo que enseñó el [capítulo 5](https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html) es que las prioridades se **calculan**: por tasa monotónica el periodo menor recibe la prioridad mayor, y la utilización se compara con una cota. El prompt le pide el cálculo y lo deja a la vista.

*Diagrama: **La estructura que se le pide al asistente.** La interrupción del botón solo manda un evento a una cola. La tarea medir, de mayor prioridad, escribe en una cola de largo uno que nunca bloquea, y mostrar y comunicar leen sin quitar. El bus I2C se protege con un mutex con herencia de prioridad. Cada tarea alimenta al perro guardián solo cuando completó su trabajo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/11-prompts-embebidos-produccion.html#11-diagrama-3))

### Prompt para la IA: Prompt para las tareas de tiempo real del monitor

```
Contexto: monitor-01, sigue AGENTS.md. Tres tareas FreeRTOS fijadas al núcleo 1 con xTaskCreatePinnedToCore: medir (prioridad 3, T = 4 ms, C = 1 ms), mostrar (2, T = 10 ms, C = 2 ms) y comunicar (1, T = 20 ms, C = 4 ms).
Objetivo: la estructura de tareas, colas y sincronización; la lógica de cada tarea va después.
- Prioridades por tasa monotónica. En un comentario, muestra U = Σ C/T = 0,65 frente a la cota de Liu y Layland para 3 tareas, 0,7798.
- Cada tarea usa vTaskDelayUntil (no vTaskDelay ni delay), para no acumular deriva.
- ISR del botón del GPIO 14: IRAM_ATTR, sin Serial y sin memoria dinámica; solo xQueueSendFromISR a una cola de 8 eventos. Una tarea filtra el rebote (50 ms).
- medir deja la lectura en una cola de largo 1 con xQueueOverwrite; mostrar y comunicar la leen con xQueuePeek. Ninguna cola puede bloquear a medir.
- El bus I2C compartido va con mutex con herencia de prioridad y plazo en xSemaphoreTake.
- Perro guardián de tareas de 20 s con esp_task_wdt_add por tarea. Cada tarea lo alimenta solo tras completar su trabajo; comunicar, tras cada paso de red. Nunca desde una ISR ni desde un temporizador.
- Cuenta los plazos vencidos de cada tarea y publícalos en el estado.
Restricciones: comprueba el valor de retorno de cada xTaskCreatePinnedToCore, xQueueCreate y xSemaphoreCreateMutex; sin variables compartidas sin protección.
Antes del código, dime los supuestos y espera mi respuesta.
Terminado: compila; una prueba fuerza que mostrar tarde 30 ms y medir no pierde ningún plazo; otra deja una tarea sin alimentar al perro y la placa se reinicia.
```

Dos comprobaciones merecen subrayarse. El asistente debe **mostrar el cálculo de la utilización**: si no sale 0,65, o si cambió los tiempos para que salga, inventó. Y «una prueba deja una tarea sin alimentar al perro» obliga a que el *watchdog* esté **conectado**, no solo declarado.

## Prompt para la energía: ciclo de trabajo, sueño profundo y presupuesto de batería calculado

El asistente casi nunca duerme al microcontrolador si no se le dice: un `delay(600000)` es, para la batería, diez minutos con la radio y la CPU encendidas. El [capítulo 6](https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html) dio las cifras del monitor y el prompt las repite. Dos detalles hacen la diferencia: pedirle que **calcule antes de programar** y que sepa **qué sobrevive al sueño**.

Las tareas del capítulo 5 y el sueño profundo conviven así: las tareas corren **dentro de la ventana despierta** y la de menor prioridad, comunicar, avisa al terminar y da la orden de dormir. Un ciclo normal dura unos 2,5 s despierto; uno con riego dura más (30 s de bomba en el esqueleto) y su costo va aparte, porque la bomba tiene su propia fuente ([capítulo 4](https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html)). Lo que sobrevive al sueño vive en la memoria RTC (*Real-Time Clock*, reloj de tiempo real: una zona que sigue alimentada al dormir) y la hora se fija por NTP (*Network Time Protocol*, protocolo de hora de red). En batería, `mostrar` se apaga: una pantalla encendida cuesta más que todo el sueño.

*Diagrama: **Una ventana despierta de pocos segundos.** El temporizador despierta el chip, se mide y la lectura entra al búfer de la memoria RTC. Si toca intentar la red, se conecta al Wi-Fi (8 s de plazo), se fija la hora (5 s) y se abre el TLS y el MQTT (5 s). Si todo sale bien, se publica el búfer; si algo falla, se cuenta el fallo y se saltan ciclos con espera exponencial. En los dos casos, bomba apagada, pin retenido y sueño profundo. El perro guardián mide tiempo sin alimentarlo: un riego largo lo alimenta cada segundo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/11-prompts-embebidos-produccion.html#11-diagrama-4))

### Prompt para la IA: Prompt para el ciclo de energía del monitor

```
Contexto: monitor-01, sigue AGENTS.md. Batería 18650 de 2.500 mAh; sueño profundo con temporizador 10 µA; medir 0,5 s a 40 mA; conectar y publicar 2 s a 120 mA (picos de 240 mA); ciclo de 600 s.
Objetivo: el ciclo despertar, medir, publicar y dormir, con su presupuesto calculado.
- Antes del código, calcula el promedio en mA y los días de batería con esas cifras. El resultado esperado es 0,443 mA y 235 días; repite con 1 s extra por el saludo TLS. Si tus números difieren, di qué supuesto cambió.
- Entre ciclos: esp_sleep_enable_timer_wakeup y esp_deep_sleep_start. delay() nunca sustituye al sueño.
- Antes de dormir: bomba apagada, gpio_hold_en((gpio_num_t)25) y gpio_deep_sleep_hold_en(). Al despertar: primero el pin de la bomba como salida en bajo y recién entonces gpio_hold_dis((gpio_num_t)25) y gpio_deep_sleep_hold_dis().
- Lo que debe sobrevivir al sueño (contador de ciclos, búfer, fallos y estado de la bomba) va en RTC_DATA_ATTR; lo demás se da por perdido.
- Plazos de la ventana: Wi-Fi 8 s, NTP 5 s, TLS y MQTT 5 s; si vencen, se duerme igual. Guarda el canal y el BSSID del Wi-Fi para reconectar rápido.
- Con la batería baja (la tensión de umbral la fijas tú, por ejemplo 3,4 V, y se mide con la celda real) pasa a un ciclo de 60 minutos.
- OLED apagada en batería. Bluetooth sin iniciar. El riego se cuenta aparte: la bomba tiene su fuente.
Antes del código, dime los supuestos y espera mi respuesta.
Terminado: el código y una tabla con el promedio, los días y qué pasa con cada supuesto (con TLS, con un ciclo de 20 minutos, con 0,25 s de medición).
```

La tabla que pide el último renglón es una comprobación barata: coincide con la del capítulo 6 o no. Quien responde «durará más de un año» sin su cuenta está adivinando.

## Prompt para la conectividad: MQTT con TLS, reconexión con espera exponencial y mensajes guardados mientras no hay red

La red falla, y mucho más en un campo que en un laboratorio. La reacción ingenua es reintentar en un bucle, que gasta batería (hasta 8 s a 120 mA por intento) y, si miles de unidades lo hacen a la vez, tumba al *broker*. La reacción de producción es la **espera exponencial** (*exponential backoff*): tras cada fallo se espera el doble, con un tope, y se agrega un poco de azar (*jitter*) para que las unidades no vuelvan sincronizadas. En el monitor que duerme, «esperar» significa **saltar ciclos**: tras 1, 2 o 3 fallos seguidos se saltan 1, 3 o 7 ciclos y el tope es 7 (70 minutos).

Las cuentas del laboratorio 2 de este capítulo muestran el costo. Con 8 s de Wi-Fi por intento, un corte de red cuesta **1,643 mA** de promedio si se reintenta en cada ciclo, y **0,243 mA** si se espera con tope de 7 ciclos (un intento cada 8). Mientras tanto, las lecturas no se pierden: se guardan en un búfer en la memoria RTC (24 lecturas, 4 horas) y, al volver la red, se publican en orden con su marca de tiempo.

### Prompt para la IA: Prompt para la conectividad MQTT con TLS

```
Contexto: monitor-01, sigue AGENTS.md. Biblioteca PubSubClient (publica con QoS 0) sobre WiFiClientSecure; broker test.mosquitto.org, puerto 8883; la CA (mosquitto.org.crt) está en ca.h.
Objetivo: una función publicarBufer() y la lógica de reintento por ciclos.
- Valida el servidor con setCACert y fija la hora por NTP antes de conectar (sin hora, el certificado parece caducado). Prohibido setInsecure().
- Identificador de cliente único: monitor-01-<sufijo>. El broker expulsa al cliente anterior si dos usan el mismo.
- Última voluntad: curso-iot/<sufijo>/monitor-01/estado, "desconectado", retenida. Al conectar, publica "en linea" retenido. Un disconnect() limpio no la dispara y "en linea" quedaría retenido: antes de dormir publica "desconectado" retenido.
- Keep alive de 15 s y plazo de socket de 5 s. Ninguna espera sin plazo.
- Cada fallo suma uno, con tope de 3 antes de desplazar (1 << fallos); se saltan 2^fallos − 1 ciclos (1, 3 o 7), más un ciclo extra al azar. Un éxito pone los fallos en 0.
- Sin red, cada lectura va a un búfer circular de 24 en la memoria RTC; si se llena, se descarta la más vieja y se cuenta.
- Al volver la red, publica el búfer completo en orden, con el campo t, y vacía solo lo que se publicó con éxito.
- Suscríbete a comando; ejecuta {"regar": s} solo si no pasó valido_hasta y nunca más de 60 s seguidos, aunque la nube pida más. Un comando retenido se entrega en cada despertar: tras ejecutarlo, borra el retenido (publica uno vacío) o guarda en RTC el id del último ejecutado y no lo repitas.
Antes del código, dime los supuestos y espera mi respuesta.
Terminado: pruebas que (1) cortan la red durante 6 ciclos y muestran 6 lecturas guardadas y publicadas en orden, (2) devuelven un certificado inválido y la conexión se rechaza, (3) repiten un comando ya ejecutado y otro vencido y la bomba no se mueve.
```

## Prompt para la seguridad y la OTA: secretos fuera del código, identidad por dispositivo e imagen firmada con reversión

La seguridad es donde el asistente es más generoso con lo equivocado: te entrega la clave del Wi-Fi como un literal, un certificado de ejemplo pegado en el código y un `setInsecure()` «para que funcione». Con una OTA el riesgo es otro: puede escribir la imagen **sobre la ranura que corre** o confirmar la versión nueva en la primera línea de `setup()`, lo que anula la reversión (el [laboratorio 1 del capítulo 10](https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html) lo mostró). Por eso el prompt fija el **orden**: descargar, verificar, activar, arrancar a prueba, comprobar la salud y confirmar antes de dormir.

### Prompt para la IA: Prompt para los secretos, la identidad y la actualización remota

```
Contexto: monitor-01, sigue AGENTS.md. Tabla de particiones con ota_0 y ota_1 de 0x140000. Versiones: 1.0.0 de fábrica, 1.1.0 buena y 1.2.0 que falla al arrancar.
Objetivo: la gestión de secretos y la actualización OTA con reversión.
- Secretos: la clave del Wi-Fi y el sufijo, en secretos.h (en .gitignore, con un secretos.h.ejemplo en el repositorio) o en Preferences. Ningún literal en el .ino y ningún secreto en los mensajes de log.
- Identidad: el identificador y el certificado del dispositivo vienen de la partición nvs, uno por unidad; no hay una clave común para toda la flota.
- Versión: const char *VERSION en un solo lugar y se publica en el campo v de la telemetría.
- OTA: la imagen llega solo por HTTPS validado y se escribe en la ranura inactiva con esp_ota_begin, esp_ota_write y esp_ota_end. Se verifica la imagen antes de esp_ota_set_boot_partition. Nunca se escribe sobre la ranura que corre.
- Reversión: la imagen nueva arranca en PENDING_VERIFY. Confirma en la primera ventana, antes de dormir, con esp_ota_mark_app_valid_cancel_rollback(): tras publicar bien o, sin red, tras una prueba de salud local (sensor y hora). Nunca duermas en PENDING_VERIFY: despertar es un reinicio y la imagen pasa a ABORTED. Si la prueba falla, esp_ota_mark_app_invalid_rollback_and_reboot().
- No instales una versión menor que la actual.
Restricciones: sin servicios de red abiertos (Telnet, FTP, HTTP) en producción.
Antes del código, dime los supuestos y espera mi respuesta.
Terminado: una prueba instala la 1.1.0, otra instala la 1.2.0 y el monitor vuelve a la 1.1.0; con el .gitignore puesto, git status no muestra secretos.h.
```

Un matiz honesto: la reversión necesita que el cargador se haya compilado con ella activada. En Arduino-ESP32 eso depende de cómo se construyó el núcleo; comprueba en tu versión si lo trae y, si no, pide ESP-IDF (como se explicó en el capítulo 10).

> **Laboratorio interactivo: Arma el prompt por piezas: activa cada criterio (perro guardián, sueño profundo, TLS, OTA) y mira el código y el consumo que cambian**
>
> Cada casilla agrega al prompt la frase que corresponde, cambia una línea del código generado (en rojo lo que hace la demo, en verde lo que pide la pieza) y recalcula el consumo con el modelo del curso (2.500 mAh, 10 µA, 0,5 s a 40 mA y 2 s a 120 mA). Los dos deslizadores son supuestos tuyos: los segundos extra del saludo TLS y el tamaño del firmware compilado. Pruebas guiadas: (1) quita todo: 120 mA y 20,8 horas; (2) activa solo el sueño: 0,443 mA y 235 días; (3) suma el TLS con 1 s extra: 0,643 mA y 162 días; (4) activa la OTA y sube el firmware a 1.400 KiB: ya no cabe en una ranura A/B de 1.280 KiB.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/11-prompts-embebidos-produccion.html#11-lab-2

## Revisar lo generado: la lista de criterios de producción, las pruebas en el simulador y las pruebas de larga duración

Cuando el asistente entrega, empieza el **revisor**. Revisar firmware no es leer el código buscando errores: es comprobar una **lista de criterios**, cada uno con una prueba, y la lista sale del archivo de instrucciones. Estos son los doce del monitor; el laboratorio 1 mide cuatro de ellos en la línea de tiempo (el 6, el 7, el 8 y el 9) y los otros ocho dependen de lo que se pidió.

| # | Criterio | Cómo se comprueba | Cap. |
|---|---|---|---|
| 1 | Ninguna espera sin plazo; ningún `delay()` largo en el camino principal | Buscar `delay(` y `while` sin salida; cortar la red y ver que el ciclo termina | 3, 5 |
| 2 | ISR mínimas: `IRAM_ATTR`, sin `Serial`, solo bandera o cola `FromISR` | Leer cada ISR; pulsar el botón 50 veces seguidas y comprobar que no se pierde ni se bloquea nada | 3 |
| 3 | Prioridades justificadas: tasa monotónica y U calculada | El comentario con U = 0,65 y 0,7798 y los tiempos de cada tarea | 5 |
| 4 | Lecturas con plazo, reintento acotado y falla distinta de un dato | Quitar el BMP180 del diagrama; llevar el potenciómetro al tope | 4, 7 |
| 5 | Bomba segura: apagada al arrancar y al dormir, con tiempo máximo y límite local aunque la nube pida más | Reiniciar a mitad del riego; publicar un comando de 300 s y otro retenido que no se repita | 4, 9 |
| 6 | Perro guardián alimentado solo desde el código que prueba que todo va bien | Dejar una tarea sin alimentarlo y ver el reinicio | 3 |
| 7 | Presupuesto calculado y medido: promedio en mA y días | La tabla coincide con el capítulo 6; con un amperímetro en la placa real, también | 6 |
| 8 | Sueño profundo y estado en `RTC_DATA_ATTR` | El contador de ciclos sigue tras el sueño; `delay` no aparece entre ciclos | 6 |
| 9 | Reconexión con espera exponencial y búfer de lecturas | Cortar la red 6 ciclos; contar lecturas guardadas y publicadas en orden | 11 |
| 10 | TLS validado: CA, hora y 8883, sin `setInsecure()` | Buscar `setInsecure`; apuntar a otro certificado y ver el rechazo | 10 |
| 11 | Secretos fuera del código e identificador único por unidad | `git grep` de la clave del Wi-Fi; dos monitores con el mismo id | 10 |
| 12 | OTA A/B con versión visible y confirmación antes de dormir, tras una prueba de salud | Instalar la 1.2.0 y ver el regreso a la 1.1.0 | 10 |

*Diagrama: **El circuito de la revisión.** El prompt con el archivo de instrucciones produce un plan y los supuestos, que aprueba una persona; luego el código y sus pruebas; luego las pruebas con fallas y la lista de criterios. Si falla un criterio, se vuelve al prompt con la frase de corrección. Solo lo que cumple los doce llega al campo, por oleadas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/11-prompts-embebidos-produccion.html#11-diagrama-5))

**Las pruebas del simulador son de fallas, no de éxito.** La demo ya publicaba bien; lo que se comprueba es el camino malo: la red cortada (cambia el SSID a uno que no existe o usa el modo de prueba del esqueleto de abajo), el sensor desconectado (el potenciómetro en un tope, que equivale a un cable suelto), un reinicio a mitad del ciclo y un cuelgue provocado. Cada falla tiene su resultado esperado: lecturas guardadas, bomba apagada, reinicio del perro guardián.

**Las pruebas del asistente reflejan su código, no la falla.** Pídele que la prueba **falle primero contra la versión ingenua** (la de la demo): si pasa contra el código malo, no prueba nada.

**Las pruebas de larga duración** buscan lo que una corrida corta no ve: una fuga de memoria de unos bytes por ciclo, un contador que desborda, una deriva del reloj o un búfer que crece. En el simulador se acorta el ciclo (de 600 s a 20 s, una semana equivale a 5,6 horas) y se registran `ESP.getFreeHeap()`, `esp_reset_reason()` y el contador de reinicios. En la placa real se mide la corriente durante días. Si algo falla, se corrige y se vuelve a pedir **con la frase de la falla**: «el monitor se cuelga en el ciclo 3 si el NTP no responde; agrega un plazo y una prueba que lo reproduzca».

### Práctica (en el navegador): Pide el firmware del monitor a un asistente con los prompts del capítulo, córrelo en Wokwi y provoca fallas

Parte del proyecto de Wokwi del [capítulo 10](https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html) (ESP32, potenciómetro de humedad en el GPIO 34, relé en el 25, LED en el 2). Guarda una copia en `embebidos/cap11/`.

1. Abre un asistente de inteligencia artificial de tu elección. Pégale el archivo de instrucciones de la sección 2 y el prompt de energía, el de conectividad y el de seguridad. Pide primero el plan y los supuestos; léelos y corrige lo que haya inventado. Luego pide el código.
2. Si no tienes un asistente, usa este esqueleto de referencia. Crea además `secretos.h` (`WIFI_SSID "Wokwi-GUEST"`, `WIFI_CLAVE ""`, `WIFI_CANAL 6`, `SUFIJO "abc123"` con el tuyo) y `ca.h` (`const char CA_MOSQUITTO[] = R"EOF(...)EOF";` con el certificado `mosquitto.org.crt` del capítulo 10 en formato PEM (*Privacy-Enhanced Mail*)). En `libraries.txt` agrega `PubSubClient`. No se suscribe a `comando`: ese comportamiento solo lo pide el prompt de conectividad. No lo compilé en este texto: léelo, mídelo y no lo des por bueno.

```
// Capítulo 11: esqueleto de producción de monitor-01 (referencia; una sola tarea, sin las del capítulo 5)
#include <WiFi.h>
#include <WiFiClientSecure.h>
#include <PubSubClient.h>
#include <esp_task_wdt.h>
#include <esp_ota_ops.h>
#include <time.h>
#include "secretos.h"   // WIFI_SSID, WIFI_CLAVE, WIFI_CANAL, SUFIJO (fuera del repositorio)
#include "ca.h"         // CA_MOSQUITTO: el PEM de mosquitto.org.crt

#define PRUEBA 1        // 1: ciclo de 20 s, red cortada en los ciclos 3 a 8 y cuelgue en el 12; 0: producción
const char *VERSION = "1.1.0";
const int PIN_LED = 2, PIN_HUMEDAD = 34, PIN_LUZ = 35, PIN_BOMBA = 25;
const int CRUDO_SECO = 3200, CRUDO_MOJADO = 1400;
const float UMBRAL_ON = 30, UMBRAL_OFF = 60;
const uint64_t CICLO_US = (PRUEBA ? 20ULL : 600ULL) * 1000000ULL;
const int MAX_BUFER = 24, RIEGO_S = 30;
const float TEMP_FIJA = 23.5, BATERIA_FIJA = 3.92;   // simuladas: el esqueleto no lee el BMP180 ni la celda

struct Lectura { uint32_t t; float humedad; int luz; bool bomba; };
RTC_DATA_ATTR Lectura bufer[MAX_BUFER];
RTC_DATA_ATTR int nBufer = 0, fallos = 0, saltar = 0, descartadas = 0;
RTC_DATA_ATTR bool bomba = false;
RTC_DATA_ATTR uint32_t ciclo = 0;

WiFiClientSecure red;
PubSubClient mqtt(red);

float humedadPct(int crudo) {
  float p = (CRUDO_SECO - crudo) * 100.0 / (CRUDO_SECO - CRUDO_MOJADO);
  return constrain(p, 0.0, 100.0);
}

bool redCortada() { return PRUEBA && ciclo >= 3 && ciclo <= 8; }   // falla inyectada

bool conectarWiFi(uint32_t plazoMs) {
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_CLAVE, WIFI_CANAL);
  uint32_t t0 = millis();
  while (WiFi.status() != WL_CONNECTED) {
    if (millis() - t0 > plazoMs) return false;
    esp_task_wdt_reset();
    delay(100);
  }
  return true;
}

bool sincronizarHora(uint32_t plazoMs) {
  if (time(nullptr) > 1700000000) return true;       // el reloj sobrevive al sueño; si no, se pide otra vez
  configTime(0, 0, "pool.ntp.org");
  uint32_t t0 = millis();
  while (time(nullptr) < 1700000000) {
    if (millis() - t0 > plazoMs) return false;
    esp_task_wdt_reset();
    delay(100);
  }
  return true;
}

bool publicarBufer() {
  String base = String("curso-iot/") + SUFIJO + "/monitor-01/";
  String tEstado = base + "estado", tTele = base + "telemetria";
  String id = String("monitor-01-") + SUFIJO;        // un id por unidad
  red.setCACert(CA_MOSQUITTO);                       // se valida; nada de setInsecure()
  mqtt.setServer("test.mosquitto.org", 8883);
  mqtt.setKeepAlive(15);
  mqtt.setSocketTimeout(5);
  if (!red.connect("test.mosquitto.org", 8883, 5000)) return false;   // plazo de 5 s para el saludo TLS
  if (!mqtt.connect(id.c_str(), nullptr, nullptr, tEstado.c_str(), 0, true, "desconectado")) return false;
  mqtt.publish(tEstado.c_str(), "en linea", true);
  for (int i = 0; i < nBufer; i++) {
    char js[192];
    snprintf(js, sizeof js, "{\"t\": %lu, \"humedad\": %.0f, \"temp\": %.1f, \"luz\": %d, \"bateria\": %.2f, \"bomba\": %s, \"v\": \"%s\"}",
             (unsigned long)bufer[i].t, bufer[i].humedad, TEMP_FIJA, bufer[i].luz, BATERIA_FIJA,
             bufer[i].bomba ? "true" : "false", VERSION);
    if (!mqtt.publish(tTele.c_str(), js)) return false;
    esp_task_wdt_reset();
  }
  mqtt.publish(tEstado.c_str(), "desconectado", true);   // un disconnect() limpio no dispara la ultima voluntad
  mqtt.loop();
  mqtt.disconnect();
  return true;
}

bool intentarRed() {
  if (redCortada()) return false;
  if (!conectarWiFi(8000)) return false;
  bool ok = sincronizarHora(5000) && publicarBufer();
  WiFi.disconnect(true);
  return ok;
}

void confirmarOta(bool publicoBien, bool sensorOk) {
  const esp_partition_t *corriendo = esp_ota_get_running_partition();
  esp_ota_img_states_t estado;
  if (esp_ota_get_state_partition(corriendo, &estado) != ESP_OK || estado != ESP_OTA_IMG_PENDING_VERIFY) return;
  if (publicoBien || sensorOk) esp_ota_mark_app_valid_cancel_rollback();   // salud: publicó o, sin red, el sensor responde
  else esp_ota_mark_app_invalid_rollback_and_reboot();                   // despertar sin confirmar la pasaría a ABORTED
}

void setup() {
  Serial.begin(115200);
  ciclo++;
#if ESP_ARDUINO_VERSION_MAJOR >= 3
  esp_task_wdt_config_t cfg = { .timeout_ms = 20000, .idle_core_mask = 0, .trigger_panic = true };
  if (esp_task_wdt_reconfigure(&cfg) != ESP_OK) esp_task_wdt_init(&cfg);
#else
  esp_task_wdt_init(20, true);
#endif
  esp_task_wdt_add(NULL);                            // el perro de 20 s vigila esta tarea
  pinMode(PIN_BOMBA, OUTPUT);
  digitalWrite(PIN_BOMBA, LOW);                      // primero salida en bajo...
  gpio_hold_dis((gpio_num_t)PIN_BOMBA);              // ...y recien entonces se suelta la retencion
  gpio_deep_sleep_hold_dis();
  pinMode(PIN_LED, OUTPUT);
  if (esp_reset_reason() != ESP_RST_DEEPSLEEP) bomba = false;   // tras cualquier reinicio, la bomba apagada
  if (PRUEBA && ciclo == 12) { Serial.println("me cuelgo a proposito"); while (true) delay(100); }

  int crudo = analogRead(PIN_HUMEDAD);
  bool sensorOk = crudo > 300 && crudo < 3900;       // fuera de rango: es una falla, no una sequedad
  float h = humedadPct(crudo);
  if (!sensorOk) bomba = false;
  else if (!bomba && h < UMBRAL_ON) bomba = true;
  else if (bomba && h > UMBRAL_OFF) bomba = false;

  if (sensorOk) {                                    // solo se guardan lecturas posibles
    if (nBufer == MAX_BUFER) { memmove(bufer, bufer + 1, sizeof(Lectura) * (MAX_BUFER - 1)); nBufer--; descartadas++; }
    bufer[nBufer++] = { (uint32_t)time(nullptr), h, analogRead(PIN_LUZ) * 100 / 4095, bomba };
  }

  if (bomba) {                                       // riego en pulsos: el relé nunca queda encendido al dormir
    digitalWrite(PIN_BOMBA, HIGH); digitalWrite(PIN_LED, HIGH);
    for (int s = 0; s < RIEGO_S; s++) { delay(1000); esp_task_wdt_reset(); }
    digitalWrite(PIN_BOMBA, LOW); digitalWrite(PIN_LED, LOW);
  }

  bool publicoBien = false;
  if (saltar > 0) {
    saltar--;
    Serial.printf("ciclo %lu: sin red, faltan %d ciclos, %d lecturas guardadas\n", (unsigned long)ciclo, saltar, nBufer);
  } else if (intentarRed()) {
    Serial.printf("ciclo %lu: publicadas %d lecturas\n", (unsigned long)ciclo, nBufer);
    nBufer = 0; fallos = 0; publicoBien = true;
  } else {
    if (fallos < 3) fallos++;                        // tope antes del desplazamiento
    saltar = (1 << fallos) - 1;                      // 1, 3, 7, 7, ... ciclos
    Serial.printf("ciclo %lu: falló la red, salto %d ciclos\n", (unsigned long)ciclo, saltar);
  }
  confirmarOta(publicoBien, sensorOk);               // en la primera ventana; nunca se duerme en PENDING_VERIFY

  digitalWrite(PIN_BOMBA, LOW);
  gpio_hold_en((gpio_num_t)PIN_BOMBA);
  gpio_deep_sleep_hold_en();
  Serial.flush();
  esp_sleep_enable_timer_wakeup(CICLO_US);
  esp_deep_sleep_start();
}

void loop() {}
```

3. Corre la simulación con `PRUEBA 1` y mira la consola. Entre los ciclos 3 y 8 la red está «cortada»: debes ver saltos de 1 y de 3 ciclos y las lecturas acumulándose. Al volver la red (ciclo 9), una publicación con las 7 guardadas. Suscríbete con `mosquitto_sub` al tema de telemetría para comprobar que llegaron en orden. La lectura del ciclo 1 sale con `t` cercano a 0 porque la hora se fija después de medir: es un defecto del esqueleto, y corregirlo es otra frase de corrección.
4. Lleva el potenciómetro de la humedad a un tope y espera un ciclo: el sensor «se cae», la bomba no se enciende y la lectura no se guarda. Llévalo a 2700 de crudo: la bomba riega 30 s y se apaga.
5. En el ciclo 12 el programa se cuelga a propósito: el perro guardián lo reinicia a los 20 s. Mira si `ciclo` continúa o vuelve a 1. En el chip real vuelve a 1 y el búfer se pierde: `RTC_DATA_ATTR` solo sobrevive al sueño profundo, no a un reinicio por perro guardián; para eso existe `RTC_NOINIT_ATTR`, con una marca de validez. En el simulador, anota lo que veas.
6. Con la lista del capítulo en la mano, marca cada uno de los 12 criterios en lo que entregó el asistente (o en el esqueleto). Para cada uno que falle, escribe la **frase de corrección** y vuelve a pedirla.

**Qué observar:** qué criterios cumplió el asistente solo (suelen ser los que ya estaban en el archivo de instrucciones: pines y temas) y cuáles tuviste que volver a pedir (suelen ser la espera exponencial, el búfer y el orden de la confirmación de la OTA). Anota cuántas rondas necesitaste y qué frase de corrección funcionó: es la parte del archivo de instrucciones que falta.

> **En la práctica.** Dónde vive esto hoy. Los equipos de firmware ya tratan el archivo de instrucciones como parte del repositorio, junto al código. La lista de criterios se vuelve **integración continua** (*continuous integration*): cada cambio compila, corre en un simulador como Wokwi con fallas inyectadas y recién entonces se despliega, por oleadas pequeñas, con la reversión de la OTA como red de seguridad. Un asistente acelera el primer borrador; la revisión sigue siendo del equipo.

## La idea clave

**Los criterios de producción de un firmware (tiempo real, energía, seguridad y actualización) se piden por escrito y se comprueban en el simulador; el asistente no los supone.** Un prompt corto produce una demo que dura 20,8 horas y se cuelga en el primer corte. El archivo de instrucciones fija la placa, los pines, las tareas, el presupuesto y las reglas; un prompt por pieza pide los plazos, las colas, el sueño profundo, el TLS validado y la OTA con reversión; y la revisión comprueba doce criterios con fallas inyectadas, no con la ruta feliz.

## Pruébate

### Pruébate

- **¿Por qué un firmware que funciona en el simulador puede durar 20,8 horas en batería, y qué cifra lo explica?**
  Respuesta: Porque se queda despierto con la radio encendida a 120 mA. Con 2.500 mAh, $2500 / 120 \approx 20{,}8$ horas; el mismo monitor con sueño profundo y un ciclo de 10 minutos promedia 0,443 mA y dura 235 días.
- **Un asistente propone `delay(600000)` entre lecturas. ¿Qué pides en el prompt para evitarlo y cómo lo compruebas?**
  Respuesta: Pides sueño profundo con temporizador (`esp_sleep_enable_timer_wakeup` y `esp_deep_sleep_start`) y la tabla de promedio y días. Se comprueba buscando `delay(` entre ciclos y viendo que el contador en `RTC_DATA_ATTR` sigue tras dormir.
- **Con la regla «se saltan $2^n - 1$ ciclos, con tope de 7», ¿cuánto espera el monitor tras 1, 2, 3 y 5 fallos seguidos con ciclos de 10 minutos?**
  Respuesta: Tras 1, 2, 3 y 5 fallos salta 1, 3, 7 y 7 ciclos: 10, 30, 70 y 70 minutos, más el ciclo normal. El tope evita esperas de horas y limita el consumo en un corte largo.
- **Un asistente escribe una prueba para la reconexión y pasa a la primera. ¿Qué haces antes de confiar en ella?**
  Respuesta: Compruebo que falle contra la versión ingenua (la de la demo). Si la prueba pasa también con el código malo, no prueba nada; el asistente la escribió a imagen de su propio código.
- **¿Por qué el perro guardián de 20 s no se alimenta desde un temporizador?**
  Respuesta: Porque un temporizador sigue vivo aunque el programa esté colgado y alimentaría al perro sin que nada funcione. Se alimenta desde el código que prueba que el trabajo se completó.
- **¿Qué pides para que una OTA no deje al monitor en un bucle de reinicios, y en qué momento se confirma la imagen nueva?**
  Respuesta: Pides reversión (la imagen arranca en PENDING_VERIFY) y confirmas con `esp_ota_mark_app_valid_cancel_rollback()` en la primera ventana, tras una prueba de salud, y antes de dormir: despertar es un reinicio y una imagen sin confirmar pasa a ABORTED. Si se confirma antes de probar, la imagen mala ya es VALID y el cargador la sigue eligiendo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué el *jitter* completo reparte mejor las reconexiones de una flota que uno parcial?
   Pista: busca «Exponential Backoff And Jitter» de Amazon.
2. ¿Cómo se prueban los cortes de red en un firmware real sin desconectar el cable, por ejemplo con un enrutador que pierde paquetes o con un proxy que los descarta?
   Pista: busca «network emulation packet loss tc netem».
3. ¿Qué es una prueba *hardware-in-the-loop* y qué agrega a las pruebas del simulador de un firmware?
   Pista: busca «hardware in the loop testing embedded firmware».
4. ¿Qué hace Wokwi en integración continua y cómo se corre un escenario con una falla inyectada sin abrir el navegador?
   Pista: busca «Wokwi CI wokwi-cli scenario».

## Para saber más

### Para saber más

- [Sistemas distribuidos, capítulo 14: prompts para código distribuido de producción](https://aaramirez.github.io/sistemas-distribuidos/14-prompts-distribuidos-produccion.html) · el mismo método para servicios, con plazos y reintentos idempotentes
- [Seguridad informática, capítulo 13: prompts de seguridad en producción](https://aaramirez.github.io/seguridad-informatica/13-prompts-seguridad-produccion.html) · el mismo método para código seguro
- [AGENTS.md](https://agents.md) · el formato abierto de archivo de instrucciones para asistentes de código, en inglés
- [ESP-IDF: modos de suspensión](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/sleep_modes.html) · el sueño profundo y la memoria RTC, en inglés
- [ESP-IDF: perros guardianes](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/wdts.html) · el de tareas y el de interrupciones, en inglés
- [ESP-IDF: actualizaciones OTA](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/ota.html) · estados de la imagen y reversión, en inglés
- [Amazon Builders' Library: «Exponential Backoff And Jitter»](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) · la comparación de las variantes con simulaciones, en inglés
- [Documentación de Wokwi](https://docs.wokwi.com/) · el simulador del curso, incluida la integración continua
