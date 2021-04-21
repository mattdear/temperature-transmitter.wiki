# Contents
1. [Requirements](#system)
2. [Set-up](#set-up)
3. [Grafana Information](#grafana-information)

---

# Requirements
- Raspberry Pi 3 Model B+
- Download of Ubuntu Core 20

---

# Set-up
## Step 1. Preparing the Raspberry Pi
1. Install and configure Ubuntu Core 20 - Full instructions on how to do this can be found here [Ubuntu Core](https://ubuntu.com/core/docs/uc20/install)
2. Install Node-Red using the following command `sudo snap install node-red`
3. Set the static IP on the device or on DHCP
4. Reboot the device and browse to the assigned `[hosted_location]:1880`
5. Import the Node-Red flows.json

## Step 2 Physical install of Raspberry Pi
The Raspberry Pi can now be installed to the relevant location and connected to the digital sensors that are used for the recording of temperature and flow rate.

## Step 3. Go to Configuration UI
With the hardware install you can now navigate to the configuration UI at `[hosted_location]:1880/ui` 

## Step 4. Configure Site Information
At the configuration screen, there will be a column of value which can me configured depending on:
- Site Name
- Transmitter Name
- Site Code
- Site Latitude
- Site Longitude
- Sensor Co-efficient
- Sensor Resistances
- Flow Rate

![Configure UI](images/user_guide/configure.png)

## Step 5. Dashboard
With the site now configured it will begin to read the data from the sensors and send this through the system. The visualisation of this can be found at  `IP Address:3000`. This Will be the dashboard for any received data.

![Main Dashboard](images/user_guide/grafana-1.png)

---

# Grafana Information
## Power Levels
Here you can see the Power Levels of all the sites.  
![Power Levels](images/user_guide/grafana-2.png)

## Alerts
If any of the sites are recording a power level which is too high the alert will be displayed here.  
![Power Levels](images/user_guide/grafana-3.png)

## Map
A map overview can be seen of all the sites, when hovering you will see the site code and most recent power level.  
![Power Levels](images/user_guide/grafana-4.png)

## Site Information
A link to other site can be found here, which will lead to a page with more details on the site and respective transmitters.  
![Power Levels](images/user_guide/grafana-5.png)

## Individual Site Information
Here you can see an example of the site information including the power level history and the current power level along with the current temperature out.  
![Power Levels](images/user_guide/grafana-6.png)
