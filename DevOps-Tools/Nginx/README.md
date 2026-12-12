# NGINX – Complete Documentation (Roman Urdu)

# 1. NGINX Kya Hai?

**NGINX (Engine-X)** aik high-performance, open-source web server hai jo websites aur web applications ko internet par serve karne ke liye use hota hai.

NGINX sirf web server nahi hai, balkay isay multiple purposes ke liye use kiya jata hai:

- Web Server
- Reverse Proxy
- Load Balancer
- HTTP Cache
- SSL/TLS Termination
- API Gateway (basic reverse proxy functionality ke through)
- Static File Server
- TCP/UDP Proxy

NGINX ko specially high traffic applications aur concurrent connections handle karne ke liye design kiya gaya hai.

### Example

Suppose tumhari application Next.js mein bani hui hai aur tumhara backend Node.js mein hai.

Tumhari application ke servers:

- Frontend: `localhost:3000`
- Backend: `localhost:5000`
- NGINX: `localhost:80`

Jab koi user tumhari website open karega:

```text
https://example.com
```

Request pehle NGINX ke paas jayegi. NGINX decide karega ke request frontend ko forward karni hai ya backend ko.

---

# 2. NGINX Kaise Kaam Karta Hai?

NGINX event-driven aur asynchronous architecture use karta hai.

Traditional servers mein aksar har connection ke liye separate thread ya process use hota hai.

NGINX mein aik worker process multiple connections ko efficiently handle kar sakta hai.

### NGINX Architecture

```text
             CLIENT
                |
                |
                v
          NGINX SERVER
                |
        -----------------
        |               |
        v               v
    FRONTEND          BACKEND
   Next.js:3000      Node.js:5000
        |               |
        |               |
        v               v
     Website         API Data
```

### NGINX Ke Important Components

**1. Master Process**

Master process NGINX ka main process hota hai.

Iski responsibilities:

- Configuration file read karna.
- Worker processes start karna.
- Worker processes manage karna.
- Configuration reload karna.
- New worker processes create karna.

**2. Worker Processes**

Worker processes actual client requests handle karte hain.

Responsibilities:

- HTTP requests receive karna.
- Static files serve karna.
- Reverse proxy requests forward karna.
- Client connections manage karna.

**3. Event Loop**

NGINX event-driven architecture use karta hai.

Iska matlab worker process multiple client connections ko asynchronous way mein handle kar sakta hai.

---

# 3. NGINX Install Kaise Karein?

NGINX Linux, Windows aur different operating systems par available hai.

Ubuntu par installation:

### Step 1: System Update

```bash
sudo apt update
```

### Step 2: NGINX Install

```bash
sudo apt install nginx -y
```

### Step 3: Version Check

```bash
nginx -v
```

### Step 4: NGINX Start

```bash
sudo systemctl start nginx
```

### Step 5: NGINX Enable

```bash
sudo systemctl enable nginx
```

Is command se NGINX system restart hone ke baad automatically start ho jayega.

### Step 6: Status Check

```bash
sudo systemctl status nginx
```

### Step 7: Browser Mein Check

Browser open karo:

```text
http://localhost
```

Agar NGINX successfully install hua hai to default welcome page show hoga.

---

# 4. Important NGINX Commands

| Command | Description |
|---|---|
| `sudo systemctl start nginx` | NGINX start karta hai |
| `sudo systemctl stop nginx` | NGINX stop karta hai |
| `sudo systemctl restart nginx` | NGINX restart karta hai |
| `sudo systemctl reload nginx` | Configuration reload karta hai |
| `sudo systemctl status nginx` | NGINX ka status check karta hai |
| `sudo systemctl enable nginx` | System startup par enable karta hai |
| `sudo systemctl disable nginx` | Automatic startup disable karta hai |
| `nginx -v` | NGINX version show karta hai |
| `sudo nginx -t` | Configuration test karta hai |
| `sudo nginx -T` | Complete configuration show karta hai |

**Important:** Configuration change karne ke baad pehle test karo:

```bash
sudo nginx -t
```

Agar configuration valid hai to reload karo:

```bash
sudo systemctl reload nginx
```

---

# 5. NGINX Directory Structure

Ubuntu par NGINX install karne ke baad important directories ye hoti hain:

```text
/etc/nginx/
│
├── nginx.conf
│
├── sites-available/
│   └── default
│
├── sites-enabled/
│   └── default
│
├── conf.d/
│
├── snippets/
│
├── mime.types
│
└── modules-enabled/
```

### Important Directories

**1. nginx.conf**

Ye NGINX ki main configuration file hai.

```bash
sudo nano /etc/nginx/nginx.conf
```

Is file mein global settings, worker processes, events aur HTTP configuration define hoti hai.

**2. sites-available**

Is directory mein websites ki configuration files store hoti hain.

Example:

```text
/etc/nginx/sites-available/example.com
```

**3. sites-enabled**

Is directory mein woh configurations hoti hain jo NGINX actually use karta hai.

Usually yahan `sites-available` ki configuration ka symbolic link banaya jata hai.

**4. conf.d**

Additional configuration files rakhne ke liye use hoti hai.

**5. snippets**

Reusable configuration blocks store karne ke liye use hoti hai.

---

# 6. NGINX Configuration File

NGINX ki configuration directives aur contexts par based hoti hai.

Example:

```nginx
worker_processes auto;

events {
    worker_connections 1024;
}

http {

    server {

        listen 80;

        server_name example.com;

        location / {

            root /var/www/html;

            index index.html;

        }

    }

}
```

### Configuration Explanation

**worker_processes**

Worker processes ki quantity define karta hai.

```nginx
worker_processes auto;
```

`auto` available CPU cores ke mutabiq worker processes configure karta hai.

**worker_connections**

Har worker process ke liye maximum connections define karta hai.

```nginx
events {
    worker_connections 1024;
}
```

**http**

HTTP-related configuration define karne ke liye use hota hai.

**server**

Har website ya virtual host ki configuration define karta hai.

**listen**

Define karta hai ke NGINX kis port par requests receive karega.

```nginx
listen 80;
```

**server_name**

Website ka domain name define karta hai.

```nginx
server_name example.com www.example.com;
```

**location**

Different URL paths ke liye rules define karta hai.

---

# 7. NGINX Static File Server

NGINX static files serve karne ke liye bohat efficient hai.

Static files ki examples:

- HTML
- CSS
- JavaScript
- Images
- Fonts
- PDF Files

Example:

```nginx
server {

    listen 80;

    server_name example.com;

    root /var/www/mywebsite;

    index index.html;

    location / {

        try_files $uri $uri/ =404;

    }

}
```

### Explanation

`root` website ki files ka directory path define karta hai.

`index` default file define karta hai.

`try_files` requested file ko check karta hai. Agar file nahi milti to 404 response return karta hai.

Example directory:

```text
/var/www/mywebsite/
│
├── index.html
├── style.css
├── script.js
└── images/
```

---

# 8. NGINX Reverse Proxy

Reverse Proxy NGINX ka sab se important feature hai.

Reverse Proxy client aur backend server ke darmiyan aik intermediary ka kaam karta hai.

Client directly backend server ko request nahi bhejta. Request pehle NGINX ke paas aati hai.

NGINX request ko appropriate backend server tak forward karta hai.

### Architecture

```text
              CLIENT
                 |
                 |
                 v
             NGINX
             Port 80
                 |
        -------------------
        |                 |
        v                 v
    FRONTEND           BACKEND
   Port 3000           Port 5000
```

### Reverse Proxy Configuration

Suppose tumhari Next.js application port `3000` par chal rahi hai.

NGINX configuration:

```nginx
server {

    listen 80;

    server_name example.com;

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

### Important Directives

**proxy_pass**

Request ko backend server tak forward karta hai.

```nginx
proxy_pass http://127.0.0.1:3000;
```

**proxy_set_header Host**

Original host information backend tak forward karta hai.

**X-Real-IP**

Client ka original IP address forward karta hai.

**X-Forwarded-For**

Request ke forwarding chain mein client IP information maintain karta hai.

**X-Forwarded-Proto**

Original request ka protocol HTTP ya HTTPS backend ko batata hai.

---

# 9. NGINX Load Balancing

Load Balancing ka matlab incoming traffic ko multiple backend servers mein distribute karna hai.

Suppose tumhari application ke 3 backend servers hain:

```text
Server 1: localhost:5001

Server 2: localhost:5002

Server 3: localhost:5003
```

Agar tamam traffic aik hi server ko mile to server overload ho sakta hai.

Load Balancer traffic ko multiple servers mein distribute karta hai.

### Architecture

```text
                 CLIENTS
                    |
                    v
                NGINX
              LOAD BALANCER
                    |
          ---------------------
          |         |         |
          v         v         v
       SERVER 1  SERVER 2  SERVER 3
        :5001     :5002     :5003
```

### Configuration

```nginx
upstream backend_servers {

    server 127.0.0.1:5001;

    server 127.0.0.1:5002;

    server 127.0.0.1:5003;

}

server {

    listen 80;

    server_name example.com;

    location / {

        proxy_pass http://backend_servers;

    }

}
```

### Load Balancing Algorithms

**1. Round Robin**

Default load balancing method hai.

Requests bari bari different servers ko assign hoti hain.

```nginx
upstream backend {

    server 127.0.0.1:5001;

    server 127.0.0.1:5002;

    server 127.0.0.1:5003;

}
```

**2. Least Connections**

Jis server par active connections kam hoti hain, usay next request milti hai.

```nginx
upstream backend {

    least_conn;

    server 127.0.0.1:5001;

    server 127.0.0.1:5002;

    server 127.0.0.1:5003;

}
```

**3. IP Hash**

Client IP address ki base par requests ko specific backend server ke saath associate karta hai.

```nginx
upstream backend {

    ip_hash;

    server 127.0.0.1:5001;

    server 127.0.0.1:5002;

}
```

Ye method session persistence ke liye useful ho sakta hai.

---

# 10. NGINX SSL/TLS aur HTTPS

SSL/TLS website aur client ke darmiyan communication encrypt karne ke liye use hota hai.

HTTP aur HTTPS mein difference:

**HTTP:**

```text
http://example.com
```

**HTTPS:**

```text
https://example.com
```

HTTPS mein TLS encryption use hoti hai.

NGINX HTTPS traffic handle kar sakta hai.

### SSL Certificate Install

Ubuntu par Let's Encrypt aur Certbot install karo:

```bash
sudo apt install certbot python3-certbot-nginx -y
```

Certificate generate karne ke liye:

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

Certbot NGINX configuration mein HTTPS setup karne mein help karta hai.

### HTTPS Configuration Example

```nginx
server {

    listen 443 ssl;

    server_name example.com;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;

    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    location / {

        proxy_pass http://127.0.0.1:3000;

    }

}
```

HTTP se HTTPS redirect karne ke liye:

```nginx
server {

    listen 80;

    server_name example.com www.example.com;

    return 301 https://$host$request_uri;

}
```

---

# 11. NGINX Caching

Caching ka matlab frequently requested data ko temporarily store karna hai.

Is se backend server par load kam hota hai aur response time improve hota hai.

NGINX proxy caching support karta hai.

### Cache Configuration

```nginx
proxy_cache_path /var/cache/nginx
    levels=1:2
    keys_zone=my_cache:10m
    max_size=1g
    inactive=60m;

server {

    listen 80;

    server_name example.com;

    location / {

        proxy_pass http://127.0.0.1:3000;

        proxy_cache my_cache;

        proxy_cache_valid 200 10m;

    }

}
```

### Important Directives

- `proxy_cache_path`: Cache storage location define karta hai.
- `levels`: Cache directory structure define karta hai.
- `keys_zone`: Cache metadata ke liye shared memory zone define karta hai.
- `max_size`: Cache ka maximum size define karta hai.
- `inactive`: Inactive cache entries ko remove karne ka time define karta hai.
- `proxy_cache_valid`: HTTP response status ke mutabiq cache duration define karta hai.

**Important:** Dynamic API responses ko blindly cache nahi karna chahiye, especially authentication aur user-specific data ko.

---

# 12. NGINX Rate Limiting

Rate Limiting aik security feature hai jo aik client ki requests ki quantity control karta hai.

Example:

Agar aik IP address bohat zyada requests bhej raha hai to NGINX uski requests limit kar sakta hai.

### Configuration

```nginx
http {

    limit_req_zone $binary_remote_addr
        zone=api_limit:10m
        rate=10r/s;

    server {

        listen 80;

        server_name example.com;

        location /api/ {

            limit_req zone=api_limit burst=20 nodelay;

            proxy_pass http://127.0.0.1:5000;

        }

    }

}
```

### Explanation

`limit_req_zone` request limit ke liye shared memory zone create karta hai.

`$binary_remote_addr` client IP identify karta hai.

`rate=10r/s` aik IP ke liye average 10 requests per second ki rate define karta hai.

`burst=20` short traffic spikes ke liye additional requests allow karta hai.

`nodelay` burst requests ko delay kiye baghair process karne deta hai.

---

# 13. NGINX WebSocket Configuration

WebSocket real-time communication ke liye use hota hai.

Examples:

- Live Chat Applications
- Real-Time Notifications
- Multiplayer Games
- Live Dashboards
- Real-Time Tracking

NGINX WebSocket connections ko reverse proxy ke through forward kar sakta hai.

### Configuration

```nginx
map $http_upgrade $connection_upgrade {

    default upgrade;

    '' close;

}

server {

    listen 80;

    server_name example.com;

    location /socket/ {

        proxy_pass http://127.0.0.1:5000;

        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;

        proxy_set_header Connection $connection_upgrade;

        proxy_set_header Host $host;

        proxy_read_timeout 3600s;

    }

}
```

WebSocket connections ke liye HTTP upgrade headers important hote hain.

---

# 14. NGINX Security

Production applications mein NGINX ki security bohat important hai.

### 1. Hide NGINX Version

NGINX version expose hone se bachane ke liye:

```nginx
http {

    server_tokens off;

}
```

### 2. Limit Request Body Size

Large file uploads ko limit karne ke liye:

```nginx
server {

    client_max_body_size 10M;

}
```

### 3. Disable Directory Listing

```nginx
location / {

    autoindex off;

}
```

### 4. Block Sensitive Files

```nginx
location ~ /\. {

    deny all;

}
```

Ye hidden files aur directories ki public access block karne mein help karta hai.

### 5. Security Headers

```nginx
add_header X-Content-Type-Options "nosniff" always;

add_header X-Frame-Options "SAMEORIGIN" always;

add_header Referrer-Policy "strict-origin-when-cross-origin" always;
```

Security headers ko application ki requirements ke mutabiq configure karna chahiye.

---

# 15. NGINX with Next.js

NGINX ko Next.js application ke samne reverse proxy ke taur par use kar sakte hain.

### Step 1: Next.js Build

```bash
npm run build
```

### Step 2: Next.js Start

```bash
npm run start
```

By default application port 3000 par run ho sakti hai.

### Step 3: NGINX Configuration

```bash
sudo nano /etc/nginx/sites-available/nextjs
```

Configuration:

```nginx
server {

    listen 80;

    server_name example.com;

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

### Step 4: Enable Website

```bash
sudo ln -s /etc/nginx/sites-available/nextjs /etc/nginx/sites-enabled/
```

### Step 5: Test Configuration

```bash
sudo nginx -t
```

### Step 6: Reload NGINX

```bash
sudo systemctl reload nginx
```

Ab domain ke through Next.js application access ki ja sakti hai.

---

# 16. NGINX with Node.js / Express

Suppose tumhari Express application port 5000 par run kar rahi hai.

NGINX configuration:

```nginx
server {

    listen 80;

    server_name api.example.com;

    location / {

        proxy_pass http://127.0.0.1:5000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;

    }

}
```

Ab frontend se API requests:

```text
https://api.example.com
```

ke through backend tak pohanchengi.

---

# 17. NGINX with Docker

NGINX ko Docker container mein bhi run kiya ja sakta hai.

### Step 1: NGINX Docker Image

```bash
docker pull nginx
```

### Step 2: Container Run

```bash
docker run -d \
    --name nginx-server \
    -p 80:80 \
    nginx
```

### Step 3: Running Containers Check

```bash
docker ps
```

### Step 4: Container Logs

```bash
docker logs nginx-server
```

### Step 5: Container Stop

```bash
docker stop nginx-server
```

### Step 6: Container Remove

```bash
docker rm nginx-server
```

### Docker Compose Example

```yaml
services:

  nginx:

    image: nginx:stable

    container_name: nginx-server

    ports:

      - "80:80"

    volumes:

      - ./nginx.conf:/etc/nginx/nginx.conf:ro

    restart: unless-stopped
```

Start:

```bash
docker compose up -d
```

Stop:

```bash
docker compose down
```

---

# 18. NGINX Logging

NGINX requests aur errors ko log files mein store karta hai.

Logs debugging aur monitoring ke liye useful hain.

### Access Logs

Access logs mein incoming requests ki information hoti hai.

Default location:

```text
/var/log/nginx/access.log
```

View logs:

```bash
sudo tail -f /var/log/nginx/access.log
```

### Error Logs

Error logs mein NGINX ke errors aur warnings hoti hain.

Default location:

```text
/var/log/nginx/error.log
```

View logs:

```bash
sudo tail -f /var/log/nginx/error.log
```

### Important Commands

Last 100 lines:

```bash
sudo tail -n 100 /var/log/nginx/error.log
```

Live logs:

```bash
sudo tail -f /var/log/nginx/access.log
```

---

# 19. NGINX Performance Optimization

Production applications mein performance optimize karna important hai.

### 1. Worker Processes

```nginx
worker_processes auto;
```

Available CPU cores ke according worker processes configure karta hai.

### 2. Worker Connections

```nginx
events {

    worker_connections 2048;

}
```

Har worker process ke liye connection limit configure karta hai.

### 3. Gzip Compression

```nginx
gzip on;

gzip_vary on;

gzip_min_length 1024;

gzip_types
    text/plain
    text/css
    application/json
    application/javascript
    application/xml;
```

Gzip response data compress karta hai jis se network transfer size reduce hota hai.

### 4. Keep Alive

```nginx
keepalive_timeout 65;
```

Client aur server ke darmiyan connections reuse karne mein help karta hai.

### 5. Static File Caching

```nginx
location ~* \.(css|js|jpg|jpeg|png|gif|svg|woff2)$ {

    expires 30d;

    add_header Cache-Control "public, max-age=2592000";

}
```

Static assets browser mein cache ho sakte hain.

---

# 20. NGINX vs Apache

NGINX aur Apache dono popular web servers hain.

| Feature | NGINX | Apache |
|---|---|---|
| Architecture | Event-driven | Process/thread-based options |
| Performance | High concurrency ke liye optimized | Configuration ke mutabiq |
| Reverse Proxy | Supported | Supported |
| Load Balancing | Supported | Supported |
| Static Files | Highly efficient | Supported |
| Dynamic Content | Usually application server ko proxy karta hai | Modules ke through bhi support |
| Configuration | nginx.conf | httpd.conf |
| .htaccess | Supported nahi | Supported |

### NGINX Kab Use Karein?

- High traffic websites.
- Reverse proxy architecture.
- Multiple backend servers.
- Microservices.
- Static file serving.
- Load balancing.

### Apache Kab Use Karein?

- Existing Apache-based infrastructure.
- `.htaccess` requirements.
- Apache-specific modules aur configurations.

---

# 21. NGINX Common Errors

### Error 1: 502 Bad Gateway

Iska matlab NGINX ko upstream backend server se valid response nahi mila.

Possible reasons:

- Node.js server down hai.
- Backend wrong port par run ho raha hai.
- `proxy_pass` ka URL incorrect hai.
- Backend connection refused kar raha hai.

Check:

```bash
sudo tail -f /var/log/nginx/error.log
```

### Error 2: 404 Not Found

Possible reasons:

- Requested file available nahi.
- Incorrect root directory.
- Location configuration incorrect.

### Error 3: 403 Forbidden

Possible reasons:

- File permissions incorrect.
- Directory access permission missing.
- NGINX user ko files access karne ki permission nahi.

### Error 4: Configuration Failed

Check:

```bash
sudo nginx -t
```

### Error 5: Port Already in Use

Check:

```bash
sudo ss -tulpn | grep :80
```

Is se pata chalega ke port 80 kis process ke use mein hai.

---

# 22. NGINX with PM2

PM2 Node.js applications ko production mein manage karne ke liye use hota hai.

NGINX aur PM2 ko aik saath use kar sakte hain.

Architecture:

```text
             INTERNET
                 |
                 v
              NGINX
              Port 80
                 |
                 v
             PM2 MANAGER
                 |
          ----------------
          |              |
          v              v
       APP 1           APP 2
      Port 3000       Port 3001
```

### Step 1: PM2 Install

```bash
npm install -g pm2
```

### Step 2: Application Start

```bash
pm2 start npm --name my-app -- start
```

### Step 3: PM2 Status

```bash
pm2 status
```

### Step 4: PM2 Logs

```bash
pm2 logs
```

### Step 5: NGINX Reverse Proxy

```nginx
server {

    listen 80;

    server_name example.com;

    location / {

        proxy_pass http://127.0.0.1:3000;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

    }

}
```

Is architecture mein PM2 application ko manage karta hai aur NGINX incoming HTTP requests handle karta hai.

---

# 23. NGINX Production Deployment Workflow

Production server par NGINX setup karne ka general workflow:

**Step 1:** VPS purchase aur Linux server setup karo.

**Step 2:** Domain ka DNS record VPS ke public IP ke saath configure karo.

**Step 3:** NGINX install karo.

**Step 4:** Next.js ya Node.js application deploy karo.

**Step 5:** PM2 ya Docker ke through application run karo.

**Step 6:** NGINX reverse proxy configure karo.

**Step 7:** SSL certificate install karo.

**Step 8:** HTTPS enable karo.

**Step 9:** Firewall configure karo.

**Step 10:** Logs aur server monitoring setup karo.

### Production Architecture

```text
                  USERS
                    |
                    v
                 INTERNET
                    |
                    v
                CLOUDFLARE
                    |
                    v
                NGINX SERVER
                    |
          -----------------------
          |          |          |
          v          v          v
       NEXT.JS    NODE.JS     STATIC
        :3000      :5000       FILES
          |          |
          v          v
       FRONTEND   DATABASE
```

---

# 24. Important NGINX Concepts

| Concept | Description |
|---|---|
| Web Server | HTTP requests handle karta hai |
| Reverse Proxy | Client requests backend tak forward karta hai |
| Load Balancer | Traffic multiple servers mein distribute karta hai |
| SSL/TLS | Communication encrypt karta hai |
| HTTPS | Secure HTTP communication |
| Caching | Frequently accessed data store karta hai |
| Rate Limiting | Requests ki rate control karta hai |
| Gzip | Response compress karta hai |
| Upstream | Backend servers define karta hai |
| Location | URL-based routing rules define karta hai |
| Worker Process | Client connections handle karta hai |
| Master Process | Worker processes manage karta hai |
| Access Log | Incoming requests record karta hai |
| Error Log | Errors aur warnings record karta hai |

---

# 25. NGINX Best Practices

Production environment mein in practices ko follow karna chahiye:

1. Hamesha `nginx -t` se configuration test karo.
2. Production applications mein HTTPS use karo.
3. NGINX version information hide rakho.
4. Backend ports ko publicly expose na karo jab zaroorat na ho.
5. Firewall ke through unnecessary ports block karo.
6. Request body size limit configure karo.
7. Important endpoints par rate limiting use karo.
8. Access aur error logs regularly monitor karo.
9. Static assets ke liye caching configure karo.
10. Configuration files ka backup rakho.
11. Application aur NGINX dono ke logs monitor karo.
12. SSL certificates ki renewal check karo.

---

# 26. Useful Official Resources

NGINX ko advanced level par seekhne ke liye official documentation:

- NGINX Official Website: https://nginx.org/
- NGINX Documentation: https://nginx.org/en/docs/
- NGINX Beginner's Guide: https://nginx.org/en/docs/beginners_guide.html
- NGINX Reverse Proxy: https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/
- NGINX Load Balancing: https://nginx.org/en/docs/http/load_balancing.html
- NGINX SSL Configuration: https://nginx.org/en/docs/http/configuring_https_servers.html

---

# Conclusion

NGINX modern web development aur DevOps infrastructure ka aik important component hai.

Agar tum Full Stack Developer ya DevOps Engineer ho to NGINX ki understanding bohat useful hai.

Especially jab tum Next.js, Node.js, Express, Docker, PM2 aur VPS ke saath production applications deploy karte ho.

NGINX seekhne ke baad tum apni applications ke liye reverse proxy, HTTPS, load balancing, caching aur production-level server configuration implement kar sakte ho.
