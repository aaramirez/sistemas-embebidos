# Sistemas embebidos e IoT

> Computadores pequeños que miden y actúan sobre el mundo: microcontroladores, entradas y salidas, interrupciones, tiempo real, sensores, energía, los buses I2C y SPI, MQTT y LoRa, seguridad y actualizaciones remotas, de la placa a la nube.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/sistemas-embebidos/

---

# Tabla de contenido

*Los 11 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-embebidos/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · La placa

Qué es un microcontrolador y cómo el código toca el mundo: pines, señales, interrupciones y sensores.

### 01. Qué es un sistema embebido

Microcontrolador frente a microprocesador, las familias de hoy, la cadena de compilación cruzada y el monitor de plantas.

- Un computador dentro de otra cosa: restricciones de costo, energía, tamaño y tiempo
- Microcontrolador frente a microprocesador: todo en un chip
- Familias de hoy: AVR (Arduino), ARM Cortex-M, ESP32 y RISC-V
- El mapa de memoria: *flash*, RAM y periféricos
- Compilación cruzada, el *firmware* y cómo llega a la placa
- Programar sin sistema operativo: el bucle principal (*superloop*)
- Arduino, MicroPython, ESP-IDF y Zephyr: niveles de abstracción
- El monitor de plantas: el plan del curso y el primer LED que parpadea

**Laboratorios**

- Mapa de memoria de un microcontrolador: pasa el cursor por cada región y mira qué vive ahí y cuánto ocupa el programa
- Del código a la placa: sigue el *blink* del compilador cruzado al binario, a la *flash* y al pin que cambia

**Prácticas**

- Abre un proyecto ESP32 nuevo en Wokwi (wokwi.com, gratis en el navegador), conecta un LED con su resistencia y haz que parpadee. Qué observar: el tamaño del binario que informa la compilación y la memoria que queda libre

**La idea clave:** Un sistema embebido se diseña desde sus restricciones: cada byte, cada miliamperio y cada milisegundo cuentan.

### 02. Entradas y salidas: GPIO, ADC y PWM

Registros mapeados en memoria, pines digitales, resistencias de *pull-up*, rebote, conversión analógica y modulación por ancho de pulso.

- Registros mapeados en memoria: escribir en una dirección enciende un pin
- GPIO: entrada, salida, *pull-up* y *pull-down*
- El rebote de un botón y cómo filtrarlo
- Del voltaje al número: el ADC, su resolución y su referencia
- PWM: simular un voltaje con pulsos; brillo de un LED y velocidad de un motor
- Niveles lógicos, corriente máxima por pin y cómo no quemar la placa
- El monitor de plantas lee el sensor de humedad del suelo

**Laboratorios**

- Un registro de GPIO interactivo: enciende bits y mira qué pines cambian en la placa
- Rebote: presiona un botón simulado, mira la señal en un osciloscopio y ajusta el filtro hasta contar una sola pulsación
- ADC y PWM: mueve la resolución del ADC y el ciclo de trabajo del PWM y mira la señal y el valor leído

**Prácticas**

- En Wokwi, conecta un potenciómetro a una entrada analógica y un LED a una salida PWM, y haz que el brillo siga al potenciómetro. Qué observar: el rango de valores del ADC y la forma de la señal PWM en el analizador lógico del simulador

**La idea clave:** Para el código, el mundo físico son direcciones de memoria: leer un registro es medir y escribirlo es actuar.

### 03. Interrupciones, temporizadores y el perro guardián

Rutinas de servicio, el controlador de interrupciones, la latencia, `volatile`, los temporizadores y el *watchdog*.

- Sondeo frente a interrupciones (el mecanismo del procesador está en Arquitectura del computador)
- La rutina de servicio de interrupción (ISR): corta, rápida y sin bloquear
- El controlador de interrupciones (NVIC): prioridades y anidamiento
- Datos compartidos con una ISR: `volatile`, secciones críticas y colas
- Temporizadores: periódicos, de un disparo, captura de entrada
- El perro guardián (*watchdog*): reiniciar cuando el programa se cuelga
- De bucle principal a programa guiado por eventos

**Laboratorios**

- Línea de tiempo de interrupciones: dispara eventos de distinta prioridad y mira cuándo se atienden, se anidan o esperan
- Latencia: alarga la ISR y mira cómo se pierden pulsos de un sensor rápido

**Prácticas**

- En Wokwi, cuenta pulsaciones de un botón con una interrupción en lugar de leerlo en el bucle, y deja que el *watchdog* reinicie la placa si el bucle se traba a propósito. Qué observar: el mensaje de reinicio en la consola serie y cuánto tarda en dispararse

**La idea clave:** Una interrupción responde al mundo sin esperar; la ISR hace lo mínimo y deja el resto al programa principal.

### 04. Sensores, señales y actuadores

Muestreo y el teorema de Nyquist-Shannon, ruido, filtros digitales sencillos, calibración y cómo mover una bomba o un motor.

- Qué mide un sensor: resistivo, capacitivo, digital
- Muestrear: el teorema de Nyquist-Shannon y el *aliasing* (la teoría a fondo está en Teoría de la información)
- Ruido y filtros: media móvil, filtro exponencial y mediana
- Calibración: de lectura cruda a unidades físicas
- Histéresis: no regar y dejar de regar cada segundo
- Actuadores: relés, transistores, motores y servos; por qué un pin no alimenta una bomba
- El control de lazo cerrado en una línea (el control PID a fondo está en Robótica)
- El monitor de plantas decide cuándo regar

**Laboratorios**

- *Aliasing*: mueve la frecuencia de muestreo frente a una señal y mira cuándo la reconstrucción miente
- Filtros: agrega ruido a la lectura de humedad y compara la media móvil, la exponencial y la mediana
- Histéresis: ajusta los dos umbrales de riego y mira cuántas veces se enciende la bomba en un día simulado

**La idea clave:** Entre el sensor y la decisión siempre hay un filtro y un margen: las lecturas crudas mienten.

## Parte 2 · Tiempo y energía

Responder antes de un plazo y durar meses con una batería: las dos restricciones que separan un embebido de un computador de escritorio.

### 05. Sistemas de tiempo real y RTOS

Plazos duros y blandos, FreeRTOS y Zephyr, planificación de tasa monotónica y EDF, la cota de Liu y Layland y la herencia de prioridad.

- Tiempo real no es rápido, es predecible: plazos duros, firmes y blandos
- Un sistema operativo de tiempo real: tareas, colas, semáforos y *ticks* (la planificación y la sincronización en general están en Sistemas operativos)
- FreeRTOS y Zephyr
- Tareas periódicas: periodo, tiempo de ejecución en el peor caso y plazo
- Planificación de tasa monotónica y la cota de Liu y Layland, con su demostración
- *Earliest Deadline First* y la utilización del 100 %
- Análisis de tiempo de respuesta
- Inversión de prioridad, herencia y techo de prioridad: el caso de la Mars Pathfinder
- El monitor de plantas pasa a tres tareas: medir, mostrar y comunicar

**Laboratorios**

- Planificador de tiempo real: define tareas con periodo y costo, elige tasa monotónica o EDF, y mira en el Gantt qué plazos se cumplen
- La cota de Liu y Layland: sube la utilización y mira dónde la tasa monotónica deja de garantizar los plazos
- Inversión de prioridad: tres tareas y un cerrojo, con y sin herencia de prioridad, como en la Mars Pathfinder

**Prácticas**

- En Wokwi, corre el ejemplo de FreeRTOS del ESP32 con dos tareas de distinta prioridad y bloquea una con un retardo. Qué observar: el orden de los mensajes en la consola serie y qué pasa con la tarea de menor prioridad cuando la mayor nunca cede

**La idea clave:** En tiempo real se demuestra, antes de ejecutar, que cada tarea cumple su plazo en el peor caso.

### 06. Consumo de energía y vida de la batería

Dónde se va la corriente, modos de sueño, ciclo de trabajo, presupuesto de energía y cosecha de energía.

- Potencia, corriente y capacidad: de miliamperios-hora a días
- Quién consume: CPU, radio, sensores y fugas
- Modos de bajo consumo: inactivo, sueño ligero y sueño profundo
- Ciclo de trabajo: despertar, medir, transmitir y dormir
- Reloj, voltaje y frecuencia: bajar la velocidad para ahorrar
- Cosecha de energía: paneles solares pequeños y supercondensadores
- El monitor de plantas pasa a una batería

**Laboratorios**

- Presupuesto de batería: ajusta cada cuánto mide y transmite el monitor, la potencia de la radio y la capacidad de la batería, y mira cuántos días dura
- Perfil de corriente: la gráfica de un ciclo de trabajo con sus picos al transmitir, y el área que es la energía gastada

**Prácticas**

- En Wokwi, pon el ESP32 en sueño profundo con despertar por temporizador cada 10 segundos. Qué observar: que la placa se reinicia en cada despertar y qué variables sobreviven solo si están en la memoria RTC

**La idea clave:** Un dispositivo a batería pasa casi todo el tiempo dormido: el diseño se mide en energía por medición.

## Parte 3 · Conectar

Cómo hablan los chips en la placa, cómo hablan los dispositivos con la red y cómo llegan los datos a la nube.

### 07. UART, I2C, SPI y CAN

Los buses con que el microcontrolador habla con sensores y pantallas: tramas, relojes, direcciones y errores.

- Serie y paralelo, síncrono y asíncrono
- UART: bits de inicio y parada, velocidad en baudios y la consola serie
- I2C: dos hilos, direcciones, *ACK* y el bus compartido
- SPI: cuatro hilos, velocidad y selección de esclavo
- CAN: arbitraje sin colisiones en el automóvil y la industria
- Leer una hoja de datos y un diagrama de tiempos
- El monitor de plantas suma un sensor de temperatura y una pantalla OLED por I2C, y una tarjeta microSD por SPI

**Laboratorios**

- Analizador lógico: envía un byte por UART, I2C y SPI y decodifica cada trama bit por bit
- Arbitraje de CAN: dos nodos transmiten a la vez y mira cómo gana el identificador más bajo sin perder la trama

**Prácticas**

- En Wokwi, conecta el sensor de temperatura BMP180 y una pantalla OLED por I2C, y escanea el bus. Qué observar: las direcciones que responden y las tramas en el analizador lógico del simulador

**La idea clave:** Dentro de la placa se elige el bus por hilos, velocidad y número de dispositivos: I2C para muchos y lentos, SPI para pocos y rápidos.

### 08. Protocolos de IoT: MQTT, CoAP, BLE y LoRa

Publicar y suscribir con MQTT, CoAP sobre UDP, Bluetooth de baja energía, LoRaWAN y Matter, y cómo elegir.

- Por qué HTTP no siempre conviene en un dispositivo pequeño (TCP/IP a fondo está en Redes de computadoras)
- MQTT: *broker*, temas, comodines, niveles de calidad de servicio, mensajes retenidos y última voluntad
- CoAP: REST sobre UDP
- Bluetooth de baja energía: anuncios, GATT y servicios
- Largo alcance y bajo consumo: LoRa y LoRaWAN, NB-IoT y LTE-M (la radio y las redes del operador están en Cómo funciona un telco)
- Redes en malla del hogar: Zigbee, Thread y Matter
- Cómo elegir: alcance, consumo, ancho de banda y costo
- El monitor de plantas publica sus lecturas por MQTT

**Laboratorios**

- Simulador de MQTT: varios dispositivos publican y suscriben temas con comodines; cambia la calidad de servicio y corta la red para ver qué mensajes llegan
- Mapa de protocolos: mueve alcance, consumo y datos por día y mira qué tecnologías quedan

**Prácticas**

- Suscríbete a un tema propio en el *broker* público de pruebas `test.mosquitto.org` con `mosquitto_sub` (Linux, macOS y Windows) o con un cliente MQTT web, y haz que el monitor de plantas de Wokwi publique en ese tema. Qué observar: la latencia de cada lectura y qué recibe un suscriptor nuevo cuando el mensaje es retenido

**La idea clave:** Publicar y suscribir desacopla al dispositivo de quien usa sus datos: el *broker* hace de intermediario.

### 09. De la placa a la nube

Arquitectura dispositivo-pasarela-nube, la sombra del dispositivo, series de tiempo, paneles, reglas y computación en el borde.

- Tres niveles: dispositivo, pasarela y nube
- Registrar y aprovisionar miles de dispositivos
- La sombra o gemelo del dispositivo: el estado deseado y el reportado
- Series de tiempo: guardar y consultar millones de lecturas (los *pipelines* de datos están en Ingeniería de datos)
- Paneles y alertas: avisar cuando la planta tiene sed
- Computación en el borde: decidir en el dispositivo o en la nube
- Comandos de la nube al dispositivo y qué hacer si está dormido o sin red

**Laboratorios**

- Sombra del dispositivo: cambia el estado deseado desde un panel, desconecta el dispositivo y mira cómo se reconcilia al volver
- Borde o nube: mueve dónde se filtra y decide, y mira el tráfico, la latencia y el consumo de batería

**Prácticas**

- Conecta el monitor de plantas de Wokwi a un panel gratuito que lea MQTT (por ejemplo, Node-RED corriendo en tu computador) y arma una gráfica de humedad con una alerta. Qué observar: qué pasa en el panel cuando el dispositivo se duerme o pierde la red

**La idea clave:** El dispositivo reporta y la nube reconcilia: el estado deseado y el reportado se acercan aunque haya cortes.

## Parte 4 · Llevarlo a producción

Un prototipo que funciona no es un producto: seguridad, actualizaciones remotas y lo que hay que pedirle a un asistente de IA para que el firmware llegue al campo.

### 10. Seguridad de dispositivos y actualizaciones remotas

Arranque seguro, identidad por dispositivo, TLS mutuo, almacenamiento de claves y actualizaciones OTA firmadas con particiones A/B.

- Lo que sale mal en IoT: contraseñas de fábrica, puertos abiertos y la botnet Mirai
- Arranque seguro: la cadena de confianza desde la ROM
- Identidad por dispositivo: certificados, elementos seguros y TPM
- Comunicación cifrada: TLS mutuo y sus costos en un microcontrolador (las primitivas y su matemática están en Criptografía)
- Actualizaciones por el aire (OTA): imagen firmada, particiones A/B y reversión
- Ataques físicos: depuradores abiertos, lectura de la *flash* y canales laterales
- Normas y listas de control: ETSI EN 303 645 y las recomendaciones de OWASP IoT (la explotación a fondo está en Seguridad informática)

**Laboratorios**

- Actualización A/B: instala una versión buena y una que falla al arrancar, y mira cómo el cargador vuelve a la anterior
- Cadena de confianza: cambia un byte en cualquier etapa del arranque y mira dónde se detiene la verificación

**Prácticas**

- En Wokwi, configura el monitor de plantas para conectarse al *broker* de pruebas por el puerto con TLS y valida su certificado. Qué observar: el tiempo y la memoria extra que cuesta el saludo TLS frente a la conexión sin cifrar

**La idea clave:** Un dispositivo en el campo debe probar quién es, aceptar solo código firmado y poder volver atrás si una actualización falla.

### 11. Prompts para generar firmware de producción

Qué pedirle a un asistente de IA para que el firmware que genera tenga tiempo real, bajo consumo, seguridad, OTA y pruebas, y no sea una demo.

- La distancia entre una demo y un firmware en el campo: lo que el asistente omite si no se pide (`delay` en todas partes, ISR largas, credenciales en el código, sin *watchdog*, sin reconexión)
- El archivo de instrucciones del proyecto: placa y versión del SDK, tareas y prioridades, presupuesto de memoria y energía, convenciones y reglas que no se negocian (el método general está en Ingeniería de software)
- Prompt para los controladores: lectura de sensores por I2C y SPI con tiempos de espera, reintentos y detección de fallas
- Prompt para las tareas de tiempo real: ISR mínimas, colas entre tareas, prioridades justificadas y *watchdog*
- Prompt para la energía: ciclo de trabajo, sueño profundo y presupuesto de batería calculado
- Prompt para la conectividad: MQTT con TLS, reconexión con espera exponencial y mensajes guardados mientras no hay red
- Prompt para la seguridad y la OTA: secretos fuera del código, identidad por dispositivo e imagen firmada con reversión
- Revisar lo generado: la lista de criterios de producción, las pruebas en el simulador y las pruebas de larga duración

**Laboratorios**

- Demo o producción: el monitor de plantas generado con un prompt corto y con uno completo, corriendo una semana simulada con cortes de red y batería baja, y la lista de criterios que cumple cada uno
- Arma el prompt por piezas: activa cada criterio (*watchdog*, sueño profundo, TLS, OTA) y mira el código y el consumo que cambian

**Prácticas**

- Pide a un asistente el firmware del monitor de plantas con el prompt del capítulo, córrelo en Wokwi y corta la red y reinicia la placa a propósito. Qué observar: qué criterios cumplió solo y cuáles tuviste que volver a pedir

**La idea clave:** Los criterios de producción de un firmware (tiempo real, energía, seguridad y actualización) se piden por escrito y se comprueban en el simulador; el asistente no los supone.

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

---

# Sensores, señales y actuadores

*Hasta aquí el monitor sabe leer un pin, atender una interrupción y contar el tiempo. Este capítulo le agrega lo que le falta para decidir algo con sentido: tratar la lectura como lo que es, una medida con ruido de un mundo que cambia. Recorre qué mide un sensor, cuándo muestrear miente (el teorema de Nyquist-Shannon y el alias), cómo se limpia la lectura con una media móvil, un filtro exponencial o una mediana, cómo se calibra de número crudo a porcentaje, por qué un umbral único hace chocar la bomba contra sí misma (la histéresis), qué hace falta entre un pin y una bomba (transistor, relé y diodo) y cómo se cierra el lazo. Termina con el monitor regando la planta del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html.

El material de Computación está en proceso de curado: puede tener errores.

El hilo del curso: el monitor ya lee la humedad del suelo por el **ADC** (*Analog-to-Digital Converter*, conversor analógico-digital; [capítulo 2](https://aaramirez.github.io/sistemas-embebidos/02-entradas-y-salidas.html)) y sabe reaccionar a un evento sin esperarlo ([capítulo 3](https://aaramirez.github.io/sistemas-embebidos/03-interrupciones-y-temporizadores.html)). Aquí gana su primera **decisión**: un filtro, una calibración, una regla con histéresis y un relé que enciende la bomba cuando la planta del curso, el potos de la maceta junto a la ventana, tiene sed. Es la pieza del capítulo y termina en una práctica en Wokwi.

## Qué mide un sensor: resistivo, capacitivo, digital

> **Imagínalo así.** Un sensor es un **traductor**: el mundo habla en agua, luz y grados, y el microcontrolador solo entiende voltajes y números. Como todo traductor, no es perfecto: a veces traduce con retraso, a veces con acento (un sesgo constante) y a veces se equivoca de palabra (un pico). Casi todo el capítulo trata de cómo desconfiar de la traducción con método.

Un **sensor** (*sensor*) convierte una magnitud física en una señal eléctrica; el elemento que lo hace se llama **transductor** (*transducer*). Hay tres familias, según qué señal entregan.

- **Resistivo** (*resistive*): lo que cambia es una resistencia. Una fotorresistencia baja su resistencia con la luz; un termistor NTC (*Negative Temperature Coefficient*) la baja con el calor. Una resistencia no se lee con un ADC: se arma un **divisor de voltaje** (*voltage divider*) con otra resistencia fija, y lo que se mide es el voltaje del punto medio, $V_{out} = V_{cc}\,\dfrac{R_2}{R_1+R_2}$. Con la fotorresistencia del monitor (`luz`, en el pin **GPIO** 35; *General-Purpose Input/Output*, entrada y salida de propósito general) más luz significa menos resistencia y un voltaje distinto.
- **Capacitivo** (*capacitive*): lo que cambia es una capacidad. El agua tiene una constante dieléctrica cercana a 80, mientras el suelo seco y el aire están entre 1 y 5, así que una placa que «siente» el suelo cambia su capacidad según cuánta agua lo rodea. Un pequeño circuito oscilador convierte esa capacidad en un voltaje. Es la opción que usa el monitor (`humedad`, en GPIO 34), porque los sensores resistivos de dos puntas se corroen por electrólisis en meses y los capacitivos tienen el metal cubierto. En el módulo típico el voltaje **baja cuando hay más agua**, y por eso la calibración de más abajo va «al revés».
- **Digital** (*digital*): el sensor trae su propio ADC y su lógica, y entrega el número ya convertido por un bus. El BMP180 del monitor (temperatura y presión, dirección 0x77 en un bus **I2C**, *Inter-Integrated Circuit*, de dos cables) es así: no lees un voltaje, le preguntas un valor. El otro bus habitual en sensores es el **SPI** (*Serial Peripheral Interface*, interfaz serie para periféricos), de cuatro cables y más rápido. Los buses se estudian en el [capítulo 7](https://aaramirez.github.io/sistemas-embebidos/07-buses-de-la-placa.html).

| Familia | Qué cambia | Cómo se lee | En el monitor |
|---|---|---|---|
| Resistivo | La resistencia | Divisor de voltaje y ADC | Luz (fotorresistencia, GPIO 35) |
| Capacitivo | La capacidad | Oscilador, voltaje y ADC | Humedad del suelo (GPIO 34) |
| Digital | Un registro interno | Bus I2C o SPI | Temperatura y presión (BMP180) |

Todo el capítulo recorre una cadena de seis etapas, de lo físico a la decisión. Las tres primeras son analógicas (voltajes que varían de forma continua: el suelo, el sensor y el filtro **RC**, de resistencia y condensador) y las tres últimas son digitales (números que procesa tu programa: el ADC, la calibración y la decisión, que incluye el filtro digital y la histéresis):

*Diagrama: **De la humedad del suelo a la bomba.** Seis etapas: tres analógicas (el suelo, el sensor y el acondicionamiento con un filtro RC) y tres digitales (el ADC, la calibración y la decisión con filtro e histéresis). Debajo de cada etapa, el valor que tendría con el suelo al 50 % de humedad.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html#04-diagrama-1))

Una nota sobre el simulador: Wokwi no tiene sensor de humedad del suelo. En el curso, **un potenciómetro hace de sensor capacitivo**: su perilla es «cuánta agua hay». El código es idéntico al que usaría la planta real; solo cambia quién produce el voltaje.

## Muestrear: el teorema de Nyquist-Shannon y el *aliasing*

> **Imagínalo así.** En las películas viejas, la rueda de una carreta parece girar despacio, parada o hacia atrás. No es magia: la cámara toma 24 fotos por segundo y la rueda se mueve tanto entre foto y foto que el cerebro enlaza cada rayo con el del lado equivocado. **Muestrear es tomar fotos de una señal.** Si las fotos son pocas para lo rápido que cambia, la señal real se disfraza de otra más lenta.

Un microcontrolador no ve una señal continua: ve **muestras** (*samples*), un número cada $T_s$ segundos, con una **frecuencia de muestreo** (*sampling rate*) $f_s = 1/T_s$. La pregunta es qué se pierde entre muestra y muestra. El **teorema de muestreo de Nyquist-Shannon** (*Nyquist-Shannon sampling theorem*), con raíces en Nyquist (1928) y formulado como se usa hoy por Shannon (1949), dice que una señal cuyas componentes no pasan de $f_{max}$ se puede reconstruir sin pérdida solo si se muestrea a más del doble:

$$
f_s > 2 f_{max}
$$

La mitad de $f_s$ se llama **frecuencia de Nyquist** (*Nyquist frequency*). Lo que está por encima no se pierde de forma honesta: se **dobla** hacia abajo como en un espejo. Una componente de frecuencia $f$ aparece, tras el muestreo, con la frecuencia aparente

$$
f_{ap} = |f - k\,f_s|, \qquad k \text{ el entero más cercano a } f/f_s
$$

Es el **alias** (*aliasing*). La derivación cabe en una línea: las muestras son $x_n = \sin(2\pi f\,n/f_s)$ y, como sumar un múltiplo entero de $2\pi$ no cambia un seno, $\sin(2\pi f n/f_s) = \sin\big(2\pi (f - k f_s)\,n/f_s\big)$ para cualquier entero $k$. Los mismos puntos sirven para describir una señal de $f$ y una de $f - k f_s$, y el programa no tiene cómo distinguirlas.

El caso del capítulo: una senoide de **60 Hz** (el zumbido de la red eléctrica en muchos países; en otros son 50 Hz) muestreada a **100 Hz**. Como $60 > 50$, hay alias: $k = 1$ y $f_{ap} = |60 - 100| = 40$ Hz. El programa cree ver una señal de 40 Hz que no existe.

*Diagrama: **Muestreo y alias.** Arriba, la señal real de 60 Hz (azul) y las muestras cada 10 ms (puntos naranja): caen exactamente sobre una senoide de 40 Hz con la fase invertida (naranja punteada). Abajo, el eje de frecuencias: el espejo está en la mitad de la frecuencia de muestreo, 50 Hz, y los 60 Hz se reflejan en 40 Hz.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html#04-diagrama-2))

> **Laboratorio interactivo: Aliasing: mueve la frecuencia de la señal y la de muestreo, y mira cuándo la reconstrucción miente**
>
> La figura superior muestra la señal real (azul), las muestras (puntos) y lo que el programa reconstruye con esas muestras (naranja). La inferior muestra en el eje de frecuencias dónde está la señal y dónde la ve el programa. Pruebas guiadas: (1) con la señal de 60 Hz y $f_s$ de 100 Hz, el programa ve 40 Hz; (2) sube $f_s$ a 130 Hz y los 60 Hz se ven bien; (3) deja $f_s$ en 100 Hz y baja la señal a 49 Hz, justo por debajo de Nyquist: se ve bien, aunque con pocas muestras por ciclo; (4) con $f$ = 100 Hz y $f_s$ = 100 Hz, la señal se ve como una línea recta (0 Hz); (5) activa el filtro RC antes del ADC y mira cuánto baja la amplitud de lo que está sobre Nyquist.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html#04-lab-1

Con la humedad el alias no suele ser un problema de la señal, porque el suelo cambia en horas y una lectura cada 10 minutos sobra. El problema es **lo que entra por el cable**: un cable largo de sensor es una antena que recoge el zumbido de la red. Si el monitor lee una vez cada 10 minutos ($f_s \approx 0{,}0017$ Hz), el zumbido de 60 Hz se dobla a una frecuencia lentísima y se ve como una variación lenta y aleatoria del suelo, algo que parece real. Se combate en dos lugares:

1. **Antes del ADC**, con un filtro pasa bajos analógico (*anti-aliasing filter*) de una resistencia y un condensador, que quita lo rápido que el ADC no podría distinguir. Es la única defensa completa: después del muestreo la mentira ya está dentro.
2. **Durante la medida**, tomando varias lecturas seguidas y promediándolas (**sobremuestreo**, *oversampling*). Si la ventana dura un número entero de ciclos del zumbido, el promedio lo cancela: 100 ms son exactamente 5 ciclos de 50 Hz y 6 ciclos de 60 Hz. Los multímetros digitales usan este mismo truco.

La teoría del muestreo a fondo, con la transformada de Fourier, está en el [temario de Teoría de la información](https://aaramirez.github.io/teoria-de-la-informacion/temario.html). Aquí basta con la regla, el alias y saber dónde se corrige.

## Ruido y filtros: media móvil, filtro exponencial y mediana

> **Imagínalo así.** Preguntas la hora a cinco personas y contestan 10:02, 10:01, 10:03, 10:02 y 11:45. Tres formas de responder. **Promedias** las cinco: 10:26, y un solo loco te arruinó la respuesta. **Das más peso a lo reciente** y recuerdas lo anterior solo a medias: sigue bien al reloj, pero el loco todavía te mueve algo. **Tomas al del medio** cuando las ordenas: 10:02, y el loco no existe. Cada filtro es una de esas tres actitudes.

Toda lectura trae **ruido** (*noise*): variaciones que no vienen del suelo sino del ADC, de la fuente y del cable. Se modela como una variable aleatoria alrededor del valor real; en el curso, un ruido gaussiano con desviación estándar $\sigma$ = 3 puntos de humedad, más a veces un **valor atípico** (*outlier*), un pico aislado muy alejado. Un **filtro digital** (*digital filter*) combina lecturas sucesivas para quedarse con la parte que no es ruido. Los tres que usa el curso:

- **Media móvil** (*moving average*) de $N$ lecturas: $y_n = \dfrac{1}{N}\sum_{k=0}^{N-1} x_{n-k}$. Si el ruido de cada lectura es independiente, el ruido del promedio baja a $\sigma/\sqrt{N}$: con $N = 5$, a 0,45 $\sigma$. A cambio, el resultado llega con un **retraso** de $(N-1)/2$ muestras ante un cambio real, y necesita guardar las últimas $N$ lecturas.
- **Filtro exponencial** (*exponential filter*, también *exponential moving average*, EMA): $y_n = \alpha\,x_n + (1-\alpha)\,y_{n-1}$, con $0 < \alpha \le 1$. Solo guarda **una** variable, la salida anterior, y por eso es el favorito en los microcontroladores. Un $\alpha$ chico suaviza más y reacciona más lento. Dos números lo describen. Su **constante de tiempo** es $\tau = -1/\ln(1-\alpha)$ muestras: con $\alpha = 0{,}1$, unas 9,5 muestras para cubrir el 63 % de un escalón. Y el ruido que deja pasar sale de sumar una serie geométrica, $\mathrm{Var}(y) = \alpha^2\sigma^2 \sum_k (1-\alpha)^{2k} = \dfrac{\alpha}{2-\alpha}\sigma^2$, es decir $\sigma_y = \sigma\sqrt{\alpha/(2-\alpha)}$: con $\alpha = 0{,}1$ queda en 0,23 $\sigma$, mejor que una media móvil de 5 (0,45 $\sigma$) pero con un retraso mayor.
- **Mediana** (*median filter*) de $N$ lecturas: se ordenan las últimas $N$ y se toma la central. Un pico aislado no puede ser la central, así que **no pasa nunca**, y un escalón verdadero sí pasa sin redondearse. Es no lineal y no promedia el ruido gaussiano tan bien, pero es la defensa contra el valor atípico. Muchos diseños encadenan ambas: mediana de 3 o de 5 para quitar los picos y filtro exponencial para suavizar.

*Diagrama: **La misma lectura, tres filtros.** La humedad real (línea verde) vale 50 % y salta a 60 % en la muestra 30; los puntos grises son las lecturas, con ruido de 3 puntos y dos picos falsos (muestras 14 y 44). La media móvil y el filtro exponencial suavizan pero se contagian de los picos; la mediana los ignora y respeta el escalón. Los tres llegan al nuevo valor con algo de retraso.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html#04-diagrama-3))

En código, el filtro exponencial cabe en una línea, y con $\alpha$ potencia de dos se hace sin números decimales:

```
// y = y + (x - y) / 8, es decir alfa = 1/8, en enteros
filtrada += (crudo - filtrada) >> 3;
```

> **Laboratorio interactivo: Filtros: agrega ruido a la lectura de humedad y compara la media móvil, el filtro exponencial y la mediana**
>
> La humedad real vale 40 % y salta a 60 % en la muestra 100 (puntos grises: lecturas con ruido; línea verde: la verdad). Mueve el ruido, el tamaño de la media móvil, el $\alpha$ del exponencial y la ventana de la mediana, y activa los picos falsos. La tabla da, para cada filtro, el ruido que queda antes del escalón y las muestras que tarda en llegar al 90 % del salto. Pruebas guiadas: (1) $\sigma$ = 3, $N$ = 5 y $\alpha$ = 0,2: los dos filtros lineales bajan el ruido a un tercio o a la mitad; (2) baja $\alpha$ a 0,05: casi sin ruido y con mucho retraso; (3) activa los picos y mira cuál se contagia y cuál no; (4) sube la ventana de la mediana a 9: sigue respetando el escalón, pero tarda más.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html#04-lab-2

## Calibración: de lectura cruda a unidades físicas

> **Imagínalo así.** Una balanza de baño que marca 700 g con el plato vacío y 69,3 kg con una pesa de 70 kg miente de dos formas: tiene un **desfase** y una **escala** distinta. Para arreglarla no hace falta desarmarla: basta pesar dos cosas conocidas (nada y la pesa) y trazar la recta que une lo que marca con lo que vale.

El ADC entrega un número **crudo** (*raw*), de 0 a 4095 en un ADC de 12 bits, que no es todavía una humedad. La **calibración** (*calibration*) lo convierte en una unidad física. Con un sensor que se comporta como una recta, bastan **dos puntos de referencia**: el sensor en el aire (0 % de humedad) y en agua (100 %). En el curso las lecturas crudas son **3200 en el aire** y **1400 en agua**, con atenuación de 11 dB en el ADC (en la versión reciente de **ESP-IDF** (*Espressif IoT Development Framework*, el entorno oficial de desarrollo de Espressif) la constante se llama `ADC_ATTEN_DB_12`). La recta que pasa por esos dos puntos da la humedad:

$$
h\,[\%] = \frac{3200 - \text{crudo}}{3200 - 1400} \times 100
$$

recortada a 0-100 para que un ruido por fuera de los extremos no produzca humedades imposibles. El orden está invertido (3200 arriba de 1400) porque con más agua el voltaje **baja**. Tres puntos de control: un crudo de 3200 es 0 %, uno de 2300 es 50 % y uno de 1400 es 100 %. Y los umbrales de riego se pueden pasar al espacio crudo con la misma recta: 30 % es el crudo 2660 y 60 % es el 2120. En código:

```
float humedadPct(int crudo) {
  float p = (3200 - crudo) * 100.0 / (3200 - 1400);
  return constrain(p, 0.0, 100.0);
}
```

Dos advertencias que el simulador no muestra. **El ADC del ESP32 no es lineal**, sobre todo cerca de 0 V y del tope (el [capítulo 2](https://aaramirez.github.io/sistemas-embebidos/02-entradas-y-salidas.html) lo advierte): Espressif graba en cada chip valores de calibración de fábrica y ESP-IDF ofrece una biblioteca para convertir el crudo en milivoltios; Arduino-ESP32 expone esa conversión como `analogReadMilliVolts()`. Y **la calibración es del sensor y del suelo**: cada sensor capacitivo es un poco distinto, y un sustrato arenoso no se comporta como uno arcilloso. Por eso las dos constantes (3200 y 1400) no van «quemadas» en el código de producción: se miden en el sitio y se guardan en una memoria no volátil.

## Histéresis: no regar y dejar de regar cada segundo

> **Imagínalo así.** Un termostato que enciende la calefacción a 20 °C y la apaga a 20 °C se pasaría el día prendiendo y apagando, cada vez que el termómetro oscile una décima. El de verdad enciende a 19 °C y apaga a 21 °C: hay una **banda muerta** entre ambos y, dentro de ella, el aparato **recuerda** qué estaba haciendo. Esa memoria es la histéresis.

La **histéresis** (*hysteresis*) es una regla de decisión que depende no solo de la entrada, sino de la decisión anterior. Con un umbral único, por ejemplo «enciende la bomba si la humedad es menor de 40 %», una lectura con ruido de $\pm$3 puntos que anda por 40 cruza el umbral una y otra vez; la bomba se enciende, el suelo sube un par de puntos, la bomba se apaga, el suelo cae por la evaporación y vuelve a encender. Con dos umbrales, la regla pasa a ser:

- si la bomba está **apagada** y la humedad baja de **30 %**, se **enciende**;
- si la bomba está **encendida** y la humedad sube de **60 %**, se **apaga**;
- en cualquier otro caso, **no cambia**.

La banda entre 30 % y 60 % es el margen. En electrónica analógica el mismo comportamiento lo da un **disparador de Schmitt** (*Schmitt trigger*).

El curso lo mide con un **día simulado**: el suelo parte de 45 %, se seca 1,5 puntos por hora (hasta 1,5 más con el sol), la bomba lo sube 2 puntos por minuto y se lee una vez por minuto con ruido de 3 puntos (semilla 42). Los resultados son los de la figura:

| Regla | Encendidos de la bomba en el día | Minutos de bomba |
|---|---|---|
| Un solo umbral, 40 % | **24** | 24 |
| Histéresis 30 % / 60 % | **2** | 22 |
| Histéresis 30 % / 60 % con filtro exponencial ($\alpha$ = 0,1) | **1** | 25 |
| Un solo umbral, 40 %, con el mismo filtro | 12 | 22 |

Se lee así: el filtro solo no basta (12 encendidos con un umbral único), la histéresis sola resuelve casi todo (2) y las dos juntas son lo mejor (1). Cada encendido de más tiene un costo: el desgaste del contacto del relé (con carga, la hoja de datos de un relé común garantiza del orden de cien mil operaciones, según el modelo), el arranque de la bomba y el agua. Otra defensa común, sobre todo con compresores y motores, es un **tiempo mínimo** entre cambios de estado, con el que ninguna regla puede encender y apagar más de una vez por minuto.

*Diagrama: **Un día de riego, un umbral frente a dos.** Arriba, con un solo umbral de 40 % la lectura lo cruza todo el día y la bomba se enciende 24 veces; abajo, con histéresis 30/60 se enciende 2 veces. La franja de abajo de cada panel marca cuándo está encendida la bomba. Mismo suelo, misma semilla.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html#04-diagrama-4))

> **Laboratorio interactivo: Histéresis: ajusta los dos umbrales de riego y mira cuántas veces se enciende la bomba en un día simulado**
>
> Mueve el umbral de encendido y el de apagado, y activa o no el filtro exponencial. La gráfica muestra la lectura (azul), la humedad real (gris) y la franja de la bomba; la lectura cuenta los encendidos y los minutos de bomba del día. Pruebas guiadas: (1) pon los dos umbrales en 40 %: 24 encendidos; (2) 30 y 60 %: 2 encendidos y 22 minutos; (3) 30 y 60 % con el filtro: 1 encendido; (4) estrecha la banda a 38 y 42 %: vuelve el chateo (20 encendidos); (5) sube el umbral de apagado a 90 %: un solo encendido, pero con 27 minutos de bomba, más agua en cada riego.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html#04-lab-3

## Actuadores: relés, transistores, motores y servos

> **Imagínalo así.** Un pin del microcontrolador es como la voz de un guardia que dice «abran la compuerta»: puede dar la orden, pero no mueve la compuerta. Quien la mueve es un mecanismo con fuerza propia. Entre la voz y la fuerza hay un intermediario que traduce una orden débil a una acción potente: el transistor y el relé.

Un **actuador** (*actuator*) convierte una orden eléctrica en algo físico: abrir una válvula, girar un motor, encender una bomba. Un pin del ESP32 **no puede alimentar una bomba** por tres razones.

1. **Corriente.** La hoja de datos del ESP32 da unos 40 mA como corriente típica de fuente por pin (y esa cifra baja cuando se usan muchos pines a la vez). Una bomba pequeña pide cientos de mA. Pedirle más a un pin lo daña.
2. **Tensión.** La bomba puede necesitar 5 V o 12 V; el pin da 3,3 V.
3. **Inducción.** Un motor y la bobina de un relé son **inductivos**: al cortar la corriente, el campo magnético colapsa y la inductancia $L$ genera un voltaje $v = L\,di/dt$ que, al cortar de golpe, puede llegar a cientos de voltios en un instante. Ese pico mata transistores y reinicia microcontroladores.

La solución es poner una etapa de potencia entre el pin y la carga, con tres piezas:

- Un **transistor** (*transistor*) que hace de interruptor. En el **NPN** (un transistor bipolar que conduce cuando su base recibe corriente) de un módulo de relé la corriente de **base** (*base*) es pequeña y controla una corriente de **colector** (*collector*) mucho mayor: $I_C \approx \beta\,I_B$. Con una resistencia de 1 kΩ entre el pin y la base, el pin da $(3{,}3 - 0{,}7)/1000 = 2{,}6$ mA, y con una ganancia $\beta$ = 100 el transistor puede llevar hasta 260 mA, de sobra para la bobina de un relé común (unos 70 mA a 5 V, según el modelo). Los **MOSFET** (*Metal-Oxide-Semiconductor Field-Effect Transistor*, transistor de efecto de campo de metal-óxido-semiconductor) de nivel lógico cumplen la misma función con una compuerta que casi no consume corriente.
- Un **relé** (*relay*): un interruptor mecánico accionado por un electroimán. Su gran ventaja es el **aislamiento**: el circuito de la bobina y el de los contactos no comparten ningún cable, así que la bomba y su fuente van por otro lado y hasta puede ser de corriente alterna. Sus desventajas: es lento (varios milisegundos), tiene un número finito de operaciones y hace ruido eléctrico. Una alternativa sin partes móviles es el **relé de estado sólido** (*solid-state relay*, SSR).
- Un **diodo de rueda libre** (*flyback diode*), en paralelo con la bobina y en sentido contrario al de la corriente. Cuando el transistor corta la corriente, la bobina empuja la corriente hacia el diodo, que la deja circular y disipar su energía sin pico. Los módulos de relé que se compran ya traen transistor, resistencia y diodo; una bomba o un motor sueltos, alimentados por un transistor, necesitan su propio diodo en paralelo.

*Diagrama: **El relé de la bomba.** A la izquierda, el ESP32 solo da la señal de GPIO 25 (más 5 V y tierra para el módulo). Dentro del módulo, la resistencia limita la corriente de base, el transistor maneja la bobina y el diodo en contra absorbe el pico. A la derecha, los contactos COM y NO están en otro circuito, con la bomba y su fuente propia. La línea punteada es el aislamiento. Ojo con la polaridad: muchos módulos de relé reales son **activos en bajo** (el relé se cierra con el pin en LOW), así que revisa la hoja del tuyo antes de copiar el código; el de Wokwi, con `transistor: "npn"` por omisión, es activo en alto, como el programa de este capítulo.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html#04-diagrama-5))

Los otros dos actuadores del capítulo se manejan con la **PWM** (*Pulse-Width Modulation*, modulación por ancho de pulso) del [capítulo 2](https://aaramirez.github.io/sistemas-embebidos/02-entradas-y-salidas.html). Un **motor de corriente continua** gira más rápido con más ciclo de trabajo, y para cambiar el sentido se necesita un puente H (*H-bridge*), de lo que el [capítulo 6 de Robótica](https://aaramirez.github.io/robotica/06-sensores-y-actuadores.html) trata a fondo. Un **servomotor** (*servo*) recibe una señal PWM de 50 Hz y su posición la fija el ancho del pulso: en un servo típico, 1 ms equivale a un extremo, 1,5 ms al centro y 2 ms al otro extremo (varía según el modelo).

Un último cuidado, el más importante de todos en un actuador: **¿qué pasa si el firmware se cuelga o el sensor falla?** Un cable de sensor desconectado suele leerse como «suelo seco», y un monitor ingenuo regaría sin parar hasta inundar la maceta. Por eso un firmware serio nunca pone la bomba solo bajo la lógica de la humedad: añade un **tiempo máximo** de bomba encendida, seguido de una **pausa obligatoria** (sin ella, la regla de la humedad la volvería a encender en la lectura siguiente), trata una lectura fuera de rango como una **falla** (no como sequedad) y deja la bomba **apagada** al reiniciarse. El perro guardián del [capítulo 3](https://aaramirez.github.io/sistemas-embebidos/03-interrupciones-y-temporizadores.html) cubre el caso de cuelgue.

## El control de lazo cerrado en una línea

En un **lazo abierto** (*open loop*) el monitor regaría dos minutos todos los días a las seis: confía en un modelo y no mira. Falla con la lluvia, con el calor y con la maceta nueva. En un **lazo cerrado** (*closed loop*) mide, compara con lo que quiere y actúa: la bomba corrige el error que acaba de leer. La regla de histéresis es un lazo cerrado de **todo o nada** (*on-off control*), y en una línea de código se escribe así:

```
bomba = (h < 30) ? true : (h > 60) ? false : bomba;
```

Si en vez de encender o apagar hace falta una acción **graduada** (la velocidad de un motor, la temperatura de un horno), se usa un controlador **proporcional-integral-derivativo** (**PID**, *Proportional-Integral-Derivative*). Su construcción, su sintonía y su estabilidad están en el [capítulo 7 de Robótica](https://aaramirez.github.io/robotica/07-control.html); aquí basta saber que el lazo de todo o nada de la bomba es la versión más simple de la misma idea.

*Diagrama: **El lazo cerrado del monitor.** Arriba, de izquierda a derecha, el comparador con histéresis ordena, el relé enciende la bomba y la bomba sube la humedad del suelo; el sol y la evaporación la bajan. Abajo, de derecha a izquierda, el sensor, la calibración y el filtro devuelven la lectura al comparador.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html#04-diagrama-6))

## El monitor de plantas decide cuándo regar

Ya están todas las piezas de la cadena de la primera figura: el sensor vuelve la humedad un voltaje; un filtro RC lo limpia antes del ADC; el ADC lo vuelve un número crudo; la calibración, un porcentaje; y la decisión (sexta etapa) junta el filtro exponencial, que estabiliza el porcentaje, con la histéresis, que ordena al relé encender o apagar la bomba. Falta ensamblarlas y probarlas.

### Práctica (en el navegador): El monitor decide cuándo regar: histéresis con un potenciómetro y un relé en Wokwi

Parte del proyecto de Wokwi del [capítulo 2](https://aaramirez.github.io/sistemas-embebidos/02-entradas-y-salidas.html) (o abre uno nuevo en `https://wokwi.com/projects/new/esp32`). Si lo abres nuevo, pega este `diagram.json` en su pestaña (es el subconjunto del monitor que usa este capítulo, con los pines del curso):

```
{
  "version": 1,
  "author": "Curso Sistemas embebidos e IoT",
  "editor": "wokwi",
  "parts": [
    { "type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {} },
    { "type": "wokwi-led", "id": "led1", "top": -60, "left": 160, "attrs": { "color": "green" } },
    { "type": "wokwi-resistor", "id": "r1", "top": 20, "left": 150, "rotate": 90, "attrs": { "value": "220" } },
    { "type": "wokwi-potentiometer", "id": "humedad", "top": -120, "left": -160, "attrs": {} },
    { "type": "wokwi-relay-module", "id": "bomba", "top": 260, "left": 160, "attrs": {} }
  ],
  "connections": [
    [ "esp:TX", "$serialMonitor:RX", "", [] ],
    [ "esp:RX", "$serialMonitor:TX", "", [] ],
    [ "esp:2", "r1:1", "green", [] ],
    [ "r1:2", "led1:A", "green", [] ],
    [ "led1:C", "esp:GND.1", "black", [] ],
    [ "humedad:VCC", "esp:3V3", "red", [] ],
    [ "humedad:GND", "esp:GND.1", "black", [] ],
    [ "humedad:SIG", "esp:34", "orange", [] ],
    [ "bomba:VCC", "esp:5V", "red", [] ],
    [ "bomba:GND", "esp:GND.1", "black", [] ],
    [ "bomba:IN", "esp:25", "purple", [] ]
  ],
  "dependencies": {}
}
```

1. Reemplaza el contenido de `sketch.ino` por este programa (guárdalo también en tu carpeta personal como `embebidos/cap04/sketch.ino`, con su `diagram.json`; sin cuenta, Wokwi solo guarda en este navegador):

```
// Capítulo 4: el monitor decide cuándo regar (calibración, filtro exponencial e histéresis)
const int PIN_LED = 2;        // LED de estado: refleja la bomba
const int PIN_HUMEDAD = 34;   // el potenciómetro hace de sensor capacitivo (ADC1_CH6)
const int PIN_BOMBA = 25;     // IN del módulo de relé

const int CRUDO_SECO = 3200;      // lectura en el aire = 0 %
const int CRUDO_MOJADO = 1400;    // lectura en agua = 100 %
const float UMBRAL_ON = 30.0;     // se enciende bajo 30 %
const float UMBRAL_OFF = 60.0;    // se apaga sobre 60 %
const float ALFA = 0.1;           // filtro exponencial
const unsigned long PERIODO_MS = 500;              // una lectura cada medio segundo (acelera la demo)
const unsigned long BOMBA_MAX_MS = 5UL * 60 * 1000; // la bomba nunca pasa de 5 minutos seguidos
const unsigned long BOMBA_PAUSA_MS = 10UL * 60 * 1000; // y tras el tope descansa 10 minutos

float filtrada = -1;
bool bomba = false;
bool bloqueada = false;       // pausa obligatoria tras el tope
int encendidos = 0;
unsigned long t_lectura = 0, t_bomba = 0, t_bloqueo = 0;

float humedadPct(int crudo) {
  float p = (CRUDO_SECO - crudo) * 100.0 / (CRUDO_SECO - CRUDO_MOJADO);
  return constrain(p, 0.0, 100.0);
}

void setup() {
  Serial.begin(115200);
  pinMode(PIN_BOMBA, OUTPUT);
  pinMode(PIN_LED, OUTPUT);
  digitalWrite(PIN_BOMBA, LOW);   // al arrancar, la bomba apagada (módulo activo en alto; muchos reales son activos en bajo)
  Serial.println("t_s  crudo  humedad  filtrada  bomba  encendidos");
}

void loop() {
  if (millis() - t_lectura < PERIODO_MS) return;
  t_lectura = millis();

  int crudo = analogRead(PIN_HUMEDAD);
  float h = humedadPct(crudo);
  filtrada = (filtrada < 0) ? h : ALFA * h + (1 - ALFA) * filtrada;

  // fin de la pausa; la resta de enteros sin signo sigue bien aunque millis() dé la vuelta
  if (bloqueada && millis() - t_bloqueo >= BOMBA_PAUSA_MS) bloqueada = false;

  if (!bomba && !bloqueada && filtrada < UMBRAL_ON) {
    bomba = true; encendidos++; t_bomba = millis();
  } else if (bomba && (filtrada > UMBRAL_OFF || millis() - t_bomba > BOMBA_MAX_MS)) {
    if (filtrada <= UMBRAL_OFF) {   // la apagó el tope, no la humedad
      bloqueada = true; t_bloqueo = millis();
      Serial.println("TOPE: bomba apagada, pausa obligatoria de 10 minutos");
    }
    bomba = false;
  }
  digitalWrite(PIN_BOMBA, bomba ? HIGH : LOW);
  digitalWrite(PIN_LED, bomba ? HIGH : LOW);

  Serial.printf("%5lu  %5d  %6.1f  %8.1f  %5s  %d\n",
                t_lectura / 1000, crudo, h, filtrada, bomba ? "ON" : "off", encendidos);
}
```

2. Inicia la simulación. Arrastra el potenciómetro hasta que el crudo sea cercano a 2300 (50 %). Con la perilla quieta, la bomba debe seguir apagada.
3. Baja la perilla del potenciómetro hasta un crudo por encima de 2700 (humedad menor de 30 %) y espera unos segundos: la bomba se enciende (el LED verde se prende y el módulo de relé cambia).
4. Ahora súbela lentamente hasta que la humedad pase de 30 % pero no de 60 % (crudo entre 2660 y 2120): la bomba debe **seguir encendida**. Sigue subiendo hasta pasar de 60 % (crudo menor de 2120): se apaga.
5. Prueba el chateo. Cambia `UMBRAL_ON` y `UMBRAL_OFF` a 40.0 y mueve el potenciómetro con pequeñas oscilaciones alrededor de 40 %. Luego sube `ALFA` a 1.0 (sin filtro) y repite.

**Qué observar:** con 30/60, entre un crudo de 2660 y uno de 2120 el estado de la bomba depende de lo que pasó antes: es la histéresis. La columna `filtrada` va detrás de `humedad`, con un retraso de unas 10 lecturas (5 s) con $\alpha$ = 0,1: es el precio del filtro. Con los umbrales iguales y sin filtro, un temblor de la perilla enciende y apaga la bomba (el contador `encendidos` sube de a uno por oscilación), y con el filtro los cambios se amortiguan, pero no desaparecen: eso solo lo logra la banda. En el relé de Wokwi el contacto cambia junto con el LED; si no lo ves claro, confía en el LED de GPIO 2 y en la consola. Para ver el tope de seguridad, baja `BOMBA_MAX_MS` a `10UL * 1000` y `BOMBA_PAUSA_MS` a `20UL * 1000`, deja la perilla en seco y mira: a los 10 s la consola avisa «TOPE», la bomba se apaga y no vuelve a encender hasta pasados 20 s, aunque la humedad siga baja.

> **Un caso real.** **Regar a ciegas cuesta más que medir.** Un caso típico en riego agrícola: un temporizador riega todos los días a la misma hora. En una semana de lluvia sigue encendiendo las bombas y anega los lotes; en una de calor riega de menos. La mejora no es una bomba mejor ni un temporizador más caro: es agregar un sensor de humedad por lote, un filtro y una regla con histéresis, es decir, cerrar el lazo. Lo que más se gana no es el agua, sino dejar de depender de que alguien mire el cielo.

> **En la práctica.** **Dónde vive esto hoy.** En Arduino-ESP32, `analogRead()` y `analogReadMilliVolts()` leen el ADC; en ESP-IDF, la API *oneshot* de ADC y su biblioteca de calibración convierten el crudo en milivoltios con los datos de fábrica. Filtros como el exponencial y la mediana se escriben a mano en pocas líneas y también hay bibliotecas pequeñas que los traen; en los equipos reales de riego y de climatización, la histéresis y los tiempos mínimos entre cambios son la norma, y se configuran como parámetros del equipo. El [capítulo 5](https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html) pasa este mismo monitor a tres tareas con plazos, y el [capítulo 6](https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html) lo pone a dormir entre lecturas.

## La idea clave

**Entre el sensor y la decisión siempre hay un filtro y un margen: las lecturas crudas mienten.** Se muestrea a más del doble de la frecuencia más alta (si no, aparece un alias que el software no puede deshacer), se limpia la lectura con un filtro que se elige por lo que cuesta en retraso, se calibra con dos puntos conocidos, se decide con histéresis para no oscilar y se actúa a través de una etapa de potencia (transistor, relé y diodo) que protege al microcontrolador. Todo el lazo se cierra con una lectura, y se diseña pensando en qué pasa cuando el sensor falla. En el [capítulo 5](https://aaramirez.github.io/sistemas-embebidos/05-tiempo-real.html) la medición, la pantalla y la comunicación dejan de ir en un solo bucle y pasan a ser tareas con plazos.

## Pruébate

### Pruébate

- **Una senoide de 80 Hz se muestrea a 100 Hz. ¿Qué frecuencia ve el programa?**
  Respuesta: $f_{ap} = |80 - 1 \cdot 100| = 20$ Hz. Está por encima de Nyquist (50 Hz), así que se dobla: la señal real de 80 Hz aparece como una de 20 Hz.
- **Una lectura cruda es 2000. ¿Qué humedad es, con las constantes del curso, y qué hace la bomba si estaba apagada?**
  Respuesta: $h = (3200 - 2000)/1800 \times 100 = 66{,}7\ \%$. Está sobre 60 %, así que la bomba, apagada, sigue apagada.
- **Con $\alpha$ = 0,1, la salida anterior del filtro es 40 y llega la lectura 50. ¿Cuánto vale la nueva salida?**
  Respuesta: $y = 0{,}1 \cdot 50 + 0{,}9 \cdot 40 = 41$.
- **Las últimas cinco lecturas son 52, 49, 95, 51 y 50. ¿Cuánto da la media y cuánto la mediana de 5, y cuál conviene?**
  Respuesta: Media: 59,4. Mediana: se ordenan (49, 50, 51, 52, 95) y la central es 51. Conviene la mediana: el 95 es un pico falso y la media lo contagia, mientras la mediana lo ignora.
- **¿Por qué con umbrales de 30 % y 60 % la bomba no vibra aunque la lectura oscile de ±3 puntos cerca de 40 %?**
  Respuesta: Porque la lectura oscila en medio de la banda muerta, donde la regla no cambia el estado. Para cambiar tendría que bajar de 30 % o subir de 60 %, y el ruido de ±3 puntos no llega.
- **¿Por qué un pin del ESP32 no puede alimentar una bomba de 300 mA y qué hace el diodo de un módulo de relé?**
  Respuesta: El pin da unos 40 mA como máximo típico y 3,3 V, y la bomba exige más corriente y a veces más voltaje. El diodo, en paralelo con la bobina y en sentido contrario, da camino a la corriente cuando el transistor la corta, y evita el pico de voltaje de la inducción.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el sobremuestreo con *dithering* y cómo permite ganar bits de resolución efectiva en un ADC, aun cuando la lectura tiene ruido?
   Pista: busca «oversampling decimation ADC extra bits».
2. ¿Por qué los módulos comerciales de humedad del suelo capacitivos entregan un voltaje que baja al subir la humedad?
   Pista: busca «capacitive soil moisture sensor v1.2 555 timer output».
3. ¿Qué es un MOSFET de nivel lógico y por qué importa su resistencia $R_{DS(on)}$ medida a 3,3 V de compuerta y no a 10 V?
4. ¿Qué es un filtro de Kalman y en qué situaciones supera a un filtro exponencial?
   Pista: busca «Kalman filter explained intuition».
5. ¿Qué es la histéresis magnética de un material y qué relación tiene con la histéresis de un termostato o de un disparador de Schmitt?
6. ¿Cómo se mide el ruido de un ADC (ENOB, *effective number of bits*) y qué dice sobre los bits «reales» de un ADC de 12 bits?

## Para saber más

### Para saber más

- [Lee y Seshia, Introduction to Embedded Systems](https://ptolemy.berkeley.edu/books/leeseshia/) · el libro de referencia; los capítulos de sensores, actuadores y sistemas de tiempo discreto, gratis, en inglés
- [Smith, The Scientist and Engineer's Guide to Digital Signal Processing, capítulo 15 (media móvil)](https://www.dspguide.com/ch15.htm) · la media móvil y sus propiedades, gratis, en inglés
- [Teorema de muestreo de Nyquist-Shannon (Wikipedia)](https://es.wikipedia.org/wiki/Teorema_de_muestreo_de_Nyquist-Shannon) · el enunciado y su historia
- [ESP-IDF, ADC oneshot y su calibración](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/adc_oneshot.html) · la documentación oficial de Espressif del ADC, en inglés
- [Hoja de datos del ESP32](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf) · las corrientes por pin y del ADC, en inglés
- [Capítulo 7 de Robótica: control](https://aaramirez.github.io/robotica/07-control.html) · el PID a fondo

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

---

# De la placa a la nube

*El monitor ya publica sus lecturas por MQTT, pero una nube no es solo un buzón: es el lugar donde se registra cada dispositivo, se guarda su historia, se dibuja un panel y se manda una orden a un aparato que duerme y que quizá no la oiga hasta dentro de horas. Este capítulo recorre ese camino: los tres niveles (dispositivo, borde y nube), el registro de cada aparato, la sombra que reconcilia lo que se quiere con lo que se tiene, las series de tiempo, los paneles y las alertas, qué decidir en el borde y cómo mandar un comando a un dispositivo dormido. La práctica monta un panel local en Node-RED con una gráfica y una alerta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-embebidos/09-de-la-placa-a-la-nube.html.

El material de Computación está en proceso de curado: puede tener errores.

El hilo del curso: en el [capítulo 8](https://aaramirez.github.io/sistemas-embebidos/08-protocolos-de-iot.html) el monitor de plantas aprendió a publicar su telemetría y su estado en un *broker*. Falta lo que ocurre al otro lado: alguien que guarde esas lecturas, las dibuje, avise cuando la planta tiene sed y pueda mandarle una orden al monitor aunque esté dormido, con la pila en juego y la red que se cae.

## Los tres niveles: dispositivo, borde y nube

> **Imagínalo así.** Piensa en una cadena de tiendas. **El dispositivo** es el vendedor de la caja: ve cada cliente y resuelve lo inmediato (cobrar, dar el cambio) sin consultar a nadie. **El borde** es el gerente de la sucursal: junta lo de varias cajas, decide cosas locales (abrir otra caja) y solo manda a la oficina lo importante. **La nube** es la oficina central: ve todas las sucursales, guarda el historial y decide la estrategia, pero está lejos y a veces no contesta.

Un sistema de **IoT** (*Internet of Things*, Internet de las cosas) se organiza casi siempre en tres niveles:

- **Dispositivo**: el microcontrolador con sus sensores y actuadores. Mide, decide lo urgente (apagar la bomba si se pasó de tiempo) y duerme casi todo el tiempo. Tiene poca memoria, pila y una radio que usa lo menos posible.
- **Borde** (*edge*): un equipo intermedio, que puede ser un router, una pasarela de **BLE** (*Bluetooth Low Energy*, Bluetooth de baja energía) o **LoRa** (*Long Range*, largo alcance), un computador pequeño en la casa o en el armario. Traduce protocolos, filtra, agrupa, guarda mientras no hay Internet y puede decidir **sin salir a Internet**. A veces no existe, y entonces el dispositivo habla directo al *broker*.
- **Nube** (*cloud*): servidores remotos con el *broker*, la base de datos de series de tiempo, el panel, las alertas y las aplicaciones. Ve toda la flota y guarda la historia, pero cada decisión que depende de ella paga la latencia y el riesgo de la red.

*Diagrama: **Los tres niveles de un sistema IoT.** El monitor de plantas (dispositivo) habla por BLE o Wi-Fi con una pasarela (borde), que sube los datos a la nube por **MQTT** (*Message Queuing Telemetry Transport*, transporte de mensajes en cola para telemetría) con **TLS** (*Transport Layer Security*, seguridad de la capa de transporte); los comandos bajan por el mismo camino. Cuanto más abajo se decide, menos se depende de la red; cuanto más arriba, más se ve de toda la flota.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/09-de-la-placa-a-la-nube.html#09-diagrama-1))

La pregunta de diseño de todo el capítulo es **dónde se decide cada cosa**. Regar si la humedad bajó de 30 % es una decisión de **milisegundos** que no puede esperar a la nube: vive en el dispositivo. Avisarle a una persona, también, pero se hace en la nube. Y lo que pasó el martes pasado solo se sabe en la nube.

## Registrar y aprovisionar un dispositivo

Antes de que el *broker* escuche al monitor, el sistema tiene que saber **que existe** y **que es el que dice ser**. Hay dos cosas distintas:

- **Registrar** (*register*): dar de alta al dispositivo en el sistema: un identificador único (`monitor-01`), a qué cliente o planta pertenece, qué modelo y versión de *firmware* trae, qué temas puede usar.
- **Aprovisionar** (*provision*): entregarle al dispositivo su **identidad secreta** y su configuración: la red Wi-Fi, la dirección del *broker*, y sobre todo una **credencial propia**, un certificado y una clave privada, o al menos un usuario y una clave únicos. Si todos los dispositivos de la flota comparten la misma clave, comprometer uno compromete a todos.

Hay tres formas habituales de hacerlo. **De fábrica**: la credencial se graba en cada dispositivo al producirlo (la más segura, pero obliga a manejar el proceso de producción). **Por reclamo** (*claim*): todos salen con una credencial temporal común, con permisos mínimos, y la primera vez que se encienden la cambian por una propia a través de un servicio de aprovisionamiento. **Por el usuario**: el instalador escanea un código **QR** (*Quick Response*, respuesta rápida) del aparato, o lo configura por BLE desde el teléfono (el uso clásico de BLE del capítulo 8), y el servicio crea su identidad. Los grandes proveedores de nube tienen servicios para esto y el [capítulo 10](https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html) explica dónde guardar la clave dentro del chip, porque una clave en el *firmware* se extrae con un lector de la memoria.

*Diagrama: **Aprovisionamiento por reclamo.** ① El monitor sale de fábrica con una credencial de reclamo temporal, igual para todos y de permisos mínimos, y la presenta junto con su número de serie. ② El servicio la valida y registra el dispositivo (`monitor-01`). ③ Le devuelve una credencial propia y la lista de temas que puede usar; ④ el monitor la guarda en el chip y descarta la de reclamo. ⑤⑥ Desde ahí se conecta al *broker* con su propia identidad, y solo puede usar sus temas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/09-de-la-placa-a-la-nube.html#09-diagrama-5))

En el curso no hay nube propia: el *broker* es público y la «identidad» es el sufijo que cada lector elige. Es una simplificación de práctica; en un sistema real, ese sufijo sería un identificador asignado por el servicio y cada tema estaría protegido por reglas de acceso (el dispositivo `monitor-01` solo puede publicar en sus temas y leer `comando` y `deseado`).

## La sombra o gemelo del dispositivo

> **Imagínalo así.** Un dispositivo que duerme es como un amigo que viaja y revisa su correo cada tanto. No le dices «súbete al tren ahora»: le dejas una **nota en su buzón** con lo que quieres y, cuando abra el correo, hará lo que pueda y te contestará con lo que realmente hizo. Tú lees esa respuesta, no su mente. Tu nota y su respuesta son dos documentos distintos, y la diferencia entre ambos es lo que falta por hacer.

El problema: la aplicación quiere cambiar la configuración del monitor («riega cuando la humedad baje de 35 %»), pero el monitor está dormido más del 99 % del tiempo, o sin red. Si la aplicación le manda el cambio directamente y el monitor no lo oye, el cambio se pierde, y la aplicación no sabe qué tiene realmente el aparato.

La solución es la **sombra del dispositivo** (*device shadow*, o **gemelo digital** del dispositivo, *device twin*): un documento, guardado en la nube (o, en el curso, en mensajes retenidos del *broker*), que representa al aparato con **tres partes**:

- **Estado deseado** (*desired*): lo que **la aplicación quiere**. Lo escribe la nube o el panel.
- **Estado reportado** (*reported*): lo que **el dispositivo dice que tiene**. Lo escribe solo el dispositivo, cuando aplica algo.
- **Delta**: la diferencia: las claves en las que deseado y reportado no coinciden. Es la lista de tareas pendientes del dispositivo.

En el curso la sombra del monitor son dos temas retenidos, `deseado` y `reportado`, con la configuración:

```
{"umbral_on": 30, "umbral_off": 60, "periodo_s": 600}
```

**El ciclo de reconciliación.** La aplicación publica un nuevo `deseado` (retenido: se queda en el *broker*). Cuando el dispositivo despierta, se conecta, **lee el deseado** (el retenido le llega al suscribirse), compara con lo que tiene, **aplica** lo que difiera y publica el nuevo `reportado`. Mientras tanto el panel muestra el delta («pendiente»). Cuando coinciden, el delta se vacía. Si el dispositivo no despierta en horas, el delta se queda: **la nube no pierde la intención**. Y si la aplicación cambia de idea dos veces antes de que el dispositivo despierte, el aparato solo verá la última, que es lo que se quiere.

Dos detalles de diseño. Cada documento lleva un **número de versión** que crece con cada escritura, para detectar mensajes viejos o duplicados y descartarlos. Y el dispositivo debe **validar** lo que recibe. `umbral_on` es la humedad **bajo** la cual enciende la bomba y `umbral_off`, la humedad **sobre** la cual la apaga, así que `umbral_on` debe ser menor que `umbral_off`. Si el deseado trae `umbral_on` 70 y `umbral_off` 40, entre 40 % y 70 % las dos condiciones valdrían a la vez y la bomba oscilaría: el monitor lo rechaza, **no cambia su reportado**, y el delta persiste como señal de que algo está mal. **AWS** (*Amazon Web Services*, servicios web de Amazon) IoT llama a esto *Device Shadow* y Azure IoT Hub *device twin*; el mecanismo es el mismo.

*Diagrama: **La sombra del monitor.** La aplicación escribe el estado deseado (versión 7: umbral de apagado 60); el dispositivo, que duerme, tiene reportado la versión 6 (umbral de apagado 50). El delta, `umbral_off: 60`, es lo que falta. Al despertar, el dispositivo lee el delta, lo aplica y reporta; el delta queda vacío y el sistema converge, aunque pasen horas.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/09-de-la-placa-a-la-nube.html#09-diagrama-2))

> **Laboratorio interactivo: La sombra del dispositivo: deseado, reportado y delta**
>
> Cambia los umbrales con los controles y pulsa «publica el estado deseado»: el dispositivo duerme, no se entera. Luego pulsa «el dispositivo despierta y concilia». Pruebas guiadas: (1) cambia el umbral de apagado a 70, publica, y mira el delta; despierta el dispositivo y mira que converge; (2) publica tres cambios seguidos antes de despertarlo: ¿cuántos aplica? (3) marca «sin red» y despiértalo: ¿qué pasa con el delta? (4) pon `umbral_on` en 70 y `umbral_off` en 40, publica y despierta: el dispositivo rechaza el cambio, el reportado no cambia y el delta persiste; ¿cómo lo notaría el operador?
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/09-de-la-placa-a-la-nube.html#09-lab-1

## Series de tiempo: guardar la historia

Una lectura de humedad no sirve sola; sirve **en el tiempo**: «bajó de 60 a 30 en cuatro días» o «sube cada vez que riega». Los datos de sensores son **series de tiempo** (*time series*): filas con una marca de tiempo y valores, que se escriben siempre al final y casi nunca se modifican. Las bases de datos pensadas para eso (InfluxDB, TimescaleDB y similares, como ejemplos del mercado) comprimen series, borran lo viejo por reglas y calculan promedios por ventana de tiempo sin leer cada fila.

El tamaño crece rápido. Un monitor que publica cada 10 minutos escribe **144 filas por día**; mil monitores, 144.000 por día y **52.560.000 por año** (1.000 × 144 × 365). Las decisiones habituales son tres. **Retención**: dejar el detalle de cada 10 minutos por una semana y después guardar solo promedios por hora. **Agregación** (*downsampling*): la gráfica de un mes no necesita 4.320 puntos, con 720 (por hora) se ve igual. **Qué guardar**: si el dato cambió poco, quizá no hace falta escribirlo, y esa es la publicación por excepción del apartado siguiente. Esta idea de procesar flujos de eventos a escala es el tema de [Ingeniería de datos, capítulo 8](https://aaramirez.github.io/ingenieria-de-datos/08-streaming.html).

Dos trampas propias de IoT. La **marca de tiempo** debe decir cuándo se **midió**, no cuándo llegó el mensaje: un monitor que acumuló lecturas sin red y las sube juntas no puede ponerles la misma hora. Y como el reloj del dispositivo se desvía, conviene que la nube registre también la hora de llegada.

## Paneles y alertas

Un **panel** (*dashboard*) muestra lo que pasa ahora y la tendencia: la última lectura, la gráfica de las últimas horas, el estado (`en linea` o `desconectado`) y un botón para regar. Una **alerta** es un panel que mira por ti: avisa cuando una condición se cumple. Una buena alerta es útil y rara. Tres reglas:

1. **Avisar de lo accionable.** «La planta tiene sed» sí; «la humedad cambió 1 punto», no.
2. **Con histéresis**, como en el control de la bomba: se activa al bajar de 30 %, y no vuelve a avisar hasta que la humedad suba de 60 % (se «rearma»). Sin eso, una humedad que oscila entre 29 y 31 manda decenas de mensajes.
3. **Vigilar también el silencio.** Un dispositivo que dejó de publicar no produce ninguna alerta de «humedad baja»: simplemente no hay datos. Hace falta una alerta de **ausencia de datos** («hace más de 25 minutos que `monitor-01` no publica») y el estado `desconectado` de la última voluntad del capítulo 8.

**Node-RED** (de la OpenJS Foundation, *low-code* hecho con nodos que se conectan con cables) y su panel **Dashboard** son una herramienta del mercado muy usada para prototipos de IoT: cada caja recibe mensajes, los transforma con un poco de JavaScript y los manda a otra. La práctica de este capítulo lo usa.

## Decidir en el borde o en la nube

La cuestión es qué datos viajan y quién actúa. **En el borde** se filtra («publica solo si la humedad cambió 4 puntos»), se agrega (un promedio cada hora) y se decide lo urgente. **En la nube** se guarda todo lo que haga falta para saber qué pasó, se compara entre dispositivos y se entrena lo que requiera muchos datos.

Los números del modelo de energía del [capítulo 6](https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html), con la pila de 2.500 mAh, lo ponen en perspectiva. Publicar las 144 mediciones diarias da un promedio de **0,443 mA** y **235 días** de pila. Publicar solo una de cada seis (decidir en el borde si es relevante) baja el promedio a **0,110 mA** y sube la duración a **947 días**. Y no publicar nunca lleva el promedio a **0,0433 mA** y **2.404 días**, pero la nube no ve nada. No hay respuesta única: hay un compromiso entre visibilidad y autonomía.

*Diagrama: **Borde o nube: cuánto se publica y cuánto dura la pila.** Las tres opciones con el modelo del capítulo 6: publicar siempre (235 días), publicar una de cada seis (947) o nunca publicar (2.404). Cada mensaje que no sube ahorra energía, pero también visibilidad.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/09-de-la-placa-a-la-nube.html#09-diagrama-3))

Hay otras razones, además de la energía, para decidir en el borde: la **latencia** (un lazo de control no puede esperar cientos de milisegundos a la nube), la **disponibilidad** (si cae Internet, el riego debe seguir, y por eso en el monitor la regla de la bomba corre en el microcontrolador) y la **privacidad** (la cámara de la entrada procesa la imagen en casa y solo sube el «llegó alguien»). Las razones para ir a la nube son el contexto global, el historial largo y el cómputo pesado.

> **Laboratorio interactivo: Borde o nube: una serie de humedad de 144 mediciones**
>
> Un día de humedad del monitor (144 mediciones, una cada 10 minutos, con 62 % tras cada riego). Elige dónde se decide: publicar todo, publicar solo los cambios de cierto tamaño, o nunca publicar. Pruebas guiadas: (1) «todo a la nube»: anota los mensajes por día, los bytes de MQTT, el promedio en mA y los días de pila; (2) pasa a publicar por excepción con 4 puntos y compara; sube el umbral a 15 y mira cuándo la curva en la nube pierde los puntos que importan; (3) activa la caída de conexión entre las 12 y las 18: ¿cuántos mensajes se pierden y qué sigue haciendo el monitor?; (4) con «todo a la nube», sube la latencia a 2.000 ms: ¿puede la nube decidir regar a tiempo?
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/09-de-la-placa-a-la-nube.html#09-lab-2

## Comandos a un dispositivo dormido

Ahora, el camino inverso: el panel manda «riega 30 segundos» y el monitor está en sueño profundo, con la radio apagada hasta dentro de diez minutos. Hay tres estrategias, de menos a más sofisticada, y se combinan:

1. **Mensaje retenido y sondeo al despertar.** El comando se publica **retenido** en el tema `comando`; el dispositivo, al despertar, se conecta, se suscribe, y el *broker* le entrega el último. Es lo más simple, pero tiene dos trampas: el comando **se queda ahí** y, si el dispositivo se suscribe de nuevo, lo ejecuta otra vez, así que el dispositivo debe **borrarlo** (publicando un retenido vacío) o llevar un identificador y guardar el último que ejecutó. Y un comando viejo puede ejecutarse **tarde**: «regar 30 s» de ayer.
2. **Sesión persistente con QoS 1** (*Quality of Service*, calidad de servicio: el nivel 1 entrega «al menos una vez»). El monitor se conecta con la sesión persistente (capítulo 8) y se suscribe con QoS 1: el *broker* le **guarda en cola** los comandos que lleguen mientras duerme, y se los entrega al reconectar, cada uno al menos una vez (puede llegar repetido).
3. **Ventana de escucha.** Si hace falta una respuesta más rápida, el dispositivo se mantiene despierto un rato (unos segundos) tras cada publicación, con la radio escuchando, por si hay algo para él. Cuesta energía: es la elección entre latencia y pila de la que habla el capítulo 6, y es como funcionan los dispositivos de LoRaWAN de clase A (reciben solo justo después de transmitir).

*Diagrama: **Un comando a un dispositivo dormido.** La aplicación publica `{"regar": 30}` retenido con QoS 1 y el *broker* lo guarda. Minutos después el monitor despierta, se conecta y se suscribe; el *broker* le entrega el comando. El monitor comprueba que no haya caducado y que el límite local de la bomba lo permita, riega y publica la telemetría con la bomba encendida, que el panel muestra.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/09-de-la-placa-a-la-nube.html#09-diagrama-4))

Tres defensas que el dispositivo debe tener sin importar la estrategia, porque los comandos llegan por una red que no controla:

- **Expiración.** El comando lleva una hora o una duración máxima de vigencia (`{"regar": 30, "valido_hasta": 1893456000}`: una hora Unix, aquí el 1 de enero de 2030, que el panel calcula como «ahora más unos minutos»), y el monitor lo descarta si ya pasó.
- **Idempotencia.** Ejecutar el mismo comando dos veces debe ser seguro, o reconocerse como repetido (con un identificador). Un «regar 30 s» duplicado por QoS 1 mojaría la planta el doble: es mejor mandar «el estado deseado de la bomba es regada hasta tal hora» que «riega 30 s ahora».
- **Límite local.** Sin importar lo que pida la nube, el monitor **nunca** riega más de un máximo propio (por ejemplo 60 s seguidos y tres veces por hora). Es la defensa final si un comando llega corrupto, duplicado o malicioso, y es la razón por la que la seguridad física de un actuador no puede depender de la nube. El [capítulo 10](https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html) retoma el tema.

### Práctica (en la terminal): Un panel local en Node-RED con gráfica y alerta

Necesitas Node.js 22.9 o superior (la versión **LTS**, *Long Term Support*, de soporte largo) y el monitor de Wokwi del capítulo 8 publicando en tu sufijo. Node-RED corre en tu computador y se muestra en el navegador; no hay Docker ni cuentas. La práctica se probó con Node-RED 5.0.10 y el paquete de panel `@flowfuse/node-red-dashboard` 1.39.0 en Windows.

1. Instala Node.js y Node-RED:

```
# Windows
winget install OpenJS.NodeJS.LTS
npm install -g node-red

# macOS
brew install node
sudo npm install -g node-red

# Linux
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm install -g node-red
```

Comprueba con `node --version`: Node-RED 5 pide la 22.9 o una más nueva, y nodered.org recomienda la 24. En muchas distribuciones `sudo apt install nodejs npm` instala una versión más vieja, por eso en Linux se agrega primero el repositorio de NodeSource; si prefieres otro método, usa [las instrucciones de Node.js](https://nodejs.org/en/download) o *nvm*.

2. Abre una terminal nueva (para que encuentre `node`) y arranca Node-RED:

```
node-red
```

3. Abre `http://localhost:1880` en el navegador. En el menú de arriba a la derecha elige **Manage palette**, pestaña **Install**, busca **`@flowfuse/node-red-dashboard`** (el «Dashboard 2.0»; no el antiguo `node-red-dashboard`, que está abandonado) e instálalo.
4. Copia el flujo de abajo en un archivo de texto y **reemplaza `CAMBIA-ESTO` por tu sufijo** (hay tres, uno en cada tema). Luego, en el menú de Node-RED, **Import**, pega todo el contenido y pulsa **Import**, y luego **Deploy**:

```
[
{"id":"e9000001","type":"tab","label":"Monitor de plantas","disabled":false,"info":""},
{"id":"e9000002","type":"mqtt-broker","name":"test.mosquitto.org","broker":"test.mosquitto.org","port":"1883","clientid":"","autoConnect":true,"usetls":false,"protocolVersion":"4","keepalive":"60","cleansession":true,"autoUnsubscribe":true,"birthTopic":"","closeTopic":"","willTopic":""},
{"id":"e9000003","type":"ui-theme","name":"Tema del curso","colors":{"surface":"#ffffff","primary":"#0d74ce","bgPage":"#f4f6f8","groupBg":"#ffffff","groupOutline":"#d9d9e0"},"sizes":{"density":"default","pagePadding":"12px","groupGap":"12px","groupBorderRadius":"4px","widgetGap":"12px"}},
{"id":"e9000004","type":"ui-base","name":"Monitor de plantas","path":"/dashboard","appIcon":"","includeClientData":true,"acceptsClientConfig":["ui-notification","ui-control"],"showPathInSidebar":false,"headerContent":"page","navigationStyle":"default","titleBarStyle":"default"},
{"id":"e9000005","type":"ui-page","name":"Planta del curso","ui":"e9000004","path":"/monitor","icon":"home","layout":"grid","theme":"e9000003","breakpoints":[{"name":"Default","px":"0","cols":"3"},{"name":"Tablet","px":"576","cols":"6"},{"name":"Small Desktop","px":"768","cols":"9"},{"name":"Desktop","px":"1024","cols":"12"}],"order":1,"className":""},
{"id":"e9000006","type":"ui-group","name":"Lecturas","page":"e9000005","width":"12","height":"1","order":1,"showTitle":true,"className":"","visible":"true","disabled":"false","groupType":"default"},
{"id":"e9000010","type":"mqtt in","z":"e9000001","name":"telemetría","topic":"curso-iot/CAMBIA-ESTO/monitor-01/telemetria","qos":"1","datatype":"json","broker":"e9000002","nl":false,"rap":true,"rh":0,"inputs":0,"x":140,"y":100,"wires":[["e9000011"]]},
{"id":"e9000011","type":"function","z":"e9000001","name":"extraer y avisar","outputs":3,"timeout":0,"noerr":0,"initialize":"","finalize":"","func":"const t = msg.payload;\nif (!t || typeof t.humedad !== 'number') return null;\n\n// 1) la serie para la gráfica: un mensaje por magnitud\nconst serie = [\n  { topic: 'humedad %', payload: t.humedad },\n  { topic: 'luz %', payload: t.luz }\n];\n\n// 2) la alerta con histéresis: avisa una vez al bajar de 30 %, y se rearma al subir de 60 %\nlet alerta = null;\nconst avisada = flow.get('avisada') || false;\nif (!avisada && t.humedad < 30) {\n  flow.set('avisada', true);\n  alerta = { payload: 'La planta tiene sed: humedad ' + t.humedad + ' %' };\n} else if (avisada && t.humedad > 60) {\n  flow.set('avisada', false);\n}\n\n// 3) el texto de la última lectura\nconst texto = { payload: 'humedad ' + t.humedad + ' %, temperatura ' + t.temp + ' °C, batería ' + t.bateria + ' V, bomba ' + (t.bomba ? 'encendida' : 'apagada') };\n\nreturn [ serie, alerta, texto ];","libs":[],"x":360,"y":100,"wires":[["e9000012"],["e9000013"],["e9000014"]]},
{"id":"e9000012","type":"ui-chart","z":"e9000001","group":"e9000006","name":"Humedad y luz","label":"Humedad y luz (%)","order":1,"chartType":"line","category":"topic","categoryType":"msg","xAxisLabel":"","xAxisProperty":"","xAxisPropertyType":"timestamp","xAxisType":"time","xAxisFormat":"","xAxisFormatType":"auto","xmin":"","xmax":"","yAxisLabel":"%","yAxisProperty":"payload","yAxisPropertyType":"msg","ymin":"0","ymax":"100","bins":10,"action":"append","stackSeries":false,"pointShape":"circle","pointRadius":4,"showLegend":true,"removeOlder":1,"removeOlderUnit":"3600","removeOlderPoints":"","colors":["#0095ff","#ff7f0e","#2ca02c"],"textColor":["#666666"],"textColorDefault":true,"gridColor":["#e5e5e5"],"gridColorDefault":true,"width":"12","height":"6","className":"","interpolation":"linear","x":600,"y":60,"wires":[[]]},
{"id":"e9000013","type":"ui-notification","z":"e9000001","ui":"e9000004","position":"top right","colorDefault":true,"color":"#000000","displayTime":"10","showCountdown":true,"outputs":0,"allowDismiss":true,"dismissText":"Cerrar","allowConfirm":false,"confirmText":"Confirmar","raw":false,"className":"","name":"alerta de sed","x":600,"y":120,"wires":[]},
{"id":"e9000014","type":"ui-text","z":"e9000001","group":"e9000006","order":2,"width":"12","height":"1","name":"última lectura","label":"Última lectura","format":"{{msg.payload}}","layout":"row-spread","style":false,"font":"","fontSize":16,"color":"#717171","wrapText":false,"className":"","value":"payload","valueType":"msg","x":610,"y":180,"wires":[]},
{"id":"e9000020","type":"mqtt in","z":"e9000001","name":"estado","topic":"curso-iot/CAMBIA-ESTO/monitor-01/estado","qos":"1","datatype":"utf8","broker":"e9000002","nl":false,"rap":true,"rh":0,"inputs":0,"x":120,"y":240,"wires":[["e9000021"]]},
{"id":"e9000021","type":"ui-text","z":"e9000001","group":"e9000006","order":3,"width":"12","height":"1","name":"estado del dispositivo","label":"Estado del dispositivo","format":"{{msg.payload}}","layout":"row-spread","style":false,"font":"","fontSize":16,"color":"#717171","wrapText":false,"className":"","value":"payload","valueType":"msg","x":400,"y":240,"wires":[]},
{"id":"e9000030","type":"ui-button","z":"e9000001","group":"e9000006","name":"regar 30 s","label":"Regar 30 s","order":4,"width":"4","height":"1","emulateClick":false,"tooltip":"","color":"","bgcolor":"","className":"","icon":"","iconPosition":"left","payload":"{\"regar\": 30}","payloadType":"str","topic":"topic","topicType":"msg","buttonColor":"","textColor":"","iconColor":"","enableClick":true,"enablePointerdown":false,"pointerdownPayload":"","pointerdownPayloadType":"str","enablePointerup":false,"pointerupPayload":"","pointerupPayloadType":"str","x":130,"y":320,"wires":[["e9000031"]]},
{"id":"e9000031","type":"mqtt out","z":"e9000001","name":"comando","topic":"curso-iot/CAMBIA-ESTO/monitor-01/comando","qos":"1","retain":"false","respTopic":"","contentType":"","userProps":"","correl":"","expiry":"","broker":"e9000002","x":380,"y":320,"wires":[]}
]
```

5. Abre el panel en `http://localhost:1880/dashboard/monitor`. Con el monitor de Wokwi corriendo (capítulo 8), aparecen la última lectura, el estado y la gráfica de humedad y luz.
6. Provoca la alerta desde otra terminal publicando una lectura con la humedad baja (con `mosquitto_pub` del capítulo 8; en PowerShell, el acento grave protege las comillas del JSON):

```
# Windows
& "C:\Program Files\mosquitto\mosquitto_pub.exe" -h test.mosquitto.org -t "curso-iot/abc123/monitor-01/telemetria" -m "{`"humedad`": 25, `"temp`": 23.5, `"luz`": 61, `"bateria`": 3.92, `"bomba`": false}"

# macOS y Linux
mosquitto_pub -h test.mosquitto.org -t "curso-iot/abc123/monitor-01/telemetria" -m '{"humedad": 25, "temp": 23.5, "luz": 61, "bateria": 3.92, "bomba": false}'
```

7. Pulsa **Regar 30 s** en el panel y mira en una terminal con `mosquitto_sub` (tema `curso-iot/abc123/monitor-01/comando`) el comando que sale.
8. Detén la simulación de Wokwi y espera: mira el panel durante unos minutos.

**Qué observar:** aparece una notificación «La planta tiene sed: humedad 25 %» **una sola vez**; una segunda lectura baja no la repite, y solo se rearma tras una humedad por encima de 60 % (la histéresis del código del nodo *función*). El botón publica `{"regar": 30}` con QoS 1, y el monitor de Wokwi, que no se suscribe a `comando`, lo ignora: un comando sin quien lo escuche no hace nada. Al detener el monitor, la gráfica simplemente **deja de crecer** y la última lectura se queda congelada: el panel no avisa de que hay silencio; solo el estado cambia a `desconectado` cuando el *broker* publica la última voluntad. Eso es lo que hay que cubrir con una alerta de ausencia de datos.

### Práctica (en la terminal): Un comando retenido que espera a un dispositivo dormido

Con la terminal y las herramientas de Mosquitto del capítulo 8 (en Windows, con la ruta completa, como en las pestañas) se simula el dispositivo que duerme y despierta.

1. Publica un comando **retenido** con QoS 1 mientras «el dispositivo duerme» (nadie suscrito):

```
# Windows
& "C:\Program Files\mosquitto\mosquitto_pub.exe" -h test.mosquitto.org -t "curso-iot/abc123/monitor-01/comando" -m "{`"regar`": 30}" -q 1 -r

# macOS y Linux
mosquitto_pub -h test.mosquitto.org -t "curso-iot/abc123/monitor-01/comando" -m '{"regar": 30}' -q 1 -r
```

2. «El dispositivo despierta»: suscríbete al tema, mostrando si el mensaje es retenido, y cierra con Ctrl+C:

```
# Windows
& "C:\Program Files\mosquitto\mosquitto_sub.exe" -h test.mosquitto.org -t "curso-iot/abc123/monitor-01/comando" -q 1 -F "%I retenido=%r %p"

# macOS y Linux
mosquitto_sub -h test.mosquitto.org -t "curso-iot/abc123/monitor-01/comando" -q 1 -F "%I retenido=%r %p"
```

3. Repite el paso 2: el comando llega **otra vez**.
4. El dispositivo ya ejecutó: bórralo publicando un mensaje vacío retenido, y vuelve a suscribirte:

```
# Windows
& "C:\Program Files\mosquitto\mosquitto_pub.exe" -h test.mosquitto.org -t "curso-iot/abc123/monitor-01/comando" -n -r

# macOS y Linux
mosquitto_pub -h test.mosquitto.org -t "curso-iot/abc123/monitor-01/comando" -n -r
```

**Qué observar:** el suscriptor recibe el comando apenas se conecta, aunque se publicó mucho antes, con `retenido=1`: eso es lo bueno, la intención no se perdió. Y lo recibe **cada vez** que se suscribe: eso es lo peligroso, porque el dispositivo ejecutaría «riega 30 s» en cada despertar. Tras publicar el vacío retenido ya no llega nada. En un dispositivo real, el borrado (o un identificador de comando ya visto) es parte del programa.

> **Un caso real.** **Un parche que esperó a que el aparato despertara.** Un operador **FTTH** (*Fiber To The Home*, fibra hasta el hogar) de la región tiene sensores de temperatura y puerta en armarios de calle, alimentados con pila y conectados por una red celular de bajo consumo. Cambiar el periodo de medición de todos a la vez, un lunes, no es posible: la mayoría duerme horas con la radio apagada. El operador publica el nuevo valor en el estado deseado de cada sensor y deja que se vaya aplicando: en una semana, casi todos han reportado el cambio; los que no, quedan con un delta abierto que el equipo revisa. No se mandó ninguna orden en un instante determinado: se dejó una intención y se esperó la convergencia.

> **En la práctica.** **Dónde vive esto hoy.** AWS IoT Core, Azure IoT Hub y servicios equivalentes de los operadores ofrecen exactamente estas piezas, ya hechas: registro de dispositivos con certificado por aparato, *broker* MQTT, sombras o gemelos, reglas que envían los datos a bases de series de tiempo y a alertas, y trabajos de actualización por oleadas. Para armar algo propio se suele usar Mosquitto o EMQX, una base de series de tiempo, Grafana o Node-RED para el panel, y un servicio de alertas.

## La idea clave

**El dispositivo reporta y la nube reconcilia: el estado deseado y el reportado se acercan aunque haya cortes.** El sistema se organiza en dispositivo, borde y nube, y para cada decisión se pregunta dónde debe tomarse (lo urgente y lo de seguridad, abajo; la historia y lo global, arriba). Cada aparato se registra y recibe una identidad propia; su sombra tiene un deseado que escribe la nube, un reportado que escribe el dispositivo y un delta que se cierra cuando este despierta. La serie de tiempo guarda la historia (52.560.000 filas al año para mil monitores), el panel la muestra y la alerta, con histéresis, avisa solo de lo accionable, también cuando hay silencio. Y un comando a un dispositivo dormido necesita expiración, idempotencia y un límite local, porque la red nunca garantiza cuándo llega. El [capítulo 10](https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html) cierra con lo que protege todo esto: la seguridad y las actualizaciones.

## Pruébate

### Pruébate

- **La aplicación publica un deseado nuevo y el dispositivo duerme seis horas. ¿Qué ve el panel durante ese tiempo y qué pasa al despertar el dispositivo?**
  Respuesta: El panel ve el deseado nuevo, el reportado viejo y un delta no vacío («pendiente»). Al despertar, el dispositivo lee el deseado (retenido en el *broker*), lo valida, lo aplica y publica el reportado nuevo; el delta se vacía.
- **¿Para qué sirve el número de versión de cada documento de la sombra?**
  Respuesta: Para distinguir mensajes nuevos de viejos o duplicados: si llega una actualización con versión menor o igual a la que ya se tiene, se descarta. Así un retraso o un reintento de la red no deshace un cambio posterior.
- **El monitor publica 144 mediciones diarias. ¿Cuántas filas por año generan 2.500 monitores?**
  Respuesta: 2.500 × 144 × 365 = 131.400.000 filas por año.
- **¿Por qué la regla «riega si la humedad baja de 30 %» vive en el dispositivo y no en la nube?**
  Respuesta: Porque debe seguir funcionando si cae Internet, decide en milisegundos y es una acción física con riesgo (inundar una planta); la nube solo recibe el resultado y puede cambiar los umbrales por la sombra.
- **Una alerta de «humedad baja» no sonó en tres días y la planta se secó. ¿Qué pudo haber pasado y qué alerta faltaba?**
  Respuesta: El monitor pudo quedarse sin pila o sin red y dejó de publicar, de modo que nunca llegó una lectura baja. Faltaba una alerta de ausencia de datos (o por el estado `desconectado` de la última voluntad).
- **Un comando «riega 30 s» se envía con QoS 1 y llega duplicado. ¿Qué dos medidas evitan que el monitor riegue 60 segundos?**
  Respuesta: Un identificador de comando que el monitor recuerda (idempotencia) y el límite local de la bomba, que no permite más de un máximo de riego en cierto tiempo; también sirve plantear el comando como estado deseado en lugar de acción.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el aprovisionamiento «justo a tiempo» (*just-in-time provisioning*) en AWS IoT y cómo se parece o se diferencia del aprovisionamiento por reclamo?
   Pista: busca «AWS IoT fleet provisioning by claim».
2. ¿Qué es la **cardinalidad** de las etiquetas en una base de series de tiempo y por qué un identificador que cambia en cada lectura puede volverla inmanejable?
   Pista: busca «time series database high cardinality tags».
3. ¿Qué es un *Digital Twin* en la industria y en qué se diferencia de la sombra de un dispositivo?
   Pista: busca «digital twin vs device shadow».
4. ¿Cuánto tiempo guarda un *broker* la sesión y los mensajes en cola de un cliente que no vuelve, y quién fija ese límite en MQTT 5?
   Pista: busca «MQTT session expiry interval».
5. ¿Qué es la computación en el borde (*edge computing*) con modelos de aprendizaje automático en un microcontrolador (TinyML) y qué decisiones permite sin la nube?
   Pista: busca «TinyML ESP32 edge impulse».

## Para saber más

### Para saber más

- [Node-RED: instalación local](https://nodered.org/docs/getting-started/local) · los comandos oficiales para cada sistema, en inglés
- [Node-RED Dashboard 2.0 (FlowFuse)](https://dashboard.flowfuse.com/) · los nodos del panel: gráficas, texto, botones, notificaciones, en inglés
- [AWS IoT: sombras de dispositivo](https://docs.aws.amazon.com/iot/latest/developerguide/iot-device-shadows.html) · el modelo de estado deseado, reportado y delta con versiones, en inglés
- [Azure IoT Hub: gemelos de dispositivo](https://learn.microsoft.com/en-us/azure/iot-hub/iot-hub-devguide-device-twins) · el mismo concepto en otro proveedor, en inglés
- [AWS IoT: aprovisionamiento de flotas](https://docs.aws.amazon.com/iot/latest/developerguide/iot-provision.html) · registro y credenciales por dispositivo, en inglés
- [Especificación de MQTT 3.1.1](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html) · retenidos, sesión persistente y entrega en cola, en inglés
- [Node.js: descargas](https://nodejs.org/en/download) · la versión LTS para el sistema que uses, en inglés

---

# Seguridad de dispositivos y actualizaciones remotas

*Un monitor de plantas en el escritorio puede ser un prototipo; uno colgado de una pared, con Wi-Fi y sin nadie que lo toque en años, es un computador de Internet que cualquiera puede intentar abrir. Este capítulo le da al monitor lo que separa un prototipo de un producto. Parte de lo que salió mal en la botnet Mirai (una lista de 62 contraseñas de fábrica), construye la cadena de confianza del arranque seguro desde la ROM, le da al monitor una identidad propia con un certificado, cifra su conversación con el *broker* por el puerto 8883 de `test.mosquitto.org` y mide lo que cuesta, y termina con la pieza que más vidas salva en el campo: la actualización por el aire con dos particiones (A y B), imagen firmada y reversión automática, con las versiones 1.0.0, 1.1.0 y 1.2.0 que falla al arrancar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html.

El material de Computación está en proceso de curado: puede tener errores.

**El hilo del curso.** El monitor ya mide ([capítulo 4](https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html)), duerme ([6](https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html)), habla con sus sensores por I2C y SPI ([7](https://aaramirez.github.io/sistemas-embebidos/07-buses-de-la-placa.html)) y publica en un *broker* y en un panel ([8](https://aaramirez.github.io/sistemas-embebidos/08-protocolos-de-iot.html) y [9](https://aaramirez.github.io/sistemas-embebidos/09-de-la-placa-a-la-nube.html)). Este capítulo le agrega lo que un producto necesita y un prototipo no: **probar quién es**, **aceptar solo código firmado**, **hablar cifrado** y **poder volver atrás** cuando una actualización sale mal. Las matemáticas de hashes, firmas y cifrado de la conexión están en [Criptografía](https://aaramirez.github.io/criptografia/10-tls-13.html); aquí interesa dónde viven en un microcontrolador y cuánto cuestan.

## Lo que sale mal en IoT: contraseñas de fábrica, puertos abiertos y la botnet Mirai

> **Imagínalo así.** Un constructor entrega mil departamentos con la misma llave, y en la etiqueta de la llave dice «admin». Nadie la cambia, porque nadie lo pide y la puerta abre. Un ladrón no necesita ingenio: prueba la llave de fábrica en cada puerta de la ciudad, de una en una, sin parar. Lo que falla no es una cerradura sino la costumbre de entregar todas iguales.

En 2016 eso fue literal. **Mirai** fue un programa malicioso que no explotaba ninguna vulnerabilidad sofisticada. Un bot escaneaba direcciones de Internet buscando servicios **Telnet** (*Telnet*: un acceso remoto antiguo y sin cifrar) en los puertos 23 y 2323. Al encontrar uno, probaba 10 pares de usuario y contraseña tomados al azar de una lista de **62** credenciales de fábrica de cámaras, grabadoras y enrutadores. Si entraba, un **cargador** (*loader*) instalaba el programa y el dispositivo se volvía otro bot que también escaneaba. Antonakakis y colaboradores (USENIX Security, 2017) midieron un pico de unos **600.000** dispositivos infectados en noviembre de 2016. Con ellos se lanzaron inundaciones que superaron los **600 Gbps** contra el sitio de un periodista (septiembre de 2016) y dejaron sin servicio a Dyn, un proveedor del sistema de nombres de dominio (*Domain Name System*, DNS), el 21 de octubre de 2016.

*Diagrama: **Cómo se propagó Mirai.** ① Un bot escanea Internet en busca de Telnet (puertos 23 y 2323) y ② prueba 10 pares usuario-contraseña de una lista de 62. ③ Si entra a una cámara con la clave de fábrica, informa la dirección y las credenciales a un servidor de informe. ④ El cargador entra y descarga el programa. ⑤ La cámara es ahora un bot que también escanea. ⑥ El atacante ordena atacar y ⑦ cientos de miles de dispositivos inundan al objetivo. Nada de esto requirió un fallo de programación: bastó una lista corta y un puerto abierto.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html#10-diagrama-1))

Una contraseña única y aleatoria por dispositivo habría detenido a Mirai por aritmética. Una de 12 caracteres de 62 símbolos (letras y dígitos) tiene $62^{12} \approx 3{,}2 \times 10^{21}$ combinaciones; a mil intentos por segundo, probarlas todas tomaría unos $10^{11}$ años, contra los 62 intentos que necesitaba Mirai por dispositivo. La lección: **la seguridad de la flota es la del dispositivo más débil**, porque el atacante prueba la misma llave en todos.

Mirai dejó una lista de errores que se repiten: contraseñas iguales en todas las unidades, servicios abiertos que nadie usa, ninguna forma de actualizar el *firmware* y comunicación sin cifrar. Antes de elegir defensas hay que preguntarse **de quién se defiende el dispositivo** (el **modelo de amenazas**, *threat model*). El monitor tiene tres atacantes: uno **de la red** (escucha o altera lo que viaja por Wi-Fi), uno **remoto** (intenta entrar por un puerto abierto o mandar una actualización falsa) y uno **físico** (tiene el aparato en la mano). Cada sección que sigue cierra una puerta distinta.

## Arranque seguro: la cadena de confianza desde la ROM

> **Imagínalo así.** En una cadena de custodia, cada persona que recibe una prueba revisa el sello de la anterior antes de firmar la entrega. Si alguien rompió un sello, la cadena se detiene ahí, aunque el resto de las firmas esté en orden. Pero el primer sello tiene que venir de alguien en quien se confía sin revisar: en el arranque, ese primero es una pieza que ni siquiera se puede reescribir.

Cuando el ESP32 recibe corriente, corre primero la **ROM** (*Read-Only Memory*), un programa grabado en silicio por Espressif que nadie puede cambiar. La ROM carga el **cargador de segundo nivel** (*second-stage bootloader*) desde la *flash*, y este carga la aplicación, el *firmware* del monitor. Sin protección, cada etapa ejecuta lo que encuentra: quien reescriba la *flash* (por el puerto serie, con una actualización falsa, con un clip sobre el chip) controla el aparato.

El **arranque seguro** (*secure boot*) agrega una verificación en cada traspaso. Necesita dos ideas de Criptografía:

- Un **hash** (*hash function*), aquí SHA-256 (*Secure Hash Algorithm*, de 256 bits), convierte cualquier imagen en un resumen de 32 bytes. Cambiar **un solo bit** de la imagen cambia aproximadamente la mitad de los 256 bits del resumen, de modo que es inútil intentar «arreglar» el resumen a mano. Lo verás en el segundo laboratorio.
- Una **firma digital** (*digital signature*) liga ese hash a quien posee una **clave privada**. En RSA (*Rivest-Shamir-Adleman*, por sus autores), el fabricante calcula $s = H^d \bmod n$ con su clave privada $d$; cualquiera con la clave pública $(n, e)$ comprueba que $s^e \bmod n$ da de nuevo $H$ (en la práctica con un relleno, RSA-PSS, *Probabilistic Signature Scheme*). Nadie sin $d$ puede producir una firma válida para un hash nuevo. Cómo y por qué funciona está en el [capítulo de firmas digitales](https://aaramirez.github.io/criptografia/09-firmas-digitales.html).

La cadena del ESP32, según la documentación de Espressif para Secure Boot v2, es esta. El **hash de la clave pública** del fabricante se **quema** en los **eFuse** (*electronic fuses*, fusibles electrónicos del chip: bits que se programan una vez y no se borran). La ROM verifica el bloque de firma del cargador: comprueba que el hash de la clave del bloque coincide con el quemado en el eFuse, que la firma RSA-PSS es auténtica y que el hash de la imagen es el firmado. Si las tres cosas son ciertas, le entrega el control; el cargador repite la verificación con la aplicación, **cada vez que arranca y también en cada actualización por el aire**. La clave es RSA de 3072 bits y el esquema aplica a partir de la revisión 3.0 del ESP32; los chips anteriores usan la versión 1 de Secure Boot.

*Diagrama: **La cadena de confianza del arranque seguro.** Arriba, el eFuse con el hash de la clave pública, quemado una sola vez. La ROM, grabada en silicio, verifica ① la firma del cargador de segundo nivel; el cargador verifica ② la de la aplicación con la misma clave, y solo entonces corre el firmware del monitor. Si cambia un byte de cualquier etapa, su hash ya no coincide con el firmado, la verificación falla y la etapa siguiente no corre.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html#10-diagrama-2))

El segundo laboratorio muestra por qué el hash de la clave va en el eFuse y no en la *flash*: en la *flash*, el atacante la reemplazaría por la suya y firmaría lo que quisiera. El silicio, o un eFuse protegido contra escritura, no se reescribe con un programador.

> **Laboratorio interactivo: Cadena de confianza: cambia un byte de cualquier etapa del arranque y mira dónde se detiene la verificación**
>
> Las tres etapas muestran sus 16 bytes de ejemplo (una imagen real tiene cientos de miles), su hash SHA-256 real y las tres comprobaciones del cargador: la clave del bloque contra el eFuse, la firma y el hash de la imagen. Elige qué hace el atacante y qué byte cambia. Pruebas guiadas: (1) cambia un byte del cargador: se detiene ahí y la aplicación nunca recibe el control; (2) cambia la aplicación y fírmala con la clave del atacante: la firma es auténtica, pero la clave no coincide con el eFuse; (3) fírmala con la clave robada del fabricante: la cadena no puede distinguirla, la clave de firma es el secreto más valioso; (4) apaga el arranque seguro: el chip corre cualquier cosa. Cambia la posición del byte y mira que el hash cambia por completo.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html#10-lab-2

Tres decisiones de operación acompañan al arranque seguro. **Los eFuse no se borran**: quemar el hash de la clave es irreversible, así que se prueba primero en una placa de sacrificio. **La clave privada es el secreto más valioso de la empresa**: si se pierde, no hay cómo firmar actualizaciones; si se filtra, cualquiera firma código «legítimo». Vive en un servidor de firma o en un módulo de seguridad de *hardware*, nunca en el repositorio ni en una laptop; el ESP32 guarda un solo hash de clave; otros chips admiten varias y revocación. Y **Wokwi no quema eFuse**: aquí se aprende con el laboratorio y la documentación, y la práctica real exige una placa.

## Identidad por dispositivo: certificados, elementos seguros y TPM

> **Imagínalo así.** Una contraseña compartida es como un santo y seña que conocen todos los empleados: sirve para entrar, pero no dice *quién* entró. Una cédula con foto, firmada por una autoridad, dice quién eres y se puede revocar sin cambiar la de nadie más. En IoT, la cédula es un certificado y la autoridad es una **CA** (*Certificate Authority*, autoridad certificadora).

Un **certificado X.509** (*X.509 certificate*) es un archivo corto con tres cosas: el nombre del dispositivo (aquí `monitor-01`), su **clave pública** y la **firma de una CA** que dice «esta clave pública le pertenece a este nombre». El dispositivo guarda además su **clave privada**, que nunca sale de él. Para probar quién es, firma un reto con esa clave; quien tiene el certificado puede comprobarlo con la clave pública, y puede comprobar que la CA lo firmó.

Lo que importa en una flota es que **cada unidad tenga su propia identidad**: así se revoca una cámara robada sin tocar las demás y la extracción de una clave no compromete las mil. Una sola clave compartida y escrita en el código convierte el ataque físico a un aparato en un ataque a toda la flota.

La **provisión** (*provisioning*) la da en fábrica, en cuatro pasos: el dispositivo genera su par de claves, envía una **solicitud de firma** (*Certificate Signing Request*, CSR) con su clave pública, la CA la firma y el certificado vuelve. La práctica siguiente recorre esos cuatro pasos con `openssl`. Lo ideal es que la clave privada **nunca exista fuera del chip**. Dónde guardarla tiene niveles:

| Dónde vive la clave privada | Qué protege |
|---|---|
| En la *flash*, en claro | Nada frente a quien lee la *flash*: la de las contraseñas «en el código» |
| En la *flash* con cifrado de *flash* y arranque seguro | Un clip sobre el chip ve solo texto cifrado: lo básico con ESP32 |
| En un periférico de firma digital del chip (el de los ESP32-S2, S3 y C3; el ESP32 original no lo tiene) | Ni el propio *firmware* puede leer la clave |
| En un **elemento seguro** (*secure element*): un chip aparte, barato, que firma sin dejar salir la clave (por ejemplo, la familia ATECC de Microchip) | Ni un volcado completo del microcontrolador la revela |
| En un **TPM** (*Trusted Platform Module*, estándar del Trusted Computing Group) | Lo mismo; común en pasarelas y computadores, raro en microcontroladores |

### Práctica (en la terminal): Fabrica la identidad de `monitor-01`: una CA propia, el certificado del dispositivo y una verificación que falla

Necesitas `openssl`: en macOS y Linux ya viene; en Windows, si falta, instálalo con `winget install ShiningLight.OpenSSL.Light` y abre una terminal nueva. Las claves son de prueba.

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force $HOME\embebidos\cap10
cd $HOME\embebidos\cap10

# macOS y Linux
mkdir -p ~/embebidos/cap10
cd ~/embebidos/cap10
```

Crea la CA, que se queda en tu máquina, y el certificado del dispositivo. Claves de curva elíptica P-256: más pequeñas y rápidas que RSA para un microcontrolador.

```
# Windows, macOS y Linux
openssl ecparam -name prime256v1 -genkey -noout -out ca.key
openssl req -x509 -new -key ca.key -sha256 -days 365 -subj "/CN=CA del curso" -out ca.crt
openssl ecparam -name prime256v1 -genkey -noout -out monitor-01.key
openssl req -new -key monitor-01.key -subj "/CN=monitor-01" -out monitor-01.csr
openssl x509 -req -in monitor-01.csr -CA ca.crt -CAkey ca.key -CAcreateserial -days 365 -sha256 -out monitor-01.crt
```

Comprueba que la CA reconoce el certificado, mira lo que dice y después prueba con otra CA que no lo firmó:

```
# Windows, macOS y Linux
openssl verify -CAfile ca.crt monitor-01.crt
openssl x509 -in monitor-01.crt -noout -subject -issuer -dates
openssl ecparam -name prime256v1 -genkey -noout -out otra.key
openssl req -x509 -new -key otra.key -sha256 -days 365 -subj "/CN=CA falsa" -out otra.crt
openssl verify -CAfile otra.crt monitor-01.crt
```

**Qué observar:** el primer `verify` dice `monitor-01.crt: OK`, y `x509` muestra `subject=CN=monitor-01` y `issuer=CN=CA del curso` con un año de vigencia. El segundo `verify` falla con `unable to get local issuer certificate`: un certificado vale solo frente a la CA que lo firmó. `monitor-01.crt` pesa unos 570 bytes; `monitor-01.key` es el secreto: quien la copie es `monitor-01`. En un producto, esa clave vive en el chip y no en un archivo.

## Comunicación cifrada: TLS mutuo y sus costos en un microcontrolador

**TLS** (*Transport Layer Security*) es el protocolo que da tres garantías a una conexión TCP: **confidencialidad** (nadie en el camino lee), **integridad** (nadie modifica sin que se note) y **autenticación** (sabes con quién hablas). Es lo que hace el candado de un navegador, y MQTT lo usa sin cambios: el mismo protocolo MQTT corre sobre un canal TLS, por convención en el puerto **8883** en lugar del 1883 sin cifrar. El detalle del saludo en TLS 1.3 está en [Criptografía](https://aaramirez.github.io/criptografia/10-tls-13.html); aquí interesa lo que se le pide al monitor.

En el saludo, el *broker* manda su certificado, y el monitor debe comprobar **tres cosas**: que lo firmó una CA que él ya conocía (por eso el monitor guarda `mosquitto.org.crt`), que el **nombre** del certificado es el del servidor al que quería llegar (`test.mosquitto.org`) y que **está vigente**. Si falla cualquiera, la conexión se aborta. En **TLS mutuo** (*mutual TLS*, mTLS) se agrega lo contrario: el servidor pide el certificado del cliente y el monitor responde con el suyo y una firma hecha con su clave privada; así el *broker* sabe que es `monitor-01` y no un impostor con la contraseña de alguien. `test.mosquitto.org` ofrece las dos variantes: el 8883 con certificado solo del servidor y el 8884, que exige un certificado de cliente firmado por la CA de Mosquitto: el de la «CA del curso» de la práctica anterior no sirve ahí, porque ese *broker* no la conoce.

*Diagrama: **El saludo de TLS entre el monitor y el *broker*.** ① ClientHello con las versiones y los conjuntos de cifrado. ② El *broker* responde con su certificado y una firma. ③ El monitor valida la cadena con la CA que guarda, el nombre y las fechas. ④ En TLS mutuo, el *broker* pide el certificado del cliente y ⑤ el monitor lo envía con una firma hecha con su clave privada. ⑥ Ambos confirman con Finished y ⑦ el MQTT CONNECT ya viaja cifrado. A la derecha, el costo: una ida y vuelta más con TLS 1.3, dos con TLS 1.2, cálculo de firmas y unos 40 KB de RAM.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html#10-diagrama-3))

Una trampa que hace fallar la práctica a casi todos: **el reloj**. Un microcontrolador arranca creyendo que es 1970, y un certificado vigente desde 2020 «todavía no es válido». Antes del saludo hay que fijar la hora, normalmente con **NTP** (*Network Time Protocol*). La tentación opuesta, `setInsecure()`, cifra el canal pero no valida nada: no sabe con quién habla y cualquiera que se interponga sirve. Aparece en los ejemplos de Internet; en un producto no se usa.

**Lo que cuesta.** TLS no es gratis en un aparato con 520 KB de RAM:

- **Memoria.** Para su ejemplo de petición HTTPS con validación del servidor, Espressif publica unos **42.196 bytes** de montículo por omisión; sin guardar el certificado del servidor, 38.533 B, y con *buffers* dinámicos, 22.013 B. Da el orden: decenas de KB por conexión.
- **Tiempo.** Cada ida y vuelta (*round trip*, RTT) cuenta. Con una RTT de 180 ms (la que se midió hacia `test.mosquitto.org` desde una conexión doméstica; la tuya será otra), TCP cuesta 1 RTT y el CONNECT/CONNACK de MQTT otro: unos 0,36 s sin cifrar. TLS 1.3 agrega 1 RTT (0,54 s) y TLS 1.2 agrega 2 (0,72 s), más la CPU de verificar firmas y derivar claves.
- **Energía.** A los 120 mA del modelo del [capítulo 6](https://aaramirez.github.io/sistemas-embebidos/06-consumo-de-energia.html), **un segundo más de saludo** por ciclo de 10 minutos sube el promedio de 0,443 mA a 0,643 mA y baja la vida de la batería de 235 a **162 días**. Por eso el monitor publica en lotes.

### Práctica (en la terminal): Mira el saludo TLS de `test.mosquitto.org:8883` con `openssl s_client` y valida su certificado con `mosquitto.org.crt`

Necesitas `openssl` (como en la práctica anterior). Es un servidor público de pruebas: solo se conecta, no se envía nada. Su tiempo de respuesta varía mucho según la hora, porque lo usa mucha gente.

```
# Windows (PowerShell)
curl.exe -O https://test.mosquitto.org/ssl/mosquitto.org.crt
openssl s_client -connect test.mosquitto.org:8883 -CAfile mosquitto.org.crt -brief
openssl s_client -connect test.mosquitto.org:8883 -brief

# macOS y Linux
curl -O https://test.mosquitto.org/ssl/mosquitto.org.crt
openssl s_client -connect test.mosquitto.org:8883 -CAfile mosquitto.org.crt -brief < /dev/null
openssl s_client -connect test.mosquitto.org:8883 -brief < /dev/null
```

En Windows el comando se queda esperando después de imprimir el saludo: pulsa Ctrl+C. El primero valida con la CA del curso; el segundo la omite.

**Qué observar:** con `-CAfile` ves `Protocol version: TLSv1.3`, `Ciphersuite: TLS_AES_256_GCM_SHA384`, `Peer certificate: ... CN=test.mosquitto.org` y `Verification: OK`. Sin `-CAfile` la conexión se cifra igual, pero aparece `verify error:num=20:unable to get local issuer certificate`: el canal está cifrado y aun así no sabes con quién hablas, porque la CA de Mosquitto no está entre las de confianza de tu sistema.

### Práctica (en el navegador): En Wokwi, conecta el monitor a `test.mosquitto.org` primero por el puerto 1883 y luego por el 8883 con TLS, y compara el tiempo y la memoria

Parte del proyecto del capítulo 9 o de uno nuevo ([wokwi.com/projects/new/esp32](https://wokwi.com/projects/new/esp32)) con el `diagram.json` del curso; guarda una copia en `embebidos/cap10/`. La salida a Internet pasa por la pasarela pública de Wokwi, que está monitoreada: **ningún dato real ni contraseña propia**. Elige un `SUFIJO` de seis letras al azar para que tu árbol de temas no choque con el de nadie.

1. En la pestaña de bibliotecas (o en `libraries.txt`) agrega `PubSubClient`.
2. Reemplaza `sketch.ino` por este programa. Incluye el certificado de la CA (`mosquitto.org.crt`, público; es el que descargaste en la práctica anterior) y publica una telemetría de prueba en cada puerto.

```
// embebidos/cap10/sketch.ino: el monitor de plantas, capitulo 10 (TLS al puerto 8883)
#include <WiFi.h>
#include <WiFiClientSecure.h>
#include <PubSubClient.h>
#include <time.h>

const char* BROKER = "test.mosquitto.org";
const char* SUFIJO = "abc123";            // cambia por seis letras tuyas
const int PIN_HUMEDAD = 34;

// CA que firma al broker: mosquitto.org.crt (publico)
const char CA_PEM[] = R"EOF(
-----BEGIN CERTIFICATE-----
MIIEAzCCAuugAwIBAgIUBY1hlCGvdj4NhBXkZ/uLUZNILAwwDQYJKoZIhvcNAQEL
BQAwgZAxCzAJBgNVBAYTAkdCMRcwFQYDVQQIDA5Vbml0ZWQgS2luZ2RvbTEOMAwG
A1UEBwwFRGVyYnkxEjAQBgNVBAoMCU1vc3F1aXR0bzELMAkGA1UECwwCQ0ExFjAU
BgNVBAMMDW1vc3F1aXR0by5vcmcxHzAdBgkqhkiG9w0BCQEWEHJvZ2VyQGF0Y2hv
by5vcmcwHhcNMjAwNjA5MTEwNjM5WhcNMzAwNjA3MTEwNjM5WjCBkDELMAkGA1UE
BhMCR0IxFzAVBgNVBAgMDlVuaXRlZCBLaW5nZG9tMQ4wDAYDVQQHDAVEZXJieTES
MBAGA1UECgwJTW9zcXVpdHRvMQswCQYDVQQLDAJDQTEWMBQGA1UEAwwNbW9zcXVp
dHRvLm9yZzEfMB0GCSqGSIb3DQEJARYQcm9nZXJAYXRjaG9vLm9yZzCCASIwDQYJ
KoZIhvcNAQEBBQADggEPADCCAQoCggEBAME0HKmIzfTOwkKLT3THHe+ObdizamPg
UZmD64Tf3zJdNeYGYn4CEXbyP6fy3tWc8S2boW6dzrH8SdFf9uo320GJA9B7U1FW
Te3xda/Lm3JFfaHjkWw7jBwcauQZjpGINHapHRlpiCZsquAthOgxW9SgDgYlGzEA
s06pkEFiMw+qDfLo/sxFKB6vQlFekMeCymjLCbNwPJyqyhFmPWwio/PDMruBTzPH
3cioBnrJWKXc3OjXdLGFJOfj7pP0j/dr2LH72eSvv3PQQFl90CZPFhrCUcRHSSxo
E6yjGOdnz7f6PveLIB574kQORwt8ePn0yidrTC1ictikED3nHYhMUOUCAwEAAaNT
MFEwHQYDVR0OBBYEFPVV6xBUFPiGKDyo5V3+Hbh4N9YSMB8GA1UdIwQYMBaAFPVV
6xBUFPiGKDyo5V3+Hbh4N9YSMA8GA1UdEwEB/wQFMAMBAf8wDQYJKoZIhvcNAQEL
BQADggEBAGa9kS21N70ThM6/Hj9D7mbVxKLBjVWe2TPsGfbl3rEDfZ+OKRZ2j6AC
6r7jb4TZO3dzF2p6dgbrlU71Y/4K0TdzIjRj3cQ3KSm41JvUQ0hZ/c04iGDg/xWf
+pp58nfPAYwuerruPNWmlStWAXf0UTqRtg4hQDWBuUFDJTuWuuBvEXudz74eh/wK
sMwfu1HFvjy5Z0iMDU8PUDepjVolOCue9ashlS4EB5IECdSR2TItnAIiIwimx839
LdUdRudafMu5T5Xma182OC0/u/xRlEm+tvKGGmfFcN0piqVl8OrSPBgIlb+1IKJE
m/XriWr/Cq4h/JfB7NTsezVslgkBaoU=
-----END CERTIFICATE-----
)EOF";

WiFiClient red;
WiFiClientSecure redTLS;
PubSubClient mqtt(red);
PubSubClient mqttTLS(redTLS);

String tema(const char* hoja) { return String("curso-iot/") + SUFIJO + "/monitor-01/" + hoja; }

int humedadPct() {                          // calibracion del capitulo 2
  int crudo = analogRead(PIN_HUMEDAD);
  float p = (3200.0 - crudo) / (3200.0 - 1400.0) * 100.0;
  return (int)constrain(p, 0.0, 100.0);
}

void esperarHora() {                        // sin hora valida, el certificado "aun no es valido"
  configTime(0, 0, "pool.ntp.org");
  Serial.print("Hora por NTP");
  while (time(nullptr) < 1700000000) { delay(200); Serial.print("."); }
  Serial.println(" lista");
}

void probar(PubSubClient& cliente, const char* etiqueta, int puerto) {
  cliente.setServer(BROKER, puerto);
  uint32_t antes = ESP.getFreeHeap();
  uint32_t t0 = millis();
  bool ok = cliente.connect((String("monitor-01-") + SUFIJO).c_str());
  uint32_t ms = millis() - t0;
  uint32_t despues = ESP.getFreeHeap();
  Serial.printf("%s (puerto %d): %s en %lu ms; memoria libre %lu -> %lu bytes (%ld ocupados); minimo desde el arranque %lu\n",
                etiqueta, puerto, ok ? "conectado" : "FALLO", (unsigned long)ms,
                (unsigned long)antes, (unsigned long)despues, (long)antes - (long)despues,
                (unsigned long)ESP.getMinFreeHeap());
  if (ok) {
    String carga = String("{\"humedad\": ") + humedadPct() + ", \"temp\": 23.5, \"luz\": 61, \"bateria\": 3.92, \"bomba\": false}";
    cliente.publish(tema("telemetria").c_str(), carga.c_str());
    cliente.loop();
    delay(300);
    cliente.disconnect();
  } else {
    char buf[100] = "";
    redTLS.lastError(buf, sizeof(buf));
    Serial.printf("  estado MQTT %d; ultimo error TLS: %s\n", cliente.state(), buf);
  }
}

void setup() {
  Serial.begin(115200);
  WiFi.begin("Wokwi-GUEST", "", 6);
  while (WiFi.status() != WL_CONNECTED) { delay(100); }
  Serial.println("Wi-Fi conectado");
  esperarHora();
  redTLS.setCACert(CA_PEM);
  probar(mqtt, "Sin cifrar", 1883);
  delay(1000);
  probar(mqttTLS, "Con TLS", 8883);
}

void loop() { delay(1000); }
```

3. Ejecuta y mira la consola serie. Con `mosquitto_sub` (capítulo 8), suscríbete a `curso-iot/TU_SUFIJO/#` en `test.mosquitto.org` y ejecuta de nuevo para ver llegar los dos mensajes.
4. Daña a propósito una línea de datos del certificado, ejecuta y mira el mensaje de `lastError`. Luego restáuralo.

**Qué observar:** las dos líneas de la consola, con el tiempo en milisegundos y la memoria que ocupa cada conexión. Con TLS espera más tiempo y varias decenas de KB menos de memoria libre; la cifra exacta depende del núcleo Arduino-ESP32 y de la hora, porque la pasarela de Wokwi y el *broker* público son compartidos y la conexión puede tardar segundos. Con tus dos números y los 120 mA del capítulo 6, calcula cuántos días de batería cuesta el saludo en un ciclo de 10 minutos.

## Actualizaciones por el aire (OTA): imagen firmada, particiones A/B y reversión

> **Imagínalo así.** Te mudas a una casa nueva sin vender la vieja: cargas la mudanza, enciendes la luz, abres la llave y pruebas que haya agua. Si todo anda, te quedas; si el techo gotea, vuelves a la vieja esa misma noche, porque nunca la dejaste. Con una sola casa, una mudanza que sale mal te deja en la calle.

Un producto en el campo tendrá errores que no vio nadie: si no puede actualizarse, son permanentes; si se actualiza **mal**, un paquete defectuoso inutiliza la flota. La **actualización por el aire** (*over-the-air*, OTA) debe ser segura en cuatro sentidos: código auténtico, imagen completa, aparato intacto si se corta la corriente y posibilidad de deshacer si el código nuevo falla.

**Dos particiones, A y B.** La memoria *flash* se divide en regiones (**particiones**) con una **tabla de particiones**. Para OTA se reservan **dos ranuras de aplicación**, `ota_0` y `ota_1`, más una pequeña partición `otadata` que dice cuál sigue. Las otras particiones del esquema guardan ajustes (`nvs`, almacenamiento no volátil), archivos (`spiffs`) y el volcado de un fallo (`coredump`). En el esquema por omisión de Arduino-ESP32 para 4 MB (las llama `app0` y `app1`, de subtipo `ota_0` y `ota_1`) cada una mide `0x140000` bytes, 1,25 MiB:

```
# Name,   Type, SubType, Offset,  Size, Flags
nvs,      data, nvs,     0x9000,  0x5000,
otadata,  data, ota,     0xe000,  0x2000,
app0,     app,  ota_0,   0x10000, 0x140000,
app1,     app,  ota_1,   0x150000,0x140000,
spiffs,   data, spiffs,  0x290000,0x160000,
coredump, data, coredump,0x3F0000,0x10000,
```

El precio de tener dos ranuras es la memoria: sin OTA, el mismo esquema reserva una sola de 2 MiB (`0x200000`); con OTA, cada imagen debe caber en 1,25 MiB.

La actualización corre así, con las versiones del curso. De fábrica, `ota_0` tiene la **1.0.0** y `otadata` la señala. El monitor **descarga** la 1.1.0 **en la ranura inactiva**, `ota_1`, sin tocar la que corre. Verifica la firma y el hash, y recién entonces llama a `esp_ota_set_boot_partition()`, que actualiza `otadata`. Reinicia, y el cargador elige `ota_1`. Si la 1.1.0 arranca bien, queda; `ota_0` conserva la 1.0.0 como respaldo. Para la 1.2.0 la ranura inactiva es ahora `ota_0` (se sobrescribe la 1.0.0): se descarga, se activa, pero **falla al arrancar**, y el cargador vuelve a la 1.1.0 en `ota_1`. Una propiedad lo hace seguro: **la versión que corre nunca se sobrescribe**. Si se corta la corriente a mitad de la descarga, `otadata` sigue señalando la ranura buena.

*Diagrama: **Particiones A/B y tres momentos de una actualización.** Arriba, el mapa de la *flash*: cargador, tabla, `nvs`, `otadata`, `ota_0`, `ota_1`, `spiffs` y `coredump`. Abajo, tres filas: de fábrica, la 1.0.0 corre desde `ota_0` y `ota_1` está vacía; después de la OTA a 1.1.0, esta corre desde `ota_1` y `ota_0` guarda la 1.0.0 de respaldo; en la OTA a 1.2.0 se escribe en `ota_0`, no se confirma, el cargador la marca ABORTED y vuelve a la 1.1.0 de `ota_1`.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html#10-diagrama-4))

**La reversión.** Que el cargador sepa volver exige que la versión nueva tenga que **ganarse** la confirmación. ESP-IDF lo hace con estados en `otadata`, siempre que el cargador se compile con `CONFIG_BOOTLOADER_APP_ROLLBACK_ENABLE`:

1. Una imagen recién activada queda **NEW**. En el arranque, el cargador la elige **una sola vez** y la pasa a **PENDING_VERIFY**.
2. Si la aplicación arranca y supera sus propias pruebas, llama a `esp_ota_mark_app_valid_cancel_rollback()` y la imagen queda **VALID**, que se elige siempre.
3. Si el aparato se reinicia (por un pánico, por el *watchdog* del [capítulo 3](https://aaramirez.github.io/sistemas-embebidos/03-interrupciones-y-temporizadores.html) o por corte de energía) sin haberla confirmado, el cargador la pasa a **ABORTED** y arranca la anterior. Despertar del sueño profundo también es un reinicio: **no se duerme en PENDING_VERIFY**. Si la propia aplicación detecta que no puede seguir, llama a `esp_ota_mark_app_invalid_rollback_and_reboot()` y queda **INVALID**.

*Diagrama: **Los estados de una imagen.** Una imagen escrita y activada queda NEW; el cargador la elige una vez y pasa a PENDING_VERIFY; si la aplicación la confirma, VALID; si se reinicia sin confirmar, ABORTED; si la aplicación detecta la falla y se descarta, INVALID. ABORTED e INVALID no se eligen más: arranca la anterior.* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html#10-diagrama-5))

Lo importante, y donde se equivoca el código de ejemplo, es **cuándo** confirmar: en la primera ventana despierta, con una prueba de salud local o un plazo, antes de dormir. La prueba de que una versión sirve no es que llegó a `setup()`; es que hace lo que el monitor debe hacer: conectó al Wi-Fi, abrió la sesión con el *broker* y publicó una telemetría. En el núcleo Arduino-ESP32, que también soporta la reversión (con `verifyRollbackLater()` y `verifyOta()` como ganchos, cuando el núcleo se compila con la opción), el patrón es este:

```
#include <esp_ota_ops.h>

extern "C" bool verifyRollbackLater() { return true; }   // la declara debil en C; el nucleo no confirma solo

void confirmarSiTodoBien(bool conectadoAlBroker, bool publicoTelemetria) {
  const esp_partition_t* corriendo = esp_ota_get_running_partition();
  esp_ota_img_states_t estado;
  if (esp_ota_get_state_partition(corriendo, &estado) != ESP_OK) return;
  if (estado != ESP_OTA_IMG_PENDING_VERIFY) return;        // ya confirmada antes
  if (conectadoAlBroker && publicoTelemetria) {
    esp_ota_mark_app_valid_cancel_rollback();              // VALID: se queda
  } else {
    esp_ota_mark_app_invalid_rollback_and_reboot();        // INVALID: vuelve a la anterior
  }
}
```

Si, en cambio, se confirma en la primera línea de `setup()`, la 1.2.0 de este capítulo se declara válida antes de fallar, y el cargador no vuelve atrás: el laboratorio lo muestra con la lista desplegable. En el Arduino-ESP32 precompilado la reversión depende de cómo se compiló el núcleo; con ESP-IDF se activa en `menuconfig`. En ambos casos comprueba en una placa que una imagen que falla se descarta.

> **Laboratorio interactivo: Actualización A/B: instala una versión buena y una que falla al arrancar, y mira cómo el cargador vuelve a la anterior**
>
> El monitor sale de fábrica con la 1.0.0 en `ota_0`. Pulsa «Actualizar a 1.1.0» y avanza con «Paso» (o «Iniciar»): se descarga en `ota_1`, se activa y, si arranca bien, se confirma. Después pulsa «Actualizar a 1.2.0»: se escribe en `ota_0`, falla al arrancar y el cargador vuelve a la 1.1.0. Pruebas guiadas: (1) apaga la reversión y repite la 1.2.0: queda en un bucle de reinicios; (2) con la reversión activada, elige confirmar «en la primera línea de `setup()`» y repite la 1.2.0: el cargador no vuelve atrás; (3) marca «se corta la corriente» y actualiza: la imagen a medias nunca se elige. «Reiniciar el monitor» devuelve la 1.0.0 de fábrica.
>
> Se usa en la página: https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html#10-lab-1

**Firmar, no solo cifrar.** La OTA suele descargarse por HTTPS, y TLS protege el **canal**: nadie en el camino cambia los bytes. No protege contra un servidor comprometido o un espejo malicioso, que entregaría código «legítimo» por un canal perfecto. Por eso la imagen se **firma** con la clave privada del fabricante y el dispositivo verifica la firma antes de activarla. Con Secure Boot v2, el cargador comprueba la firma otra vez al arrancar y ESP-IDF la verifica durante la OTA; sin arranque seguro, ESP-IDF aún puede verificarla en la OTA. El dispositivo debe tener el mismo cuidado con las versiones: la **reversión** (volver a la versión anterior que funcionaba, la de este capítulo) es distinta de la **protección contra retroceso** (*anti-rollback*), que impide instalar una versión *vieja* con una vulnerabilidad conocida; ESP-IDF la implementa con un número de versión de seguridad guardado en un eFuse (`CONFIG_BOOTLOADER_APP_ANTI_ROLLBACK`).

Una OTA de 1 MiB a 100 KB/s son unos 10 s con la radio a 120 mA: unos 0,35 mAh, el 0,014 % de la batería de 2.500 mAh. La energía no es el problema; lo es la operación: se despliega **por oleadas** (primero el 1 % de la flota, que verá la versión defectuosa), se mide y se sigue o se detiene. La reversión local no la sustituye: los dispositivos que arrancan pero hacen algo mal (publicar valores erróneos) solo los detecta el servidor.

## Ataques físicos: depuradores abiertos, lectura de la *flash* y canales laterales

Todo lo anterior supone un atacante lejano. Un monitor en un lugar público o una cámara robada dejan **al atacante con el aparato en la mano**, con entradas que no existen en la red:

- **El puerto serie de descarga** del ESP32, con el que se programa de fábrica, puede reescribir o leer el *firmware* si se deja abierto.
- **JTAG** (*Joint Test Action Group*, el grupo que lo definió), el puerto de depuración, da control completo de la CPU y la memoria. ESP-IDF lo deshabilita con un eFuse, y lo hace automáticamente cuando se activa el cifrado de *flash*.
- **El chip de *flash***: con un clip de pruebas sobre sus patas se copia todo, incluidas claves y contraseñas del Wi-Fi guardadas. La defensa es el **cifrado de *flash***: el contenido se cifra con AES-256 (*Advanced Encryption Standard*, clave de 256 bits) con una clave que vive en un eFuse y que el *software* no puede leer; el cargador la genera y la quema en el primer arranque, y el hardware descifra sobre la marcha.
- **Inyección de fallas** (*fault injection*): un pulso en la alimentación o en el reloj, en el instante preciso, hace que la CPU salte una comprobación, por ejemplo la verificación de firma del arranque.
- **Canales laterales** (*side channels*): medir el consumo de corriente mientras el chip cifra deja deducir la clave, aunque nunca salga por un pin.

*Diagrama: **Por dónde entra un atacante con el dispositivo en la mano y cómo se cierra.** Cinco filas: puerto serie de descarga (se cierra con arranque seguro y desactivando el modo de descarga), JTAG (eFuse), el chip de *flash* (cifrado de *flash* con la clave en un eFuse), la alimentación y el reloj (inyección de fallas: sin cura total) y el consumo (canal lateral: una clave distinta por dispositivo).* ([ver el diagrama](https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html#10-diagrama-6))

Los dos últimos **no tienen cura total**. Espressif publica avisos sobre estos ataques contra algunos de sus chips, con mitigaciones. La respuesta de ingeniería es **limitar el daño**: una clave y un certificado distintos por unidad (extraer una no abre las demás), cifrado de *flash* y arranque seguro en capas, y los avisos del fabricante aplicados como una actualización más. Y decidir cuánta defensa se justifica: un monitor de plantas no se protege como el medidor de un servicio público.

## Normas y listas de control: ETSI EN 303 645 y OWASP IoT

No hay que inventar la lista de qué revisar. La norma europea **ETSI EN 303 645** (*Cyber Security for Consumer Internet of Things: Baseline Requirements*; su primera versión como norma europea es de 2020) reúne 13 disposiciones para IoT de consumo, y el monitor responde a casi todas: sin contraseñas universales de fábrica (5.1, identidad por dispositivo), un medio para reportar vulnerabilidades (5.2), *software* actualizable (5.3, la OTA), parámetros sensibles guardados con seguridad (5.4, cifrado de *flash*), comunicación segura (5.5, TLS), superficie de ataque mínima (5.6, JTAG y descarga cerrados), integridad del *software* (5.7, arranque seguro), datos personales protegidos (5.8), resistencia a cortes (5.9, reconexión y ranura A/B), revisar la telemetría (5.10), borrar los datos del usuario (5.11), facilidad de instalación (5.12) y validar los datos de entrada (5.13, como los comandos del tema `comando`).

La lista **OWASP IoT Top 10** de 2018 (OWASP: *Open Worldwide Application Security Project*) es más corta: I1 contraseñas débiles o fijas, I2 servicios de red inseguros, I3 interfaces inseguras del ecosistema, I4 sin mecanismo seguro de actualización, I5 componentes desactualizados, I6 privacidad insuficiente, I7 transferencia y almacenamiento inseguros, I8 sin gestión de dispositivos, I9 configuración por omisión insegura e I10 sin endurecimiento físico. Casi cada una tiene su apartado aquí; la explotación está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/11-cadena-de-suministro.html).

Las normas son cada vez más obligaciones. La **Ley de Ciberresiliencia de la Unión Europea** (*Cyber Resilience Act*) entró en vigor el 10 de diciembre de 2024; sus obligaciones principales se aplican desde el 11 de diciembre de 2027 y la de reportar vulnerabilidades explotadas, desde el 11 de septiembre de 2026, según la Comisión Europea. Un producto conectado debe poder recibir actualizaciones de seguridad durante su periodo de soporte para venderse en ese mercado.

**Lista de control del monitor** antes de llevarlo al campo, que el [capítulo 11](https://aaramirez.github.io/sistemas-embebidos/11-prompts-embebidos-produccion.html) convierte en criterios para pedir a un asistente de inteligencia artificial (IA):

| Criterio | Cómo se comprueba |
|---|---|
| Ninguna credencial repetida ni escrita en el código | Revisar el repositorio; buscar cadenas en la *flash* de una unidad |
| TLS con CA, nombre y fecha validados; sin `setInsecure()` | Buscar `setInsecure`; conectar con una CA equivocada y ver el fallo |
| Arranque seguro y cifrado de *flash* activos; JTAG y descarga cerrados | Inspeccionar los eFuse en una placa de prueba |
| Imagen firmada y verificada antes de activar | Probar una imagen con un byte cambiado: debe rechazarse |
| Dos ranuras y reversión, con confirmación *después* de conectar | Probar una imagen que falle al arrancar: debe volver sola |

> **En la práctica.** Tres hábitos de quien pone dispositivos en el campo. **Uno**: la actualización se diseña *primero*. **Dos**: la clave de firma se trata como la llave de la empresa, con copia protegida, acceso restringido y un plan para el día en que se filtre. **Tres**: se prueba el camino malo, no solo el bueno: una imagen corrupta, una firma falsa, un corte a mitad de la descarga, un reloj en 1970.

## La idea clave

**Un dispositivo en el campo debe probar quién es, aceptar solo código firmado y poder volver atrás si una actualización falla.** Mirai mostró lo que pasa cuando cada unidad sale con la misma clave y sin forma de actualizarse. La respuesta es una cadena: la ROM verifica al cargador y este a la aplicación (arranque seguro, con el hash de la clave en un eFuse); cada unidad tiene su certificado y su clave privada; la conversación con el *broker* va por TLS con certificado y hora validados (un segundo de saludo extra cuesta, en el modelo del curso, de 235 a 162 días de batería); y las actualizaciones llegan firmadas a la ranura inactiva de un esquema A/B y se confirman solo después de comprobar que funcionan, de modo que una 1.2.0 que falla al arrancar devuelve al monitor a la 1.1.0. Los ataques físicos no tienen cura total: se limita el daño con una clave por unidad. El [capítulo 11](https://aaramirez.github.io/sistemas-embebidos/11-prompts-embebidos-produccion.html) convierte todo esto en instrucciones por escrito para un asistente de IA.

## Pruébate

### Pruébate

- **¿Cuántos intentos por dispositivo necesitaba Mirai, y por qué una contraseña aleatoria única de 12 caracteres de 62 símbolos lo habría detenido?**
  Respuesta: Hasta 62, los de la lista de credenciales de fábrica. Una contraseña única tiene $62^{12} \approx 3{,}2 \times 10^{21}$ combinaciones: del orden de $10^{11}$ años a mil intentos por segundo, y no sirve en otro dispositivo.
- **En el arranque seguro del ESP32, ¿por qué el hash de la clave pública se quema en un eFuse y no se guarda en la *flash*?**
  Respuesta: Porque la *flash* se puede reescribir: el atacante pondría su propia clave de confianza y firmaría su código. Un eFuse protegido no se modifica.
- **Un atacante cambia un byte de la aplicación y la vuelve a firmar con su propia clave. ¿En qué comprobación falla?**
  Respuesta: En la primera: el hash de la clave de su bloque de firma no coincide con el quemado en el eFuse. La firma sería auténtica, pero la clave no es la de confianza.
- **Con un ciclo de 10 minutos, 0,443 mA de promedio y 235 días de batería, ¿cuántos días quedan si el saludo TLS agrega 1 s a 120 mA por ciclo?**
  Respuesta: Se agregan 120 mA·s por ciclo: de 265,975 a 385,975 mA·s, o 0,643 mA de promedio. $2.500 / 0{,}643 / 24 \approx 162$ días.
- **¿Por qué la 1.2.0 del laboratorio no vuelve a la 1.1.0 si la aplicación confirma la imagen en la primera línea de `setup()`?**
  Respuesta: Porque la reversión solo descarta imágenes que siguen en PENDING_VERIFY. Al confirmar antes de probar nada, la imagen ya está en VALID cuando falla, y el cargador la sigue eligiendo: queda en un bucle de reinicios.
- **¿Qué diferencia hay entre la reversión (*rollback*) y la protección contra retroceso (*anti-rollback*)?**
  Respuesta: La reversión vuelve a la versión anterior cuando la nueva falla. La protección contra retroceso impide instalar una versión más vieja que la marcada por un contador de seguridad en un eFuse, para que nadie «actualice» a una con una vulnerabilidad conocida.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un módulo de seguridad de *hardware* (HSM) y cómo firma un servidor de lanzamientos las imágenes sin que la clave privada salga de él?
   Pista: busca «HSM code signing firmware release».
2. ¿Qué es una lista de materiales de *software* (SBOM) y por qué la Ley de Ciberresiliencia europea la menciona para productos con elementos digitales?
   Pista: busca «SBOM Cyber Resilience Act».
3. ¿Qué es el TLS 1.3 con reanudación de sesión (*session resumption*) y cómo reduce el costo de reconectar en un dispositivo que despierta cada 10 minutos?
   Pista: busca «TLS 1.3 session resumption PSK 0-RTT IoT».

## Para saber más

### Para saber más

- [Antonakakis y colaboradores, «Understanding the Mirai Botnet» (USENIX Security 2017)](https://www.usenix.org/conference/usenixsecurity17/technical-sessions/presentation/antonakakis) · el análisis de siete meses de Mirai, en inglés
- [ESP-IDF: actualizaciones OTA, con la reversión y la protección contra retroceso](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/ota.html) · la documentación de Espressif, en inglés
- [ETSI EN 303 645, requisitos básicos de ciberseguridad para IoT de consumo](https://www.etsi.org/deliver/etsi_en/303600_303699/303645/02.01.01_60/en_303645v020101p.pdf) · el texto de la norma, en inglés
- [OWASP Internet of Things](https://owasp.org/www-project-internet-of-things/) · el Top 10 de 2018 y las guías de pruebas, en inglés
- [RFC 8446, TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446) · el protocolo completo, en inglés
- [Cyber Resilience Act, Comisión Europea](https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act) · fechas y alcance de la ley, en inglés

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
