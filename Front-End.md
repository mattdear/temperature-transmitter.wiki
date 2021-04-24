# Grafana
The Grafana dashboards are responsive and dynamic, and have been tested on mobile and desktop devices. In the provided system, data is retrieved from the database through 'Flux' queries. See the [InfluxDB documentation](https://docs.influxdata.com/influxdb/v2.0/query-data/get-started/) for information on working with Flux.

## Set-up
The provided Grafana container requires some manual configuration before it can display data from the database. Firstly, the database must be [added as a datasource](#adding-a-data-source). Then the [provided dashboards](https://github.com/mattdear/temperature_transmitter/tree/dev/Grafana-setup/JSON-files) should be [imported](#importing-json-dashboards).

See the [developer guide](https://github.com/mattdear/temperature_transmitter/wiki/Developers-Guide#set-up) for information on starting the entire system (including the Grafana container).

### Adding a Data Source
1. Navigate to Grafana at `[hosted_location]:3000`. Sign in with the default credentials. Click 'Data Sources' in the sidebar select the 'Add data Sources' button.

![Data Source button location](https://github.com/mattdear/temperature_transmitter/wiki/images/front_end/data_source/figure1.png)

2. Select InfluxDB

![InfluxDB option](https://github.com/mattdear/temperature_transmitter/wiki/images/front_end/data_source/figure2.png)

3. If using the [provided deployment script](https://github.com/mattdear/temperature_transmitter/wiki/Developers-Guide#step-3--docker-compose), fill in the highlighted fields with the following values. Otherwise, enter the information for your own deployment. If some fields are not available, ensure `Flux` is set as the query language.

Field|Value|Notes
---|---|---
URL|`http://database:8086`|This is the local reference to the connected 'database' container.
User|\[Default Username\]|These credentials are the same as for logging into the Database.
Password|\[Default Password\]|These credentials are the same as for logging into the Database.
Organization|`Arqiva`|This is the default organisation in the provided database container.
Token|[Database Token]|See [here](https://github.com/mattdear/temperature_transmitter/wiki/Developers-Guide#step-4-configure-the-influxdb-connection) for instructions to obtain the token.
Default Bucket|`TransmitterPower`|-

![Data Source button location](https://github.com/mattdear/temperature_transmitter/wiki/images/front_end/data_source/figure3.png)

4. Save the changes. The Data Source is now configured.

### Importing JSON Dashboards
1. Navigate to Grafana at `[hosted_location]:3000`. Sign in with the default credentials and select 'Manage' under 'Dashboards' in the sidebar.

![Manage Dashboards button location](https://github.com/mattdear/temperature_transmitter/wiki/images/front_end/dashboards/figure1.png)

2. Select 'Import'.

![Import button](https://github.com/mattdear/temperature_transmitter/wiki/images/front_end/dashboards/figure2.png)

3. On the import page select 'Upload JSON file'. The JSON files for each dashboard are provided [here](https://github.com/mattdear/temperature_transmitter/tree/dev/Grafana-setup/JSON-files).

![Upload JSON button](https://github.com/mattdear/temperature_transmitter/wiki/images/front_end/dashboards/figure3.png)

4. Give your dashboard a Name (associated with the site) and select the InfluxDB Data Source (configured above), then select 'Import'.

![Upload JSON button](https://github.com/mattdear/temperature_transmitter/wiki/images/front_end/dashboards/figure4.png)

5. Repeat these steps for each dashboard.

## Provided Dashboards
The provided dashboards are available [here](https://github.com/mattdear/temperature_transmitter/tree/dev/Grafana-setup/JSON-files). There are two types of dashboard provided.

### ArqivaTempTransmitter
This dashboard serves as an overview of all sites. It includes a map panel that displays the most recent power level readings from each site.

### Site Dashboards
Also provided are several dashboards for individual sites. These show data displays for transmitters on the given site.

## Further Information
Further information on working with Grafana and creating custom dashboards can be found in the [official Grafana documentation](https://grafana.com/docs/).

# Wireframes
Initial wireframe designs for the provided dashboards can be found [here](https://github.com/mattdear/temperature_transmitter/wiki/Wireframes).
