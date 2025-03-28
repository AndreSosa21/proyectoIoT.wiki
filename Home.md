# Sistema IoT para monitorear y controlar condiciones en prensas de fabricación de caucho

## Descripción del diseño

El sistema diseñado permite monitorear en tiempo real las variables críticas del proceso de vulcanización (proceso en el que el caucho crudo es calentado en presencia de azufre, haciéndolo más duro y resistente al frío. [1] )en Rubbertec S.A.S., una empresa dedicada a la fabricación de pisos de caucho. Este proceso requiere condiciones precisas de **temperatura, presión y humedad**, ya que cualquier desviación puede afectar la calidad del producto final, generar desperdicios de material y aumentar los costos de producción.

### Arquitectura del sistema

La arquitectura propuesta corresponde a un ecosistema **IoT (Internet de las Cosas)** distribuido, diseñado específicamente para el monitoreo y control en entornos industriales. Está conformado por los siguientes componentes:

- **Sensores físicos**: Se implementan sensores de **temperatura**, **humedad** y **presión** conectados a las prensas de caucho. Estos sensores se encargan de recopilar datos relevantes del entorno en tiempo real.
  
- **Microcontrolador**: El microcontrolador recibe los datos de los sensores y actúa como nodo central de procesamiento y transmisión. Está programado para enviar la información a través de una red inalámbrica utilizando el protocolo MQTT.

- **Broker MQTT**: Se utiliza un **broker MQTT (Message Queuing Telemetry Transport)** como intermediario que gestiona la comunicación entre el microcontrolador (publicador) y el cliente final (suscriptor), asegurando un intercambio de datos eficiente, liviano y confiable.

- **Cliente HTML**: Los datos recolectados se visualizan a través de una **interfaz web (página HTML)** que permite al personal técnico de la empresa controlar y monitorear el estado de las variables en tiempo real.



<img width="712" alt="diseño ecosistema IoT" src="https://github.com/user-attachments/assets/9fb52ae6-51ba-4672-87d8-28defe3ba34a" />

### Tipo de red y protocolos utilizados

El sistema utiliza una red **inalámbrica local (Wi-Fi)** para establecer la conectividad entre los sensores, el microcontrolador y el broker. El protocolo de comunicación principal es **MQTT**, una solución de mensajería tipo *publish/subscribe* optimizada para redes con bajo ancho de banda y dispositivos con recursos limitados.

### Protocolo MQTT
MQTT es un protocolo que se basa en el modelo de publicación y subscripción; normalmente, en las comunicaciones de red los clientes y servidores se comunican directamente, en cambio, con MQTT, se utiliza un patrón para desacoplar el emisor del mensaje y el receptor, teniendo un tercer componente llamado agente de mensajes que controla la comunicación [2]
### Componentes MQTT
- Cliente: cualquier dispositivo como un servidor o microcontrolador que puede actuar como editor o receptor de mensajes
- Agente : Sistema que coordina mensajes entre clientes; puede recibir y filtrar los mensajes, identificar los clientes suscritos etc.
- Conexion : Comunicacion entre clientes y agentes, se hace al enviar el mensaje conectar al agente MQTT.

### Aplicación en el diseño propuesto

En el diseño propuesto, MQTT se utiliza para transmitir los datos críticos del proceso industrial de vulcanización desde el microcontrolador hacia el entorno de monitoreo y control:

- Los sensores de **temperatura**, **humedad** y **presión** están conectados al microcontrolador, el cual actúa como **cliente MQTT y publicador** de los datos recolectados.
- El microcontrolador envía periódicamente esta información al **broker MQTT**, que está ubicado en una red local o servidor configurado dentro del entorno industrial.
- La **página de monitoreo HTML** (cliente web) está suscrita a los temas correspondientes a cada variable, actuando como **cliente MQTT receptor**, lo que le permite mostrar en tiempo real las condiciones de operación de las prensas.



Este protocolo ofrece ventajas clave como:

- **Baja latencia.**
- **Mínimo consumo de energía.**
- **Escalabilidad** para integrar más sensores o puntos de control en el futuro.
- **Tolerancia a fallos** gracias al control de calidad de servicio (QoS) en la entrega de mensajes.

### Justificación técnica

Esta solución fue diseñada teniendo en cuenta los problemas identificados durante el análisis en Rubbertec S.A.S., como las **variaciones en presión y temperatura**, así como el **exceso de humedad** en la materia prima. Estos factores dificultaban el proceso de vulcanización, causando fallos en la calidad y tiempos de producción.

Con la implementación de este sistema:

- Se detectan desviaciones **en tiempo real**.
- Se **automatiza la recopilación de datos**.
- Se **reducen los errores humanos** en las revisiones manuales.
- Se **optimiza el tiempo de respuesta** ante fallos.
- Se **mejora la trazabilidad** y análisis de los datos históricos.

### Diagrama de flujo del proceso (falta)
## Proceso de validación
### Objetivo de la validación

El objetivo de la validación es comprobar la viabilidad del diseño propuesto para el sistema IoT de monitoreo en prensas industriales de vulcanización, utilizando el entorno de simulación Cisco Packet Tracer. Esta validación busca asegurar que los dispositivos pueden comunicarse correctamente dentro de una red inalámbrica local, que los datos pueden transmitirse desde los sensores al microcontrolador y finalmente al sistema de monitoreo, replicando así el flujo real de información en el entorno industrial.

### Topología de red simulada(falta)

### Configuración de dispositivos

A continuación, se describen las configuraciones realizadas a los dispositivos involucrados en la simulación del sistema IoT en Cisco Packet Tracer, replicando condiciones operativas reales del proceso de vulcanización en la empresa Rubbertec.

---

#### 🔧 Sensor de temperatura

![image](https://github.com/user-attachments/assets/74cfcfc3-3a68-4dc0-9866-1cccec793586)


El sensor de temperatura se configuró utilizando un script en Python adaptado al entorno de Cisco Packet Tracer. Este sensor obtiene continuamente el valor del entorno definido como `"Ambient Temperature"`, el cual es normalizado y convertido a una señal analógica para ser enviada al pin A0.

El script incluye una función de mapeo para escalar el rango de -100 a 100 °C en una salida de 0 a 255, simulando una señal analógica proporcional a la temperatura detectada en la prensa de caucho.

---

#### 💧 Sensor de humedad

![image](https://github.com/user-attachments/assets/925a797d-5338-4cb3-88fe-51c59a2942fc)


Este sensor emplea un enfoque similar al anterior, accediendo a la variable ambiental `"Humidity"` definida en el entorno. El valor obtenido se ajusta dentro del rango 0–100 % y se convierte también a una señal analógica proporcional, enviada por el pin A0. Esto permite simular de forma precisa la humedad relativa presente en la materia prima.

---

#### 💧 Sensor de presión (falta)


---


#### 🌬️ Air cooler y 🔥 heating element

![image](https://github.com/user-attachments/assets/9af51eb3-6e48-418c-9e9b-777c6c374430)


Ambos actuadores simulan el control de temperatura en el entorno de producción:

- **Air cooler**: Disminuye progresivamente la temperatura (−10 °C/h) y la humedad (−2 %/h) del entorno, cuando se activa mediante una señal digital recibida por el pin 0. La activación se refleja también en un pin digital de salida (pin 5).

- **Heating element**: Aumenta la temperatura del entorno a una tasa de +10 °C/h y reduce levemente la humedad. El funcionamiento también depende del estado de la entrada digital en el pin 0. La lógica interna ajusta la contribución del dispositivo al entorno mediante la función `Environment.setContribution`.

Ambos dispositivos son fundamentales para emular variaciones térmicas típicas del proceso de vulcanización.

---

#### 🌫️ Humidificador

![image](https://github.com/user-attachments/assets/6b637ac1-a1f2-4759-9613-8c62e7713829)


Este componente incrementa la humedad del entorno cuando está activo. La activación puede realizarse tanto de forma local como remota, ya que el script utiliza la librería `IoEClient` que permite comunicación simulada desde interfaces gráficas o entornos de monitoreo externos.

- Su estado (encendido o apagado) se controla mediante entradas digitales y se reporta mediante el método `reportStates`.
- Modifica el entorno con una tasa de aporte del 5 %/h, proporcional al volumen simulado.

---

#### 🧠 Home Gateway (SBC0)

![image](https://github.com/user-attachments/assets/2896b284-9c10-4cf4-b8cb-041f1ff034ef)


El microcontrolador SBC0 actúa como nodo central de recolección y procesamiento de datos en el sistema. Su configuración fue realizada en el entorno de Cisco Packet Tracer utilizando múltiples scripts en Python para:

- Leer datos analógicos provenientes de sensores conectados a los pines A0, A1 y A2.
- Serializar la información recolectada.
- Enviarla por protocolo serial al gateway o hacia un broker MQTT (en una implementación real).
- Permitir la toma de decisiones básicas en el borde (edge computing), dependiendo del valor leído.

Dada la limitación del entorno simulado, se configuró como emisor de datos y simulador de lógica embebida del sistema IoT.

---

#### 🖥️ Servidor (Server0)

![image](https://github.com/user-attachments/assets/de5ea4e4-558c-4049-9b68-15f93b2dc3fc)


El servidor representa el nodo final del sistema, con los siguientes servicios habilitados:

- **HTTP**: reservado para alojar una futura interfaz de monitoreo web donde se visualizarán las variables en tiempo real.
- **Email**: configurado como canal alternativo de transmisión de datos, en caso de fallo del canal MQTT. Permite que el SBC0 envíe reportes por correo simulado al cliente (PC0), garantizando redundancia en la arquitectura.

Esta configuración complementa la estructura tolerante a fallos, cumpliendo con criterios de confiabilidad industrial.

---

Cable Modem (Cable-Modem-PT): Es un dispositivo que proporciona acceso a Internet, transformando las señales de cable coaxial en señales de datos que pueden ser entendidas por los dispositivos en la red. En el diagrama, este dispositivo es el que conecta la red local de PC0 a la red externa.

Coaxial Splitter (CoAxialSplitter-PT): Este dispositivo actúa como un divisor de señal coaxial. El coaxial splitter toma una señal de entrada y la divide en varias salidas, lo que permite distribuir la señal a varios dispositivos sin interferencias.

Cloud0 (Cloud-PT): Representa la nube o red externa. En este caso, simula la conexión a Internet o una red más amplia fuera de la red local. Es donde los dispositivos pueden acceder a servicios externos, servidores remotos o bases de datos, y donde los datos de la red de la empresa o de la casa llegan a Internet.


### Pruebas realizadas
#### Toma de datos de los sensores :

### Retos encontrados y soluciones
## Anexos
En la entrega de la tarea se encuentra el archivo cisco packet tracer, para explorar más a fondo el funciomaniento de los actuadores, ir a **configuracion avanzada** donde se ven los codigos completos y comentados. 

## Referencias 
[1] Fundación Descubre, “La vulcanización del caucho,” *Clickmica*, [En línea]. Disponible en: https://clickmica.fundaciondescubre.es/conoce/descubrimientos/la-vulcanizacion-del-caucho/. [Accedido: 27-mar-2025].

[2] Amazon Web Services, “¿Qué es MQTT?,” *AWS*, [En línea]. Disponible en: https://aws.amazon.com/es/what-is/mqtt/. [Accedido: 27-mar-2025].


