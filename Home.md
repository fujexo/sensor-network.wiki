# Welcome to the sensor-network wiki!

I was thinking about a IOT network consisting of sensors and other stuff for a long time now.
At a weekend after a long week of working, I finally started another approach on this topic.

The basic idea was:
1) add some sensors using ESP8266 NodeMCU boards
2) publish their readings into MQTT  
3) add data somehow to an InfluxDB
4) Graph data using Grafana

After some playing with Salt and RPi, I finally decided the following:
1) ESP8266 NodeMCU & DHT22 Temp/Humi sensor
2) MQTT Broker (mosquitto)
3) MQTT > dooblr > InfluxDB
4) InfluxDB
5) Grafana  

The first working and (maybe) stable version is now on GitHub, I'm just creating some initial documentation and adding the stuff I created during the initial setup.

If you have any questions or inputs or something else, please don't hesitate to contact me.
Cheers,
fujexo