# Contents
1. [System](#system)
2. [Initial Planning](#initial-planning)
3. [Set-up](#set-up)
4. [Active Deployment](#active-deployment)
5. [Containers](#containers)
    * [Raspberry Pi 1](#raspberry-pi-1---raspberry-pi-simulation--configuration)
    * [Raspberry Pi 2](#raspberry-pi-2---dummy-data-transmitter)
    * [MQTT Broker UI](#mqtt-broker-ui)
    * [MQTT Client](#mqtt-client)
    * [Database](#database)
    * [Dashboard](#dashboard)
6. [Testing](#testing)
7. [Further Work](#further-work)

---

# System
The system is comprised of 6 services running on a bridged network.
An example of the running system can be found [here](#active-deployment).

![Diagram of proposed system](https://github.com/mattdear/temperature_transmitter/blob/docs/Proposed%20Solution/proposed_solution.png)
This architecture of the system is further explained [here](https://github.com/mattdear/temperature_transmitter/wiki/Architecture-Diagram).

Data is gathered from on-site sensors and sent through the system.
![Diagram of the messages used throughout the system](https://github.com/mattdear/temperature_transmitter/blob/docs/Message%20Diagram/Message%20Diagram.png?raw=true)

---

# Initial Planning
* Designed from customer brief
* PID
* Use Cases
* Requirements
* Scrum
* Team

---

# Set-up
## Step 1. Environment
The system has been designed and tested on Windows 10 and Ubuntu Linux. It is provided as several Dockerfiles and related configuration files and a Docker-Compose script that runs all the containers together on a bridged network.
### Install Requirements
- Docker
- Docker Compose

## Step 2. Download
Download the latest version of the project from the [main branch](https://github.com/mattdear/temperature_transmitter).

## Step 3.  Docker Compose
Navigate to the downloaded `transmission_strength_monitoring_system` directory and run `docker-compose up` in a CLI.
The [Inital Deployment Docker Compose script](https://github.com/mattdear/temperature_transmitter/blob/main/transmission_strength_monitoring_system/docker-compose.yml) can be run in any environment with Docker and Docker Compose installed. This script creates six [containers](#containers) - **raspberrypi_1**, **raspberrypi_2**, **mqttclient**, **broker**, **database**, and **dashboard** - one for each of the services comprising the system. Some of these containers require further set-up once deployed.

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

![Docker Diagram](https://github.com/mattdear/temperature_transmitter/blob/docs/Docker%20Diagram/Docker%20Diagram.png)

## Raspberry Pi 1 - Raspberry Pi Simulation / Configuration
*Port: 4000*
### Description
This Node-RED container is automatically deployed with the flow  [Remote_Site_Flows_Raspberry_Pi_1.json](https://github.com/mattdear/temperature_transmitter/blob/main/transmission_strength_monitoring_system/raspberrypi_1/Remote_Site_Flows_Raspberry_Pi_1.json "Remote_Site_Flows_Raspberry_Pi_1.json").

- UI
- URL
- Init node
- Loops every X minutes
- Global variables

The user interface created by this instance is accessed through `[hosted_location]:4000/ui/`.

## Raspberry Pi 2 - Dummy Data Transmitter
*Port: 4001*
### Description
This Node-RED container simulates messages from multiple sites and transmitters by looping over a pre-defined dictionary of sites and outputting MQTT messages containing randomised dummy data.

This is the Node-RED flow used to generate and send the dummy data to the MQTT broker.

Figure 2 shows the For Each Site function node. This node returns an array of sites in the JSON format.

Figure 3 shows an array loop which iterates through the array in figure 2 for each object and calls the For Each Antenna function node.

The For Each Transmitter function node which takes the JSON site object from loop 1 and creates an array of the transmitters from that site.

Another array loop iterates over the transmitters in the given JSON site object and calls the Create JSON function node for each antenna.

The create JSON function node which generates some random values for the dummy data and takes the site name and antenna from the msg received. Then a JSON object is created for the site antenna. The msg topic is then set to reflect the site and antenna e.g Arqiva/Sandale/Antenna1.

The MQTT out node which sends a message to the mqtt broker and uses the topic from the msg topic set in figure 6.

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