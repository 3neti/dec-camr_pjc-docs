# 🔧 Troubleshooting Guide

This guide provides comprehensive troubleshooting procedures for common issues in the CAMR PJC system. Use this guide to diagnose and resolve problems quickly.

---

## 📋 Quick Diagnosis

### System Health Checklist

```mermaid
flowchart TB
    A[Issue Reported] --> B{Component?}
    B -->|Database| C[Check Database Connection]
    B -->|Gateway| D[Check Gateway Connectivity]
    B -->|Application| E[Check Laravel Logs]
    B -->|Reports| F[Check Report Generation]
    
    C --> G[Review Error Logs]
    D --> G
    E --> G
    F --> G
    
    G --> H{Issue Resolved?}
    H -->|No| I[Escalate to Developer]
    H -->|Yes| J[Document Solution]
```

---

## 🗄️ Database Issues

### Problem: "SQLSTATE[HY000] [2002] Connection refused"

**Symptoms**: Application cannot connect to database

**Causes**:
- MySQL service not running
- Incorrect database credentials
- Wrong port configuration

**Solutions**:

```bash
# 1. Check MySQL service status
sudo systemctl status mysql

# 2. Start MySQL if stopped
sudo systemctl start mysql

# 3. Verify database credentials in .env
cat .env | grep DB_

# 4. Test connection manually
mysql -h localhost -P 3380 -u root -p

# 5. Clear Laravel config cache
php artisan config:clear
```

### Problem: "SQLSTATE[42S02]: Base table or view not found"

**Symptoms**: Missing table errors

**Causes**:
- Migrations not run
- Wrong database selected

**Solutions**:

```bash
# 1. Check current database
mysql -u root -p -e "SELECT DATABASE();"

# 2. Run migrations
php artisan migrate

# 3. Check migration status
php artisan migrate:status

# 4. If needed, reset and remigrate (⚠️ DESTRUCTIVE)
php artisan migrate:fresh --seed
```

### Problem: "Deadlock found when trying to get lock"

**Symptoms**: Random query failures under load

**Causes**:
- Concurrent updates to same records
- Long-running transactions

**Solutions**:

```sql
-- 1. Check for locked tables
SHOW OPEN TABLES WHERE In_use > 0;

-- 2. View current processes
SHOW PROCESSLIST;

-- 3. Kill problematic process (if identified)
KILL [process_id];

-- 4. Optimize frequently locked tables
OPTIMIZE TABLE meter_data;
```

---

## 🌐 Gateway Connectivity Issues

### Problem: Gateway shows as "Offline" (>= 1 day)

**Symptoms**: `DATEDIFF(NOW(), last_log_update) >= 1`

**Diagnostic Steps**:

```bash
# 1. Check gateway's last_log_update
mysql -u root -p meter_reading_pjc -e "
SELECT gateway_id, gateway_name, last_log_update, 
       DATEDIFF(NOW(), last_log_update) as days_offline 
FROM meter_gateway_table 
WHERE DATEDIFF(NOW(), last_log_update) >= 1;"

# 2. Ping gateway device
ping [gateway_ip_address]

# 3. Check if gateway can reach server
# (From gateway device)
curl http://[server_ip]/api/gateway-heartbeat

# 4. Review gateway logs
tail -f /var/log/gateway/gateway.log
```

**Common Causes & Solutions**:

| Cause | Solution |
|-------|----------|
| **Network outage** | Verify network connectivity, check switches |
| **Gateway device powered off** | Power cycle device, check power supply |
| **Firewall blocking** | Verify firewall rules allow traffic on required ports |
| **Gateway software crashed** | SSH into device, restart gateway service |
| **Database not updating** | Check API endpoint logs for errors |

### Problem: Gateway polling but data not saving

**Symptoms**: Gateway appears online but no new meter data

**Solutions**:

```bash
# 1. Check recent API calls
tail -f storage/logs/laravel.log | grep "gateway-data"

# 2. Verify gateway MAC address is correct
mysql -u root -p meter_reading_pjc -e "
SELECT gateway_id, gateway_name, gateway_mac FROM meter_gateway_table 
WHERE gateway_id = [gateway_id];"

# 3. Check if meters are associated with gateway
mysql -u root -p meter_reading_pjc -e "
SELECT COUNT(*) FROM meter_table WHERE gateway_id_idx = [gateway_id];"

# 4. Test API endpoint manually
curl -X POST http://localhost/api/gateway-data \
  -H "Content-Type: application/json" \
  -d '{"gateway_mac":"AA:BB:CC:DD:EE:FF","meter_data":[...]}'
```

---

## 📊 Report Generation Issues

### Problem: SAP Report shows incorrect data

**Symptoms**: Consumption values don't match expected

**Diagnostic Steps**:

```sql
-- 1. Verify cutoff time is 10:14:59
-- Check SAPReportController.php lines 107, 111, 243, 247

-- 2. Check data exists for time period
SELECT COUNT(*) FROM meter_data 
WHERE datetime BETWEEN '2024-01-01 10:14:59' AND '2024-01-31 10:14:59';

-- 3. Verify meter multipliers are correct
SELECT meter_id, meter_name, multiplier FROM meter_table;

-- 4. Check for missing data
SELECT meter_id, DATE(datetime) as date, COUNT(*) as readings
FROM meter_data
WHERE datetime BETWEEN '2024-01-01' AND '2024-01-31'
GROUP BY meter_id, DATE(datetime)
HAVING COUNT(*) < 96;  -- Should be 96 readings per day (15-min intervals)
```

### Problem: Report export timeout

**Symptoms**: Report generation fails after 60 seconds

**Causes**:
- Too much data (> 100,000 rows)
- Database query too slow

**Solutions**:

```php
// 1. Increase PHP max_execution_time
// In .htaccess or php.ini
set_time_limit(300);  // 5 minutes

// 2. Implement chunking in report controller
Excel::download(new RAWReportExport($data), 'report.xlsx', null, [
    'chunk_size' => 1000
]);

// 3. Add database indexes
CREATE INDEX idx_meter_data_datetime ON meter_data(datetime);
CREATE INDEX idx_meter_data_meter_id ON meter_data(meter_id);
```

---

## 🔐 Authentication Issues

### Problem: "Please provide a valid app key"

**Symptoms**: White screen or app key error

**Solutions**:

```bash
# 1. Generate new application key
php artisan key:generate

# 2. Clear config cache
php artisan config:clear

# 3. Verify APP_KEY in .env
grep APP_KEY .env

# 4. Restart web server
sudo systemctl restart php7.4-fpm
sudo systemctl restart nginx
```

### Problem: Session timeout too quickly

**Symptoms**: Users logged out after < 120 minutes

**Solutions**:

```bash
# 1. Check SESSION_LIFETIME in .env
grep SESSION_LIFETIME .env  # Should be 120

# 2. Verify session driver
grep SESSION_DRIVER .env  # Should be 'database'

# 3. Clear sessions table if corrupted
mysql -u root -p meter_reading_pjc -e "TRUNCATE TABLE sessions;"

# 4. Clear Laravel cache
php artisan cache:clear
php artisan config:clear
```

---

## 📧 Email Notification Issues

### Problem: Emails not sending

**Symptoms**: No emails received for user creation/password reset

**Solutions**:

```bash
# 1. Test SMTP connection
telnet smtp.gmail.com 587

# 2. Verify MAIL_ variables in .env
grep MAIL_ .env

# 3. Test email via Tinker
php artisan tinker
>>> Mail::raw('Test', fn($m) => $m->to('test@example.com'));

# 4. Check Laravel logs for mail errors
tail -f storage/logs/laravel.log | grep -i mail

# 5. Verify Gmail app password (if using Gmail)
# Visit: https://myaccount.google.com/apppasswords
```

---

## 🎨 Web Interface Issues

### Problem: Logo not displaying

**Symptoms**: Broken image icon in header

**Solutions**:

```sql
-- 1. Check if logo exists in database
SELECT LENGTH(image_logo) as logo_size FROM web_page_settings;

-- 2. Verify base64 encoding is valid
-- Logo should start with "iVBORw0KGgo..." for PNG or "/9j/4AAQ..." for JPEG

-- 3. Test logo display directly
SELECT SUBSTRING(image_logo, 1, 50) FROM web_page_settings;
```

```bash
# 4. Re-upload logo via web interface
# Admin > Click Header Title > Upload New Logo
```

### Problem: CSS changes not applying

**Symptoms**: Style changes in CSS files not visible

**Solutions**:

```bash
# 1. Clear browser cache
Ctrl+Shift+R (Windows/Linux)
Cmd+Shift+R (Mac)

# 2. Check if CSS file is being loaded
# Browser DevTools > Network > Filter: CSS

# 3. Verify file permissions
ls -la public/style/

# 4. Force reload assets
php artisan cache:clear
```

---

## 🚨 Performance Issues

### Problem: Slow page load times

**Symptoms**: Pages take > 5 seconds to load

**Diagnostic Steps**:

```bash
# 1. Check database query performance
# Enable query log in MySQL
SET GLOBAL general_log = 'ON';

# 2. Review slow query log
tail -f /var/log/mysql/mysql-slow.log

# 3. Check Laravel debug bar (if installed)
composer require barryvdh/laravel-debugbar --dev
```

**Common Solutions**:

```php
// 1. Add eager loading to reduce N+1 queries
$sites = SiteModel::with('gateways', 'meters')->get();

// 2. Cache frequently accessed data
$sites = Cache::remember('sites', 3600, function () {
    return SiteModel::all();
});

// 3. Add database indexes
CREATE INDEX idx_meter_data_composite ON meter_data(meter_id, datetime);
```

---

## 🔍 Debugging Techniques

### Enable Debug Mode

```bash
# .env file
APP_DEBUG=true
APP_ENV=local
```

**⚠️ Warning**: Never enable debug mode in production!

### Check Laravel Logs

```bash
# Real-time log monitoring
tail -f storage/logs/laravel.log

# Search for specific errors
grep -i "error" storage/logs/laravel.log

# View last 100 lines
tail -n 100 storage/logs/laravel.log
```

### Database Query Debugging

```php
// Enable query logging in controller
\DB::enableQueryLog();

// Your queries here
$sites = SiteModel::all();

// Dump queries
dd(\DB::getQueryLog());
```

### Network Debugging

```bash
# Test API endpoint
curl -X POST http://localhost/api/gateway-data \
  -H "Content-Type: application/json" \
  -d '{"gateway_mac":"AA:BB:CC:DD:EE:FF"}' \
  -v

# Check open ports
netstat -tuln | grep LISTEN

# Test database connection
mysqladmin -h localhost -P 3380 -u root -p ping
```

---

## 📚 Related Documentation

- [Known Issues](known-issues.md) - Known bugs and limitations
- [Installation Guide](../installation.md) - Initial setup
- [Database Schema](../database-schema.md) - Database structure
- [Configuration](../configuration.md) - System configuration

---

**Property:** PJC  
**Framework:** Laravel 8  
**Last Updated:** 2024-11-07
