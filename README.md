# PostgreSQL Deployment Guide
**Deploy React Frontend & Node. js Backend on AWS EC2 with PostgreSQL**

---

## Prerequisites
- AWS EC2 instance (Amazon Linux 2023)
- Domain name (optional)

---

## Step 1: Initial EC2 Setup

```bash
# Enter root user
sudo su

# Update system
sudo dnf update -y
```

## Step 2: Install Node.js, npm, PM2, and Git

```bash
# Install Node.js 18
curl -fsSL https://rpm.nodesource.com/setup_18.x | sudo bash -
sudo dnf install -y nodejs

# Verify installation
node -v
npm -v

# Install PM2
sudo npm install -g pm2

# Install Git
sudo dnf install -y git
```

## Step 3: Install and Configure PostgreSQL

```bash
# Install PostgreSQL 15
sudo dnf install -y postgresql15-server postgresql15

# Initialize database
sudo postgresql-setup --initdb

# Start and enable PostgreSQL
sudo systemctl start postgresql
sudo systemctl enable postgresql

# Verify installation
psql --version
```

### Configure PostgreSQL Authentication

```bash
# Edit pg_hba.conf
sudo nano /var/lib/pgsql/data/pg_hba.conf
```

Find these lines (around line 80-85):

```
host    all             all             127.0.0.1/32            ident
host    all             all             ::1/128                 ident
```

Change to:

```
host    all             all             127.0.0.1/32            md5
host    all             all             ::1/128                 md5
```

Save: Ctrl + X, Y, Enter

```bash
# Restart PostgreSQL
sudo systemctl restart postgresql
```

### Create Database and User

```bash
# Connect as postgres user
sudo -u postgres psql
```

```sql
-- Create user with password
CREATE USER USER_NAME WITH PASSWORD 'USER_PASSWORD';

-- Create database owned by the user
CREATE DATABASE DATABASE_NAME OWNER USER_NAME;

-- Allow user to create databases
ALTER USER USER_NAME CREATEDB;

-- Grant full access on the database
GRANT ALL PRIVILEGES ON DATABASE DATABASE_NAME TO USER_NAME;

-- Allow connecting to default postgres database
GRANT CONNECT ON DATABASE postgres TO USER_NAME;

-- Switch to the new database
\c DATABASE_NAME

-- Grant schema permissions
GRANT ALL ON SCHEMA public TO USER_NAME;

-- Exit
\q

```

### Test Connection

```bash
psql -U USER_NAME -d DATABASE_NAME -h HOST_NAME
# Enter password: USER_PASSWORD
# Type \q to exit

```

## Step 4: Clone Repository

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

## Step 5: Setup Backend

```bash
# Create backend directory
sudo mkdir -p /var/www/backend
sudo chown -R $USER:$USER /var/www/backend

# Move backend files
mv backend/* /var/www/backend/
# OR if backend is in current directory
# cp -r * /var/www/backend/

# Navigate to backend
cd /var/www/backend

# Install dependencies
npm install
```

### Create . env File

```bash
nano .env

Save: Ctrl + X, Y, Enter

### Run Database Migrations

```bash
cd /var/www/backend/migrations

# Run all SQL migration files
for file in *.sql; do
  echo "Running:  $file"
  psql -U deepak -d deepak -h localhost -f "$file"
done

# Verify tables created
psql -U deepak -d deepak -h localhost -c "\dt"
```

### Start Backend with PM2

```bash
cd /var/www/backend

# Update package.json start script to use node (not nodemon)
nano package.json
```

Ensure this:

```json
{
  "scripts": {
    "start":  "node server.js"
  }
}
```

```bash
# Start with PM2
pm2 start npm --name "backend" -- start
pm2 save
pm2 startup

# Check logs
pm2 logs backend
pm2 list
```

## Step 6: Build and Deploy React Frontend

### Option A: Build on EC2 (if low memory, create swap)

```bash
# Create swap file (4GB)
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Verify swap
swapon --show
free -h
```

### Build React App

```bash
cd /path/to/frontend
npm install
NODE_OPTIONS="--max-old-space-size=4096" npm run build
```

### Option B: Build Locally and Upload
Build on your local machine and upload the build folder to EC2.

### Deploy Frontend Files

```bash
# Create directory
sudo mkdir -p /var/www/html
sudo chown -R $USER: $USER /var/www/html

# Copy build files
cp -r build/* /var/www/html/

# OR move from specific path
# mv /path/to/build/* /var/www/html/
```

### Remove Swap (if created)

```bash
sudo swapoff -a
sudo rm -f /swapfile
```

## Step 7: Install and Configure Nginx

```bash
# Install Nginx
sudo dnf install -y nginx

# Edit configuration
sudo nano /etc/nginx/nginx.conf
```

Replace entire file with:

```nginx
user nginx;
worker_processes auto;
error_log /var/log/nginx/error. log;
pid /run/nginx.pid;

include /usr/share/nginx/modules/*.conf;

events {
    worker_connections 1024;
}

http {
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile            on;
    tcp_nopush          on;
    tcp_nodelay         on;
    keepalive_timeout   65;
    types_hash_max_size 4096;

    include             /etc/nginx/mime.types;
    default_type        application/octet-stream;

    include /etc/nginx/conf.d/*.conf;

    server {
        listen       80;
        listen       [:: ]: 80;
        server_name  _;

        location / {
            root /var/www/html;
            index index.html;
            try_files $uri $uri/ /index.html;
        }

        location /api/ {
            proxy_pass http://localhost:5000;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_cache_bypass $http_upgrade;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

Save: Ctrl + X, Y, Enter

```bash
# Test configuration
sudo nginx -t

# Start and enable Nginx
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```

## Step 8: Configure EC2 Security Group

Add inbound rules: 
- SSH (22) - Your IP
- HTTP (80) - 0.0.0.0/0
- HTTPS (443) - 0.0.0.0/0

## Step 9: Test Deployment

```bash
# Test backend directly
curl http://localhost:5000/api/events

# Test through Nginx
curl http://localhost/api/events

# Get public IP
curl http://checkip.amazonaws.com

# Test from browser
# http://YOUR_EC2_IP/
# http://YOUR_EC2_IP/api/events
```

## Step 10: Enable SSL (Optional)

```bash
# Install Certbot
sudo dnf install -y certbot python3-certbot-nginx

# Get certificate (replace with your domain)
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com

# Test auto-renewal
sudo certbot renew --dry-run
```

After SSL is enabled, Nginx config will look like:

```nginx
server {
    listen 80;
    server_name yourdomain.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name yourdomain. com;
    
    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:! aNULL:!MD5;

    location / {
        root /var/www/html;
        index index.html;
        try_files $uri /index.html;
    }

    location /api/ {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

## File Structure

```
/var/www/
├── backend/
│   ├── server.js
│   ├── package.json
│   ├── .env
│   ├── config/
│   │   ├── db.js
│   │   └── razorpay.js
│   ├── routes/
│   │   └── index.js
│   ├── controllers/
│   ├── migrations/
│   │   ├── database.sql
│   │   ├── table.sql
│   │   └── *.sql
│   └── node_modules/
└── html/
    ├── index.html
    ├── assets/
    └── static/
```

## Useful Commands

### Check Services

```bash
# Nginx
sudo systemctl status nginx
sudo systemctl restart nginx

# PostgreSQL
sudo systemctl status postgresql
sudo systemctl restart postgresql

# Backend (PM2)
pm2 list
pm2 logs backend
pm2 restart backend
pm2 stop backend
```

### View Logs

```bash
# Backend logs
pm2 logs backend --lines 100

# Nginx access logs
sudo tail -f /var/log/nginx/access.log

# Nginx error logs
sudo tail -f /var/log/nginx/error.log

# PostgreSQL logs
sudo tail -f /var/lib/pgsql/data/log/postgresql-*.log
```

### Database Commands

```bash
# Connect to database
psql -U YOUR_USERNAME -d YOUR_DATABASE -h localhost -W

# List tables
psql -U YOUR_USERNAME -d YOUR_DATABASE -h localhost -W -c "\dt"

# View table data
psql -U YOUR_USERNAME -d YOUR_DATABASE -h localhost -W -c "SELECT * FROM table_name;"

# Backup database
pg_dump -U YOUR_USERNAME -h localhost -W YOUR_DATABASE > backup.sql

# Restore database
psql -U YOUR_USERNAME -h localhost -W YOUR_DATABASE < backup.sql

```

### Check Ports

```bash
sudo netstat -tulpn | grep -E ': 80|:5000|:5432'
```

## Troubleshooting

### Backend not starting

```bash
cd /var/www/backend
node server.js
# Check error message
```

### Database connection error

```bash
# Test connection
psql -U deepak -d deepak -h localhost

# Check pg_hba.conf
sudo cat /var/lib/pgsql/data/pg_hba.conf | grep -v "^#" | grep -v "^$"
```

### Nginx 404 errors

```bash
# Check backend is running
pm2 list

# Check Nginx logs
sudo tail -f /var/log/nginx/error.log
```

### Permission issues

```bash
# Fix backend directory permissions
sudo chown -R $USER:$USER /var/www/backend

# Fix frontend directory permissions
sudo chown -R nginx: nginx /var/www/html
```

## Monitoring and Maintenance

### Monitor Backend

```bash
# Real-time monitoring
pm2 monit

# Check memory/CPU usage
pm2 show backend
```

### Restart All Services

```bash
pm2 restart all
sudo systemctl restart nginx
sudo systemctl restart postgresql
```

### Auto-restart on Reboot

```bash
# PM2 startup script (already done in Step 5)
pm2 startup
pm2 save

# Verify services enabled
sudo systemctl is-enabled nginx
sudo systemctl is-enabled postgresql
```

## Conclusion

Your React app with Node.js backend and PostgreSQL is now deployed on AWS EC2! 🚀

**Access your app:**
- Frontend: `http://YOUR_EC2_IP/`
- API: `http://YOUR_EC2_IP/api/`

**With SSL (if configured):**
- Frontend: `https://yourdomain.com/`
- API: `https://yourdomain.com/api/`
