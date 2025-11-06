# Installation Guide

## 📋 Overview

This guide provides step-by-step instructions for installing and configuring the CAMR PJC application on a fresh server.

## ✅ Prerequisites

Before installation, ensure you have:

- Server meeting [System Requirements](system-requirements.md)
- Root or sudo access
- SSH access to the server
- MySQL/MariaDB installed
- PHP 7.3, 7.4, 8.0, or 8.2 installed with required extensions
- Composer installed globally
- Git installed

## 📦 Installation Steps

### 1. Clone the Repository

```bash
cd /var/www
sudo git clone <repository-url> camr-pjc
cd camr-pjc
```

### 2. Set Directory Permissions

```bash
sudo chown -R www-data:www-data /var/www/camr-pjc
sudo chmod -R 755 /var/www/camr-pjc
sudo chmod -R 775 /var/www/camr-pjc/storage
sudo chmod -R 775 /var/www/camr-pjc/bootstrap/cache
```

### 3. Install PHP Dependencies

```bash
composer install --no-dev --optimize-autoloader
```

For development environment:
```bash
composer install
```

### 4. Configure Environment

Copy the environment configuration:

```bash
cp Copy.env .env
```

Edit `.env` file with your settings:

```bash
nano .env
```

#### Environment Configuration

```env
APP_NAME=AMR
APP_ENV=production
APP_KEY=base64:aX5Yg7cTEia7Y/egSkcb/f0ofcATkG4NeTHMuTj5Kkg=
APP_DEBUG=false
APP_URL=https://your-domain.com

LOG_CHANNEL=stack

DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=meter_reading_pjc
DB_USERNAME=your_db_user
DB_PASSWORD=your_db_password

SESSION_DRIVER=database
SESSION_LIFETIME=120

MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your_email@gmail.com
MAIL_PASSWORD=your_app_password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=your_email@gmail.com
MAIL_FROM_NAME="Centralized Automated Meter Reading"
```

!!! warning "Important"
    - Set `APP_ENV=production` for production servers
    - Set `APP_DEBUG=false` in production
    - Generate a new `APP_KEY` using `php artisan key:generate`
    - Use strong database credentials

### 5. Create Database

Log into MySQL and create the database:

```bash
mysql -u root -p
```

```sql
CREATE DATABASE meter_reading_pjc CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'camr_user'@'localhost' IDENTIFIED BY 'strong_password';
GRANT ALL PRIVILEGES ON meter_reading_pjc.* TO 'camr_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### 6. Run Database Migrations

```bash
php artisan migrate
```

This will create all necessary tables:
- `user_access_group`
- `meter_company_table`
- `user_tb`
- `meter_building_table`
- `live_meter_data`
- `meter_configuration_file`
- `meter_location_table`
- `activity_log`
- `meter_site`
- `meter_details`
- `load_profile`
- `meter_rtu`
- `meter_division_table`
- `meter_data`
- `web_page_settings`
- `sessions`

### 7. Compile Frontend Assets

Install Node.js dependencies:

```bash
npm install
```

Compile assets:

```bash
# For production
npm run production

# For development
npm run dev
```

### 8. Configure Web Server

#### Apache Configuration

Create a new virtual host:

```bash
sudo nano /etc/apache2/sites-available/camr-pjc.conf
```

```apache
<VirtualHost *:80>
    ServerName your-domain.com
    ServerAlias www.your-domain.com
    ServerAdmin admin@your-domain.com
    DocumentRoot /var/www/camr-pjc/public

    <Directory /var/www/camr-pjc/public>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/camr-pjc-error.log
    CustomLog ${APACHE_LOG_DIR}/camr-pjc-access.log combined
</VirtualHost>
```

Enable the site and required modules:

```bash
sudo a2ensite camr-pjc
sudo a2enmod rewrite
sudo systemctl reload apache2
```

#### Nginx Configuration

Create a new server block:

```bash
sudo nano /etc/nginx/sites-available/camr-pjc
```

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name your-domain.com www.your-domain.com;
    root /var/www/camr-pjc/public;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";

    index index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.0-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

Enable the site:

```bash
sudo ln -s /etc/nginx/sites-available/camr-pjc /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 9. Set Up SSL Certificate (Recommended)

Using Certbot for Let's Encrypt:

```bash
sudo apt install certbot python3-certbot-apache  # For Apache
# OR
sudo apt install certbot python3-certbot-nginx   # For Nginx

sudo certbot --apache  # For Apache
# OR
sudo certbot --nginx   # For Nginx
```

### 10. Create Initial Admin User

You'll need to manually insert an admin user into the database:

```sql
USE meter_reading_pjc;

INSERT INTO user_tb (
    user_id_sap,
    user_name,
    user_real_name,
    user_password,
    user_type,
    user_access,
    user_email_address,
    created_by_user_idx,
    created_at,
    modified_by_user_idx,
    updated_at
) VALUES (
    'ADMIN001',
    'admin',
    'System Administrator',
    '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', -- password: "password"
    'Administrator',
    'All',
    'admin@pjc.com',
    1,
    NOW(),
    1,
    NOW()
);
```

!!! danger "Security"
    Change the default password immediately after first login!

### 11. Set Up Scheduled Tasks

Add to crontab for background tasks:

```bash
sudo crontab -e
```

Add this line:

```cron
* * * * * cd /var/www/camr-pjc && php artisan schedule:run >> /dev/null 2>&1
```

### 12. Configure File Storage

Ensure storage link exists:

```bash
php artisan storage:link
```

### 13. Clear and Optimize Cache

```bash
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan optimize
```

## ✅ Verification

### Test Web Access

1. Navigate to your domain: `https://your-domain.com`
2. You should see the login page
3. Login with the admin credentials created earlier
4. Change the default password

### Test Gateway API

Test if gateway devices can reach the API endpoint:

```bash
curl -X POST https://your-domain.com/api/gateway-device/test \
  -H "Content-Type: application/json" \
  -d '{"test": "data"}'
```

### Check Logs

Monitor logs for any errors:

```bash
tail -f /var/www/camr-pjc/storage/logs/laravel.log
```

## 🔧 Post-Installation Configuration

### 1. Create Company and Division

Log into the web interface and:
1. Navigate to Company Management
2. Create a company record for PJC
3. Create divisions as needed

### 2. Add Initial Site

1. Navigate to Site Management
2. Click "Add New Site"
3. Fill in site details
4. Save the site

### 3. Configure Web Settings

1. Navigate to Web Settings
2. Upload company logo
3. Set branding colors
4. Configure site name and description

### 4. Add Users

1. Navigate to User Management
2. Add users with appropriate roles
3. Assign site access permissions

## 🔄 Updating the Application

### Pull Updates

```bash
cd /var/www/camr-pjc
sudo git pull origin main
```

### Update Dependencies

```bash
composer install --no-dev --optimize-autoloader
npm install
npm run production
```

### Run Migrations

```bash
php artisan migrate
```

### Clear Cache

```bash
php artisan config:clear
php artisan route:clear
php artisan view:clear
php artisan cache:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

## 🐛 Troubleshooting

### Permission Issues

If you encounter permission errors:

```bash
sudo chown -R www-data:www-data /var/www/camr-pjc
sudo chmod -R 755 /var/www/camr-pjc
sudo chmod -R 775 /var/www/camr-pjc/storage
sudo chmod -R 775 /var/www/camr-pjc/bootstrap/cache
```

### Database Connection Errors

- Verify database credentials in `.env`
- Check MySQL is running: `sudo systemctl status mysql`
- Test connection: `mysql -u camr_user -p meter_reading_pjc`

### 500 Internal Server Error

- Check Laravel logs: `/var/www/camr-pjc/storage/logs/laravel.log`
- Check web server logs
- Ensure `.env` file exists and is readable
- Run `php artisan config:clear`

### Session/Cache Issues

```bash
php artisan cache:clear
php artisan config:clear
php artisan view:clear
```

## 📚 Next Steps

- [Configuration](configuration.md) - Detailed configuration options
- [User Management](user-management.md) - Managing users and permissions
- [Site Management](modules/site-management.md) - Adding sites and gateways
- [Gateway Device API](api/gateway-device-api.md) - Configuring gateway devices

---

**Property:** PJC  
**Framework:** Laravel 8  
**Database:** `meter_reading_pjc`
