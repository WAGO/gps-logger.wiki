> This wiki describes how the GPS logger can be installed on the WAGO 750-8217 mobile radio controller. The GPS coordinates are determined from the radio cell information of the connected cell towers. This requires a WAGO 750-8217 with FW 18 Patch3 or higher and a data connection to the internet.

# Quickstart

Short instructions for the direct start. In order to use the application, an OpenCelliD account is required, which can be used to access the cell parameter database. Docker must also be installed. If any errors occur during these steps, please refer to the following chapter with FAQs. 
## Generate OpenCelliD Access Token
* Calling the website https://opencellid.org/ to create an account (Free to use)
* After logging in, the token required for the application can be created under "API Access Tokens" via "Create Access Token". This token must be saved for the following steps
## Install Docker on the PFC 750-8217
* Install Docker according to the following instructions: https://github.com/WAGO/docker-ipk 
## Start the Docker container on the PFC 750-8217
* Establish an SSH connection to your PFC (prerequisite firmware 18 Patch3 or newer) e.g. with PuTTY.
* Use the following command in the command line (duration approx. 15 min):
     * The variables starting with **your_** must be adapted to your system (!)
     * Not all parameters are necessary

`docker run -d -v locationLog:/app/volume -p **your_port**:5000 -e OPENCELLID_KEY=**your_access_token** _-e ROOT_PWD=**your_root_password** -e BRIDGE_IP_HOST=**your_bridge_IP_host**--name **your_container_name** --restart=always_ wagoreichau/gps`

**The options have the following meaning:**

**-d**
Starts the container in the background.

**-v locationLog:/app/volume** 
Creates a folder through which data is exchanged between the host system and the container. The folder should not be renamed. (!)

**-p your_port:5000**
5000 is the port on which the web interface runs in the container. This is forwarded to your_port from the host system. Thus, you can reach the web interface via the IP of the PFC and your_port. For example, “your_port = 8080” leads to the following web address of the GUI: 192.168.1.17:8080

**-e OPENCELLID_KEY=your_access_token**
your_access_token is needed to convert the information of your cell tower into GPS coordinates. This must be requested via OpenCelliD.

**-e ROOT_PWD=your_root_password**
Is needed to get access to the host. Must be specified if the root password is not "wago"!

**-e BRIDGE_IP_HOST=your_bridge_IP_host**
Default: 172.17.0.1
If no changes have been made to the Docker network, the value does not need to be changed. To check, enter "docker network inspect bridge" and check the IP address under "name": "bridge" -> "gateway".

**--name your_container_name**
Herewith a name can be given to the container

**--restart=always**
If this option is added, the container will start automatically after reboot of the PFC.

**wagoreichau/gps**
Name of the docker image.

## Starting the GPS log via the web interface
* Open the web interface by entering IP.address.of.PFC:your_port in your browser. (e.g. 192.168.1.17:8080)
* Start logging by clicking "Start Logging". If you are using a Docker image with test data, the first processing will take about 1min, because the test data must be processed additionally. To display new data, the page must be reloaded.

## Frequent errors
**General**
* The container only works on the PFC 750-8217 and requires FW18 patch 3 or higher.

**Regarding 1.3 Start the Docker container on the PFC 750-8217**
* Time and date of the PFC must be set correctly. (Can be changed via the WBM)
* IP forwarding must be activated. (see https://github.com/WAGO/docker-ipk for further information)
* If the root password is not "wago", it must be specified.
* Check the IP address of the host in the bridge network. If it is not 172.17.0.1 the optional parameter needs to be set.

**Regarding 1.4 Starting the GPS log via the web interface**
* The web interface is only accessible via http and not via https
* The following error may occur when the application is started, and the bridge IP was entered incorrectly:

![](https://github.com/WAGO/gps-logger/blob/main/images/wiki/fault1.jpg)

# General
![](https://github.com/WAGO/gps-logger/blob/main/images/wiki/architectureOverview.png)
The Docker image is usable with the 750-8217 starting with FW18 Patch3. It converts the cell parameters of the connected cell tower into GPS coordinates. This is done using the API of OpenCelliD. The GPS data is stored locally with additional information (time, technology, range) and can be viewed via the container's web server. The container logs every 10s. The user interface can be viewed on devices in the same network as the 750-8217. To do this, the IP address of the PFC with the port for the container must be entered in the browser. (e.g. 192.168.1.17:8080)

![](https://github.com/WAGO/gps-logger/blob/main/images/wiki/graphicalExample.png)

wagoreichau/gps:latest		The actual version
wagoreichau/gps:X.X			Version X.X
wagoreichau/gps:X.X-example	Version X.X with example data points

## OpenCelliD
OpenCellID by Unwired Labs is a collaborative community project that collects GPS positions of cell towers and their corresponding location area identity.In April 2017, Markus Semm transferred maintainership of OpenCelliD.org to Unwired Labs, a geolocation service provider. More than 49,000 contributors are registered with OpenCellID, contributing more than 1 million new measurements every day on average to the OpenCellID database. As of August 21, 2017 the database contained 35.5 million unique cells and 2.1 billion unique measurements. OpenCellID publishes an aggregate data set of cell locations licensed under a Creative Commons Attribution-ShareAlike 4.0 International License with the intention of promoting free use and redistribution of the data. (https://en.wikipedia.org/wiki/OpenCellID)
 
**Important additions:**
Not for all cell towers there is a dataset in the database and therefore no GPS coordinate. The coverage is about 60-70%. Per day the first 50 requests for which there is no entry in OpenCelliD are automatically forwarded to the private database of Unwired Labs. This offers a better coverage of about 90%. The following chapter describes how the raw data looks like when there was no entry in the database.

## Display raw GPS data
If "/getJson" is added to the address for the web interface, the raw data can be viewed. These can be interpreted as follows:
Complete entry with determined GPS coordinate from OpenCelliD API:
{"date":"2021-01-29","lat":52.287748,"lon":8.926026,"range":718,"technology":"LTE","time":"17:43:00"}

OpenCelliD-API does not provide a coordinate for this radio cell, but there is a cellular connection:
{"date":"2021-01-29","lat":"","lon":"","range":"","technology":"LTE","time":"17:44:21"}

The PFC is not connected to any radio cell:
{"date":"2021-01-29","lat":"","lon":"","range":"","technology":"unknown","time":"18:01:12"}

# Further information for developer
## Endpoints

| Command         | Methods  | Parameter | Return values | Comment |
| --- | --- | --- | --- | --- |
| **/**           | GET  | - | The website for graphical evaluation and control | Provides the graphical user interface for browsers |
| **/startLog**   | GET  | - | Log started; Log already started; Error | Start the GPS log |
| **/stopLog**    | GET  | - | Log stopped; Log already stopped; Error | Stop the GPS log |
| **/logStatus**  | GET  | - | True; False                             | Actual log state |
| **/getJson**    | GET  | - | GPS datasets in JSON format: {"spots":[{"date": "YYYY-MM-DD", "lat": XX.XXXXXX, "lon": XX.XXXXXX, "range": XXX, "technology": "XXX", "time": "HH:MM:SS"}, {…}, …]} | Returns all GPS datasets (coordinate, time, range, net technology) |
| **/setJson**    | POST | The GPS data in JSON format (see /getJson) | Success; invalid format | Allows to overwrite the stored GPS data. The sent data will completely overwrite the existing ones |
| **/getJsonSize**  | GET  | - | Current memory usage: "stored points / max. allowed points". e.g.: "123/5000" | Gives information about the amount of datsets |
| **/shutdown**  | GET  | - | Shutting down | Shuts down the web server. This does not terminate Docker Container |
 
## Structure of the image
The folder structure is based on that of a Python Flask server.(app.py, static, templates) The "volumes" folder contains files that are shared with the host system. Under "script" are bash scripts which are used to start and stop the log. When the container is started, "app.py" is executed.

**ajaxRequest.js:**
Makes the requests to the web server and processes the responses.
When the page is loaded, it requests the GPS data, the current log status and the amount of data points. This data is used to populate the interface. All requests to the web server and processing of the response reside here. These are essentially events triggered by the buttons in the web interface.

**app.py:**
This file is the main script. It starts the web server and translates the Cell data into GPS data "App.py" creates the Flask server in a thread. 

![](https://github.com/WAGO/gps-logger/blob/main/images/wiki/acticityDiagramm.png)

When the log is started, the Cell data is converted into GPS data every 10s in another thread. Additionally it is checked if the GPS data has become too long. To convert the Cell data into GPS data, it is first determined from when the last GPS information is. All Cell data created later will be translated to GPS coordinates using the OpenCelliD API. The "cell.log" is then checked for its length and if necessary shortened to 100 logs. However, the cell log for the last GPS information is always retained.

**cell.log:**
The stored Cell data in JSON format. For example, the data looks like this:
{"date": "2021-01-29", "time": "17:43:00", "location": [{"cid": "13600002", "fallback_to_auto": "no", "lac": "45190", "mccmnc": "26202", "operator": "vodafone.de", "operator_identifier": "", "operator_short": "vodafone.de", "registration_mode": "auto", "signal_rssi": -74, "signal_strength": 48, "state": "registered_roaming", "technology": "LTE", "technology_selection": "auto"}]}
One line corresponds to one log entry.

**Dockerfile:**
Describes how to create the image from the files. The image is based on Python3. Further libraries are installed for this. Then the environment variables "ROOT_PWD", "BRIDGE_IP_HOST" and "OPENCELLID_KEY" are created and all other scripts are copied into the image.

**index.html:**
Provides the html framework for the website..

**jquery-3.5.1.min.js:**
Library for JS to make the requests to the web server, among other things.

**killCellLog.sh:**
Establishes an SSH connection to the host and finishes logging.
Establishes an SSH connection with ROOT_PWD and BRIDGE_IP_HOST. Then starts "logCell.sh" on the host.

**location.json:**
The saved GPS data in JSON format. For example, the data looks like this:
{"spots": [{"date": "2021-01-29", "lat": 52.287748, "lon": 8.926026, "range": 718, "technology": "LTE", "time": "17:43:00"}, {…}, …]}

**logCell.sh:**
Logs the cell data in 10s clock.
Calls "/etc/config-tools/config_mdmd-ng -n get json" in 10s cycle and adds the return with additional timestamp "cell.log".

**script.js:**
Builds mainly the map element with Leaflet. The individual map elements are created from the GPS data. (map, circles, markers, route). Also the events to show/hide and filter these elements are implemented here.
**startCellLog.sh:**
Establishes an SSH connection to the host and starts logging. Establishes an SSH connection with "ROOT_PWD" and "BRIDGE_IP_HOST". Then stops "logCell.sh" on the host.

**style.css:**
Describes the style of the website. Adjusts the website to 1280x800 size. Describes the grid of the website and other designs.



  
