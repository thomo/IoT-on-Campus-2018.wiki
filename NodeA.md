# Send MQTT message with environment sensor data with InfluxDB Line Protocol

## [[telegraf]] subscribe MQTT Topic for sensor data

**MQTT topic** _sensors/campus_

**InfluxDB MSG**
We have two possiblities to send our sensor data as InfluxDB Line Protocol. We can send each measurement as its own or in one message

1. 3 messages with each value alone
temperature,node=node01 value=25.4
humidity,node=node01 value=54.32
pressure,node=node01 value=1.01545556

2. 1 Message with all values
sensors,node=node01 temp=25.4,hum=54.32,press=1.01545556