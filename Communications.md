# Broker - ActiveMQ

An ActiveMQ message broker is used to manage all MQTT messages recieved from the on-site devices at each transmitter. Each MQTT message is received on a topic with the following structure.

`Arqiva/{Site}/{Transmitter}`

# Client - Node-RED
The internal client is a Node-RED instance that processes all MQTT sent to the broker then forwards the data to the InfluxDB datastore.

![Client Flow Diagram](./images/client_flow.png)

The *Broker* node subscribes to `Arqiva/#` - the highest level topic - so that it receives messages from all transmitters. These messages contain JSON objects with measurements and timestamps from the sensors on each Raspberry Pi. 

The *Parse JSON* node extracts information from each JSON object and the path it was sent from and formats readings for each transmitter into an array of two JSON objects. This is the format required by InfluxDB to **separate data** from **metadata**.
```
[
    // fields
    {
        "tempIn" : ...,
	"tempOut" : ...,
	...
    },

    // tags
    {
        "site" : ...,
	"antenna" : ...
    }
]
```
The *fields* object contains the data read from the on-site sensors for the given transmitter. The *tags* object contains the metadata about which site and transmitter sent the readings.

Finally, the *InfluxDB* node sends the JSON array to InfluxDB where the data is saved in a bucket called "TransmitterReadings".

# Database - InfluxDB

An InfluxDB time-series database stores the transmitted sensor readings and meta-data. If no timestamp data is included in the JSON, then the data is saved under the current system time when the message is received.