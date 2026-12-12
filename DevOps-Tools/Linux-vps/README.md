# Linux VPS – Complete Learning Guide

## 1. Linux VPS Kya Hai?

**VPS (Virtual Private Server)** ek virtual server hota hai jo physical server ke resources ko virtual machines mein divide karke provide kiya jata hai.

Linux VPS mein Linux operating system install hota hai, jise hum remotely SSH ke through access aur manage kar sakte hain.

Developers VPS ka use websites, backend APIs, databases, Docker containers aur doosri applications host karne ke liye karte hain.

### VPS Se Kya Kar Sakte Hain?

- React aur Next.js applications deploy karna.
- Node.js aur Hono.js backend host karna.
- PostgreSQL aur MySQL databases run karna.
- MongoDB aur Redis deploy karna.
- Docker containers run karna.
- Nginx reverse proxy configure karna.
- SSL certificates install karna.
- Domain aur subdomains configure karna.
- Background workers run karna.
- Automated backups manage karna.
- Multiple applications ek server par host karna.

### VPS Architecture

```text
             Internet
                 |
                 v
              Domain
                 |
                 v
              VPS IP
                 |
                 v
             Linux VPS
                 |
          -----------------
          |       |       |
          v       v       v
        Nginx   Node.js  Database
                 |
                 v
             Application
```

---

# 2. VPS vs Shared Hosting vs Dedicated Server

| Feature | Shared Hosting | VPS | Dedicated Server |
|---|---|---|---|
| Resources | Shared | Virtual allocated resources | Entire physical server |
| Root Access | Usually limited | Usually available | Available |
| Performance | Shared environment | More control | High control |
| Custom Software | Limited | Supported | Supported |
| Scalability | Limited | Flexible | Hardware-dependent |
| Cost | Low | Medium | High |

### VPS Ka Faida

VPS par aapko root ya sudo access mil sakta hai.

Iska matlab aap:

- Packages install kar sakte hain.
- Services configure kar sakte hain.
- Firewall manage kar sakte hain.
- Custom software deploy kar sakte hain.
- Multiple applications run kar sakte hain.

---

# 3. Linux Distributions

VPS par different Linux distributions use ki ja sakti hain.

Popular distributions:

| Distribution | Usage |
|---|---|
| Ubuntu Server | Web hosting and application deployment |
| Debian | Stable server environments |
| AlmaLinux | Enterprise Linux environments |
| Rocky Linux | Enterprise server environments |
| Fedora Server | Modern Linux server technologies |

### Recommended Distribution

Beginners aur Node.js developers ke liye Ubuntu Server ek practical starting point hai.

---

# 4. VPS Purchase Karne Se Pehle

VPS select karte waqt ye specifications consider karein:

### CPU

CPU server ki processing capacity determine karta hai.

### RAM

RAM applications aur services ke runtime memory requirements handle karti hai.

### Storage

Storage mein operating system, application files, databases aur logs store hote hain.

### Bandwidth

Bandwidth network traffic aur data transfer capacity se related hoti hai.

### Example VPS Configuration

```text
CPU: 2 vCPU
RAM: 4 GB
Storage: 80 GB SSD
OS: Ubuntu Server
Network: Public IPv4
```

Ye sirf example configuration hai. Actual requirements application workload par depend karti hain.

---

# 5. VPS Se SSH Connection

SSH ka full form **Secure Shell** hai.

SSH remote Linux server ko securely access aur manage karne ke liye use hota hai.

### SSH Connection

```bash
ssh root@YOUR_SERVER_IP
```

Example:

```bash
ssh root@192.0.2.10
```

Yahan `192.0.2.10` example IP address hai.

### Custom SSH Port

```bash
ssh -p 2222 root@YOUR_SERVER_IP
```

### SSH Key Generate Karna

Apne local computer par:

```bash
ssh-keygen -t ed25519 -C "my-vps-key"
```

Public key display karein:

```bash
cat ~/.ssh/id_ed25519.pub
```

Public key VPS ke `authorized_keys` file mein add karein.

### SSH Key Se Connect Karna

```bash
ssh -i ~/.ssh/id_ed25519 username@YOUR_SERVER_IP
```

**Important:** Private SSH key kisi ke saath share nahi karni chahiye.

---

# 6. Basic Linux Commands

Linux server manage karne ke liye terminal commands samajhna zaroori hai.

## Current Directory

```bash
pwd
```

## Files List

```bash
ls
```

Hidden files:

```bash
ls -la
```

## Directory Change

```bash
cd /var/www
```

## Directory Create

```bash
mkdir my-project
```

## File Create

```bash
touch index.js
```

## File Read

```bash
cat index.js
```

## File Edit

```bash
nano index.js
```

## File Copy

```bash
cp source.txt destination.txt
```

## File Move

```bash
mv old.txt new.txt
```

## File Delete

```bash
rm file.txt
```

## Directory Delete

```bash
rm -r folder
```

**Warning:** `rm -rf` bohat powerful command hai. Isay use karne se pehle path carefully check karein.

---

# 7. Linux File System Structure

Linux mein files aur directories ek hierarchical structure mein organized hoti hain.

```text
/
|
|--- bin/
|--- boot/
|--- dev/
|--- etc/
|--- home/
|--- lib/
|--- opt/
|--- root/
|--- run/
|--- srv/
|--- tmp/
|--- usr/
|--- var/
|      |
|      |--- log/
|      |--- www/
|      |--- lib/
|      |--- cache/
|
|--- mnt/
```

### Important Directories

| Directory | Purpose |
|---|---|
| `/` | Root directory |
| `/home` | Normal users ke home directories |
| `/root` | Root user ka home |
| `/etc` | System configuration |
| `/var` | Variable data and logs |
| `/var/log` | System logs |
| `/var/www` | Common web application directory |
| `/tmp` | Temporary files |
| `/usr` | User-space programs and libraries |
| `/opt` | Optional application software |
| `/etc/nginx` | Nginx configuration |

---

# 8. Linux Users and Permissions

Linux multi-user operating system hai.

Har user aur group ke paas specific permissions hoti hain.

### Current User

```bash
whoami
```

### Users List

```bash
cat /etc/passwd
```

### Create User

```bash
sudo adduser deploy
```

### Sudo Group Mein Add Karna

Ubuntu:

```bash
sudo usermod -aG sudo deploy
```

### File Permissions

Linux permissions ke three basic types hain:

| Permission | Meaning | Numeric Value |
|---|---|---|
| Read | File read karna | 4 |
| Write | File modify karna | 2 |
| Execute | File execute karna | 1 |

### chmod Example

```bash
chmod 755 script.sh
```

### Owner Change

```bash
sudo chown deploy:deploy app.js
```

### Recursive Ownership

```bash
sudo chown -R deploy:deploy /var/www/my-app
```

**Important:** Production directories ko unnecessarily `777` permission na dein.

---

# 9. Ubuntu Server Update

VPS setup ke baad system packages update karna chahiye.

```bash
sudo apt update
```

Installed packages upgrade:

```bash
sudo apt upgrade -y
```

Unused packages remove:

```bash
sudo apt autoremove -y
```

### Ubuntu Version

```bash
lsb_release -a
```

### Kernel Version

```bash
uname -r
```

---

# 10. Linux System Monitoring

Server resources monitor karna important hai.

### CPU and Processes

```bash
top
```

Alternative:

```bash
htop
```

Install:

```bash
sudo apt install htop -y
```

### RAM Usage

```bash
free -h
```

### Disk Usage

```bash
df -h
```

### Directory Size

```bash
du -sh /var/www/my-app
```

### Running Processes

```bash
ps aux
```

### Specific Port Check

```bash
sudo ss -tulpn
```

### Network Information

```bash
ip addr
```

---

# 11. Linux Services – systemd

Linux servers par background services ko manage karne ke liye systemd commonly use hota hai.

### Service Status

```bash
sudo systemctl status nginx
```

### Start Service

```bash
sudo systemctl start nginx
```

### Stop Service

```bash
sudo systemctl stop nginx
```

### Restart Service

```bash
sudo systemctl restart nginx
```

### Enable on Boot

```bash
sudo systemctl enable nginx
```

### Disable on Boot

```bash
sudo systemctl disable nginx
```

### Service Logs

```bash
sudo journalctl -u nginx
```

Latest logs:

```bash
sudo journalctl -u nginx -f
```

---

# 12. Linux Firewall – UFW

UFW ka full form **Uncomplicated Firewall** hai.

Ye Ubuntu par firewall rules manage karne ke liye use hota hai.

### Install

```bash
sudo apt install ufw -y
```

### SSH Allow

```bash
sudo ufw allow OpenSSH
```

Agar SSH custom port par hai to us port ko explicitly allow karein.

### HTTP Allow

```bash
sudo ufw allow 80/tcp
```

### HTTPS Allow

```bash
sudo ufw allow 443/tcp
```

### Firewall Enable

```bash
sudo ufw enable
```

### Firewall Status

```bash
sudo ufw status verbose
```

**Important:** SSH access allow aur verify kiye baghair firewall enable na karein, warna server se lock out ho sakte hain.

---

# 13. Nginx – Web Server and Reverse Proxy

## Nginx Kya Hai?

Nginx ek high-performance web server aur reverse proxy hai.

VPS par Node.js applications ke saamne Nginx use karna common practice hai.

### Nginx Responsibilities

- Incoming HTTP requests receive karna.
- HTTPS connections handle karna.
- Reverse proxy provide karna.
- Static files serve karna.
- Multiple applications ko route karna.
- Load balancing.
- Request forwarding.

### Install Nginx

```bash
sudo apt update

sudo apt install nginx -y
```

### Start Nginx

```bash
sudo systemctl start nginx
```

### Enable Nginx

```bash
sudo systemctl enable nginx
```

### Check Status

```bash
sudo systemctl status nginx
```

### Nginx Default Configuration

```text
/etc/nginx/
|
|--- nginx.conf
|
|--- sites-available/
|
|--- sites-enabled/
|
|--- snippets/
```

### Reverse Proxy Configuration

Suppose Node.js application port `3000` par run ho rahi hai.

Configuration file:

```bash
sudo nano /etc/nginx/sites-available/my-app
```

Configuration:

```nginx
server {
    listen 80;

    server_name example.com www.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For
            $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto
            $scheme;
    }
}
```

Enable configuration:

```bash
sudo ln -s /etc/nginx/sites-available/my-app \
/etc/nginx/sites-enabled/
```

Configuration test:

```bash
sudo nginx -t
```

Reload:

```bash
sudo systemctl reload nginx
```

Ab domain ki HTTP requests Nginx ke through Node.js application tak forward hongi.

---

# 14. Node.js VPS Par Install Karna

Node.js backend applications deploy karne ke liye Node.js runtime install karna hota hai.

### Recommended Method: Node Version Manager (NVM)

NVM install karne ke liye official installation instructions follow karein:

https://github.com/nvm-sh/nvm

Terminal restart karne ke baad:

```bash
nvm install --lts
```

Current version:

```bash
node -v
```

NPM version:

```bash
npm -v
```

### Project Clone

```bash
git clone YOUR_REPOSITORY_URL
```

Project directory:

```bash
cd your-project
```

Dependencies:

```bash
npm install
```

Build:

```bash
npm run build
```

Start:

```bash
npm start
```

---

# 15. PM2 – Process Manager

## PM2 Kya Hai?

PM2 Node.js applications ko background mein run aur manage karne ke liye process manager hai.

### Install

```bash
npm install -g pm2
```

### Application Start

```bash
pm2 start dist/index.js --name my-api
```

### Process List

```bash
pm2 list
```

### Logs

```bash
pm2 logs my-api
```

### Restart

```bash
pm2 restart my-api
```

### Stop

```bash
pm2 stop my-api
```

### Delete

```bash
pm2 delete my-api
```

### Monitoring

```bash
pm2 monit
```

### Startup Configuration

```bash
pm2 startup
```

PM2 jo command generate kare usay execute karein.

### Save Process List

```bash
pm2 save
```

Is se configured processes server restart hone ke baad restore ho sakte hain.

---

# 16. PostgreSQL VPS Par Install Karna

PostgreSQL ek relational database management system hai.

### Install

```bash
sudo apt update

sudo apt install postgresql postgresql-contrib -y
```

### Check Status

```bash
sudo systemctl status postgresql
```

### PostgreSQL Shell

```bash
sudo -u postgres psql
```

### Database Create

```sql
CREATE DATABASE myapp;
```

### User Create

```sql
CREATE USER appuser WITH PASSWORD 'strong-password';
```

### Database Permissions

```sql
GRANT ALL PRIVILEGES ON DATABASE myapp TO appuser;
```

PostgreSQL ke newer versions mein schema permissions bhi configure karni par sakti hain:

```sql
\c myapp

GRANT USAGE, CREATE ON SCHEMA public TO appuser;
```

### Exit

```sql
\q
```

### Connection String

```env
DATABASE_URL="postgresql://appuser:strong-password@localhost:5432/myapp"
```

**Security:** PostgreSQL ko public internet par expose na karein. Application aur database same VPS par hon to localhost connection use karein.

---

# 17. MySQL VPS Par Install Karna

### Install

```bash
sudo apt install mysql-server -y
```

### Status

```bash
sudo systemctl status mysql
```

### Secure Installation

```bash
sudo mysql_secure_installation
```

### MySQL Shell

```bash
sudo mysql
```

### Database Create

```sql
CREATE DATABASE myapp;
```

### User Create

```sql
CREATE USER 'appuser'@'localhost'
IDENTIFIED BY 'strong-password';
```

### Permissions

```sql
GRANT ALL PRIVILEGES ON myapp.*
TO 'appuser'@'localhost';

FLUSH PRIVILEGES;
```

---

# 18. Redis VPS Par Install Karna

Redis ek in-memory data store hai.

Iska use caching, sessions, queues aur real-time application data ke liye hota hai.

### Install

```bash
sudo apt install redis-server -y
```

### Status

```bash
sudo systemctl status redis-server
```

### Redis CLI

```bash
redis-cli
```

### Test

```bash
PING
```

Expected response:

```text
PONG
```

### Redis Security

- Redis ko public internet par expose na karein.
- Localhost ya private network par bind karein.
- Authentication aur ACLs configure karein.
- Firewall rules apply karein.

---

# 19. Docker on Linux VPS

## Docker Kya Hai?

Docker ek containerization platform hai jo applications aur unki dependencies ko containers mein package karta hai.

VPS par Docker ki madad se multiple applications isolated environments mein run kar sakte hain.

### Docker Install

Official installation guide:

https://docs.docker.com/engine/install/ubuntu/

### Version Check

```bash
docker --version
```

### Docker Compose

```bash
docker compose version
```

### Image Pull

```bash
docker pull nginx
```

### Container Run

```bash
docker run -d -p 8080:80 nginx
```

### Running Containers

```bash
docker ps
```

### Stop Container

```bash
docker stop CONTAINER_ID
```

### Remove Container

```bash
docker rm CONTAINER_ID
```

### Docker Compose Example

`compose.yaml`

```yaml
services:
  app:
    build: .
    container_name: my-node-app
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"
    environment:
      NODE_ENV: production
```

Run:

```bash
docker compose up -d --build
```

Logs:

```bash
docker compose logs -f
```

Stop:

```bash
docker compose down
```

Production mein Docker socket aur privileged containers ko unnecessary expose na karein.

---

# 20. Domain VPS Ke Saath Connect Karna

Agar aapne domain purchase kiya hai to usay VPS ke public IP ke saath connect kar sakte hain.

### DNS Records

| Record | Name | Value |
|---|---|---|
| A | @ | VPS_PUBLIC_IP |
| A | www | VPS_PUBLIC_IP |
| A | api | VPS_PUBLIC_IP |

Example:

```text
example.com
www.example.com
api.example.com
```

DNS propagation mein kuch waqt lag sakta hai.

### DNS Check

```bash
dig example.com
```

Alternative:

```bash
nslookup example.com
```

---

# 21. SSL Certificate – HTTPS

SSL/TLS certificate website ko HTTPS par secure karne ke liye use hota hai.

Let's Encrypt free domain-validated certificates provide karta hai.

### Certbot Install

Ubuntu ke supported package method ke mutabiq Certbot install karein.

```bash
sudo apt install certbot python3-certbot-nginx -y
```

### Certificate Generate

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

### Auto Renewal Test

```bash
sudo certbot renew --dry-run
```

Ab website HTTPS ke through access ki ja sakti hai.

---

# 22. Multiple Applications on One VPS

Ek VPS par multiple applications host ki ja sakti hain.

Example:

```text
Linux VPS
   |
   |--- Nginx
   |
   |--- Frontend
   |      |
   |      |--- example.com
   |
   |--- Backend
   |      |
   |      |--- api.example.com
   |
   |--- Admin Panel
   |      |
   |      |--- admin.example.com
   |
   |--- Database
   |      |
   |      |--- PostgreSQL
   |
   |--- Redis
```

### Port Mapping

| Application | Internal Port |
|---|---:|
| Frontend | 3000 |
| Backend API | 4000 |
| Admin Panel | 5000 |
| PostgreSQL | 5432 |
| Redis | 6379 |

Public traffic ko Nginx ke through route karein. Internal application aur database ports ko public internet ke liye open na karein.

---

# 23. Linux Logs Management

Server errors diagnose karne ke liye logs important hain.

### System Logs

```bash
sudo journalctl
```

### Nginx Access Logs

```bash
sudo tail -f /var/log/nginx/access.log
```

### Nginx Error Logs

```bash
sudo tail -f /var/log/nginx/error.log
```

### PM2 Logs

```bash
pm2 logs
```

### PostgreSQL Logs

```bash
sudo journalctl -u postgresql -f
```

### Disk Space Check

```bash
df -h
```

Logs ko monitor aur rotate karna chahiye taake disk full na ho.

---

# 24. Linux Server Security

Production VPS ko secure rakhna bohat zaroori hai.

### SSH Security

- SSH key authentication use karein.
- Root SSH login disable karne par consider karein.
- Password authentication disable karne se pehle key login verify karein.
- SSH access trusted IPs tak restrict karein.
- SSH port change karna optional hai, security ka substitute nahi.

### Firewall

Sirf required ports open karein:

```text
22  -> SSH
80  -> HTTP
443 -> HTTPS
```

### Fail2ban

Fail2ban suspicious repeated authentication attempts par IP addresses ko temporarily block kar sakta hai.

Install:

```bash
sudo apt install fail2ban -y
```

Status:

```bash
sudo systemctl status fail2ban
```

### Automatic Security Updates

Ubuntu par unattended upgrades configure kiye ja sakte hain:

```bash
sudo apt install unattended-upgrades -y
```

Configuration aur reboot requirements ko review karein.

### Additional Security Practices

- Strong passwords use karein.
- Regular package updates karein.
- Database public access disable karein.
- Application secrets protect karein.
- File permissions restrict karein.
- Backups maintain karein.
- SSH logs monitor karein.
- Unused services disable karein.

---

# 25. VPS Backup and Recovery

Backup production infrastructure ka important part hai.

### Database Backup

PostgreSQL:

```bash
pg_dump -U appuser -h localhost myapp > backup.sql
```

Restore:

```bash
psql -U appuser -h localhost myapp < backup.sql
```

### Compressed Backup

```bash
pg_dump -U appuser myapp | gzip > backup.sql.gz
```

### Application Backup

```bash
tar -czf app-backup.tar.gz /var/www/my-app
```

### Important Backup Practices

- Automated daily backups configure karein.
- Database aur uploaded files ka backup alag rakhein.
- Off-server ya remote storage use karein.
- Backup retention policy define karein.
- Backups ki restore testing karein.
- Sensitive backups encrypt karein.

**Important:** Same VPS par backup rakhna sufficient disaster recovery strategy nahi hai.

---

# 26. Git Deployment Workflow

VPS par GitHub repository deploy karne ke liye Git install karein.

```bash
sudo apt install git -y
```

### Repository Clone

```bash
git clone YOUR_REPOSITORY_URL
```

### Update Application

```bash
cd my-project

git pull origin main

npm install

npm run build

pm2 restart my-api
```

Production deployment mein dependency installation, build aur restart ko controlled deployment script ya CI/CD pipeline mein organize karna behtar hai.

---

# 27. CI/CD with GitHub Actions

CI/CD ka matlab Continuous Integration aur Continuous Delivery/Deployment hai.

Iski madad se code push hone ke baad automated testing aur deployment perform ki ja sakti hai.

### Workflow

```text
Developer
    |
    v
Git Push
    |
    v
GitHub Repository
    |
    v
GitHub Actions
    |
    v
Build and Tests
    |
    v
SSH Deployment
    |
    v
Linux VPS
    |
    v
Application Restart
```

### Basic GitHub Actions Example

`.github/workflows/deploy.yml`

```yaml
name: Deploy Application

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Deploy on VPS
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.VPS_HOST }}
          username: ${{ secrets.VPS_USER }}
          key: ${{ secrets.VPS_SSH_KEY }}
          script: |
            cd /var/www/my-app
            git pull origin main
            npm ci
            npm run build
            pm2 restart my-api
```

GitHub repository secrets mein VPS credentials configure karein. Third-party GitHub Actions ko use karne se pehle unki security aur version pinning review karein.

---

# 28. Linux Networking Commands

### IP Address

```bash
ip addr
```

### Routing Table

```bash
ip route
```

### DNS Lookup

```bash
dig example.com
```

### Network Connectivity

```bash
ping example.com
```

### Port Check

```bash
sudo ss -tulpn
```

### HTTP Request

```bash
curl https://example.com
```

### Download File

```bash
wget https://example.com/file.zip
```

### Trace Network Route

```bash
traceroute example.com
```

Install:

```bash
sudo apt install traceroute -y
```

---

# 29. Linux Process Management

### Running Processes

```bash
ps aux
```

### Search Process

```bash
ps aux | grep node
```

### Process ID

```bash
pgrep -a node
```

### Kill Process

```bash
kill PROCESS_ID
```

Forcefully terminate only when necessary:

```bash
kill -9 PROCESS_ID
```

### Background Process

```bash
node app.js &
```

Long-running production applications ke liye PM2 ya systemd use karna behtar hai.

---

# 30. Linux Cron Jobs

Cron scheduled tasks run karne ke liye use hota hai.

Examples:

- Daily database backup.
- Cleanup tasks.
- Scheduled scripts.
- Log maintenance.

### Crontab Open

```bash
crontab -e
```

### Every Day at 2 AM

```cron
0 2 * * * /usr/bin/bash /home/deploy/backup.sh
```

### Every 5 Minutes

```cron
*/5 * * * * /usr/bin/curl -fsS https://example.com/health
```

### Cron Jobs List

```bash
crontab -l
```

Cron jobs ke output aur errors ko log karna chahiye.

---

# 31. Complete Node.js Production Deployment

Suppose humne Hono.js ya Express.js se backend banaya hai.

### Step 1: VPS Connect

```bash
ssh deploy@YOUR_SERVER_IP
```

### Step 2: System Update

```bash
sudo apt update && sudo apt upgrade -y
```

### Step 3: Install Git and Nginx

```bash
sudo apt install git nginx -y
```

### Step 4: Install Node.js

NVM ke through Node.js LTS install karein.

### Step 5: Clone Project

```bash
sudo mkdir -p /var/www/my-api

sudo chown -R $USER:$USER /var/www/my-api

cd /var/www/my-api

git clone YOUR_REPOSITORY_URL .
```

### Step 6: Install Dependencies

```bash
npm ci
```

### Step 7: Configure Environment

```bash
nano .env
```

Example:

```env
NODE_ENV=production
PORT=3000

DATABASE_URL=your_database_url

JWT_SECRET=your_secret
```

### Step 8: Build Application

```bash
npm run build
```

### Step 9: Start with PM2

```bash
pm2 start dist/index.js --name my-api
```

### Step 10: Configure Nginx

```nginx
server {
    listen 80;

    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Step 11: Enable HTTPS

```bash
sudo certbot --nginx -d api.example.com
```

### Step 12: Verify

```bash
curl https://api.example.com
```

Ab backend domain ke through accessible ho sakta hai.

---

# 32. Common VPS Problems and Solutions

| Problem | Possible Solution |
|---|---|
| SSH connection failed | IP, port aur SSH service check karein |
| Permission denied | User aur file permissions check karein |
| Nginx 502 error | Backend process aur port check karein |
| Port already in use | Existing process identify karein |
| Website not loading | DNS aur firewall check karein |
| SSL error | Certificate aur Nginx configuration check karein |
| Database connection failed | Credentials aur network configuration check karein |
| Server slow | CPU, RAM aur disk usage check karein |
| Disk full | Logs aur unnecessary files inspect karein |
| Application stopped | PM2/systemd status aur logs check karein |

### 502 Bad Gateway Diagnose

```bash
pm2 list
```

```bash
sudo ss -tulpn
```

```bash
sudo nginx -t
```

```bash
sudo tail -f /var/log/nginx/error.log
```

---

# 33. Linux VPS Learning Roadmap

## Beginner Level

1. Linux Fundamentals.
2. Terminal Commands.
3. File System.
4. Users and Permissions.
5. SSH.
6. Package Management.
7. Process Management.

## Intermediate Level

1. Nginx.
2. UFW Firewall.
3. Node.js Installation.
4. PM2.
5. PostgreSQL.
6. MySQL.
7. Redis.
8. Domain Configuration.
9. SSL Certificates.
10. Logs Management.

## Advanced Level

1. Docker.
2. Docker Compose.
3. CI/CD.
4. Linux Networking.
5. Cron Jobs.
6. Systemd Services.
7. Security Hardening.
8. Backup Automation.
9. Monitoring.
10. Reverse Proxy.
11. Load Balancing.
12. Server Optimization.

---

# 34. Practical Projects

### Project 1: Static Website Hosting

Technologies:
- Ubuntu VPS
- Nginx
- HTML
- CSS
- JavaScript
- Domain
- SSL

Goal: Static website ko VPS par deploy karna.

### Project 2: Node.js REST API

Technologies:
- Node.js
- Hono.js / Express.js
- PM2
- Nginx
- PostgreSQL

Goal: Production-style REST API host karna.

### Project 3: Multiple Websites Hosting

Technologies:
- Nginx
- DNS
- SSL
- Node.js
- PM2

Goal: Ek VPS par multiple websites aur APIs deploy karna.

### Project 4: Dockerized Application

Technologies:
- Docker
- Docker Compose
- Nginx
- PostgreSQL

Goal: Multiple containers ko ek VPS par manage karna.

### Project 5: Automated Deployment

Technologies:
- GitHub Actions
- SSH
- Git
- PM2

Goal: Git push ke baad automated deployment implement karna.

---

# 35. Official Documentation

### Linux

- Linux Documentation: https://docs.kernel.org/
- Ubuntu Server Guide: https://documentation.ubuntu.com/server/
- Linux Command Manual: https://man7.org/linux/man-pages/

### Server Management

- Nginx Documentation: https://nginx.org/en/docs/
- PM2 Documentation: https://pm2.keymetrics.io/docs/
- UFW Documentation: https://help.ubuntu.com/community/UFW

### Deployment

- Docker Documentation: https://docs.docker.com/
- Git Documentation: https://git-scm.com/doc
- GitHub Actions: https://docs.github.com/en/actions

### Security

- Let's Encrypt: https://letsencrypt.org/docs/
- Certbot: https://certbot.eff.org/
- Fail2ban: https://www.fail2ban.org/

### Databases

- PostgreSQL: https://www.postgresql.org/docs/
- MySQL: https://dev.mysql.com/doc/
- Redis: https://redis.io/docs/

---

# Conclusion

Linux VPS developers ko apni applications aur backend infrastructure par complete control provide karta hai.

Full-stack developer ke liye Linux commands, SSH, Nginx, PM2, PostgreSQL, Docker, SSL aur server security seekhna bohat useful hai.

**Recommended Learning Order:**

```text
Linux Fundamentals
       |
       v
SSH & Server Access
       |
       v
Users & Permissions
       |
       v
Firewall & Security
       |
       v
Nginx
       |
       v
Node.js Deployment
       |
       v
PM2
       |
       v
PostgreSQL / Redis
       |
       v
Domain & SSL
       |
       v
Docker & CI/CD
       |
       v
Production Server Management
```