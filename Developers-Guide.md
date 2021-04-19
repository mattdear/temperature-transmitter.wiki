# Contents
1. [System](#system)
2. [Set-up](#set-up)
3. [Active Deployment](#active-deployment)
4. [Containers](#containers)
    * [Raspberry Pi 1](#raspberry-pi-1---raspberry-pi-simulation--configuration)
    * [Raspberry Pi 2](#raspberry-pi-2---dummy-data-transmitter)
    * [MQTT Broker UI](#mqtt-broker-ui)
    * [MQTT Client](#mqtt-client)
    * [Database](#database)
    * [Dashboard](#dashboard)
5. [Testing](#testing)
6. [Further Work](#further-work)

---

# System
The Temperature Transmitter system is designed to monitor the power output of VHF transmitters by measuring the temperature difference of a test load of water after the transmitter power redirected to it. The system is designed to use two thermistors and a flow-rate monitor attached to a Raspberry Pi or similar device to collect the required readings and periodically transmit them to a hosted database for storage and monitoring.

An example of the running system can be found [here](#active-deployment).

![Diagram of proposed system](https://github.com/mattdear/temperature_transmitter/blob/docs/Proposed%20Solution/proposed_solution.png)  

Data is gathered from on-site sensors and collated into a packet that is sent through the system.
![Diagram of the messages used throughout the system](https://github.com/mattdear/temperature_transmitter/blob/docs/Message%20Diagram/Message%20Diagram.png?raw=true)  

The architecture of this system is further explained [here](https://github.com/mattdear/temperature_transmitter/wiki/Architecture-Diagram).

---

# Set-up
## Step 1. Environment
### Install Requirements
- Docker
- Docker Compose

### Operating System
It is recommended to run the main infrastructure of the system in Windows 10 or Ubuntu Linux and the onsite container ([Raspberry Pi 1](#raspberry-pi-1---raspberry-pi-simulation--configuration)) on Raspberry Pi OS.

## Step 2. Download
Download or clone the latest version of the project from the [main branch](https://github.com/mattdear/temperature_transmitter).

## Step 3.  Docker Compose
Navigate to the downloaded `transmission_strength_monitoring_system` directory and run `docker-compose up` in a CLI.
The [Inital Deployment Docker Compose script](https://github.com/mattdear/temperature_transmitter/blob/main/transmission_strength_monitoring_system/docker-compose.yml) creates six [containers](#containers) - **raspberrypi_1**, **raspberrypi_2**, **mqttclient**, **broker**, **database**, and **dashboard** - one for each of the services comprising the system. Some of these containers require further set-up once deployed. 

## Step 4. Configure Simulated Raspberry Pi
Once the containers have been deployed, navigate to `[hosted_location]:4000` in a browser to configure the simulated Raspberry Pi.

## Step 5. Configure InfluxDB Connection
Navigate to `[hosted_location]:1880` in a browser and configure the InfluxDB connection.

## Step 6. Grafana Datasource and Dashboards
Navigate to `[hosted_location]:3000` in a browser and configure the Grafana dashboards and datasource.
### Datasource


### Dashboards

---

# Active Deployment
Currently, a deployment of the system is live on **solent-devops1.uksouth.cloudapp.azure.com** as a demonstration. Each service of this deployment uses the [default credentials]() and is unsecured. The services can be viewed through the following ports:

Service | Technology | URL
--- | --- | ---
Raspberry Pi simulation | Node-RED | http://solent-devops1.uksouth.cloudapp.azure.com:4000/
Raspberry Pi configuration interface | Node-RED | http://solent-devops1.uksouth.cloudapp.azure.com:4000/ui/
Dummy data transmitter | Node-RED | http://solent-devops1.uksouth.cloudapp.azure.com:4001/
MQTT Broker | ActiveMQ | http://solent-devops1.uksouth.cloudapp.azure.com:8161/
Client | Node-RED | http://solent-devops1.uksouth.cloudapp.azure.com:1880/
Database | InfluxDB | http://solent-devops1.uksouth.cloudapp.azure.com:5000/
Dashboard | Grafana | http://solent-devops1.uksouth.cloudapp.azure.com:3000/

---

# Containers

The system is comprised of 6 services running on a bridged network.

![Docker Diagram](https://github.com/mattdear/temperature_transmitter/blob/docs/Docker%20Diagram/Docker%20Diagram.png)

## Raspberry Pi 1 - Raspberry Pi Simulation / Configuration
*Port: 4000*
### Description
This Node-RED container serves as an on-site controller for configuring physical sensors and transmitting their readings through a user interface. This interface is accessed through `[hosted_location]:4000/ui/`.

The flow for this container deploys automatically if run through the docker-compose script.

More information about the flow and the interface can be found [here](https://github.com/mattdear/temperature_transmitter/wiki/Back-End#remote-site-flow).

## Raspberry Pi 2 - Dummy Data Transmitter
*Port: 4001*
### Description
This Node-RED container simulates messages from multiple sites and transmitters by looping over a pre-defined dictionary of sites and outputting MQTT messages containing randomised dummy data for testing purposes.

For more information about the design of this flow, see [here](https://github.com/mattdear/temperature_transmitter/wiki/Back-End#dummy-data-flow).

### Configuration
This container is automatically deployed with its flow and does not require manual configuration.

### Modification
The dummy data content can be modified in the `For Each Site` and `Create JSON` nodes. Optionally, the entire container can also be independently shut-down if the dummy data is not desired for deployment.

## MQTT Broker UI
*Port: 8161*
### Description
- ActiveMQ
- Automatic topics
- Default credentials
- Message Hierarchy

### Configuration
The broker does not require configuration.

### Message Contents

The transmitter/site/region information will be included in the path of the MQTT message
{
	// Timestamp of when the reading was taken
	"Timestamp" : "2021-06-01T12:45:00.000Z"
	
	// Voltage differential, calibration coefficents for the thermocouple, and the
	// calculated temperature before the test load
	"Volt1" : ""
	"Coef1A" : ""
	"Coef1B" : ""
	"Temp1" : ""

	// Voltage differential, calibration coefficents for the thermocouple, and the
	// calculated temperature after the test load
	"Volt2" : ""
	"Coef2A" : ""
	"Coef2B" : ""
	"Temp2" : ""
	
	// The flow rate when the readings were taken
	"Flow" : ""
	
	// The final calculated power applied to the test load
	"Power" : ""
}

An example message that will be sent to the influxDB from the Raspberry Pi from the site.

The site and transmitter name can be configured on the Raspberry Pi which will change the message topic accordingly.


### Connecting to the Broker
Should you wish to manually send messages to the broker it can be accessed in two ways.



#### 1. From inside Docker compose
The Docker Compose script currently forwards


#### 2. From outside Docker compose
The MQTT broker is direct messages towards the broker

Messages to these paths

## MQTT Client
*Port: 1880*
### Description
This Node-RED instance reads all messages sent to the broker from the wildcard path `Arqiva/#`. The contents of these messages are then parsed and forwarded into InfluxDB. The site name and transmitter code are extracted from the path that each message was received from.

which will be read and stored into an InfluxDB database.

If latitude and longitude values are contained in the message, a geohash string is calculated and included before sending the data to the database. This geohash is used by Grafana to display the location of the readings on a map.

## Database
*Port: 5000*
### Description

## Dashboard
*Port: 3000*
### Description
A container running a Grafana instance.
Grafana is a dashboard provider which is used display the collected data in a user-friendly site.
The Grafana dashboards are responsive and dynamic, and have been tested on mobile and desktop devices.

### Set-up

#### Adding a data source
1. Navigate to the data sources page and select the “Add data sources” button
2. Select influxDB
3. Fill in the InfluxDB Details to match the below screenshots.

#### Importing JSON dashboards

1. The JSON files for each dashboard are stored within the Grafana-setup folder, in the same location as the docker-compose file.
2. On the manage dashboards page navigate to the import button
3. When on the import page select upload JSON file
4. Give your dashboard a Name (associated with the site) and select the data source, then select import.

#### Further Information
Further information on working with Grafana can be found in the [offical Grafana documentation](https://grafana.com/docs/).

### Wireframes
Inital wireframe designs for the provided dashboards can be found [here](https://github.com/mattdear/temperature_transmitter/wiki/Wireframes).

---

# Testing
* Test Plan

---

# Further Work
With the groundwork of the system finalised, the two key areas for improvement are the selection and installation of the on-site hardware, and securely hosting the developed infrastructure.

## Hardware
Considerations were made regarding the type of on-site hardware to be implemented, however no specifics have been decided.
Hardware|Possible Options
---|---
Controller|Raspberry Pi
Temperature Sensors|Thermistors
Flow Rate Sensor|-

## Security
Securing the system depends on the environment in which it is deployed. Currently, each container is secured behind credentials. For these containers to be deployed behind HTTPS, a reverse proxy server such as Apache or NGINX must be used.
The Node-RED instances and ActiveMQ can also be configured to use TLS encryption for securing the MQTT messages.

## Other Improvements
Additional areas for improvement are:
- Generating Dashboards dynamically on Grafana
- Creating a Test Harness to automate the Test Plan