# Sistema IoT para Monitorear y Controlar Condiciones en Prensas de Fabricación de Caucho
## Andrea Sosa, Samuel Rodríguez, Samuel Acero, Esteban Díaz 

## Descripción del Diseño

El sistema diseñado permite monitorear en tiempo real las variables críticas del proceso de vulcanización (proceso en el que el caucho crudo es calentado en presencia de azufre, haciéndolo más duro y resistente al frío) en Rubbertec S.A.S., una empresa dedicada a la fabricación de pisos de caucho. Este proceso requiere condiciones precisas de **temperatura, presión y humedad**, ya que cualquier desviación puede afectar la calidad del producto final, generar desperdicios de material y aumentar los costos de producción.

### Arquitectura del Sistema

La arquitectura propuesta corresponde a un ecosistema **IoT (Internet de las Cosas)** distribuido, diseñado específicamente para el monitoreo y control en entornos industriales. Está conformado por los siguientes componentes:

- **Sensores Físicos**: Se implementan sensores de **temperatura**, **humedad** y **presión** conectados a las prensas de caucho. Estos sensores se encargan de recopilar datos relevantes del entorno en tiempo real.
  
- **Microcontrolador**: El microcontrolador recibe los datos de los sensores y actúa como nodo central de procesamiento y transmisión. Está programado para enviar la información a través de una red inalámbrica utilizando el protocolo MQTT.

- **Broker MQTT**: Se utiliza un **broker MQTT (Message Queuing Telemetry Transport)** como intermediario que gestiona la comunicación entre el microcontrolador (publicador) y el cliente final (suscriptor), asegurando un intercambio de datos eficiente, liviano y confiable.

- **Cliente HTML**: Los datos recolectados se visualizan a través de una **interfaz web (página HTML)** que permite al personal técnico de la empresa controlar y monitorear el estado de las variables en tiempo real.

![Diseño Ecosistema IoT](https://github.com/user-attachments/assets/9fb52ae6-51ba-4672-87d8-28defe3ba34a)

### Tipo de Red y Protocolos Utilizados

El sistema utiliza una red **inalámbrica local (Wi-Fi)** para establecer la conectividad entre los sensores, el microcontrolador y el broker. El protocolo de comunicación principal es **MQTT**, una solución de mensajería optimizada para redes con bajo ancho de banda y dispositivos con recursos limitados.

### Protocolo MQTT

MQTT es un protocolo que se basa en el modelo de publicación y suscripción. En las comunicaciones de red tradicionales, los clientes y servidores se comunican directamente; sin embargo, con MQTT se utiliza un patrón para desacoplar el emisor del mensaje y el receptor, con un tercer componente llamado agente de mensajes que controla la comunicación [2].

#### Componentes MQTT

- **Cliente**: Cualquier dispositivo, como un servidor o microcontrolador, que puede actuar como editor o receptor de mensajes.
- **Agente**: Un sistema que coordina los mensajes entre los clientes; puede recibir y filtrar los mensajes, identificar los clientes suscritos, etc.
- **Conexión**: La comunicación entre los clientes y el agente se realiza al enviar el mensaje "connect" al agente.

### Aplicación en el Diseño Propuesto

En el diseño propuesto, MQTT se utiliza para transmitir los datos críticos del proceso industrial de vulcanización desde el microcontrolador hacia el entorno de monitoreo y control:

- Los **sensores de temperatura**, **humedad** y **presión** están conectados al microcontrolador, el cual actúa como **cliente MQTT y publicador** de los datos recolectados.
- El microcontrolador envía periódicamente esta información al **broker MQTT**, que está ubicado en una red local o servidor dentro del entorno industrial.
- La **página de monitoreo HTML** (cliente web) está suscrita a los temas correspondientes a cada variable, actuando como **cliente MQTT receptor**, lo que le permite mostrar en tiempo real las condiciones de operación de las prensas.

Este protocolo ofrece ventajas clave como:

- **Baja latencia**.
- **Mínimo consumo de energía**.
- **Escalabilidad** para integrar más sensores o puntos de control en el futuro.
- **Tolerancia a fallos** gracias al control de calidad de servicio (QoS) en la entrega de mensajes.

### Justificación Técnica

Esta solución fue diseñada teniendo en cuenta los problemas identificados durante el análisis en Rubbertec S.A.S., como las **variaciones en presión y temperatura**, así como el **exceso de humedad** en la materia prima. Estos factores dificultaban el proceso de vulcanización, causando fallos en la calidad y tiempos de producción.

Con la implementación de este sistema:

- Se detectan desviaciones **en tiempo real**.
- Se **automatiza la recopilación de datos**.
- Se **reducen los errores humanos** en las revisiones manuales.
- Se **optimiza el tiempo de respuesta** ante fallos.
- Se **mejora la trazabilidad** y análisis de los datos históricos.

### Diagrama de Flujo del Proceso 
![Imagen de WhatsApp 2025-03-28 a las 19 56 27_2871a669](https://github.com/user-attachments/assets/c0f20591-036e-4f50-9aeb-b5971909f768)

Esta imagen presenta la topología general del sistema IoT para monitorear y controlar las condiciones de las prensas de fabricación de caucho. Este sistema se divide en tres áreas clave: Hardware, Software y MQTT. Los sensores de temperatura, humedad y presión se encuentran en la sección de Hardware, y envían datos al microcontrolador que está programado en la capa de Software. Este microcontrolador se encarga de manejar los actuadores y de comunicar los datos al Broker MQTT utilizando el protocolo de comunicación MQTT. Finalmente, los datos se visualizan en una página HTML que actúa como suscriptor para mostrar el estado de las variables de las prensas en tiempo real.

## Proceso de Validación

### Objetivo de la Validación

El objetivo de la validación es comprobar la viabilidad del diseño propuesto para el sistema IoT de monitoreo en prensas industriales de vulcanización, utilizando el entorno de simulación Cisco Packet Tracer. Esta validación busca asegurar que los dispositivos pueden comunicarse correctamente dentro de una red inalámbrica local, que los datos pueden transmitirse desde los sensores al microcontrolador y finalmente al sistema de monitoreo, replicando así el flujo real de información en el entorno industrial.

### Topología de Red Simulada 
![image](https://github.com/user-attachments/assets/f21a5d61-a08c-4d65-a87e-6fdd2065f9e7)


### Configuración de Dispositivos


A continuación, se describen las configuraciones realizadas a los dispositivos involucrados en la simulación del sistema IoT en Cisco Packet Tracer, replicando condiciones operativas reales del proceso de vulcanización en la empresa Rubbertec.



---

#### 🔧 Sensor de Temperatura

![Sensor de Temperatura](https://github.com/user-attachments/assets/74cfcfc3-3a68-4dc0-9866-1cccec793586)

El sensor de temperatura se configuró utilizando un script en Python adaptado al entorno de Cisco Packet Tracer. Este sensor obtiene continuamente el valor del entorno definido como `"Ambient Temperature"`, el cual es normalizado y convertido a una señal analógica para ser enviada al pin A0.

El script incluye una función de mapeo para escalar el rango de -100 a 100 °C en una salida de 0 a 255, simulando una señal analógica proporcional a la temperatura detectada en la prensa de caucho.

---

#### 💧 Sensor de Humedad

![Sensor de Humedad](https://github.com/user-attachments/assets/925a797d-5338-4cb3-88fe-51c59a2942fc)

Este sensor emplea un enfoque similar al anterior, accediendo a la variable ambiental `"Humidity"` definida en el entorno. El valor obtenido se ajusta dentro del rango 0–100 % y se convierte también a una señal analógica proporcional, enviada por el pin A0. Esto permite simular de forma precisa la humedad relativa presente en la materia prima.

---

#### 💧 Sensor de Presión 

La imagen muestra un sensor de presión conectado a un dispositivo etiquetado como "Thing". Este componente es crucial para el monitoreo de la presión en el entorno de las prensas. El sensor de presión se encarga de medir los niveles de presión en tiempo real y enviar esta información al sistema central (como el microcontrolador o el broker MQTT) para su procesamiento y visualización. El término "Thing" en la imagen probablemente se refiere a un dispositivo o componente que interactúa con otros sensores y sistemas dentro de la arquitectura IoT, facilitando la recopilación y transmisión de datos del sensor de presión al microcontrolador o servidor de monitoreo.

![sensro](https://github.com/user-attachments/assets/f5507eb4-0322-4f82-a268-c2c8859e1980)

---

#### 🌬️ Air Cooler y 🔥 Heating Element

![Air Cooler y Heating Element](https://github.com/user-attachments/assets/9af51eb3-6e48-418c-9e9b-777c6c374430)

Ambos actuadores simulan el control de temperatura en el entorno de producción:

- **Air cooler**: Disminuye progresivamente la temperatura (−10 °C/h) y la humedad (−2 %/h) del entorno, cuando se activa mediante una señal digital recibida por el pin 0. La activación se refleja también en un pin digital de salida (pin 5).
  
- **Heating element**: Aumenta la temperatura del entorno a una tasa de +10 °C/h y reduce levemente la humedad. El funcionamiento también depende del estado de la entrada digital en el pin 0. La lógica interna ajusta la contribución del dispositivo al entorno mediante la función `Environment.setContribution`.

Ambos dispositivos son fundamentales para emular variaciones térmicas típicas del proceso de vulcanización.

---

#### 🌫️ Humidificador

![Humidificador](https://github.com/user-attachments/assets/6b637ac1-a1f2-4759-9613-8c62e7713829)

Este componente incrementa la humedad del entorno cuando está activo. La activación puede realizarse tanto de forma local como remota, ya que el script utiliza la librería `IoEClient` que permite comunicación simulada desde interfaces gráficas o entornos de monitoreo externos.

- Su estado (encendido o apagado) se controla mediante entradas digitales y se reporta mediante el método `reportStates`.
- Modifica el entorno con una tasa de aporte del 5 %/h, proporcional al volumen simulado.

---

#### 🧠 Home Gateway (SBC0)

![Home Gateway](https://github.com/user-attachments/assets/2896b284-9c10-4cf4-b8cb-041f1ff034ef)

El microcontrolador SBC0 actúa como nodo central de recolección y procesamiento de datos en el sistema. Su configuración fue realizada en el entorno de Cisco Packet Tracer utilizando múltiples scripts en Python para:

- Leer datos analógicos provenientes de sensores conectados a los pines A0, A1 y A2.
- Serializar la información recolectada.
- Enviarla por protocolo serial al gateway o hacia un broker MQTT (en una implementación real).
- Permitir la toma de decisiones básicas en el borde (edge computing), dependiendo del valor leído.

Dada la limitación del entorno simulado, se configuró como emisor de datos y simulador de lógica embebida del sistema IoT.

---

#### 🖥️ Servidor (Server0)

![Servidor](https://github.com/user-attachments/assets/de5ea4e4-558c-4049-9b68-15f93b2dc3fc)

El servidor representa el nodo final del sistema con los siguientes servicios habilitados:

- **HTTP**: reservado para alojar una futura interfaz de monitoreo web donde se visualizarán las variables en tiempo real.
- **Email**: configurado como canal alternativo de transmisión de datos, en caso de fallo del canal MQTT. Permite que el SBC0 envíe reportes por correo simulado al cliente (PC0), garantizando redundancia en la arquitectura.

Esta configuración complementa la estructura tolerante a fallos, cumpliendo con criterios de confiabilidad industrial.

---

## Pruebas Realizadas y Recolección de Datos

### Descripción General de las Pruebas

Para validar el funcionamiento del sistema propuesto, se realizaron pruebas de **lectura, transmisión y visualización** de datos en el entorno de simulación Cisco Packet Tracer. El objetivo principal fue confirmar que los **sensores de temperatura, humedad y presión** entregan información confiable al microcontrolador, y que este a su vez la puede enviar correctamente al servidor o a la interfaz de monitoreo.

1. **Inicialización de los Sensores**  
   - Se configuraron los **sensores de temperatura, humedad y presión** con sus respectivos scripts.  
   - Cada sensor convierte el valor del entorno (por ejemplo, “Ambient Temperature” o “Humidity”) a una señal analógica proporcional, enviada al pin correspondiente (A0, A1, A2).  

2. **Lectura en el Microcontrolador (SBC0)**  
   - El microcontrolador (SBC0) ejecuta un script que lee los pines analógicos asociados a cada variable (A0 para temperatura, A1 para humedad y A2 para presión).  
   - Periódicamente, el SBC0 serializa los valores leídos y los prepara para su envío. En la simulación, se observa a través de la consola de SBC0 o por el monitor serial.

3. **Transmisión y Visualización de Datos**  
   - En la simulación, la transmisión se refleja en los **logs de consola** y en el **servidor (Server0)**, que está configurado con servicios HTTP y de correo electrónico.  
   - Si la conexión MQTT estuviera habilitada (o se configurara en Packet Tracer con un broker), los datos se publicarían en el tópico correspondiente. Sin embargo, para fines de la validación básica, basta con observar la llegada de la información al servidor o la salida en consola.

### Evidencia de Recolección de Datos 
En la siguiente captura de pantalla (o "screenshot") se muestra cómo el **microcontrolador SBC0** registra los valores de **presión, humedad y temperatura** en tiempo real. Asimismo, se puede apreciar cómo estos valores se van actualizando conforme cambian las condiciones ambientales simuladas (por ejemplo, al encender el humidificador, activar el heating element o el air cooler).

![image](https://github.com/user-attachments/assets/3eb6c9a1-4073-4490-9583-e817a27333b8)

**Figura**: Lectura y recolección de datos de los sensores de presión, humedad y temperatura en la consola de SBC0.
### conexion exitosa a traves de MQTT

![mqtt1](https://github.com/user-attachments/assets/58132ea4-abd6-46ed-a877-3889fe19e450)

En esta imagen se muestra la configuración del Broker MQTT en el dispositivo PC0. Aquí, el servicio MQTT está activado y se han agregado usuarios autorizados con nombre de usuario y contraseña. Este paso es esencial para asegurar que solo los dispositivos o usuarios autorizados puedan interactuar con el sistema MQTT y recibir los mensajes que se publican desde los sensores a través del microcontrolador.

![mqtt2](https://github.com/user-attachments/assets/1787a025-2fda-4372-bb2a-b71ad8261c86)

La imagen muestra la interfaz de un Cliente MQTT en el microcontrolador (SB0). Aquí se puede observar cómo se publica un mensaje con datos de temperatura, humedad y presión. El mensaje se envía con el formato adecuado y se publica en el Broker MQTT, que luego distribuye estos datos a los dispositivos suscritos (como la página HTML). Esta parte del proceso es clave para la transmisión de datos en tiempo real entre los sensores y el sistema de monitoreo.

![mqtt3](https://github.com/user-attachments/assets/819887bc-55a1-4ca3-9211-1222e99c1af5)

La imagen muestra el entorno de programación en el microcontrolador SBC0, donde se observa el código Python que permite la recolección de datos de los sensores de temperatura, humedad y presión. El código también incluye la lógica para evaluar las condiciones de alarma, como temperaturas o niveles de humedad elevados. Si los valores detectados superan los umbrales establecidos, el sistema envía un mensaje de alerta a través del correo electrónico, notificando a los usuarios sobre la condición anómala.

### Alternativa, envio de datos por correo
![correo](https://github.com/user-attachments/assets/144ab12f-ed65-489e-8069-d2ace07445fc)

La última imagen muestra cómo el microcontrolador envía correos electrónicos con los datos recolectados por los sensores, como la temperatura, la humedad y la presión, cuando se detectan condiciones anómalas. El código del microcontrolador utiliza el protocolo SMTP para enviar estos correos. En el ejemplo mostrado, los datos son enviados a la dirección de correo pc@cisco.com, donde se observa un mensaje que contiene la información de la temperatura, humedad y presión en el momento de la alerta, así como un texto indicando si alguna de las condiciones de los sensores ha superado los umbrales establecidos. Esto permite una respuesta rápida ante cualquier desviación de los parámetros normales en las prensas de fabricación.

## Retos presentados
Durante el desarrollo del proyecto, surgieron varios desafíos que afectaron tanto la configuración del hardware como el software:

1. **Configuración del SBC y función en la LCD**  
   La configuración del SBC (Single-Board Computer) presentó complicaciones, ya que había una función específica que debía ser mostrada en la pantalla LCD, lo que requería ajustes adicionales para garantizar la correcta visualización.

2. **Sensores descalibrados**  
   Los sensores utilizados en el proyecto estaban descalibrados, lo que dificultó obtener mediciones precisas de los datos de temperatura, humedad y presión. Este inconveniente se resolvió mediante ajustes en el código y una simulación de datos en lugar de utilizar lecturas físicas reales para la presión.

3. **Problemas con la configuración de correos electrónicos**  
   Hubo dificultades al configurar el envío de correos electrónicos debido a un fallo al solucionar el DNS. Como solución, se prefirió hacer la conexión mediante la IP directa del servidor para evitar problemas adicionales con la resolución de nombres.

4. **Problemas al realizar la conexión MQTT**  
   Durante el intento de implementación de MQTT, se presentó un conflicto al instalar tanto el broker como el servidor MQTT en los mismos dispositivos. Esto generó inconvenientes en la comunicación, ya que ambos dispositivos intentaban asumir el mismo rol, lo que resultó en una conexión inestable.

5. **Limitaciones de pines en el SBC**  
   Inicialmente, se intentó utilizar un IoT Thing para simular un sensor de presión, conectándolo a un pin digital del SBC. Sin embargo, los pines analógicos ya estaban ocupados, lo que impidió realizar lecturas analógicas de manera directa. Como alternativa, se generaron datos aleatorios en el código para simular las lecturas de presión, permitiendo la implementación de alertas y la integración con otros datos, aunque sin realizar mediciones físicas.

6. **Problemas con la visualización en tiempo real mediante Cisco Packet Tracer**  
   El servidor web integrado en Cisco Packet Tracer no contaba con soporte nativo para procesar mensajes MQTT de manera dinámica, lo que impidió mostrar las alertas y lecturas en tiempo real. A pesar de intentar diversas soluciones, como la reescritura periódica de archivos HTML, no se logró implementar una solución eficaz. Finalmente, se optó por visualizar los datos en el broker y utilizar alertas en tiempo real a través de un sistema de correos electrónicos.
## Referencias 
[1] Fundación Descubre, “La vulcanización del caucho,” *Clickmica*, [En línea]. Disponible en: https://clickmica.fundaciondescubre.es/conoce/descubrimientos/la-vulcanizacion-del-caucho/. [Accedido: 27-mar-2025].

[2] Amazon Web Services, “¿Qué es MQTT?,” *AWS*, [En línea]. Disponible en: https://aws.amazon.com/es/what-is/mqtt/. [Accedido: 27-mar-2025].
## Anexos
### Código de Arduino para la Simulación

El siguiente código de Arduino simula la lectura de los valores de temperatura, humedad y presión, y los envía por correo electrónico:

```
from email import *
from time import *
from gpio import *
import random

def onEmailReceive(sender, subject, body):
    print("Received from: " + sender)
    print("Subject: " + subject)
    print("Body: " + body)

def onEmailSend(status):
    print("Send status: " + str(status))

def main():
    EmailClient.setup(
        "mcu@cisco.com",
        "192.168.25.108",
        "mcu",
        "password"
    )

    EmailClient.onReceive(onEmailReceive)
    EmailClient.onSend(onEmailSend)
    
    while True:
        temp = digitalRead(0) 
        humedad = analogRead(1)
        # Definir umbrales
        temp_threshold = 120.0
        hum_threshold  = 10.0
        pres_threshold = 50.0
        
        tempc = temp- 509
        hum_per= humedad/10
        # Generar valor aleatorio para presion usando random
        pres_raw = random.randint(0, 1023)
        pres_val = (pres_raw / 1023.0) * 100
        
        data = "Temp: " + str(tempc) + " C, Humedad: " + str(hum_per) + "%, Presion: " + str(round(pres_val, 2)) + " PSI"
        
        alert_text = ""
        if tempc > temp_threshold:
            alert_text = alert_text + "Temperatura alta; "
        if hum_per > hum_threshold:
            alert_text = alert_text + "Humedad alta; "
        if pres_val > pres_threshold:
            alert_text = alert_text + "Presion alta; "
        if alert_text != "":
            data = data + " ALERTA: " + alert_text
            
        
        EmailClient.send("pc@cisco.com", "Data", data)

        # check email once a while
        EmailClient.receive()
        sleep(5)

if __name__ == "__main__":
    main()

```
### Código del Servidor

```python
from cli import *
from time import sleep
import mqttclient
import json

# Callback que se invoca al recibir cualquier mensaje MQTT
def on_message_received(status, msg, packet):
    if status == "Success":
        try:
            data = json.loads(packet["payload"])
        except:
            data = "No era un JSON valido"

        html_str = "<html><head><title>Datos Sensores</title></head><body>"
        html_str += "<h1>Lectura de Sensores</h1>"

        if isinstance(data, dict):
            temp = data.get('temperature', 'N/A')
            hum  = data.get('humidity', 'N/A')

            html_str += "<p>Temperatura: " + str(temp) + " C</p>"
            html_str += "<p>Humedad: " + str(hum) + " %</p>"
        else:
            html_str += "<p>" + data + "</p>"

        html_str += "<hr/>Ultimo update desde MQTT"
        html_str += "</body></html>"

        with open("datossensores.html", "w") as f:
            f.write(html_str)

        print "Archivo datossensores.html actualizado."

def main():
    # Inicializamos MQTT
    mqttclient.init()

    # Registramos el callback para mensajes entrantes
    mqttclient.onMessageReceived(on_message_received)

    # Ahora sí, nos conectamos y suscribimos
    mqttclient.connect("192.168.25.109", "adminS", "adminS")
    mqttclient.subscribe("sensors/data")

    print "Script MQTT to HTML iniciado."
    print "Se conecto al broker y suscribio al topico 'sensors/data'."
    print "Cuando llegue un mensaje, se creara/actualizara 'datossensores.html'."

    # Bucle infinito
    while True:
        sleep(1)

if _name_ == "_main_":
    main()

### computador
```computador
from cli import *
from gui import *
import json
from physical import *
import re
from simulation import *
from tcp import *
from time import *

server = None
server_enabled = False
authorized_users = {}
clients = {}
subscriptions = {}
unconverted_subscriptions = {}
events = []
pdu_color = 0x79237c
on_gui_update_callback = None

setDeviceProperty(getName(), "MQTT_BROKER_ENABLED", str(server_enabled))
setDeviceProperty(getName(), "MQTT_BROKER_AUTHORIZED_USERS", str(authorized_users))
setDeviceProperty(getName(), "MQTT_BROKER_CLIENTS", str(clients))
setDeviceProperty(getName(), "MQTT_BROKER_SUBSCRIPTIONS", str(unconverted_subscriptions))

def init():
	global server
	
	if server is None:
		server = TCPServer()
		server.onNewClient(on_new_client)
		enable_service()
	
	add_custom_mqtt_pdus()

def add_custom_mqtt_pdus():
	if not Simulation.hasCustomPDU("MQTT", "MQTT CONNECT"):
		Simulation.addCustomPDU("MQTT", "MQTT CONNECT", {
			"title": "MQTT CONNECT",
			"units": "Bits",
			"unit_marks": [4],
			"width": 8,
			"fields": [
				{
					"value": "RESERVED:0",
					"size": 4
				},
				{
					"value": "CONTROL PACKET TYPE:1",
					"size": 4
				},
				{
					"value": "REMAINING LENGTH (VARIABLE LENGTH)",
					"size": 8
				}
			]
		})
	
	if not Simulation.hasCustomPDU("MQTT", "MQTT CONNACK"):
		Simulation.addCustomPDU("MQTT", "MQTT CONNACK", {
			"title": "MQTT CONNACK",
			"units": "Bits",
			"unit_marks": [4],
			"width": 8,
			"fields": [
				{
					"value": "RESERVED:0",
					"size": 4
				},
				{
					"value": "CONTROL PACKET TYPE:2",
					"size": 4
				},
				{
					"value": "REMAINING LENGTH:2",
					"size": 8
				}
			]
		})
	
	if not Simulation.hasCustomPDU("MQTT", "MQTT PUBLISH"):
		Simulation.addCustomPDU("MQTT", "MQTT PUBLISH", {
			"title": "MQTT PUBLISH",
			"units": "Bits",
			"unit_marks": [1, 3, 4],
			"width": 8,
			"fields": [
				{
					"value": "RETAIN:0",
					"size": 1
				},
				{
					"value": "QOS:{qos}",
					"size": 2
				},
				{
					"value": "DUP:0",
					"size": 1
				},
				{
					"value": "CONTROL PACKET TYPE:3",
					"size": 4
				},
				{
					"value": "REMAINING LENGTH (VARIABLE LENGTH)",
					"size": 8
				}
			]
		})
	
	if not Simulation.hasCustomPDU("MQTT", "MQTT PUBACK"):
		Simulation.addCustomPDU("MQTT", "MQTT PUBACK", {
			"title": "MQTT PUBACK",
			"units": "Bits",
			"unit_marks": [4],
			"width": 8,
			"fields": [
				{
					"value": "RESERVED:0",
					"size": 4
				},
				{
					"value": "CONTROL PACKET TYPE:4",
					"size": 4
				},
				{
					"value": "REMAINING LENGTH:2",
					"size": 8
				}
			]
		})
	
	if not Simulation.hasCustomPDU("MQTT", "MQTT PUBREC"):
		Simulation.addCustomPDU("MQTT", "MQTT PUBREC", {
			"title": "MQTT PUBREC",
			"units": "Bits",
			"unit_marks": [4],
			"width": 8,
			"fields": [
				{
					"value": "RESERVED:0",
					"size": 4
				},
				{
					"value": "CONTROL PACKET TYPE:5",
					"size": 4
				},
				{
					"value": "REMAINING LENGTH:2",
					"size": 8
				}
			]
		})
	
	if not Simulation.hasCustomPDU("MQTT", "MQTT PUBREL"):
		Simulation.addCustomPDU("MQTT", "MQTT PUBREL", {
			"title": "MQTT PUBREL",
			"units": "Bits",
			"unit_marks": [4],
			"width": 8,
			"fields": [
				{
					"value": "RESERVED:2",
					"size": 4
				},
				{
					"value": "CONTROL PACKET TYPE:6",
					"size": 4
				},
				{
					"value": "REMAINING LENGTH:2",
					"size": 8
				}
			]
		})
	
	if not Simulation.hasCustomPDU("MQTT", "MQTT PUBCOMP"):
		Simulation.addCustomPDU("MQTT", "MQTT PUBCOMP", {
			"title": "MQTT PUBCOMP",
			"units": "Bits",
			"unit_marks": [4],
			"width": 8,
			"fields": [
				{
					"value": "RESERVED:0",
					"size": 4
				},
				{
					"value": "CONTROL PACKET TYPE:7",
					"size": 4
				},
				{
					"value": "REMAINING LENGTH:2",
					"size": 8
				}
			]
		})
	
	if not Simulation.hasCustomPDU("MQTT", "MQTT SUBSCRIBE"):
		Simulation.addCustomPDU("MQTT", "MQTT SUBSCRIBE", {
			"title": "MQTT SUBSCRIBE",
			"units": "Bits",
			"unit_marks": [4],
			"width": 8,
			"fields": [
				{
					"value": "RESERVED:2",
					"size": 4
				},
				{
					"value": "CONTROL PACKET TYPE:8",
					"size": 4
				},
				{
					"value": "REMAINING LENGTH (VARIABLE LENGTH)",
					"size": 8
				}
			]
		})
	
	if not Simulation.hasCustomPDU("MQTT", "MQTT SUBACK"):
		Simulation.addCustomPDU("MQTT", "MQTT SUBACK", {
			"title": "MQTT SUBACK",
			"units": "Bits",
			"unit_marks": [4],
			"width": 8,
			"fields": [
				{
					"value": "RESERVED:0",
					"size": 4
				},
				{
					"value": "CONTROL PACKET TYPE:9",
					"size": 4
				},
				{
					"value": "REMAINING LENGTH (VARIABLE LENGTH)",
					"size": 8
				}
			]
		})
	
	if not Simulation.hasCustomPDU("MQTT", "MQTT UNSUBSCRIBE"):
		Simulation.addCustomPDU("MQTT", "MQTT UNSUBSCRIBE", {
			"title": "MQTT UNSUBSCRIBE",
			"units": "Bits",
			"unit_marks": [4],
			"width": 8,
			"fields": [
				{
					"value": "RESERVED:2",
					"size": 4
				},
				{
					"value": "CONTROL PACKET TYPE:10",
					"size": 4
				},
				{
					"value": "REMAINING LENGTH (VARIABLE LENGTH)",
					"size": 8
				}
			]
		})
	
	if not Simulation.hasCustomPDU("MQTT", "MQTT UNSUBACK"):
		Simulation.addCustomPDU("MQTT", "MQTT UNSUBACK", {
			"title": "MQTT UNSUBACK",
			"units": "Bits",
			"unit_marks": [4],
			"width": 8,
			"fields": [
				{
					"value": "RESERVED:0",
					"size": 4
				},
				{
					"value": "CONTROL PACKET TYPE:11",
					"size": 4
				},
				{
					"value": "REMAINING LENGTH:2",
					"size": 8
				}
			]
		})
	
	if not Simulation.hasCustomPDU("MQTT", "MQTT PINGREQ"):
		Simulation.addCustomPDU("MQTT", "MQTT PINGREQ", {
			"title": "MQTT PINGREQ",
			"units": "Bits",
			"unit_marks": [4],
			"width": 8,
			"fields": [
				{
					"value": "RESERVED:0",
					"size": 4
				},
				{
					"value": "CONTROL PACKET TYPE:12",
					"size": 4
				},
				{
					"value": "REMAINING LENGTH:0",
					"size": 8
				}
			]
		})
	
	if not Simulation.hasCustomPDU("MQTT", "MQTT PINGRESP"):
		Simulation.addCustomPDU("MQTT", "MQTT PINGRESP", {
			"title": "MQTT PINGRESP",
			"units": "Bits",
			"unit_marks": [4],
			"width": 8,
			"fields": [
				{
					"value": "RESERVED:0",
					"size": 4
				},
				{
					"value": "CONTROL PACKET TYPE:13",
					"size": 4
				},
				{
					"value": "REMAINING LENGTH:0",
					"size": 8
				}
			]
		})
	
	if not Simulation.hasCustomPDU("MQTT", "MQTT DISCONNECT"):
		Simulation.addCustomPDU("MQTT", "MQTT DISCONNECT", {
			"title": "MQTT DISCONNECT",
			"units": "Bits",
			"unit_marks": [4],
			"width": 8,
			"fields": [
				{
					"value": "RESERVED:0",
					"size": 4
				},
				{
					"value": "CONTROL PACKET TYPE:14",
					"size": 4
				},
				{
					"value": "REMAINING LENGTH:0",
					"size": 8
				}
			]
		})

def enable_service():
	global server_enabled
	
	server.listen(1883)
	
	server_enabled = True
	setDeviceProperty(getName(), "MQTT_BROKER_ENABLED", str(server_enabled))
	return True

def disable_service():
	global authorized_users, clients, subscriptions, server_enabled, server
	
	server.stop()
	server = TCPServer()
	server.onNewClient(on_new_client)	
	
	authorized_users = {}
	setDeviceProperty(getName(), "MQTT_BROKER_AUTHORIZED_USERS", str(authorized_users))
	clients = {}
	setDeviceProperty(getName(), "MQTT_BROKER_CLIENTS", str(clients))
	subscriptions = {}
	unconverted_subscriptions = {}
	setDeviceProperty(getName(), "MQTT_BROKER_SUBSCRIPTIONS", str(unconverted_subscriptions))
	server_enabled = False
	setDeviceProperty(getName(), "MQTT_BROKER_ENABLED", str(server_enabled))
	
	update_authorized_users_table()
	update_clients_table()
	update_subscriptions_table()
	
	return True

def add_user(username, password):
	global authorized_users
	
	if username == "":
		return False
	elif username == "" and password != "":
		return False
	elif username not in authorized_users:
		authorized_users[username] = password
		setDeviceProperty(getName(), "MQTT_BROKER_AUTHORIZED_USERS", str(authorized_users))
		return True
	else:
		return False

def remove_user(username):
	global authorized_users
	
	if username == "":
		return False
	elif username in authorized_users:
		authorized_users.pop(username, None)
		setDeviceProperty(getName(), "MQTT_BROKER_AUTHORIZED_USERS", str(authorized_users))
		return True
	else:
		return False

def on_new_client(client):
	import simulation
	
	global clients
	
	client_id = hex(int(time() * 10000000))[2:]
	clients[client_id] = client
	setDeviceProperty(getName(), "MQTT_BROKER_CLIENTS", str(clients))
	client.onConnectionChange(on_connection_change)
	client.onReceiveWithPDUInfo(process_mqtt_packet)
	
	for topic in subscriptions:
		if client_id in subscriptions[topic]:
			subscriptions[topic].remove(client_id)
	
	for topic in unconverted_subscriptions:
		if client_id in unconverted_subscriptions[topic]:
			unconverted_subscriptions[topic].remove(client_id)
			setDeviceProperty(getName(), "MQTT_BROKER_SUBSCRIPTIONS", str(unconverted_subscriptions))
	
	update_clients_table()
	update_subscriptions_table()
	
	out_packet = {}
	out_packet["cmd"] = "ID"
	out_packet["ID"] = client_id
	pdu_info = PDUInfo(pdu_color)
	pdu_info.addOutMessage("The MQTT broker sends the MQTT client its unique ID. (Cisco Packet Tracer priorietary)")
	pdu_info.setOutFormat("MQTT", "MQTT CONNECT", {})
	client.sendWithPDUInfo(json.dumps(out_packet), pdu_info)
	print_event(out_packet)

def update_authorized_users_table():
	if on_gui_update_callback is not None:
		on_gui_update_callback("update_authorized_users_table", json.dumps(authorized_users))

def update_clients_table():
	if on_gui_update_callback is not None:
		on_gui_update_callback("update_clients_table", json.dumps([client for client in clients]))

def update_subscriptions_table():
	if on_gui_update_callback is not None:
		on_gui_update_callback("update_subscriptions_table", json.dumps(subscriptions))

def state():
	state = {}
	state["server_enabled"] = server_enabled
	state["authorized_users"] = authorized_users
	state["clients"] = clients
	state["subscriptions"] = subscriptions
	state["events"] = events
	return state

def print_event(packet):
	global events

	events.append(packet)

	if on_gui_update_callback is not None:
		on_gui_update_callback("print_event", json.dumps(packet))

def on_connection_change(type):
	global clients, subscriptions
	
	if type == 1 or type == 3 or type == 4:
		for client in clients:
			if not clients[client].connected():
				for topic in subscriptions:
					if client in subscriptions[topic]:
						subscriptions[topic].remove(client)
				
				for topic in unconverted_subscriptions:
					if client in unconverted_subscriptions[topic]:
						unconverted_subscriptions[topic].remove(client[:client.rindex("(") - 1])
						setDeviceProperty(getName(), "MQTT_BROKER_SUBSCRIPTIONS", str(unconverted_subscriptions))
				
				clients.pop(client, None)
				temp_clients = dict(clients)
				
				for temp_client in temp_clients:
					if temp_client.find("(") >= 0:
						new_client = temp_client[:temp_client.rindex("(") - 1]
						temp_clients[new_client] = temp_clients.pop(temp_client)
				
				setDeviceProperty(getName(), "MQTT_BROKER_CLIENTS", str(temp_clients))
				update_clients_table()
				update_subscriptions_table()

def process_mqtt_packet(in_packet, pdu_info):
	global clients, subscriptions
	
	in_packet = json.loads(in_packet)
	print_event(in_packet)
	
	if in_packet["cmd"] == "CONNECT":
		clients[in_packet["client"]] = clients.pop(in_packet["clientId"])
		temp_clients = dict(clients)

		for client in temp_clients:
			if client.find("(") >= 0:
				new_client = client[:client.rindex("(") - 1]
				temp_clients[new_client] = temp_clients.pop(client)
		
		update_clients_table()
		setDeviceProperty(getName(), "MQTT_BROKER_CLIENTS", str(temp_clients))
		out_packet = {}
		out_packet["cmd"] = "CONNACK"
		out_packet["client"] = in_packet["client"]
		out_packet["returnCode"] = 0
		out_packet["sessionPresent"] = 0
		pdu_info.addInMessage("The MQTT broker receives a CONNECT message from the MQTT client.")
		pdu_info.addOutMessage("The MQTT broker sends a CONNACK message to the MQTT client.")
		pdu_info.setOutFormat("MQTT", "MQTT CONNACK", {})

		if not server_enabled:
			out_packet["returnCode"] = 3
			clients[in_packet["client"]].sendWithPDUInfo(json.dumps(out_packet), pdu_info)
		elif authorized_users == {} and in_packet["username"] == "" and in_packet["password"] == "":
			clients[in_packet["client"]].sendWithPDUInfo(json.dumps(out_packet), pdu_info)
		elif in_packet["username"] in authorized_users and in_packet["password"] == authorized_users[in_packet["username"]]:
			clients[in_packet["client"]].sendWithPDUInfo(json.dumps(out_packet), pdu_info)
		else:
			out_packet["returnCode"] = 5
			clients[in_packet["client"]].sendWithPDUInfo(json.dumps(out_packet), pdu_info)
		
		print_event(out_packet)
	elif in_packet["cmd"] == "SUBSCRIBE":
		converted_topic = "^" + in_packet["topic"].replace("+", "[^/]+").replace("#", ".+") + "$"
		
		if converted_topic not in subscriptions:
			subscriptions[converted_topic] = []
			unconverted_subscriptions[in_packet["topic"]] = []
			setDeviceProperty(getName(), "MQTT_BROKER_SUBSCRIPTIONS", str(unconverted_subscriptions))
		
		out_packet = {}
		out_packet["cmd"] = "SUBACK"
		out_packet["client"] = in_packet["client"]
		out_packet["packetId"] = in_packet["packetId"]
		out_packet["topic"] = in_packet["topic"]
		out_packet["qos"] = in_packet["qos"]
		out_packet["returnCode"] = in_packet["qos"]
		pdu_info.addInMessage("The MQTT broker receives a SUBSCRIBE message from the MQTT client.")
		pdu_info.addOutMessage("The MQTT broker sends a SUBACK message to the MQTT client.")
		pdu_info.setOutFormat("MQTT", "MQTT SUBACK", {})
		
		if in_packet["client"] not in subscriptions[converted_topic]:
			subscriptions[converted_topic].append(in_packet["client"])
			unconverted_subscriptions[in_packet["topic"]].append(in_packet["client"][:in_packet["client"].rindex("(") - 1])
			setDeviceProperty(getName(), "MQTT_BROKER_SUBSCRIPTIONS", str(unconverted_subscriptions))
			clients[in_packet["client"]].sendWithPDUInfo(json.dumps(out_packet), pdu_info)
		else:
			out_packet["returnCode"] = 128
			clients[in_packet["client"]].sendWithPDUInfo(json.dumps(out_packet), pdu_info)
		
		print_event(out_packet)
		update_subscriptions_table()
	elif in_packet["cmd"] == "UNSUBSCRIBE":
		converted_topic = "^" + in_packet["topic"].replace("+", "[^/]+").replace("#", ".+") + "$"
		
		if converted_topic in subscriptions:
			if in_packet["client"] in subscriptions[converted_topic]:
				subscriptions[converted_topic].remove(in_packet["client"])
				unconverted_subscriptions[in_packet["topic"]].remove(in_packet["client"][:in_packet["client"].rindex("(") - 1])
				setDeviceProperty(getName(), "MQTT_BROKER_SUBSCRIPTIONS", str(unconverted_subscriptions))
		
		out_packet = {}
		out_packet["cmd"] = "UNSUBACK"
		out_packet["client"] = in_packet["client"]
		out_packet["packetId"] = in_packet["packetId"]
		out_packet["topic"] = in_packet["topic"]
		out_packet["qos"] = in_packet["qos"]
		pdu_info.addInMessage("The MQTT broker receives an UNSUBSCRIBE message from the MQTT client.")
		pdu_info.addOutMessage("The MQTT broker sends an UNSUBACK message to the MQTT client.")
		pdu_info.setOutFormat("MQTT", "MQTT UNSUBACK", {})
		clients[in_packet["client"]].sendWithPDUInfo(json.dumps(out_packet), pdu_info)
		print_event(out_packet)
		update_subscriptions_table()
	elif in_packet["cmd"] == "PUBLISH":
		out_packet = {}
		out_packet["cmd"] = "PUBLISH"
		out_packet["client"] = in_packet["client"]

		if "packetId" in in_packet:
			out_packet["packetId"] = in_packet["packetId"]
		
		out_packet["qos"] = in_packet["qos"]
		out_packet["dup"] = in_packet["dup"]
		out_packet["topic"] = in_packet["topic"]
		out_packet["payload"] = in_packet["payload"]
		out_packet["retain"] = in_packet["retain"]
		pdu_info.addInMessage("The MQTT broker receives a PUBLISH message from the MQTT client.")

		if in_packet["qos"] != 2:
			publish_pdu_info = PDUInfo(pdu_color)
			publish_pdu_info.addOutMessage("The MQTT broker sends a PUBLISH message to the MQTT client.")
			publish_pdu_info.setOutFormat("MQTT", "MQTT PUBLISH", {"qos": in_packet["qos"]})

			for subscription in subscriptions:
				if re.search(subscription, in_packet["topic"]):
					for subscriber in subscriptions[subscription]:						
						clients[subscriber].sendWithPDUInfo(json.dumps(out_packet), publish_pdu_info)
						print_event(out_packet)
			
			if in_packet["qos"] == 1:
				out_packet["cmd"] = "PUBACK"
				pdu_info.addOutMessage("The MQTT broker sends a PUBACK message to the MQTT client.")
				pdu_info.setOutFormat("MQTT", "MQTT PUBACK", {})
				clients[in_packet["client"]].sendWithPDUInfo(json.dumps(out_packet), pdu_info)
				print_event(out_packet)
		else:
			out_packet["cmd"] = "PUBREC"
			pdu_info.addOutMessage("MQTT broker sends a PUBREC to the MQTT client.")
			pdu_info.setOutFormat("MQTT", "MQTT PUBREC", {})
			clients[in_packet["client"]].sendWithPDUInfo(json.dumps(out_packet), pdu_info)
			print_event(out_packet)
	elif in_packet["cmd"] == "PUBREL":
		out_packet = {}
		out_packet["cmd"] = "PUBLISH"
		out_packet["client"] = in_packet["client"]
		out_packet["packetId"] = in_packet["packetId"]
		out_packet["qos"] = in_packet["qos"]
		out_packet["dup"] = in_packet["dup"]
		out_packet["topic"] = in_packet["topic"]
		out_packet["payload"] = in_packet["payload"]
		out_packet["retain"] = in_packet["retain"]
		pdu_info.addInMessage("The MQTT broker receives a PUBREL message from the MQTT client.")
		publish_pdu_info = PDUInfo(pdu_color)
		publish_pdu_info.addOutMessage("The MQTT broker sends a PUBLISH message to the MQTT client.")
		publish_pdu_info.setOutFormat("MQTT", "MQTT PUBLISH", {"qos": in_packet["qos"]})
		
		for subscription in subscriptions:
			if re.search(subscription, in_packet["topic"]):
				for subscriber in subscriptions[subscription]:					
					clients[subscriber].sendWithPDUInfo(json.dumps(out_packet), publish_pdu_info)
					print_event(out_packet)
		
		out_packet["cmd"] = "PUBCOMP"
		pdu_info.addOutMessage("The MQTT broker sends a PUBCOMP message to the MQTT client.")
		pdu_info.setOutFormat("MQTT", "MQTT PUBCOMP", {})
		clients[in_packet["client"]].sendWithPDUInfo(json.dumps(out_packet), pdu_info)
		print_event(out_packet)
	elif in_packet["cmd"] == "PINGREQ":
		out_packet = {}
		out_packet["cmd"] = "PINGRESP"
		out_packet["client"] = in_packet["client"]
		pdu_info.addInMessage("The MQTT broker receives a PINGREQ message from the MQTT client.")
		pdu_info.addOutMessage("The MQTT broker sends a PINGRESP message to the MQTT client.")
		pdu_info.setOutFormat("MQTT", "MQTT PINGRESP", {})
		clients[in_packet["client"]].sendWithPDUInfo(json.dumps(out_packet), pdu_info)
		print_event(out_packet)
	elif in_packet["cmd"] == "DISCONNECT":
		for topic in subscriptions:
			if in_packet["client"] in subscriptions[topic]:
				subscriptions[topic].remove(in_packet["client"])
		
		for topic in unconverted_subscriptions:
			if in_packet["client"] in unconverted_subscriptions[topic]:
				unconverted_subscriptions[topic].remove(in_packet["client"][:in_packet["client"].rindex("(") - 1])
				setDeviceProperty(getName(), "MQTT_BROKER_SUBSCRIPTIONS", str(unconverted_subscriptions))
		
		pdu_info.addInMessage("The MQTT broker receives a DISCONNECT message from the MQTT client.")
		pdu_info.setAccepted()
		clients.pop(in_packet["client"], None)
		temp_clients = dict(clients)

		for client in temp_clients:
			if client.find("(") >= 0:
				new_client = client[:client.rindex("(") - 1]
				temp_clients[new_client] = temp_clients.pop(client)
		
		setDeviceProperty(getName(), "MQTT_BROKER_CLIENTS", str(temp_clients))
		update_clients_table()
		update_subscriptions_table()

def onGUIUpdate(callback):
	global on_gui_update_callback
	
	on_gui_update_callback = callback





<!DOCTYPE html>
<html>
<head>
    <title>MQTT Broker</title>
	<link rel="stylesheet" href="bootstrap.min.css" />
	<link rel="stylesheet" href="bootstrap-toggle.min.css" />
	<link rel="stylesheet" href="style.css" />
	<script src="jquery.min.js"></script>
	<script src="bootstrap.min.js"></script>
	<script src="bootstrap-toggle.min.js"></script>
</head>
<body>
	<div class="container-fluid" style="background-color:#2b3342">
        <br>
		<div class="card text-white mb-3" style="background-color:#2b3342"><h2>MQTT Broker</h2></div>

        <div class="card bg-secondary text-white mb-3" id="servicePanel">
			<div class="card-header">Service</div>
			<div class="card-body">
				<div class="form-group">
					<input type="checkbox" id="serviceToggle" data-toggle="toggle" data-onstyle="success" data-offstyle="danger" checked>
				</div>
			</div>
		</div>
        <div class="card bg-secondary text-white mb-3" id="authorizedUsersPanel">
			<div class="card-header">Authorized Users</div>
			<div class="card-body">
				<div class="form-group">
					<input type="text" class="form-control" id="inputUsername" placeholder="Username">
				</div>
				<div class="form-group">
					<input type="text" class="form-control" id="inputPassword" placeholder="Password">
				</div>
				<div class="form-group">
					<button type="button" class="btn btn-primary mt-3" id="btnAddUser">Add</button>
					<p id="msgAddUser"></p>
				</div>
			</div>
			<div class="card-body" id="authorizedUsersPanelBody">
				<table class="table table-striped table-hover text-white">
					<thead>
						<tr>
							<th>Username</th>
							<th>Password</th>
						</tr>
					</thead>
					<tbody id="authorizedUsersTable"></tbody>
				</table>
				<div class="form-group">
					<button type="button" class="btn btn-primary mt-3" id="btnRemoveUser">Remove</button>
					<p id="msgRemoveUser"></p>
				</div>
			</div>
        </div>
		<div class="card bg-secondary text-white mb-3" id="clientsPanel">
			<div class="card-header">Clients</div>
			<div class="card-body">
				<table class="table table-striped table-hover text-white">
					<thead>
						<tr>
							<th>Name (ID)</th>
						</tr>
					</thead>
					<tbody id="clientsTable"></tbody>
				</table>
			</div>
		</div>
		<div class="card bg-secondary text-white mb-3" id="subscriptionsPanel">
			<div class="card-header">Subscriptions</div>
			<div class="card-body">
				<table class="table table-striped table-hover text-white">
					<thead>
						<tr>
							<th>Topic</th>
							<th>Clients</th>
						</tr>
					</thead>
					<tbody id="subscriptionsTable"></tbody>
				</table>
			</div>
		</div>
		<div class="card bg-secondary text-white" id="eventLogPanel">
			<div class="card-header bg-secondary text-white">Event Log</div>
			<div class="card-body" id="eventLogPanelBody"></div>
        </div>
        <br>
	</div>
	<div id="debug"></div>
    <script src="script.js"></script>
</body>
</html>

guiEvent("state", JSON.stringify({}));

$(document).ready(function() {
	$("#serviceToggle").change(function() {
		update_gui($(this).prop("checked"));
	});
	
	$("#btnAddUser").on("click", function() {
		var username = $("#inputUsername").val();
		var password = $("#inputPassword").val();
		
		if (username === "") {
			$("#msgAddUser").removeClass("text-success").addClass("text-warning");
			$("#msgAddUser").text("Error: username cannot be empty.");
		} else if (username === "" && password !== "") {
			$("#msgAddUser").removeClass("text-success").addClass("text-warning");
			$("#msgAddUser").text("Error: username cannot be empty and password is non-empty.");
		} else {
			guiEvent("add_user", JSON.stringify({"username": username, "password": password}));
		}
	});
});

function update_gui(server_enabled) {
	if (server_enabled) {
		guiEvent("enable_service", JSON.stringify({}));
		$("#authorizedUsersPanel").removeClass("collapse");
		$("#clientsPanel").removeClass("collapse");
		$("#subscriptionsPanel").removeClass("collapse");
	} else {
		guiEvent("disable_service", JSON.stringify({}));
		$("#authorizedUsersPanel").addClass("collapse");
		$("#inputUsername").val("");
		$("#inputPassword").val("");
		$("#msgAddUser").text("");
		$("#msgRemoveUser").text("");
		$("#clientsPanel").addClass("collapse");
		$("#subscriptionsPanel").addClass("collapse");
		$("#clientsTable").empty();
		$("#subscriptionsTable").empty();
	}
}

function state(server_enabled, events) {
	if (server_enabled) {
		$("#serviceToggle").bootstrapToggle("on");
	} else {
		$("#serviceToggle").bootstrapToggle("off");
	}
	
	update_gui(server_enabled);
	
	$.each(events, function(key, value) {
		$("#eventLogPanelBody").append("<samp class=\"event\"></samp><br>");
		$(".event").last().text(JSON.stringify(value));
	});
}

function update_authorized_users_table(data) {
	$("#authorizedUsersTable").empty();
	if (!$.isEmptyObject(data)) {
		for (var username in data) {
			$("#authorizedUsersTable").append("<tr><td class=\"username\"></td><td class=\"password\"></td></tr>");
			$(".username").last().text(username);
			$(".password").last().text(data[username]);
		}
		
		$("#authorizedUsersTable tr").click(function() {
			$(this).addClass("warning").siblings().removeClass("warning");
		});
		$("#btnRemoveUser").on("click", function() {
			var username = $("#authorizedUsersTable tr.warning td:first").text();
			
			if (username !== undefined) {
				guiEvent("remove_user", JSON.stringify({"username": username}));
			}
		});
	}
}

function update_clients_table(data) {
	$("#clientsTable").empty();
	
	data.forEach(function(client) {
		$("#clientsTable").append("<tr><td>" + client + "</td></tr>");
	});
}

function update_subscriptions_table(data) {
	$("#subscriptionsTable").empty();
	
	for (var topic in data) {
		if (data[topic].length > 0) {
			var guid = guid_generator();
			var original_topic = topic.replace("^", "").replace("[^\/]+", "+").replace(".+", "#").replace("$", "");
			
			$("#subscriptionsTable").append("<tr id='" + guid + "'><td>" + original_topic + "</td>");
			
			var clients = "";
			for (var i = 0; i < data[topic].length; i++) {
				clients += data[topic][i] + "<br>";
			}
			
			$("#" + guid).append("<td>" + clients + "</td>");
			$("#subscriptionsTable").append("</tr>");
		}
	}
}

function add_user_success(username, password) {
	$("#authorizedUsersPanelBody").removeClass("collapse");
	$("#authorizedUsersTable").append("<tr><td class=\"username\"></td><td class=\"password\"></td></tr>");
	$(".username").last().text(username);
	$(".password").last().text(password);
	$("#authorizedUsersTable tr").click(function() {
		$(this).addClass("warning").siblings().removeClass("warning");
	});
	$("#btnRemoveUser").on("click", function() {
		var username = $("#authorizedUsersTable tr.warning td:first").text();
		
		if (username !== undefined) {
			guiEvent("remove_user", JSON.stringify({"username": username}));
		}
	});
	$("#msgAddUser").removeClass("text-warning").addClass("text-success");
	$("#msgAddUser").text("Success: added " + username + " as an authorized user.");
}

function add_user_fail(username) {
	$("#msgAddUser").removeClass("text-success").addClass("text-warning");
	$("#msgAddUser").text("Error: " + username + " is already an authorized user.");
}

function remove_user_success(username) {
	$("#authorizedUsersTable tr.warning").remove();
	$("#msgRemoveUser").removeClass("text-warning").addClass("text-success");
	$("#msgRemoveUser").text("Success: Removed " + username + " as an authorized user.");
}

function remove_user_fail(username) {
	$("#msgRemoveUser").removeClass("text-success").addClass("text-warning");
	$("#msgRemoveUser").text("Error: " + username + " is not an authorized user.");
}

function print_event(data) {
	$("#eventLogPanelBody").append("<samp class=\"event\"></samp><br>");
	$(".event").last().text(JSON.stringify(data));
}

function guid_generator() {
	var S4 = function() {
		return (((1+Math.random())*0x10000)|0).toString(16).substring(1);
	};
	
    return (S4()+S4()+"-"+S4()+"-"+S4()+"-"+S4()+"-"+S4()+S4()+S4());
}

function update(type, args) {
	data = JSON.parse(args);
	
	if (type === "state") {
		state(data.server_enabled, data.events);
	} else if (type === "update_authorized_users_table") {
		update_authorized_users_table(data);
	} else if (type === "update_clients_table") {
		update_clients_table(data);
	} else if (type === "update_subscriptions_table") {
		update_subscriptions_table(data);
	} else if (type === "add_user_success") {
		add_user_success(data.username, data.password);
	} else if (type === "add_user_fail") {
		add_user_fail(data.username);
	} else if (type === "remove_user_success") {
		remove_user_success(data.username);
	} else if (type === "remove_user_fail") {
		remove_user_fail(data.username);
	} else if (type === "print_event") {
		print_event(data);
	}
}



from cli import *
from gui import *
import json
import mqttbroker
from time import *

def guiEvent(type, args):
	data = json.loads(args)
	
	if type == "state":
		GUI.update("state", json.dumps(mqttbroker.state()))
		mqttbroker.update_authorized_users_table()
		mqttbroker.update_clients_table()
		mqttbroker.update_subscriptions_table()
	elif type == "enable_service":
		mqttbroker.enable_service()
	elif type == "disable_service":
		mqttbroker.disable_service()
	elif type == "add_user":
		if mqttbroker.add_user(data["username"], data["password"]):
			GUI.update("add_user_success", json.dumps({"username": data["username"], "password": data["password"]}))
		else:
			GUI.update("add_user_fail", json.dumps({"username": data["username"], "password": data["password"]}))
		mqttbroker.update_authorized_users_table()
	elif type == "remove_user":
		if mqttbroker.remove_user(data["username"]):
			GUI.update("remove_user_success", json.dumps({"username": data["username"]}))
		else:
			GUI.update("remove_user_fail", json.dumps({"username": data["username"]}))
		mqttbroker.update_authorized_users_table()

def cliEvent(type, args):
	if type == "invoked" and args[0] == "mqttbroker":
		if len(args) == 1 or len(args) == 2 and args[1] == "-?" or args[1] == "/?":
			print_cli_usage()
			CLI.exit()
		elif len(args) > 1 and args[1] != "-?" and args[1] != "/?":
			if len(args) == 2 and args[1] == "enable-service":
				mqttbroker.enable_service()
				print "Success: MQTT broker service enabled."
				print ""
				CLI.exit()
			elif len(args) == 2 and args[1] == "disable-service":
				mqttbroker.disable_service()
				print "Success: MQTT broker service disabled."
				print ""
				CLI.exit()
			elif len(args) > 2 and len(args) < 5 and args[1] == "add-user":
				password = ""
				
				if len(args) == 4:
					password = args[3]
				
				if mqttbroker.add_user(args[2], password):
					GUI.update("add_user_success", json.dumps({"username": args[2], "password": password}))
					print "Success: added new user " + args[2] + "."
				else:
					GUI.update("add_user_fail", json.dumps({"username": args[2], "password": password}))
					print "Error: could not add new user " + args[2] + "."
				
				print ""
				CLI.exit()
			elif len(args) == 3 and args[1] == "remove-user":
				if mqttbroker.remove_user(args[2]):
					GUI.update("remove_user_success", json.dumps({"username": args[2]}))
					print "Success: removed user " + args[2] + "."
				else:
					GUI.update("remove_user_fail", json.dumps({"username": args[2]}))
					print "Error: could not remove user " + args[2] + "."
				
				print ""
				CLI.exit()
			elif len(args) == 2 and args[1] == "display-last-event":
				events = mqttbroker.state()["events"]
				
				if len(events) > 0:
					print events[-1]
				
				print ""
				CLI.exit()
			elif len(args) == 2 and args[1] == "display-all-events":
				events = mqttbroker.state()["events"]
				
				for event in events:
					print event
				
				print ""
				CLI.exit()
			else:
				print_cli_usage()
				CLI.exit()
	elif type == "interrupted":
		CLI.exit()

def print_cli_usage():
	print "MQTT Broker"
	print ""
	print "Usage:"
	print "mqttbroker enable-service"
	print "mqttbroker disable-service"
	print "mqttbroker add-user <username> [password]"
	print "mqttbroker remove-user <username>"
	print "mqttbroker display-last-event"
	print "mqttbroker display-all-events"
	print ""

def on_gui_update(msg, data):
	GUI.update(msg, data)

def main():
	GUI.setup()
	CLI.setup()
	mqttbroker.init()
	mqttbroker.onGUIUpdate(on_gui_update)
	
	while True:
		delay(60000)

if _name_ == "_main_":
	main()




from cli import *
from gui import *
import json
import mqttbroker
from time import *

def guiEvent(type, args):
	data = json.loads(args)
	
	if type == "state":
		GUI.update("state", json.dumps(mqttbroker.state()))
		mqttbroker.update_authorized_users_table()
		mqttbroker.update_clients_table()
		mqttbroker.update_subscriptions_table()
	elif type == "enable_service":
		mqttbroker.enable_service()
	elif type == "disable_service":
		mqttbroker.disable_service()
	elif type == "add_user":
		if mqttbroker.add_user(data["username"], data["password"]):
			GUI.update("add_user_success", json.dumps({"username": data["username"], "password": data["password"]}))
		else:
			GUI.update("add_user_fail", json.dumps({"username": data["username"], "password": data["password"]}))
		mqttbroker.update_authorized_users_table()
	elif type == "remove_user":
		if mqttbroker.remove_user(data["username"]):
			GUI.update("remove_user_success", json.dumps({"username": data["username"]}))
		else:
			GUI.update("remove_user_fail", json.dumps({"username": data["username"]}))
		mqttbroker.update_authorized_users_table()

def cliEvent(type, args):
	if type == "invoked" and args[0] == "mqttbroker":
		if len(args) == 1 or len(args) == 2 and args[1] == "-?" or args[1] == "/?":
			print_cli_usage()
			CLI.exit()
		elif len(args) > 1 and args[1] != "-?" and args[1] != "/?":
			if len(args) == 2 and args[1] == "enable-service":
				mqttbroker.enable_service()
				print "Success: MQTT broker service enabled."
				print ""
				CLI.exit()
			elif len(args) == 2 and args[1] == "disable-service":
				mqttbroker.disable_service()
				print "Success: MQTT broker service disabled."
				print ""
				CLI.exit()
			elif len(args) > 2 and len(args) < 5 and args[1] == "add-user":
				password = ""
				
				if len(args) == 4:
					password = args[3]
				
				if mqttbroker.add_user(args[2], password):
					GUI.update("add_user_success", json.dumps({"username": args[2], "password": password}))
					print "Success: added new user " + args[2] + "."
				else:
					GUI.update("add_user_fail", json.dumps({"username": args[2], "password": password}))
					print "Error: could not add new user " + args[2] + "."
				
				print ""
				CLI.exit()
			elif len(args) == 3 and args[1] == "remove-user":
				if mqttbroker.remove_user(args[2]):
					GUI.update("remove_user_success", json.dumps({"username": args[2]}))
					print "Success: removed user " + args[2] + "."
				else:
					GUI.update("remove_user_fail", json.dumps({"username": args[2]}))
					print "Error: could not remove user " + args[2] + "."
				
				print ""
				CLI.exit()
			elif len(args) == 2 and args[1] == "display-last-event":
				events = mqttbroker.state()["events"]
				
				if len(events) > 0:
					print events[-1]
				
				print ""
				CLI.exit()
			elif len(args) == 2 and args[1] == "display-all-events":
				events = mqttbroker.state()["events"]
				
				for event in events:
					print event
				
				print ""
				CLI.exit()
			else:
				print_cli_usage()
				CLI.exit()
	elif type == "interrupted":
		CLI.exit()

def print_cli_usage():
	print "MQTT Broker"
	print ""
	print "Usage:"
	print "mqttbroker enable-service"
	print "mqttbroker disable-service"
	print "mqttbroker add-user <username> [password]"
	print "mqttbroker remove-user <username>"
	print "mqttbroker display-last-event"
	print "mqttbroker display-all-events"
	print ""

def on_gui_update(msg, data):
	GUI.update(msg, data)

def main():
	GUI.setup()
	CLI.setup()
	mqttbroker.init()
	mqttbroker.onGUIUpdate(on_gui_update)
	
	while True:
		delay(60000)

if _name_ == "_main_":
	main()
