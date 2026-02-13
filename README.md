Static Site & Node App Hosting with Nginx and Docker

This guide demonstrates setting up Nginx on Ubuntu, serving static pages and Node.js apps, and managing Docker images and containers. The workflow is tested via VSCode SSH into VMware Ubuntu server.

Table of Contents

Environment Setup

Installing Nginx on Ubuntu

Serving a Base Page via Nginx

Docker Basics for Nginx and Node

Serving Static Sites via Dockerized Nginx

Managing Containers and Images

Cleaning Up

Environment Setup

VSCode connected to Ubuntu server via SSH inside VMware.

Folder structure:

docker_sample/
├─ ui-page-test/
├─ site/
├─ screenshots/
└─ README.md


Ensure Node.js and Docker are installed.

Installing Nginx on Ubuntu

Update system and install Nginx:

```
sudo apt update
sudo apt install nginx -y
```

Start and enable Nginx:

```
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```

Open browser to check default Nginx page:

http://<VM-IP>

![description](screenshots/settingup-nginx.png)


Base Page Setup

Copy your HTML site to the default Nginx folder:
```
sudo cp -r ~/docker_sample/site/* /var/www/html/
```

Reload Nginx:

```
sudo systemctl reload nginx
```

![description](screenshots/static-site-run.png)

![description](screenshots/static-site-hosting.png)

Docker Basics for Nginx and Node

List existing images and containers:


docker images
```
docker ps -a
```

Run a Node app container:

```
docker run -d --name node_app -p 3000:3000 docker-sample
```

Run an Nginx container for testing:
```
docker run -d --name nginx_test -p 8080:80 nginx:alpine
```

![description](screenshots/images-containers.png)


Serving Static Sites via Dockerized Nginx



```
docker rm -f ui_test_nginx  # remove old container if exists
docker run -d \
  --name ui_test_nginx \
  -p 8090:80 \
  -v ~/docker_sample/ui-page-test:/usr/share/nginx/html:ro \
  nginx:alpine

```


Check in browser:

http://<VM-IP>:8090


![description](screenshots/site-hosting-nginx.png)


![description](screenshots/run-site-container.png)


Managing Containers and Images
Stop a container
```
docker stop node_app
docker stop ui_test_nginx
docker stop nginx_site
```

Remove a container
```
docker rm node_app
docker rm ui_test_nginx
docker rm nginx_site
```

Remove an image
```
docker rmi docker-sample
```

List containers

Running containers:
```
docker ps
```

All containers (including stopped):
```
docker ps -a
```



Cleaning Up

Remove all containers and images in one command to free space:

```
docker rm -f node_app ui_test_nginx nova-nginx pipeline-app nginx_site
docker rmi -f docker-sample nginx:alpine nginx:latest pipeline-app:latest
```

This setup ensures your Node.js app and static site run on separate ports without conflicts, and old containers/images are safely removed.