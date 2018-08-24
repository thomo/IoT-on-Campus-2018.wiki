## start mosquitto as service
add the following lines in the /etc/inid.d/mosquitto start script before the mosquitto will be started

touch /var/log/mosquitto.log
chmod 666 /var/log/mosquitto.log

### enable at boot time
systemctl enable mosquitto

## Examples to test on the cmd line
### subscribe
mosquitto_sub -u username -P password -t "topic"

### publish
mosquitto_pub -u username -P password -t "topic" -m "message"
