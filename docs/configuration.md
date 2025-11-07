# ⚙️ Configuration Overview

The CAMR PJC system provides comprehensive configuration management capabilities that allow administrators to customize system behavior, organizational structure, email notifications, meter device protocols, and report generation settings. Proper configuration is essential for system initialization, operational efficiency, and integration with organizational workflows.

---

## 📋 Configuration Categories

The CAMR system manages six primary categories of configuration:

| Category | Purpose | Scope |
|----------|---------|-------|
| **Environment Setup** | Core application settings (database, mail, session) | System-wide |
| **Email Configuration** | SMTP settings and notification templates | System-wide |
| **Company & Division** | Organizational hierarchy management | Multi-tenant structure |
| **Configuration Files** | Meter device XML files and Modbus protocols | Device-specific |
| **Report Settings** | Report generation parameters and cutoff times | Report behavior |
| **Web Page Settings** | UI customization (logo, header, dimensions) | User interface |

---

## 🔧 Configuration Management Approach

### Environment-Based Configuration

The CAMR system follows Laravel's environment-based configuration pattern:

- **Copy.env file** - Contains all environment-specific variables (database credentials, SMTP settings, session lifetime)
- **config/ directory** - Laravel configuration files that read from environment variables
- **Runtime configuration** - Some settings stored in database tables for dynamic updates without deployment

### Database-Driven Configuration

Certain configurations are stored in database tables to allow runtime modifications:

```php
// Web page settings (single-row table)
web_page_settings - Logo, header title, dimensions

// Organizational structure
meter_company_table - Company definitions
meter_division_table - Division definitions

// Device protocols
meter_configuration_file - XML configuration files for different meter models
```

### Configuration Precedence

When configuration values can come from multiple sources:

1. **Environment variables** (Copy.env) - Highest priority for infrastructure settings
2. **Database tables** - Dynamic settings that change during operation
3. **Config files** (config/*.php) - Default values and fallback settings
4. **Hardcoded constants** - Used only for critical system constants

---

## 🎯 Configuration Workflow

### Initial System Setup

```mermaid
flowchart TB
    A[Fresh Installation] --> B[Copy Copy.env to .env]
    B --> C[Set Database Credentials]
    C --> D[Configure SMTP Settings]
    D --> E[Generate APP_KEY]
    E --> F[Run Migrations]
    F --> G[Seed Web Page Settings]
    G --> H[Create Companies & Divisions]
    H --> I[Upload Meter Config Files]
    I --> J[System Ready]
    
    style A fill:#e1f5ff
    style J fill:#c8e6c9
```

### Runtime Configuration Updates

```mermaid
flowchart LR
    A[Admin User] --> B{Configuration Type}
    B -->|Environment| C[Modify .env<br/>Requires Restart]
    B -->|Company/Division| D[CRUD Operations<br/>Immediate Effect]
    B -->|Meter Config| E[Upload XML<br/>Gateway Refresh]
    B -->|Web Settings| F[Update Logo/Header<br/>Immediate Effect]
    
    C --> G[php artisan config:cache]
    D --> H[DataTables Reload]
    E --> I[Gateway Polls New Config]
    F --> H
```

---

## 🔐 Security Considerations

### Sensitive Information Protection

```bash
# Copy.env file permissions (never commit to version control)
chmod 600 .env

# Database credentials
DB_USERNAME=root
DB_PASSWORD=***********  # Strong password required

# SMTP credentials
MAIL_USERNAME=smtp_user@example.com
MAIL_PASSWORD=***********  # App-specific password for Gmail

# Application key (unique per installation)
APP_KEY=base64:aX5Yg7cTEia7Y/egSkcb/f0ofcATkG4NeTHMuTj5Kkg=
```

### Configuration File Validation

- **Company names** - Must be unique across the system
- **Division codes** - Must be unique identifiers
- **Meter configuration files** - XML schema validation before upload
- **SMTP settings** - Connection test before saving

---

## 📊 Configuration Tables Schema

### Company Table

```sql
-- Table: meter_company_table
CREATE TABLE meter_company_table (
    company_id INT AUTO_INCREMENT PRIMARY KEY,
    company_code VARCHAR(255) NULL,
    company_name VARCHAR(255) NOT NULL UNIQUE,
    created_by_user_idx INT NOT NULL,
    created_at DATETIME NULL,
    modified_by_user_idx INT NULL,
    updated_at DATETIME NULL
);
```

### Division Table

```sql
-- Table: meter_division_table
CREATE TABLE meter_division_table (
    division_id INT AUTO_INCREMENT PRIMARY KEY,
    division_code VARCHAR(255) NOT NULL UNIQUE,
    division_name VARCHAR(255) NOT NULL UNIQUE,
    created_by_user_idx INT NOT NULL,
    created_at DATETIME NULL,
    modified_by_user_idx INT NULL,
    updated_at DATETIME NULL
);
```

### Configuration File Table

```sql
-- Table: meter_configuration_file
CREATE TABLE meter_configuration_file (
    config_id INT AUTO_INCREMENT PRIMARY KEY,
    meter_model TEXT,
    config_file TEXT NOT NULL,  -- XML filename or content
    created_by_user_idx INT NOT NULL,
    created_at DATETIME NULL,
    modified_by_user_idx INT NULL,
    updated_at DATETIME NULL
);
```

### Web Page Settings Table

```sql
-- Table: web_page_settings (single-row table, no primary key)
CREATE TABLE web_page_settings (
    default_web_settings INT NULL DEFAULT 1,
    navigation_header_title VARCHAR(255) NULL DEFAULT 'Lighting Automation System',
    image_logo LONGBLOB,
    header_navigation_width DOUBLE NULL DEFAULT 70,
    login_page_logo_width DOUBLE NULL,
    created_at DATETIME NULL,
    created_by_user_idx INT NULL,
    updated_at DATETIME NULL,
    modified_by_user_idx INT NULL
);
```

---

## 🔄 Configuration Migration

### Migrating to New Environment

When moving the CAMR system to a new server or environment:

1. **Copy configuration files**
   ```bash
   # Copy environment file
   cp Copy.env .env
   
   # Update environment-specific values
   nano .env  # Edit DB_HOST, DB_PORT, MAIL_HOST, APP_URL
   ```

2. **Export database-driven configurations**
   ```bash
   # Export company and division data
   mysqldump -u root meter_reading_pjc meter_company_table meter_division_table > org_config.sql
   
   # Export meter configuration files
   mysqldump -u root meter_reading_pjc meter_configuration_file > meter_config.sql
   ```

3. **Import to new environment**
   ```bash
   mysql -u root meter_reading_pjc < org_config.sql
   mysql -u root meter_reading_pjc < meter_config.sql
   ```

4. **Clear and rebuild cache**
   ```bash
   php artisan config:clear
   php artisan cache:clear
   php artisan config:cache
   ```

---

## 🛠️ Configuration Management Tools

### Artisan Commands

```bash
# View current configuration
php artisan config:show

# Cache configuration for performance
php artisan config:cache

# Clear configuration cache
php artisan config:clear

# Generate new application key
php artisan key:generate
```

### Database Seeding

```bash
# Seed initial web page settings
php artisan db:seed --class=WebPageSettingsSeeder

# Seed company and division data
php artisan db:seed --class=OrganizationSeeder
```

---

## ✅ Configuration Checklist

### Pre-Deployment

- [ ] Copy.env file created and populated
- [ ] Database credentials tested
- [ ] SMTP settings verified with test email
- [ ] APP_KEY generated (php artisan key:generate)
- [ ] File permissions set correctly (storage/, bootstrap/cache/)
- [ ] Web page settings initialized

### Post-Deployment

- [ ] Companies and divisions created
- [ ] Meter configuration files uploaded
- [ ] User accounts created with proper access levels
- [ ] Gateway devices registered and polling
- [ ] Report generation tested
- [ ] Email notifications tested

---

## 🚨 Troubleshooting Configuration Issues

### Common Configuration Problems

| Issue | Cause | Solution |
|-------|-------|----------|
| Database connection errors | Incorrect DB_HOST or credentials | Verify Copy.env DB_* variables |
| Email not sending | Invalid SMTP settings | Test with `php artisan tinker` and Mail facade |
| Config changes not applied | Cached configuration | Run `php artisan config:clear` |
| Session timeout too short | SESSION_LIFETIME too low | Increase to 120 minutes or more |
| White screen (500 error) | Missing or invalid APP_KEY | Run `php artisan key:generate` |

### Configuration Validation

```php
// Test database connection
php artisan tinker
>>> DB::connection()->getPdo();

// Test SMTP configuration
php artisan tinker
>>> Mail::raw('Test email', function($msg) { $msg->to('test@example.com'); });

// Verify configuration values
php artisan tinker
>>> config('database.connections.mysql');
>>> config('mail.mailers.smtp');
```

---

## 📚 Related Documentation

- [Environment Setup](configuration/environment.md) - Detailed .env configuration
- [Email Configuration](configuration/email.md) - SMTP setup and email templates
- [Company & Division](configuration/company-division.md) - Organizational hierarchy
- [Configuration Files](configuration/config-files.md) - Meter XML protocols
- [Report Settings](configuration/report-settings.md) - Report generation parameters
- [Installation Guide](installation.md) - Initial system setup
- [Database Schema](database-schema.md) - Complete database structure
