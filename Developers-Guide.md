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
The Temperature Transmitter system is designed to monitor the power output of VHF transmitters by measuring the temperature difference of a test load of water that has had the radio frequency energy sunk into it. The system is designed to use two thermistors and a flow-rate monitor attached to a Raspberry Pi or similar device to collect the required readings and periodically transmit them to a hosted database for storage and monitoring.

An example of the running system can be found [here](#active-deployment).

![Diagram of proposed system](https://github.com/mattdear/temperature_transmitter/blob/docs/Proposed%20Solution/proposed_solution.png)  

Data is gathered from sensors connected to the on-site Raspberry Pi and collated into a packet that is transmitted through the system and into the database. Once in the database, a record of the readings can be displayed in Grafana dashboards.

![Diagram of the messages used throughout the system](https://github.com/mattdear/temperature_transmitter/blob/docs/Message%20Diagram/Message%20Diagram.png?raw=true)  

The infrastructure of this system can be deployed through a provided [Docker Compose file](https://github.com/mattdear/temperature_transmitter/blob/main/transmission_strength_monitoring_system/docker-compose.yml). The architecture of the system is further explained [here](https://github.com/mattdear/temperature_transmitter/wiki/Architecture-Diagram).

---

# Set-up
## Infrastructure and Data Transmitters
The underlying infrastructure of the system includes the [MQTT broker](#mqtt-broker-ui), the [database](#database), the [client](#mqtt-client), and the [user-facing dashboards](#dashboard). Each of these components exist as Docker containers that can be deployed through a [Docker Compose file](https://github.com/mattdear/temperature_transmitter/blob/main/transmission_strength_monitoring_system/docker-compose.yml). A [simulation of on-site hardware](#raspberry-pi-1---raspberry-pi-simulation--configuration) and a [dummy data generator](#raspberry-pi-2---dummy-data-transmitter) are also included in this file, but can be omitted if desired.

Below are instructions for the deployment of this infrastructure. For information on the set-up of the on-site hardware instead, see [here](https://github.com/mattdear/temperature_transmitter/wiki/User-Guide#set-up).

## Step 1. Environment
Set up a suitable environment for hosting the required infrastructure, this can be cloud-based or on a local machine. It is recommended to run the main infrastructure of the system on Windows 10 or Ubuntu Linux.

### Requirements
- Docker
- Docker Compose

### Ports
In a production environment, the following ports should be open to receive traffic.
Port|Purpose
---|---
1883|To receive MQTT messages from non-local devices (the on-site sensors)
3000|To allow users to access the Grafana dashboard
5000|To access InfluxDB UI and obtain security tokens during set-up
8883|To receive TLS secured MQTT messages if using TLS

## Step 2. Download
Download or clone the latest version of the project from the [main branch](https://github.com/mattdear/temperature_transmitter).

## Step 3.  Docker Compose
Navigate to the downloaded `transmission_strength_monitoring_system` directory and run `docker-compose up` in a CLI to run the [deployment script](https://github.com/mattdear/temperature_transmitter/blob/main/transmission_strength_monitoring_system/docker-compose.yml). Wait for the images to download and the containers to finish deploying.

The deployment script creates six [containers](#containers) - **raspberrypi_1**, **raspberrypi_2**, **mqttclient**, **broker**, **database**, and **dashboard** - one for each of the services comprising the system.

## Step 4. Configure the InfluxDB Connection
When it has deployed, navigate to `[hosted_location]:5000` in a browser to access InfluxDB. Sign-in with the default credentials.

![InfluxDB login](https://github.com/mattdear/temperature_transmitter/wiki/images/dev_guide/influxdb-1.png)

Go to `Data > Tokens` and either select the existing token, or generate a new one.

![InfluxDB Tokens section](https://github.com/mattdear/temperature_transmitter/wiki/images/dev_guide/influxdb-2.png)

Copy the token to the clipboard.

![InfluxDB Tokens window](https://github.com/mattdear/temperature_transmitter/wiki/images/dev_guide/influxdb-3.png)

Navigate to `[hosted_location]:1880` in a browser and sign in with the default credentials. Select the 'send to InfluxDB' node and edit the InfluxDB server connection.

![Editing the Node-RED InfluxDB node](https://github.com/mattdear/temperature_transmitter/wiki/images/dev_guide/influxdb-4.png)

Paste the token into the empty field.

![Token field on InfluxDB node](https://github.com/mattdear/temperature_transmitter/wiki/images/dev_guide/influxdb-5.png)

Save the changes and redeploy the flow.

![Deploy button in Node-RED](https://github.com/mattdear/temperature_transmitter/wiki/images/dev_guide/influxdb-6.png)

The client is now set-up to forward all readings it receives to InfluxDB.

## Step 5. Configure Simulated Raspberry Pi
Navigate to `[hosted_location]:4000/ui` in a browser to configure the simulated Raspberry Pi. Sign in with the default credentials.
Enter the desired transmitter information in the Site Configuration box.

![Pi simulator user interface](https://github.com/mattdear/temperature_transmitter/wiki/images/dev_guide/pi1_ui.png)

This Node-RED instance is now set-up. It will periodically transmit the values shown in the UI to the database.

### Optional
If it has not been disabled, the [dummy data transmitter](#raspberry-pi-2---dummy-data-transmitter) will also populate the database with random data.
Navigate to `[hosted_location]:4001` using the default credentials and disable the flow if this behaviour is not desired.

## Step 6. Grafana Datasource and Dashboards
Navigate to `[hosted_location]:3000` in a browser to configure the Grafana dashboards and datasource. Full steps available [here](https://github.com/mattdear/temperature_transmitter/wiki/Front-End#set-up).

---

# Active Deployment
Currently, a deployment of the system is live on **solent-devops1.uksouth.cloudapp.azure.com** as a demonstration. Each service of this deployment uses the default credentials and is unsecured. The services can be viewed through the following ports:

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

The system is comprised of 6 services designed to run on a bridged network.

![Docker Diagram](https://github.com/mattdear/temperature_transmitter/blob/docs/Docker%20Diagram/Docker%20Diagram.png)

## Raspberry Pi 1 - Raspberry Pi Simulation / Configuration
*Port: 4000*
### Description
This Node-RED container serves as an on-site controller for configuring physical sensors and transmitting their readings through a user interface. This interface is accessed through `[hosted_location]:4000/ui/`.

The flow for this container deploys automatically if run through the Docker Compose script.

More information about the flow and the interface can be found [here](https://github.com/mattdear/temperature_transmitter/wiki/Back-End#remote-site-flow).

## Raspberry Pi 2 - Dummy Data Transmitter
*Port: 4001*
### Description
This Node-RED container simulates messages from multiple sites and transmitters by looping over a pre-defined dictionary of sites and outputting MQTT messages containing randomised dummy data for testing purposes.

For more information about the design of this flow, see [here](https://github.com/mattdear/temperature_transmitter/wiki/Back-End#dummy-data-flow).

## MQTT Broker UI
*Port: 8161*
### Description
This container runs an ActiveMQ broker for managing the MQTT messages. Topics are generated automatically from the incoming messages. The site and transmitter name can be configured on the Raspberry Pi which will change the message topic accordingly.

The UI uses the default ActiveMQ credentials (user: 'admin'; password: 'admin') instead of the provided default credentials.

See [here](https://github.com/mattdear/temperature_transmitter/wiki/Communications#broker---activemq) for more information.

### Connecting to the Broker
Within the provided deployment script, the broker can receive messages on `http:\\broker:1883`. Alternatively it can be connected to externally through `[hosted_location]:1883`.

## MQTT Client
*Port: 1880*
### Description
This Node-RED instance reads all messages sent to the broker from the wildcard path `Arqiva/#`. The contents of these messages are then parsed and forwarded into InfluxDB. The site name and transmitter code are extracted from the path that each message was received from.

If latitude and longitude values are contained in the message, a geohash string is calculated and included before sending the data to the database. This geohash is used by Grafana to display the location of the readings on a map.

See [here](https://github.com/mattdear/temperature_transmitter/wiki/Communications#client---node-red) for more information.

## Database
*Port: 5000*
### Description
The Database container contains the InfluxDB instance that is the primary datastore for the system. It receives data as formatted JSON from the MQTT Client.

See [here](https://github.com/mattdear/temperature_transmitter/wiki/Communications#database---influxdb) for more information.

## Dashboard
*Port: 3000*
### Description
A container running a Grafana instance. Grafana is a dashboard provider which is used display the collected data in a user-friendly site.

For further detail on the provided Grafana instance, see [here](https://github.com/mattdear/temperature_transmitter/wiki/Front-End#grafana)

---

# Testing
A test plan was created to validate the operation of the system. This can be found [here](https://github.com/mattdear/temperature_transmitter/tree/dev/Test%20Plan). It is recommended to complete the test plan following set-up to confirm the system is correctly functioning.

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
The Node-RED instances and ActiveMQ can also be configured to use TLS encryption for securing the MQTT messages. Secure MQTT messages instead use port 8883.

## Other Improvements
Additional areas for improvement are:
- Generating Dashboards dynamically on Grafana
- Creating a Test Harness to automate the Test Plan