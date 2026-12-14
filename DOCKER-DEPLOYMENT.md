# Portfolio Docker deployment on Azure Ubuntu VM

This repository is a static HTML, CSS and JavaScript portfolio, served by NGINX (no Node/npm build required).

## 1. Clone
```bash
sudo apt update && sudo apt install -y git docker.io curl
sudo systemctl enable --now docker
git clone https://github.com/kriish2002/Portfolio.git
cd Portfolio
git fetch origin feature/docker-portfolio-deployment
git checkout feature/docker-portfolio-deployment
```

## 2. Build image
```bash
sudo docker build -t krishan-portfolio:v1 .
sudo docker images
```

## 3. Run on host port 8081
```bash
sudo docker run -d --name krishan-portfolio --restart unless-stopped -p 8081:80 krishan-portfolio:v1
sudo docker ps
curl -I http://localhost:8081
sudo docker logs krishan-portfolio
```
Expected: HTTP 200 response and a running container. NGINX serves the site's real index.html and relative assets. This does not change an existing NGINX container on port 8080.

## 4. Azure inbound network
Azure VM → Networking → Network settings → inbound port rule:
- Source: your own IP if appropriate (otherwise Internet only if you intend public access)
- Protocol TCP
- Destination port 8081
- Action Allow

Open `http://<VM_PUBLIC_IP>:8081` in your browser. Never copy a hardcoded IP if Azure has reassigned your VM's dynamic public IP.

## 5. Troubleshoot
```bash
sudo docker ps -a
sudo docker logs krishan-portfolio
sudo docker exec krishan-portfolio ls -la /usr/share/nginx/html/
curl -I http://127.0.0.1:8081
sudo ss -lntp | grep 8081
```
- Local curl 200 but browser not loading: verify Azure NSG, VM public IP, firewalls.
- Port already in use: choose another available host port, e.g. `-p 8082:80`, and allow it in NSG.
- CSS/images missing: inspect relative file paths and case sensitivity on Linux.
- File changes are not live: rebuild image and replace container.

## 6. Update deployment after code change
```bash
git pull
sudo docker build -t krishan-portfolio:v2 .
sudo docker stop krishan-portfolio
sudo docker rm krishan-portfolio
sudo docker run -d --name krishan-portfolio --restart unless-stopped -p 8081:80 krishan-portfolio:v2
```

Note: HTTPS requires domain and TLS reverse proxy; don't submit sensitive information over plain HTTP. VM and networking costs may apply.
