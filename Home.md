Welcome to the MySensors-MQTTCGW wiki!

## What is this?
MQTTCGW is a Gateway for the MySensors radio network.  It runs on ESP8266 and connects to any MQTT Broker (Server) on the network as a client.  For example, we can install a Mosquitto MQTT Broker on our local Mac OS X machine.  This Gateway can connect to it and publish MQTT messages for each MySensor activity, and vice versa, it will convert the MQTT messages on the appropriate topic to messages sent to MySensor sensors.  

## What is the difference between this and the MQTTGateway or Esp8266Gateway from MySensors Examples?

Both MQTTGateway or Esp8266Gateway are Servers.  
- MQTTGateway is an MQTT Broker (Server).  MQTT Clients can send messages to it to translate to the radio network.  However because it is running on the poor little Atmel328 microcontroller, it has to be limited in juicy features such as security, bridging, QOS, etc.  
- Esp8266Gateway is similar to the SerialGateway, but instead of Serial Port connection it takes TCP connections.  Nothing to do with MQTT.  

MQTTCGW (stands for for MQTT Client GateWay) is a Gateway that makes each MySensors sensor on the radio network look like an MQTT Client to the MQTT Broker (Server), exchanging messages in both directions.  Because this MQTT Broker can run on a powerful machine such as Raspberry Pi, Beaglebone, desktop computer, or even in the Cloud we can take advantage of a full-featured MQTT implementation (and there are many such - see http://mqtt.org).  

## How to build the hardware
Just follow the instructions on https://www.mysensors.org/build/esp8266_gateway

## Dependencies
The following components have to be installed:
- Arduino ESP8266: https://github.com/esp8266/Arduino .  This allows the Arduino IDE software to compile and deploy programs for ESP8266.  
- MySensors: https://www.mysensors.org/download/ .  MySensors libraries must be installed before MQTTCGW can be compiled.  

## How to configure the Gateway
In the file MQTTCGW-ESP8266.ino change the following:

    const char *ssid =  "<put the SSID of your WiFi access point here>";
    const char *wifiPassword =  "<put the WiFi password here";
    const char* mqtt_server = "<put the address (FQDN or IP address) of the MQTT Broker here>";
    const int mqtt_port = 1883; // This is the MQTT standard port.  Change it if needed. 
    const char *mqttUser = NULL; // MQTT username goes here if there is any.  Otherwise NULL
    const char *mqttPassword = NULL; // MQTT password goes here if there is any.  Otherwise NULL

Save the changes. Connect the ESP8266. Select NoteMCU as Board and the appropriate port and click on the Arduino Upload button (with NodeMCU you don't have to worry about putting the ESP8266 processor in Program Mode).  The Gateway will start running.  That's it.  

## How to test it
Here is a simple way:
- Install Mosquitto MTQQ server (download from http://mosquitto.org/download/ and follow the instructions).  Try it without authentication first - no username or password, anyone can get in.  Don't worry, this is still inside your own LAN.  
- Install an MQTT Client.  One with graphical user interface makes it easier, for example MQTT.fx (http://mqttfx.jfx4ee.org/index.php/download).  Run it, connect to your Mosquitto MQTT Broker.  Subscribe to the topic "MyMQTT/#".  That means we are listening to all MySensors sensors connected to our Gateway, or every topic that starts with "MyMQTT/".  
- Build and set up the Gateway as described above.  Start it.  You will see a message in MQTT.fx with topic "MyMQTT/0/0/V_UNKNOWN" and payload "GATEWAY CONNECTED".  Your Gateway is connected.  
- Build a sensor.  Easy one to try is RelayWithButtonActuator from MySensors examples.  Turn it on and observe the MQTT Client (MQTT.fx).  The sensor will announce itself with a few messages (let's not go into that now).  
- Try the communication.  Push the button on the RelayWithButtonActuator.  The relay turns on, but we can also see a new message in the MQTT client under topic "MyMQTT/20/1/V_LIGHT" with payload "1" telling us that the relay went on.  Now let's go the other way and control the relay via MQTT messages: using the MQTT client publish a message on topic "MyMQTT/20/1/V_LIGHT" with payload "1".  The relay turns off.  That's it.  

## What's next
- Security.  Configure authentication (usernames and passwords) on your MQTT Broker (Mosquitto).  
- Configure bridges to other MQTT Brokers.  For example bridge your home and your friend's home and expose only a subtree, allowing your friend to control only a specific subset of your home.  Just make sure you are using secure channels, like VPN, stunnel or WebSockets over HTTPS.
- Configure Home Automation Controller that connects to your MQTT Broker. Or maybe write your own web front end or mobile app.  
- Configure a bridge between your MQTT Broker and Amazon AWS IoT MQTT.  Now all your controls are in YOUR OWN SECURE CLOUD. 

Have fun!  