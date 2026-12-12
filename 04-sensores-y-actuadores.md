---
titulo: "Sensores, señales y actuadores"
curso: "Sistemas embebidos e IoT"
posicion: "Capítulo 04 de 11"
url: https://aaramirez.github.io/sistemas-embebidos/04-sensores-y-actuadores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
