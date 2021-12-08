# Setup Instructions 
Contact Arthur Dubrovskiy for Server Credentials at [arthur.dubrovskiy@mcgill.ca](arthur.dubrovskiy@mcgill.ca). <br>
To have the application set up and running on the VM, follow the following instructions: 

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

Make sure gunicorn is installed within backend pipenv environment 

Create a service file with the name of the service, which ensures that the backend runs with gunicorn which is found in the virtual environment for the backend. Look at ExecStart for the gunicorn command 

1. sudo nano /etc/systemd/system/myproject.service 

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
### Configure nginx (used same tutorial as above) 

Set up a server block in /etc/nginx/sites-available 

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
 
## Run Frontend, Backend, and NGINX 

The final step is to run the frontend, backend, and NGINX. 

### Frontend
1. ``` cd circuit-simulator-frontend ``` 
2. ``` gulp build & ``` to run the process in the background
### Backend
To run it manually, we use gunicorn which is a WSGI to run the backend:
1. ``` cd virtual-circuits-lab ```
2. ``` gunicorn --workers 5 --bind unix:virtual-circuits-lab.sock -m 007 app:app ```

What we do in the current implementation is run the backend as a linux service and pass the command to run it manually in the .service file.
### NGINX
Run the following commands to start or restart the nginx service:
* ``` sudo systemctl start nginx ```
* ```sudo systemctl stop nginx ```
* ```sudo systemctl restart nginx ```
# Bugs and Errors
1. We still have problems with the ngspice dependency:
2. 
# TODO
1. 