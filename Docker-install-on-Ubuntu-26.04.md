[Install Docker](https://wiki.crowncloud.net/index.php?How_to_Install_Docker_On_Ubuntu_26_04#Install+Docker)[Install Docker](https://wiki.crowncloud.net/index.php?How_to_Install_Docker_On_Ubuntu_26_04#Install+Docker)

Install Docker and Docker Compose using the apt package manager:

``apt install docker.io docker-compose -y``

Enable and start the Docker service immediately:

``systemctl enable --now docker``

Verify if Docker is active and running:

``systemctl status docker``

Output:

`● docker.service - Docker Application Container Engine`
     `Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; preset: enabled)`
     `Active: active (running) since Wed 2026-05-20 09:30:23 -03; 1h 16min ago`
 `Invocation: d3aa43cc1bf145f5949c25f10122b61a`
`TriggeredBy: ● docker.socket`
       `Docs: https://docs.docker.com`
   `Main PID: 362 (dockerd)`
      `Tasks: 16`
     `Memory: 79.2M (peak: 197M)`
        `CPU: 46.888s`
     `CGroup: /system.slice/docker.service`
             `└─362 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock`

<img width="912" height="239" alt="image" src="https://github.com/user-attachments/assets/6f69e159-92a9-47c6-ab63-a55309783aea" />


[Create Docker Group](https://wiki.crowncloud.net/index.php?How_to_Install_Docker_On_Ubuntu_26_04#Create+Docker+Group)[Create Docker Group](https://wiki.crowncloud.net/index.php?How_to_Install_Docker_On_Ubuntu_26_04#Create+Docker+Group)

To manage Docker as a non-root user, create a docker group:

``groupadd docker``

Add your user to the docker group:

``usermod -aG docker $USER``

****If adding a different user, replace $USER with the actual username.****

Check the installed Docker version:

``docker --version``

Output:

``Docker version 29.1.3, build 29.1.3-0ubuntu4.1``

[Test Docker Installation](https://wiki.crowncloud.net/index.php?How_to_Install_Docker_On_Ubuntu_26_04#Test+Docker+Installation)[Test Docker Installation](https://wiki.crowncloud.net/index.php?How_to_Install_Docker_On_Ubuntu_26_04#Test+Docker+Installation)

Run the hello-world test container:

`docker run hello-world`

Output:

