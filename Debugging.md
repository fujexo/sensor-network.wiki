## Send data to mosquitto
mosquitto_pub -h localhost -p 1883 -m "{'fields': {'temperature': 26.6001, 'humidity': 33.50009}, 'tags': {'sensor_name': u'test'}, 'measurement': 'sensors_all'}" -t sysensors/test/temperature

## Read data from mosquitto
mosquitto_sub -t \#