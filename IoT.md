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

## Materiales a usar:
Se aplicará el protocolo de comunicación hacia la agricultura específicamente a un cultivo de tomate cherry donde se tendrán que registrar datos como temperatura, humedad ambiente y humedad de tierra. Para la medición de temperatura y humedad del ambiente se utilizará el sensor de arduino DHT11, una de las ventajas de este módulo es que no se verá presente el ruido en las mediciones que este envíe, lo que lo hace una gran alternativa para recolectar datos de humedad y temperatura por su precisión y además por su bajo costo, este sensor cuenta con tres pines, un pin de alimentación el cual recibe de 3.3v a 5v, un pin digital para la transmisión de datos y por último un pin con conexión a tierra. Para la medición de temperatura este sensor varía de 0°C hasta los 50°C y su resolución es de 1°C(8 bits). Por otra parte para las mediciones de humedad su rango va de los de 20% RH a 90% RH con una resolución de 1% RH.
![](https://cdnx.jumpseller.com/mactornica/image/8902492/resize/570/765?1658246028)

Pensando en las necesidades del cultivo de tomates será necesario conocer la humedad del suelo o de la tierra donde estos tomates serán plantados, para ello se utiliza un sensor FC-28 el cual es un sensor que permite conocer de una forma muy sencilla la humedad de la tierra por medio de dos electrodos resistivos, esta resistencia entre los dos electrodos dependerá directamente de la humedad, a más humedad menos resistencia, este sensor debe ir conectado a una tarjeta o a un sistema embebido para el procesamiento y colección de los datos. La resistencia entre los electrodos proporciona un voltaje de 0v hasta 5 voltios cuando el suelo se encuentra muy seco, además de esto tienen un pin de salida analógica, digital y tierra. Este sensor es muy utilizado debido a su fácil uso y accesibilidad siendo implementado en muchas ocasiones en el monitoreo y sistemas automatizados de riego.
![](https://www.automatismos-mdq.com.ar/blog/wp-content/uploads/2020/11/sensor-yl-38.jpg)


Se utilizará el integrado ESP8266, el cual integra GPIO, I2C, PWM, 1-Wire y ADC. Este sistema embebido tiene entre sus características principales es que es capaz de conectarse a internet, por lo que es implementada para desarrollar aplicaciones para la IOT, además puede acoplar diferentes sensores y otros dispositivos por sus GPIOs. Cuenta con 17 pines de salida digitales, su voltaje de entrada es de 5v, soporta 2.4 GHz de Wi-Fi y cuenta con un protocolo integrado TCP/IP.
![](https://www.embtronik.com/wp-content/uploads/2020/01/wireless-module-nodemcu-v3-lua-wifi-internet.jpg)


## Resultados

## Referencias:

¿Qué es el Internet de las cosas (IoT)?. (2022). from https://www.oracle.com/co/internet-of-things/what-is-iot/

"SENSOR DE HUMEDAD Y TEMPERATURA DHT11", MACTRONICA. [Online]. Available: https://www.mactronica.com.co/sensor-de-humedad-y-temperatura-dht11. 
"Modulo Wifi Nodemcu V3 Esp8266 Arduino", embtronik. [Online]. Available: https://www.embtronik.com/producto/modulo-wifi-nodemcu-v3-esp8266-arduino/.
"Construcción de un sensor de humedad de suelo – Automatismos Mar del Plata", Automatismos-mdq.com.ar. [Online]. Available: https://www.automatismos-mdq.com.ar/blog/2020/11/construccion-de-un-sensor-de-humedad-de-suelo.html.