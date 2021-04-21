# Contents
1. [Requirements](#system)
2. [Set-up](#set-up)
3. [Grafana Information](#grafana-information)

---

# Requirements
Before the Raspberry Pi can be installed to site, it must first have Docker installed in order to run its own independent container.

A server on site must also be available to enable to raspberry Pi to connect to the local host and therefore send messages.

More information on this can be found in the [Developer Guide](https://github.com/mattdear/temperature_transmitter/wiki/Developer-Guide).

---

# Set-up
## Step 1. Install Raspberry Pi
The Raspberry Pi can now be installed to the relevant location and connected to the digital sensors that are used for the recording of temperature and flow rate.

## Step 2. Go to Configuration UI
With the hardware install you can now navigate to the configuration UI at `[local_host]:4000` 

## Step 3. Configure Site Information
At the configuration screen, there will be a collum of value which can me confiigured depending on:
- Site Name
- Transmitter Name
- Site Code
- Site Latitude
- Site Longitude
- Sensor Co-efficients
- Sensor Resistances
- Flow Rate

![Configure UI](images/user_guide/configure.png)

## Step 4. Dashboard
With the site now configured it will begin to read the data from the sensors and send this through the system. The visualisation of this can be found at  `[hosted_location]:3000`. This Will be the dashboard for any received data.

![Main Dashboard](images/user_guide/grafana-1.png)

---
# Grafana Information

##Power Levels
Here you can see the Power Levels of all the sites
![Power Levels](images/user_guide/grafana-2.png)

##Alerts
If any of the sites are recording a power level which is too high the alert will be displayed here.
![Power Levels](images/user_guide/grafana-3.png)

##Map
A map overview can be seen of all the sites, when hovering you will see the site code and most recent power level.
![Power Levels](images/user_guide/grafana-4.png)

##Site Information
A link to other site can be found here, which will lead to a page with more details on the site and respective transmitters.
![Power Levels](images/user_guide/grafana-5.png)

##Individual Site Information
Here you can see an example of the site information including the power level history and the current power level along with the current temperature out.
![Power Levels](images/user_guide/grafana-6.png)
