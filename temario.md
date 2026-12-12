---
titulo: "Tabla de contenido"
curso: "Sistemas embebidos e IoT"
url: https://aaramirez.github.io/sistemas-embebidos/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
