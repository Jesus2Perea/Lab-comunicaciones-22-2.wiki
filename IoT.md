# Bienvenidos a IoT: wiki!

Para esta guía de laboratorio se propone implementar una solución IoT basada en el protocolo MQTT (MQ
Telemetry Transport) ampliamente utilizado en aplicaciones de internet de las cosas. Se propone utilizar
la plataforma de servicios en la nube de IoT “Ubidots” tanto como Broker MQTT como para el
procesamiento, almacenamiento y visualización de datos, así como para el envío de alertas, notificaciones
o acciones de control.

## IoT
La Internet de las cosas (IoT) describe la red de objetos físicos ("cosas") que llevan incorporados sensores, software y otras tecnologías con el fin de conectarse e intercambiar datos con otros dispositivos y sistemas a través de Internet. Estos dispositivos van desde objetos domésticos comunes hasta herramientas industriales sofisticadas. Con más de 7 mil millones de dispositivos IoT conectados en la actualidad, los expertos prevén que este número aumentará a 10 mil millones para el 2020 y 22 mil millones para el 2025. Oracle cuenta con una red de [socios de dispositivos](https://www.oracle.com/co/internet-of-things/tech-partners/).

¿Qué tecnologías han hecho posible el IoT?
Si bien la idea de IoT existe desde hace mucho tiempo, una colección de avances recientes en una serie de tecnologías diferentes la ha hecho práctica.

Accede a la tecnología de sensores de bajo costo y potencia. Los sensores asequibles y fiables están haciendo posible la tecnología IoT para más fabricantes.
Conectividad. Una gran cantidad de protocolos de red para Internet ha facilitado la conexión de sensores a la nube y a otras cosas para lograr una transferencia de datos eficiente
Plataformas de informática en la nube. El aumento en la disponibilidad de plataformas en la nube permite a las empresas y a los consumidores acceder a la infraestructura que necesitan para escalar sin tener que administrarlo todo.
Aprendizaje automático y analítica. Con los avances en aprendizaje automático y analítica, junto con el acceso a cantidades grandes y variadas de datos almacenados en la nube, las empresas pueden recopilar información de forma más rápida y fácil. Por un lado, el surgimiento de estas tecnologías aliadas sigue traspasando los límites de IoT; por otro, los datos producidos por IoT también alimentan estas tecnologías.
Inteligencia artificial (IA) conversacional. Los avances en las redes neuronales han llevado el procesamiento del lenguaje natural (PLN) a los dispositivos IoT (como los asistentes personales digitales Alexa, Cortana y Siri) y los han hecho atractivos, asequibles y viables para uso doméstico.

## MQTT
MQTT son las siglas MQ Telemetry Transport, aunque en primer lugar fue conocido como Message Queing Telemetry Transport. Es un protocolo de comunicación M2M (machine-to-machine) de tipo message queue.
Está basado en la pila TCP/IP como base para la comunicación. En el caso de MQTT cada conexión se mantiene abierta y se “reutiliza” en cada comunicación. Es una diferencia, por ejemplo, a una petición HTTP 1.0 donde cada transmisión se realiza a través de conexión.
MQTT fue creado por el Dr. Andy Stanford-Clark de IBM y Arlen Nipper de Arcom (ahora Eurotech) en 1999 como un mecanismo para conectar dispositivos empleados en la industria petrolera.

![](https://www.luisllamas.es/wp-content/uploads/2019/02/protocolos-iot-pubsub.png)

Funcionamiento del protocolo:
El funcionamiento del MQTT es un servicio de mensajería push con patrón publicador/suscriptor (pub-sub). Como vimos en la entrada anterior, en este tipo de infraestructuras los clientes se conectan con un servidor central denominado broker. Para filtrar los mensajes que son enviados a cada cliente los mensajes se disponen en topics organizados jerárquicamente. Un cliente puede publicar un mensaje en un determinado topic. Otros clientes pueden suscribirse a este topic, y el broker le hará llegar los mensajes suscritos.

Seguridad del MQTT:
La seguridad siempre debe ser un factor importante a considerar en cualquier sistema de comunicación M2M. El protocolo MQTT dispone de distintas medidas de seguridad que podemos adoptar para proteger las comunicaciones. Esto incluye transporte SSL/TLS y autentificación por usuario y contraseña o mediante certificado. Sin embargo, hay que tener en cuenta que muchos de los dispositivos IoT disponen de escasa capacidad, por lo que el SLL/TLS puede suponer una carga de proceso importante.
En muchos casos, la autentificación consiste en una contraseña y usuario que son enviados como texto plano. Por último, también es posible configurar el broker para aceptar conexiones anónimas. Todo esto debe ser tenido en cuenta a la hora de configurar un sistema MQTT, y entender los riesgos de cada uno de ellos, así como su impacto en la eficiencia del sistema.

## UBIDOTS
La plataforma Ubidots refleja nuestros valores y nuestra cultura. Conozca los principios que guían a nuestro equipo, nuestro desarrollo de productos y nuestro compromiso con el cliente, ayudando a construir juntos nuestro futuro conectado.
Creemos que la visión del mundo de los países "desarrollados" frente a los "en desarrollo" está desactualizada. En cambio, hay lugares mágicos, no países, que se convierten en imanes de ideas, capital y talento de todo el mundo, inspirando a equipos con un propósito para construir productos globales que generen riqueza y cambio en las comunidades locales.
América Latina es el hogar de muchos de estos lugares, y el crecimiento de Ubidots desde Medellín solo ha fortalecido este espíritu mientras alienta a miles de compañeros emprendedores de IoT a construir negocios de clase mundial sin salir de casa. 

![](http://pdacontrolen.com/wp-content/uploads/2018/12/2.platform_ubidots-1024x576.png)

## Materiales a usar:
Se aplicará el protocolo de comunicación hacia la agricultura específicamente a un cultivo de tomate cherry donde se tendrán que registrar datos como temperatura, humedad ambiente y humedad de tierra. Para la medición de temperatura y humedad del ambiente se utilizará el sensor de arduino DHT11, una de las ventajas de este módulo es que no se verá presente el ruido en las mediciones que este envíe, lo que lo hace una gran alternativa para recolectar datos de humedad y temperatura por su precisión y además por su bajo costo, este sensor cuenta con tres pines, un pin de alimentación el cual recibe de 3.3v a 5v, un pin digital para la transmisión de datos y por último un pin con conexión a tierra. Para la medición de temperatura este sensor varía de 0°C hasta los 50°C y su resolución es de 1°C(8 bits). Por otra parte para las mediciones de humedad su rango va de los de 20% RH a 90% RH con una resolución de 1% RH.
![](https://cdnx.jumpseller.com/mactornica/image/8902492/resize/570/765?1658246028)

Pensando en las necesidades del cultivo de tomates será necesario conocer la humedad del suelo o de la tierra donde estos tomates serán plantados, para ello se utiliza un sensor FC-28 el cual es un sensor que permite conocer de una forma muy sencilla la humedad de la tierra por medio de dos electrodos resistivos, esta resistencia entre los dos electrodos dependerá directamente de la humedad, a más humedad menos resistencia, este sensor debe ir conectado a una tarjeta o a un sistema embebido para el procesamiento y colección de los datos. La resistencia entre los electrodos proporciona un voltaje de 0v hasta 5 voltios cuando el suelo se encuentra muy seco, además de esto tienen un pin de salida analógica, digital y tierra. Este sensor es muy utilizado debido a su fácil uso y accesibilidad siendo implementado en muchas ocasiones en el monitoreo y sistemas automatizados de riego.

![](https://www.automatismos-mdq.com.ar/blog/wp-content/uploads/2020/11/sensor-yl-38.jpg)

Tarjeta ESP32 de 32bits, módulo para aplicaciones IOT con WIFI, Bluetooth y soporte amplio de periféricos con múltiples formatos de comunicación.

![](https://www.sigmaelectronica.net/wp-content/uploads/2019/03/ESP-32-600x446.jpg)

Modulo WIFI que integra un receptor/emisor Bluetooth, con 32 entradas E/S digitales sobre una CPU de 32 bits.

Especificaciones:

* Procesador Tensilica Xtensa 32bits LX6 hasta 240MHz.
* Wi-Fi: 802.11b/g/n/e/i (802.11n @ 2.4 Ghz hasta 150 Mbit/s).
* Bluetooth: v4.2 BR/EDR y bluetooth  Low Energy (BLE).
* Rom:448 KiB.
* SRAM: 520 KiB.
* RTC slow SRAM: 8 KiB.
* RTC fast SRAM: 8 KiB.
* eFuse: 1 Kbit.
* Flash embebida: 0 MiB (ESP32-D0WDQ6, ESP32-D0WD, and ESP32-S0WD chips); 2 MiB (ESP32-D2WD chip); 4 MiB (ESP32-PICO-D4 SIP module).
* Periféricos compatibles: ADC, DAC, I2C, UART, Interfaz CAN 2.0, SPI, I2S, RMII y PWM entre otros.
* Seguridad tipo IEEE 802.11, WFA, WPA/WPA2 y WAPI.
* Encriptación de memoria Flash.
* Criptografía soportada por acelerador de hardware: AES, SHA-2, RSA, ECC, RNG.
* Voltaje de trabajo 3.3VDC.
* Energía y datos  via conector microUSB 5VDC.

El LM35 es un circuito electrónico sensor que puede medir temperatura. Su salida es analógica, es decir, te proporciona un voltaje proporcional a la temperatura. El sensor tiene un rango desde −55°C a 150°C. Su popularidad se debe a la facilidad con la que se puede medir la temperatura. Incluso no es necesario de un microprocesador o microcontrolador para medir la temperatura. Dado que el sensor LM35 es analógico, basta con medir con un multímetro, el voltaje a salida del sensor, para convertir el voltaje a la temperatura, el LM35 proporciona 10mV por cada grado centígrado.

![](https://hetpro-store.com/TUTORIALES/wp-content/uploads/2017/11/LM35-Pines-TO92.jpg)

Características principales
* Resolución: 10mV por cada grado centígrado.
* Voltaje de alimentación.  Por ejemplo, esté sensor se puede alimentar desde 4Vdc hasta 20Vdc.
* Tipo de medición. Salida analógica.
* Numero de pines: 3 pines, GND, VCC y VSalida.
* No requiere calibración.
* Tiene una precisión de ±¼°C.
* Esta calibrado para medir °C.
* Consumo de corriente: 60 μA
* Empaquetados comunes:
* TO-CAN.
* TO-220.
* TO-92.
SOIC8.

### Esquematico
![](https://i.ibb.co/g6JxQWw/esquematico3.png)

## Resultados

## Referencias:

¿Qué es el Internet de las cosas (IoT)?. (2022). from https://www.oracle.com/co/internet-of-things/what-is-iot/
"SENSOR DE HUMEDAD Y TEMPERATURA DHT11", MACTRONICA. [Online]. Available: https://www.mactronica.com.co/sensor-de-humedad-y-temperatura-dht11. 
"Modulo Wifi Nodemcu V3 Esp8266 Arduino", embtronik. [Online]. Available: https://www.embtronik.com/producto/modulo-wifi-nodemcu-v3-esp8266-arduino/.
"Construcción de un sensor de humedad de suelo – Automatismos Mar del Plata", Automatismos-mdq.com.ar. [Online]. Available: https://www.automatismos-mdq.com.ar/blog/2020/11/construccion-de-un-sensor-de-humedad-de-suelo.html.
L. Llamas, “¿Qué es mqtt? Su Importancia como protocolo iot,” Luis Llamas, 17-Apr-2019. [Online]. Available: https://www.luisllamas.es/que-es-mqtt-su-importancia-como-protocolo-iot/.