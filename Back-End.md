# Remote Site Flow
The remote site flow is a Node-RED flow ([available here](https://github.com/mattdear/temperature_transmitter/blob/main/transmission_strength_monitoring_system/raspberrypi_1/Remote_Site_Flows_Raspberry_Pi_1.json "Remote_Site_Flows_Raspberry_Pi_1.json")) that creates a [user interface](#remote-site-ui) for configuring simulated thermistors and transmitting their readings. Node-RED packages are available for reading in data from physical sensors which could be integrated with this flow to transmit actual readings.  

![The remote site Node-RED flow](/mattdear/temperature_transmitter/wiki/images/back_end/remote_site_flow/figure1.png)

_The remote site Node-RED flow_

The flow mostly contains UI elements followed by a function node to set a global variable to the user’s input. All the elements on the left side of the image are connected to one function node which is used to calculate the power and update the UI elements that the user can see. The ‘Create JSON’ function (pictured bottom right) is triggered every minute, but can also be triggered by a button on the UI labelled ‘Send Immediate Reading’. This function will send a JSON object containing the current data in an MQTT message.

---

```javascript
var longitude = msg.payload;
global.set("longitude", longitude);
```
_A JavaScript Function node following a UI element_

This is one of the functions that follows a UI input. It takes in the message payload and saves it to a global variable so it can be accessed later.

---

```javascript
r0 = global.get('r0');
a0 = global.get('a0');
a02 = global.get('a02');
t = global.get('t');
rt = global.get("resistance1");
rt2 = global.get("resistance2");
flowRate = global.get("flow");
power = 0;
temperatureIn = 0;
temperatureOut = 0;

temperatureIn = (rt/(r0 * a0) - (1/a0));
temperatureOut = (rt2/(r0 * a02) - (1/a02));
global.set("temperatureIn", temperatureIn);
global.set("temperatureOut", temperatureOut);

power = (temperatureOut - temperatureIn) * flowRate * 0.07;

global.set("power", power);

msg.tempIn = temperatureIn.toFixed(3),
msg.tempOut = temperatureOut.toFixed(3),
msg.voltage = global.get("voltage"),
msg.sitename = global.get("sitename"),
msg.transmitter = global.get("transmitter"),
msg.coefficient = global.get("a0"),
msg.coefficient2 = global.get("a02"),
msg.longitude = global.get("longitude"),
msg.latitude = global.get("latitude"),
msg.resistance1 = global.get("resistance1"),
msg.resistance2 = global.get("resistance2"),
msg.flow = flowRate,
msg.power = power;
msg.sitecode = global.get("sitecode");

return msg;
```
_The central calculation node_

This function is connected to each of the UI inputs and UI display elements. This function takes all of the necessary global variables to calculate the power output of the transmitter. This is done by calculating the temperature in and the temperature out then calculating the difference between the temperatures. Using the temperature difference multiply it by the flow rate and then multiply it by 0.007. Message values are then set to send out to the UI elements for the data to be displayed.

---

![The UI output nodes](/mattdear/temperature_transmitter/wiki/images/back_end/remote_site_flow/figure2.png)

_The UI output nodes_

These UI elements read the values of the messages sent in and display them to the user.

---

```javascript
sitename = global.get("sitename");
transmitter = global.get("transmitter");
timestamp = new Date();

var data = {
    "tempIn": global.get('temperatureIn'),
    "tempOut": global.get('temperatureOut'),
    "powerLevel": global.get("power"),
    "flowRate": global.get("flow"),
    "latitude": global.get("latitude"),
    "longitude": global.get("longitude"),
    "resistanceIn": global.get("resistance1"),
    "resistanceOut": global.get("resistance2"),
    "coefficientIn": global.get('a0'),
    "coefficientOut": a02 = global.get('a02'),
    "sitecode": global.get("sitecode"),
    "timestamp": timestamp
};
    
msg.payload = data;
msg.topic = "Arqiva/" + sitename + "/" + transmitter;

return msg;
```
_The 'Create JSON' function node_

This function node takes all the global variables and creates a JSON message using them. In addition, it takes a current timestamp using DateTime. The message topic is then set to the site name and transmitter name and the JSON object is given as the message payload. The data from the UI is then sent out through MQTT to the topic that was set.

## Remote Site UI

![The remote site user interface](/mattdear/temperature_transmitter/wiki/images/back_end/ui/figure1.png)

_The remote site user interface_

The is a preview of the user interface that is created by the remote site flow. The raw data of each thermistor is displayed and the calculated power is shown in the top left box. On the right side are the configuration panels for updating the site and transmitter ids, the thermistor coefficents, and placeholder input data. This information is periodically transmitted through MQTT messages as long as the flow is running, however the 'Send Immediate Reading' button can be used to trigger a manual update.

# Dummy Data Flow
This is the Node-RED flow used to send dummy data to the MQTT broker to populate the database for testing and development purposes. The dummy data content can be modified in the `For Each Site` and `Create JSON` nodes. Optionally, the entire container can also be independently shut-down if the dummy data is not desired for deployment.

![The dummy data Node-RED flow](/mattdear/temperature_transmitter/wiki/images/back_end/dummy_data_flow/figure1.png)

_The dummy data Node-RED flow_

---

```javascript
msg.array = [
        {
            "site" : "Sandale",
            "sitecode" : "SL",
            "transmitters" : ["Transmitter1", "Transmitter2", "Transmitter3"],
            "latitude" : 54.82122533219597,
            "longitude" : -3.159331096796309
        },
        {
            "site" : "Black_Hill",
            "sitecode" : "BKH",
            "transmitters" : ["Transmitter1", "Transmitter2", "Transmitter3"],
            "latitude" : 53.53887692027114,
            "longitude" : -1.8833231068889196
        },
        ... cont.

];

return msg;
```
_'For Each Site' function node_

This node returns a hardcoded array of sites in the JSON format.

---

![Array loop 1](/mattdear/temperature_transmitter/wiki/images/back_end/dummy_data_flow/figure2.png)

_Array loop 1_

This loop iterates through the site array and for each JSON object, calls the 'For Each Antenna' function node.

---

```javascript
site = msg.payload;
msg.array2 = site["transmitters"];
msg.site = site;
return msg;
```

_'For Each Antenna' Function Node_

The 'For Each Antenna' function takes the JSON site object from loop 1 and creates an array of the transmitters from that site.

---

![Array loop 2](images/back_end/dummy_data_flow/figure3.png)

_Array loop 2_

Another array loop iterates over the transmitters in the given JSON site object and calls the 'Create JSON' function node for each.

---

```javascript
site = msg.site;
sitename = site["site"];
sitecode = site["sitecode"];
transmitterID = msg.payload;

r0 = 100; //Resistance at 0°C; Assume 100 for the selected thermistors

// Coefficents of thermistors
a0 = 0.003927; 
a02 = 0.003927;

// Dummy values for resistance given by each thermistor
rt = Math.floor(Math.random() * 20) + 100; 
rt2 = rt + (Math.floor(Math.random() * 20));

// Dummy value for flow rate
flowRate = Math.floor(Math.random() * 45) + 5;

// Calculate temperature from resistances and flowrates
temperatureIn = (rt/(r0 * a0) - (1/a0));
temperatureOut = (rt2/(r0 * a02) - (1/a02));

// Calculate power level
powerLevel = ((temperatureOut - temperatureIn) * flowRate) * 0.07;

var data = {
    "tempIn": temperatureIn,
    "tempOut": temperatureOut,
    "powerLevel": powerLevel,
    "flowRate": flowRate,
    "latitude": site["latitude"],
    "longitude": site["longitude"],
    "resistanceIn": rt,
    "resistanceOut": rt2,
    "coefficientIn": a0,
    "coefficientOut": a02,
    "sitecode": sitecode
};
    
msg.payload = data;
msg.topic = "Arqiva/" + sitename + "/" + transmitterID;

return msg;
```

_'Create JSON' function node_

The create JSON function node generates some random values for the dummy data and takes the site name and transmitter from the `msg` received. Then a JSON object is created for the given transmitter. `msg.topic` is then set to reflect the site and transmitter e.g Arqiva/Sandale/Antenna1.

---

![The MQTT out node](/mattdear/temperature_transmitter/wiki/images/back_end/dummy_data_flow/figure4.png)

_The `MQTT Out` node_

Finally, the 'MQTT Out' node sends a message to the configured MQTT broker on the topic from `msg.topic` previously.
