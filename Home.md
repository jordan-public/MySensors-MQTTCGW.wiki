Welcome to the MySensors-MQTTCGW wiki!

## What is this?
MQTTCGW is a Gateway for MySensors.  It runs on ESP8266 and connects to any MQTT Broker (Server) on the network as a client.  For example, we can install a Mosquitto MQTT Broker on our local Mac OS X machine.  This Gateway can connect to it and publish MQTT messages for each MySensor activity, and vice versa, it will convert the MQTT messages on the appropriate topic to messages sent to MySensor sensors.  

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
