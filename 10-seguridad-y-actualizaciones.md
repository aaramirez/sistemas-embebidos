---
titulo: "Seguridad de dispositivos y actualizaciones remotas"
curso: "Sistemas embebidos e IoT"
posicion: "Capítulo 10 de 11"
url: https://aaramirez.github.io/sistemas-embebidos/10-seguridad-y-actualizaciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
