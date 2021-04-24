# Broker - ActiveMQ

An ActiveMQ message broker is used to manage all MQTT messages received from the on-site devices at each transmitter. Each MQTT message is received on a topic with the following structure.

`Arqiva/{Site}/{Transmitter}`

## Message Contents
Each message sent to the broker includes a JSON object describing the measured temperatures - before and after - in &deg;C and the coefficents and resistances used to calculate them,          // Timestamp of when the reading was taken
	// The flow rate when the readings were taken
// Voltage differential, calibration coefficents for the thermocouple, and the
	// calculated temperature before the test load
	// Voltage differential, calibration coefficents for the thermocouple, and the
	// calculated temperature after the test load
// The final calculated power applied to the test load
```javascript
{
	"tempIn":25.464731347084324,
	"tempOut":71.30124777183605,
	"powerLevel":128.34224598930484,
	"flowRate":40,
	"latitude":51.320377,
	"longitude":0.28610743,
	"resistanceIn":110,
	"resistanceOut":128,
	"coefficientIn":0.003927,
	"coefficientOut":0.003927,
	"sitecode":"WRO",
	"timestamp":"2021-04-20T12:48:22.902Z"
}
```
# Client - Node-RED
The internal client is a Node-RED instance that processes all MQTT sent to the broker then forwards the data to the InfluxDB datastore.

![Client Flow Diagram](/mattdear/temperature_transmitter/wiki/images/client_flow.png)

The *Broker* node subscribes to `Arqiva/#` - the highest level topic - so that it receives messages from all transmitters. These messages contain JSON objects with measurements and timestamps from the sensors on each Raspberry Pi. 

The *Parse JSON* node extracts information from each JSON object and the path it was sent from and formats readings for each transmitter into an array of two JSON objects. This is the format required by InfluxDB to separate **data** from **metadata**.

```javascript
[
    {
        "tempIn" : ...,
	"tempOut" : ...,
        ...
    },

    {
        "site" : ...,
	"antenna" : ...
    }
]
```
The first object contains the data that will be interpreted as **fields** in InfluxDB. This includes the values read from the on-site sensors for the given transmitter. The second object contains **tags**: Metadata about which site and transmitter sent the readings. Finally, the *InfluxDB* node sends the JSON array to InfluxDB.

# Database - InfluxDB
An InfluxDB time-series database stores the transmitted sensor readings and meta-data. If no timestamp data is included in the incoming JSON, then the data is saved under the current system time when the message is received.

All measurement data is stored in a bucket called `TransmitterPower`. Through the InfluxDB user interface, queries can be created for viewing the data in the database. This can be achieved through the query builder which allows filtering by fields and tags. For more information on buckets, fields, tags, and working with InfluxDB, see the [InfluxDB documentation](https://docs.influxdata.com/influxdb/v2.0/).