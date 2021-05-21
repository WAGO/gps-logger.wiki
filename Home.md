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
The Docker image is usable with the 750-8217 starting with FW18 Patch3. It converts the cell parameters of the connected cell tower into GPS coordinates. This is done using the API of OpenCelliD. The GPS data is stored locally with additional information (time, technology, range) and can be viewed via the container's web server. The container logs every 10s. The user interface can be viewed on devices in the same network as the 750-8217. To do this, the IP address of the PFC with the port for the container must be entered in the browser. (e.g. 192.168.1.17:8080)

wagoreichau/gps:latest		The actual version
wagoreichau/gps:X.X			Version X.X
wagoreichau/gps:X.X-example	Version X.X with example data points

## OpenCelliD
OpenCellID by Unwired Labs is a collaborative community project that collects GPS positions of cell towers and their corresponding location area identity.In April 2017, Markus Semm transferred maintainership of OpenCelliD.org to Unwired Labs, a geolocation service provider. More than 49,000 contributors are registered with OpenCellID, contributing more than 1 million new measurements every day on average to the OpenCellID database. As of August 21, 2017 the database contained 35.5 million unique cells and 2.1 billion unique measurements. OpenCellID publishes an aggregate data set of cell locations licensed under a Creative Commons Attribution-ShareAlike 4.0 International License with the intention of promoting free use and redistribution of the data. (https://en.wikipedia.org/wiki/OpenCellID)
 
**Important additions:**
Not for all cell towers there is a dataset in the database and therefore no GPS coordinate. The coverage is about 60-70%. Per day the first 50 requests for which there is no entry in OpenCelliD are automatically forwarded to the private database of Unwired Labs. This offers a better coverage of about 90%. The following chapter describes how the raw data looks like when there was no entry in the database.

##Display raw GPS data
If "/getJson" is added to the address for the web interface, the raw data can be viewed. These can be interpreted as follows:
Complete entry with determined GPS coordinate from OpenCelliD API:
{"date":"2021-01-29","lat":52.287748,"lon":8.926026,"range":718,"technology":"LTE","time":"17:43:00"}

OpenCelliD-API does not provide a coordinate for this radio cell, but there is a cellular connection:
{"date":"2021-01-29","lat":"","lon":"","range":"","technology":"LTE","time":"17:44:21"}

The PFC is not connected to any radio cell:
{"date":"2021-01-29","lat":"","lon":"","range":"","technology":"unknown","time":"18:01:12"}


  
