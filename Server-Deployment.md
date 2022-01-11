# Setup Instructions 
You would have to ssh to andre@capstone.ece.mcgill.ca. Please make sure you are connected to the McGill VPN before doing so.

Contact Arthur Dubrovskiy for Server Credentials at [arthur.dubrovskiy@mcgill.ca](arthur.dubrovskiy@mcgill.ca). <br>
To have the application set up and running on the VM, follow the following instructions: 

# Initial steps
We initially followed this [link](https://youtu.be/goToXTC96Co) to set up the server's firewall, ssh keys, and to learn how to run gunicorn for the flask backend. We didn't configure environment variables though. 

## Install All Dependencies 

1. Clone frontend and backend repositories to VM in home directory  
a. git clone https://github.com/EDALab/circuit-simulator-frontend.git <br>
b. git clone https://github.com/EDALab/virtual-circuits-lab.git 

2. Install all python module dependencies with pipenv install 

3. Install Nginx (used https://ubuntu.com/tutorials/install-and-configure-nginx#1-overview)  

4. Install mongodb server on ubuntu (used https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/)  

We ran into an error with installing mongodb because an older version was installed. The solution was to sudo apt-get purge mongo* which got rid of all mongo package installations. Now it works. 

 

## Configuration 

Frontend: gulp build within the circuit-simulator-frontend directory and ensure it is running on port 5500. Now, the frontend should be running! 

Running the backend as a service (used https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-18-04)  

Make sure gunicorn is installed within backend pipenv environment. In other words, make sure that the gunicorn module is installed with pip for the flas backend. 

Create a service file with the name of the service, which ensures that the backend runs with gunicorn which is found in the virtual environment for the backend. Look at ExecStart for the gunicorn command 

1. sudo nano /etc/systemd/system/virtual-circuits-lab-backend.service 

Below is the service file for virtual-circuits-lab-backend.service: 

```[Unit] 

Description=Gunicorn instance to service virtual circuits lab backend 

After=network.target 

  

[Service] 

User=andre 

Group=www-data 

WorkingDirectory=/home/andre/virtual-circuits-lab 

Environment="PATH=/home/andre/.local/share/virtualenvs/virtual-circuits-lab-kTLLDwRl/bin:/usr/bin" 

ExecStart=/home/andre/.local/share/virtualenvs/virtual-circuits-lab-kTLLDwRl/bin/gunicorn --workers 5 --bind unix:virtual-circuits-lab.sock -m 007 app:app 

  

[Install] 

WantedBy=multi-user.target 
```
2. ``` sudo systemctl start virtual-circuits-lab-backend ```

3. ``` sudo systemctl enable virtual-circuits-lab-backend ```

4. ``` sudo systemctl status virtual-circuits-lab-backend ```

The above steps are to run the backend as a linux service, rather than manually as a standalone process on the OS that is always meant to run. 

### Configure nginx (used same tutorial as above) 

Set up a server block file in the following directory /etc/nginx/sites-available

```
server { 

        listen 80; 

        server_name 132.206.31.70; 

  

        location /subcircuit { 

                proxy_pass http://unix:/home/andre/virtual-circuits-lab/virtual-circuits-lab.sock; 

        } 

  

        location /static_simulator/Test { 

                proxy_pass http://unix:/home/andre/virtual-circuits-lab/virtual-circuits-lab.sock; 

        } 

  

        location /transient_simulator/Test { 

                proxy_pass http://unix:/home/andre/virtual-circuits-lab/virtual-circuits-lab.sock; 

        } 

  

        location / { 

                proxy_pass http://localhost:5500; 

                include /etc/nginx/proxy_params; 

                proxy_redirect off; 

        } 

} 
```
Explanation of the ngninx server block above:
The server listens on port 80 of `132.206.31.70` for external and internal incoming requests as seen by the first two lines in the server block. For the "/subcircuit", "/static_simulator/Test", and "/transient_simulator/Test" endpoints, nginx forwards the requests to the backend service. Otherwise, for all requests with the following endpoint of "/", the requests are forwarded to the frontend by nginx.

## Run Frontend, Backend, and NGINX 

The final step is to run the frontend, backend, and NGINX. 

### Frontend
1. ``` cd circuit-simulator-frontend ``` 
2. ``` gulp build & ``` to run the process in the background
### Backend
To run it manually, we use gunicorn which is a WSGI to run the backend:
1. ``` cd virtual-circuits-lab ```
2. ``` gunicorn --w 5 --b 0.0.0.0:8000 app:app ```

What we do in the current implementation is run the backend as a linux service by running "sudo systemctl start virtual-circuits-lab-backend", which invokes the .service file, and specifically, the gunicorn command in that service file. If you want to edit the gunicorn command in the service file to change the number of workers used, you can edit the .service file and then issue "sudo systemctl restart virtual-circuits-lab-backend" command. 

### NGINX
Run the following commands to start or restart the nginx service:
* ``` sudo systemctl start nginx ```
* ```sudo systemctl stop nginx ```
* ```sudo systemctl restart nginx ```


# Architecture
![](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/architecture.png)'

* Client (web browser): Goes to server IP (http://132.206.31.70/ automatically on port 80) on their browser and sees frontend and can drag and drop circuit parts onto grid and run simulations 

* NGINX : Reverse proxy running on port 80, which forwards client requests to appropriate process, I.e., frontend or backend.  

* Flask Backend (runs as linux service): Gunicorn WSGI HTTP server that accepts all REST endpoint requests redirected from NGINX that originate from the frontend process 

# Clean Restart of Application when New Changes Have Been Pushed
For frontend changes:
1.  `cd circuit-simulator-frontend`
2. `git pull` the latest changes 
3. rerun `gulp build`

For backend changes:
1. `cd virtual-circuits-lab`   
2. `git pull` the latest changes
3. restart backend service  using ``` sudo systemctl restart virtual-circuits-lab-backend ```
4. check status of service using ``` sudo systemctl status virtual-circuits-lab-backend ```

No need to restart nginx if configured correctly.

# Work Session Documentation + Bugs and Errors
Below are the documented work sessions we had to deploy the application to the server/VM. We have encountered some bugs and errors, some of which have been resolved and others that are yet to be resolved.
### October 20
We started on the initial server deployment setup based off of a youtube [tutorial](https://youtu.be/goToXTC96Co).

Steps: 

1. sudo apt update && sudo apt upgrade 

2. hostnamectl set-hostname capstone-server 

3. nano /etc/hosts 
 
We set up ssh keys, and the firewall. We still need to set up config file for environment variables. 

Error while trying to run flask app: <br>
![serverSetupNoteFlaskRun](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/serverSetupNoteFlaskRun.png)

Error installing nginx: <br>
![Error installing nginx](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/serverSetupNotesNginxNotWorking.png)

### October 24
Error we got when trying to run nginx: <br>
![Error we got when trying to run nginx](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/serverSetupNotesnginx.png)
Fix: Change ownership of the file to be able to edit /etc/nginx/sites-enabled/default and comment out the line “listen [::]:80 default_server;”  

The error message indicates that the service is trying to start on IPv6 address “[::]:80” and failed due to unsupported address family. It means, the machine does not have an IPv6 address set. 

Restart nginx server: ``` sudo systemctl restart nginx ```

Run sudo nginx –t to test out nginx conf file and see if error persists. sudo nginx -t should test all files and return errors and warnings locations <br>


If you try to run nginx with “sudo nginx” and get back the error saying “bind() to 0.0.0.0:80 failed (98: address already in use)”, then run ``` ps -ef | grep nginx ``` and kill the nginx master process using its pid with ``` sudo kill [pid] ```. Rerun “sudo nginx” and it should work now.  

 

Everytime tutorial(s) say to run ``` sudo systemctl restart nginx ```, the terminal will tell you it failed because address already in use (error mentioned in above paragraph), so to circumvent it, you first have to do the ```ps –ef ```  command and kill the process and THEN run the restart command.  

 

### October 28
Fixing libngspice missing library Worksession 10/28/2021: (Links to rmmbr what we did so we can document it) 

https://pyspice.fabrice-salvaire.fr/releases/v1.6/installation.html 

https://stackoverflow.com/questions/61981689/oserror-cannot-load-library-libngspice-so 

https://packages.ubuntu.com/search?suite=default&section=all&arch=any&keywords=libngspice&searchon=names 

https://ubuntu.pkgs.org/20.04/ubuntu-universe-arm64/libngspice0-dev_31.3-2_arm64.deb.html 

https://www.devmanuals.net/install/ubuntu/ubuntu-20-04-focal-fossa/installing-libngspice0-dev-on-ubuntu20-04.html 

 

Installed libngspice0 using sudo apt install and renamed it to libngspice to match the name of the library that is missing in the error message that running the backend produced for us on the server. 

Need to find the location to place this library in  
### November 1
![ngspice bug](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/documentationBugs.png)
We went to the filepath in the error message stack trace: which was …. ngspice/Shared.py bc it was loading the library using variable self.library_path 

And checked out what the library_path was initialized to by adding a print statement to see the final product for the filepath, so that we could place our file, libngspice.so, in that filepath 

Turns out, the filepath it is looking in is the current directory that is same as Shared.py, for the file called libngspice.so 

So we are moving libngspice.so to this directory: ~/.local/share/virtualenvs/virtual-circuits-lab-kTLLDwRl/lib/python3.7/site-packages/PySpice/Spice/NgSpice 

 

This did not work. 

 

Next,  

We tried following the steps outlined in this github [issue](https://github.com/FabriceSalvaire/PySpice/issues/234) 

We had already installed ngspice using the instructions from the pyspice documentation (which was incomplete)  

 

Didn't work, so we tried, based on these forums: 

https://pyspice.discourse.group/t/oserror-cannot-load-library-libngspice-so/37/3 

https://pyspice.discourse.group/t/linux-installation-of-libngspice/84/3 

 

(2nd one specifically) post by cyber-g which had instructions to install libngspice0-dev, not just simply libngspice0, but after installing it using sudo apt install, we cldnt find libngspice0.so on the server  

 

Downgraded libngspice0 from 35 to 32.2 using ``` sudo dpkg -i libngspice0_32.2+ds-1_amd64.deb ```
### November 10, 12 & 15
We thought we fixed the ngspice dependency issue:

•	We ensured that ngspise is installed using : sudo apt install ngspice

•	We ran the command ngspice to see that it works

•	We went into virtualenvs site-packages, go into PySpice, vim Simulation.py, found the class CircuitSimulator, in which he changed in the else block, change ngspice-shared to ngspice-subprocess

Used this tutorial to set up a service: https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-18-04

Added something to try and handle ngspice dependency in .service file:
•	Added /usr/bin to path in virtual-circuits-lab-backend.service because it contains the ngspice executable which is a dependency of our application

Below you can see the updated service file
```
[Unit]
Description=Gunicorn instance to service virtual circuits lab backend
After=network.target
 
[Service]
User=andre
Group=www-data
WorkingDirectory=/home/andre/virtual-circuits-lab
Environment="PATH=/home/andre/.local/share/virtualenvs/virtual-circuits-lab-kTLLDwRl/bin:/usr/bin"
ExecStart=/home/andre/.local/share/virtualenvs/virtual-circuits-lab-kTLLDwRl/bin/gunicorn --workers 5 --bind unix:virtual-circuits-lab.sock -m 007 app:app
 
[Install]
WantedBy=multi-user.target
```
Then we got the following Bug: <br>
![Backend bug](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/serverdeploymentbugfixnginx.png) 
### November 16: Comparing Simulations of Circuit Simulator Running Locally vs. on Server
At VM IP address:  

After 1st request to simulate, frontend displays the following: 

 ![](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/Nov16VM1.png)

And backend displays the following: 
 ![](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/Nov16VM2.png)
 

Then, after pressing on simulate button a 2nd time, frontend displays the following: 
 ![](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/Nov16VM3.png)
 

 

And the backend displays the following: 
 ![](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/Nov16VM4.png)
 

Locally running simulation on same circuit: 

After 1st request to simulate, frontend displays the following: 

![](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/Nov16Local1.png)

And backend displays the following: 

![](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/Nov16Local2.png)


Then, after pressing on simulate button a 2nd time, frontend displays the following: 

![](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/Nov16Local3.png) 

And the backend displays the following: 

![](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/Nov16Local4.png)


Now, AC version of this circuit, aka just using AC voltage source 

At VM IP address: 

For the first simulation request with ac voltage source, nothing appears on the screen until the play button is pressed for the second time 

![](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/Nov16VM_AC1.png)

Meanwhile in the backend: 

![](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/Nov16VM_AC2.png)

Localhost: 

For first simulation request w/ ac voltage source, nothing appeared on the screen  

Then upon 2nd simulation request: this appears 

 ![](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/Nov16Local_AC1.png)

Meanwhile, backend looks like:  
![](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/Nov16Local_AC2.png)
### November 26
opSimulation using diode: inside subcirucit: error creating diode element 1N418 
![](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/nov26.png)
  

Outside of subcircuit: we just see repeatedly the msg: the results of this simulation will be shown here when finished – not even an alert for 500 internal server error 

Simulation using resistors/capacitors, simple stuff: internal server error – always due to the msg: vv_1 is a shorted vsrc, then click second time and it works  

 

Simulation using BJTs: inside subcircuit: error creating bjt element 2n222a 

![](https://github.com/EDALab/circuit-simulator-frontend/blob/master/DocumentationScreenshots/nov26_2.png)

The errors of the form "error creating [name] element [filename for the library file that determines how the element is simulated]" would pop up occasionally. When an element is used in simulation, its corresponding lib file is pulled up and used to simulate it according to modeling assumptions about its behavior and specs that the simulator uses - the lib file name is sent from frontend to backend along with other component information. Upon asking previous team (Team 1), we  were told this issue is due to having to change the incoming element file names from frontend to match the filename formats used and searched for in the backend (mainly, changing capitalization of the filename sent from frontend to backend to identify the lib file so that the file name being searched would match what existed in the backend). It is a weird behavior/relic from the previous team's code that we did not refactor and clean up completely - we fixed it by processing the filenames sent from frontend to match what existed in the backend by changing the capitalizations in the backend once it received the filename information from the frontend. 

# TODO
There are still some things we would have liked to implement in our server deployment, that we were not able to do or did not have the time to do. We outline them below for the future team to continue:

1. Fix libngspice dependency issue (somewhat fixed, still buggy).

2. Make sure frontend is always running (currently manually running). Backend is already running as a service.

3. Set up config variables that are dependent on runtime environment (because Frontend has hardcoded URLs for sending requests to backend that are not decided based on environment variables at runtime)