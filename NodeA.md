# Send MQTT message with environment sensor data with InfluxDB Line Protocol

## [[telegraf]] subscribe MQTT Topic for sensor data

**MQTT topic** _sensors/campus_

**InfluxDB MSG**

We have two possiblities to send our sensor data as InfluxDB Line Protocol. We can send each measurement as its own or in one message

**3 messages with each value alone**

This will create three tables in telegraf (temperature, humidity and pressure) with one field (value)

_temperature,node=node01 value=25.4_

_humidity,node=node01 value=54.32_

_pressure,node=node01 value=1.01545556_

**1 Message with all values**

This will create one table in telegraf (sensors) with three fields (temp, hum and press)

_sensors,node=node01 temp=25.4,hum=54.32,press=1.01545556_