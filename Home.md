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

## Starting the gps log via the web interface
* Open the web interface by entering IP.address.of.PFC:your_port in your browser. (e.g. 192.168.1.17:8080)
* Start logging by clicking "Start Logging". If you are using a Docker image with test data, the first processing will take about 1min, because the test data must be processed additionally. To display new data, the page must be reloaded.

## Frequent errors
**General:**
* The container only works on the PFC 750-8217 and requires FW18 patch 3 or higher.

**Regarding 1.3 Start the Docker container on the PFC 750-8217**
* Time and date of the PFC must be set correctly. (Can be changed via the WBM)
* IP forwarding must be activated. (see https://github.com/WAGO/docker-ipk for further information)
* If the root password is not "wago", it must be specified.
* Check the IP address of the host in the bridge network. If it is not 172.17.0.1 the optional parameter needs to be set.

**Regarding 1.4 Starting the gps log via the web interface**
* The web interface is only accessible via http and not via https
* The following error may occur when the application is started, and the bridge IP was entered incorrectly:

  
