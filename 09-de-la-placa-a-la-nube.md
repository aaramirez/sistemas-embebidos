---
titulo: "De la placa a la nube"
curso: "Sistemas embebidos e IoT"
posicion: "Capítulo 09 de 11"
url: https://aaramirez.github.io/sistemas-embebidos/09-de-la-placa-a-la-nube.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
