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

### Diagrama de flujo del proceso
## Proceso de validación
### Objetivo de validación
### Objetivo de la validación

El objetivo de la validación es comprobar la viabilidad del diseño propuesto para el sistema IoT de monitoreo en prensas industriales de vulcanización, utilizando el entorno de simulación Cisco Packet Tracer. Esta validación busca asegurar que los dispositivos pueden comunicarse correctamente dentro de una red inalámbrica local, que los datos pueden transmitirse desde los sensores al microcontrolador y finalmente al sistema de monitoreo, replicando así el flujo real de información en el entorno industrial.

### Topología de red simulada

### Configuración de dispositivos
-Sensor de temperatura:

-Sensor humedad:

-Air coolear y heating element: simulando condiciones de temperatura en la empresa Rubbertech

-humidificador: simulando condiciones de humedad

-Home gateway:

-Servidor
### Pruebas realizadas
### Retos encontrados y soluciones
## Referencias 
[1] Fundación Descubre, “La vulcanización del caucho,” *Clickmica*, [En línea]. Disponible en: https://clickmica.fundaciondescubre.es/conoce/descubrimientos/la-vulcanizacion-del-caucho/. [Accedido: 27-mar-2025].

[2] Amazon Web Services, “¿Qué es MQTT?,” *AWS*, [En línea]. Disponible en: https://aws.amazon.com/es/what-is/mqtt/. [Accedido: 27-mar-2025].


