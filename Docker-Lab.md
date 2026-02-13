Here’s a concise bulleted list of what you completed during this lab:

🔹 VM & Ubuntu Configuration

Deployed new Ubuntu Server VM: docker01

Configured static IP (10.0.5.12) using netplan (/etc/netplan/00-installer-config.yaml)

Updated:

/etc/hostname

/etc/hosts

cloud.cfg (to preserve hostname)

Set hostname to docker01-yourname

Configured DNS records and domain suffix

Created named sudo user and added to proper Ubuntu admin group

Disabled remote root SSH access

Verified SSH access from mgmt01 using hostname (not IP)

Elevated privileges using sudo -i

Verified external connectivity (pinged champlain.edu)

🔹 Docker Installation & Verification

Installed Docker (following DigitalOcean guide steps 1–3)

Verified Docker service is running (systemctl status docker)

Confirmed sudo user can run Docker and check version

Ran docker run hello-world

Explained container pull → image download → container execution → output → exit

🔹 Docker Compose

Installed Docker Compose

Verified version (docker-compose --version)

🔹 Container Testing & Kernel Observation

Pulled and ran Arch Linux container with custom echo message

Listed downloaded images (docker images)

Compared:

Host Ubuntu version & kernel

Container Ubuntu version & kernel

Observed shared host kernel (containers use host kernel, not their own)

🔹 Docker Web Application & Networking

Pulled and ran Python web application container

Researched docker run flags:

-d = detached mode (runs in background)

-P = publishes all exposed ports to random host ports

Identified dynamically assigned host port (PortX)

Allowed PortX through firewall

Verified web access from mgmt01 to docker01 via hostname + mapped port

Stopped test container

🔹 Dockerized WordPress (Docker Compose)

Created and configured docker-compose.yml for WordPress + database

Brought up multi-container application using docker-compose up

Accessed WordPress via hostname

Completed WordPress installation with course/name reference

🔹 Technical Reflection (Journal)

Documented:

Ubuntu networking & netplan configuration

Hostname persistence with cloud-init

Differences in Ubuntu sudo/admin groups vs Rocky

Frequently used Docker commands:

docker run

docker ps

docker images

docker stop

docker-compose up/down

systemctl status docker