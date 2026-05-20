[Install Docker](https://wiki.crowncloud.net/index.php?How_to_Install_Docker_On_Ubuntu_26_04#Install+Docker)[Install Docker](https://wiki.crowncloud.net/index.php?How_to_Install_Docker_On_Ubuntu_26_04#Install+Docker)

Install Docker and Docker Compose using the apt package manager:

``apt install docker.io docker-compose -y``

Enable and start the Docker service immediately:

``systemctl enable --now docker``

Verify if Docker is active and running:

``systemctl status docker``

Output:

<img width="912" height="234" alt="image" src="https://github.com/user-attachments/assets/0af32c70-16de-4db6-890b-b4cb5285eb45" />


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

<img width="823" height="180" alt="image" src="https://github.com/user-attachments/assets/084f379f-4b20-4a5c-a36f-76728f80393a" />

🎉 Done! Docker is successfully installed and running on Ubuntu 26.04.