# Technology Stack

## 📋 Overview

This document provides a comprehensive overview of the technologies, frameworks, packages, and tools used in the CAMR PJC application.

## 🏗️ Core Framework

### Backend Framework

**Laravel 8.x**
- **Version:** 8.0+
- **Language:** PHP 7.3+ / 8.0+ / 8.2+
- **Type:** Full-stack MVC framework
- **License:** MIT
- **Documentation:** https://laravel.com/docs/8.x

**Key Features Used:**
- Eloquent ORM for database operations
- Blade templating engine
- Laravel Mix for asset compilation
- Database migrations and seeders
- Middleware for authentication and authorization
- Session-based authentication
- Validation and form requests
- Event broadcasting
- Task scheduling

### Web Server

**Supported:**
- Apache 2.4+ with mod_rewrite
- Nginx 1.18+

### Database

**MySQL / MariaDB**
- **Version:** MySQL 5.7+ or 8.0+
- **Database Name:** `meter_reading_pjc`
- **Character Set:** utf8mb4
- **Collation:** utf8mb4_unicode_ci
- **Engine:** InnoDB (default)

## 📦 PHP Dependencies

Defined in `composer.json`:

### Core Dependencies

| Package | Version | Purpose |
|---------|---------|----------|
| `php` | ^7.0\|7.3\|^8.0\|^8.2 | PHP runtime |
| `laravel/framework` | ^8.0 | Core framework |
| `laravel/tinker` | ^2.5 | Interactive REPL |

### HTTP & Communication

| Package | Version | Purpose |
|---------|---------|----------|
| `guzzlehttp/guzzle` | ^6.3.1\|^7.0.1 | HTTP client for API requests |
| `fruitcake/laravel-cors` | ^2.0 | CORS support |
| `fideloper/proxy` | ^4.4 | Trusted proxy support |

### Data Handling

| Package | Version | Purpose |
|---------|---------|----------|
| `maatwebsite/excel` | ^3.1 | Excel import/export |
| `phpoffice/phpspreadsheet` | ^1.19 | Spreadsheet manipulation |
| `yajra/laravel-datatables-oracle` | ^9.0 | Server-side DataTables |

### Activity Logging

| Package | Version | Purpose |
|---------|---------|----------|
| `spatie/laravel-activitylog` | ^3.17 | Audit trail logging |

### Development Dependencies

| Package | Version | Purpose |
|---------|---------|----------|
| `facade/ignition` | ^2.0 | Error page |
| `fakerphp/faker` | ^1.9.1 | Test data generation |
| `mockery/mockery` | ^1.3.1 | Mocking for tests |
| `nunomaduro/collision` | ^4.3 | CLI error reporting |
| `phpunit/phpunit` | ^8.5.8\|^9.3.3 | Testing framework |

## 🎨 Frontend Stack

### Templating

**Blade Templates**
- Laravel's native templating engine
- Component-based architecture
- Template inheritance
- Directives for control structures

### CSS Framework

**Bootstrap 4**
- Responsive grid system
- Component library
- Utility classes
- Custom CAMR styling

### JavaScript Libraries

| Library | Version | Purpose |
|---------|---------|----------|
| jQuery | 3.x | DOM manipulation, AJAX |
| DataTables | 1.10.x | Interactive tables with server-side processing |
| Bootstrap JS | 4.x | Bootstrap components |
| Axios | ^0.19 | HTTP client |
| Chart.js | * | Data visualization (if used) |

### Build Tools

**Laravel Mix**
- **Version:** ^5.0.1
- **Purpose:** Asset compilation (Webpack wrapper)
- **Config File:** `webpack.mix.js`

**NPM Scripts:**
```json
"dev": "npm run development",
"watch": "npm run development -- --watch",
"production": "npm run production"
```

**Dependencies:**
```json
{
  "axios": "^0.19",
  "cross-env": "^7.0",
  "laravel-mix": "^5.0.1",
  "lodash": "^4.17.19",
  "sass": "^1.15.2",
  "sass-loader": "^8.0.0"
}
```

## 🔧 Development Tools

### Package Management

**Composer**
- **Version:** 2.0+
- **Purpose:** PHP dependency management
- **Config:** `composer.json`

**NPM**
- **Version:** 6.x / 7.x+
- **Purpose:** JavaScript dependency management
- **Config:** `package.json`

### Version Control

**Git**
- Distributed version control
- `.gitignore` configured for Laravel projects

### Artisan CLI

Laravel's command-line interface:

**Common Commands:**
```bash
php artisan migrate         # Run migrations
php artisan db:seed        # Seed database
php artisan cache:clear    # Clear cache
php artisan route:list     # List routes
php artisan tinker         # Interactive shell
php artisan schedule:run   # Run scheduled tasks
```

## 📡 External Integrations

### Email

**SMTP Configuration**
- **Default:** Gmail SMTP
- **Port:** 587 (TLS)
- **Alternative:** Any SMTP server
- **Protocol:** TLS encryption

### Gateway Devices

**RTU/Gateway Communication**
- **Protocol:** HTTP/HTTPS POST
- **Format:** JSON payloads
- **Endpoints:** Custom Laravel controllers
- **Authentication:** None (internal network)

## 🗄️ Database Technologies

### Query Builder

**Laravel Eloquent ORM**
- Active Record pattern
- Relationship management
- Query scopes
- Soft deletes support

**Raw Query Support:**
- DB facade for complex queries
- Query builder for fluent interface

### Migrations

**Laravel Migrations**
- Version control for database schema
- Rollback capability
- Seeding support
- 17 migration files for CAMR PJC

## 🔐 Security

### Authentication

**Laravel Session-based Auth**
- Session driver: Database
- Password hashing: Bcrypt
- CSRF protection: Built-in
- Session lifetime: 120 minutes (configurable)

### Authorization

**Custom Middleware**
- `isLoggedIn` - Check authentication
- `alreadyLoggedIn` - Redirect if authenticated
- Role-based access control (Administrator/User)

### Data Protection

**Measures:**
- Password hashing with Bcrypt
- CSRF token validation
- SQL injection prevention (Eloquent/Query Builder)
- XSS protection (Blade escaping)
- HTTPS support (recommended)

## 📊 Data Processing

### Excel Operations

**Maatwebsite Excel Package**
- Import meters from Excel
- Export reports to Excel
- Support for multiple formats (XLSX, CSV)
- Memory-efficient processing

**PhpSpreadsheet**
- Advanced spreadsheet operations
- Cell formatting
- Formula support
- Chart generation

### DataTables

**Yajra DataTables**
- Server-side processing
- Pagination
- Sorting and filtering
- AJAX support
- Export functionality

## 📝 Logging & Monitoring

### Application Logging

**Laravel Log System**
- **Driver:** Stack (multiple channels)
- **Storage:** `storage/logs/laravel.log`
- **Rotation:** Daily
- **Levels:** Emergency, Alert, Critical, Error, Warning, Notice, Info, Debug

### Activity Logging

**Spatie Activity Log**
- User action tracking
- Model change logging
- Causer and subject tracking
- Properties storage (JSON)
- Searchable audit trail

## ⚙️ Configuration Management

### Environment Configuration

**`.env` File**
- Application settings
- Database credentials
- Mail configuration
- Session settings
- API keys (if any)

**Config Files:**
- `config/app.php` - Application settings
- `config/database.php` - Database connections
- `config/mail.php` - Email configuration
- `config/session.php` - Session settings
- `config/datatables.php` - DataTables config

## 🚀 Deployment Stack

### Production Environment

**Recommended Setup:**
```
Web Server: Nginx 1.18+ or Apache 2.4+
PHP: 8.0+ with PHP-FPM
Database: MySQL 8.0+ or MariaDB 10.5+
Cache: File-based (or Redis for better performance)
Session: Database driver
Queue: Sync (or Redis for async jobs)
```

### SSL/TLS

**Let's Encrypt**
- Free SSL certificates
- Automatic renewal with Certbot
- HTTP to HTTPS redirect

## 🧪 Testing

### Testing Framework

**PHPUnit**
- **Version:** ^8.5.8 | ^9.3.3
- **Config:** `phpunit.xml`
- Unit testing
- Feature testing
- Database testing

**Test Utilities:**
- **Faker:** Test data generation
- **Mockery:** Object mocking
- **Collision:** Better error output

## 📈 Performance

### Caching

**Laravel Cache System**
- **Driver:** File (default)
- **Alternative:** Redis (recommended for production)
- **Cached Items:**
  - Configuration
  - Routes
  - Views
  - Application cache

### Optimization

**Production Optimizations:**
```bash
php artisan config:cache    # Cache configuration
php artisan route:cache     # Cache routes
php artisan view:cache      # Cache Blade views
composer install --optimize-autoloader --no-dev
```

## 🔄 Task Scheduling

**Laravel Scheduler**
- Cron-based task scheduling
- Defined in `app/Console/Kernel.php`
- Runs via single cron entry:
  ```cron
  * * * * * cd /path-to-app && php artisan schedule:run >> /dev/null 2>&1
  ```

## 🛠️ Development Environment

### Local Development

**Options:**
- **Laravel Valet** (macOS)
- **Laravel Homestead** (Vagrant)
- **Docker** (containerized)
- **XAMPP/WAMP** (Windows)
- **MAMP** (macOS/Windows)

### IDE Recommendations

**PhpStorm**
- Laravel plugin support
- Blade syntax highlighting
- Database tools
- Git integration

**VS Code**
- Laravel extensions
- Blade formatter
- PHP Intelephense
- GitLens

## 📚 Version Matrix

### Compatibility

| Component | Minimum Version | Recommended Version |
|-----------|----------------|---------------------|
| PHP | 7.3 | 8.0+ |
| MySQL | 5.7 | 8.0 |
| Apache | 2.4 | 2.4+ |
| Nginx | 1.18 | 1.20+ |
| Composer | 2.0 | 2.5+ |
| Node.js | 12.x | 16.x+ |
| NPM | 6.x | 8.x+ |

## 🔗 Technology References

### Official Documentation

- **Laravel 8:** https://laravel.com/docs/8.x
- **PHP:** https://www.php.net/docs.php
- **MySQL:** https://dev.mysql.com/doc/
- **Composer:** https://getcomposer.org/doc/
- **Bootstrap 4:** https://getbootstrap.com/docs/4.6/
- **jQuery:** https://api.jquery.com/
- **DataTables:** https://datatables.net/manual/

### Package Documentation

- **Laravel Excel:** https://docs.laravel-excel.com/
- **Yajra DataTables:** https://yajrabox.com/docs/laravel-datatables/
- **Spatie Activity Log:** https://spatie.be/docs/laravel-activitylog/
- **PhpSpreadsheet:** https://phpspreadsheet.readthedocs.io/

## 🎯 Technology Decisions

### Why Laravel 8?

- **Mature ecosystem** - Extensive package availability
- **MVC architecture** - Clean separation of concerns
- **Eloquent ORM** - Intuitive database operations
- **Blade templates** - Powerful templating engine
- **Built-in features** - Authentication, validation, routing
- **Active community** - Large support base

### Why MySQL?

- **Proven reliability** - Industry standard for web applications
- **Performance** - Handles large datasets efficiently
- **ACID compliance** - Data integrity
- **InnoDB engine** - Foreign key support, transactions
- **Wide hosting support** - Available on most platforms

### Why DataTables?

- **Server-side processing** - Handles large datasets
- **Rich features** - Sorting, filtering, pagination
- **Export options** - Excel, CSV, PDF
- **Responsive** - Mobile-friendly tables
- **Laravel integration** - Yajra package provides seamless integration

## 📊 System Architecture Diagram

```mermaid
flowchart TB
    subgraph Frontend
        Blade[Blade Templates]
        Bootstrap[Bootstrap 4]
        jQuery[jQuery]
        DataTables[DataTables.js]
    end
    
    subgraph Backend
        Laravel[Laravel 8]
        Eloquent[Eloquent ORM]
        Controllers[Controllers]
        Middleware[Middleware]
    end
    
    subgraph Data
        MySQL[(MySQL Database)]
        Session[(Session Store)]
        Logs[Log Files]
    end
    
    subgraph External
        Gateway[RTU Gateways]
        SMTP[Email Server]
    end
    
    Blade --> Laravel
    jQuery --> Controllers
    DataTables --> Controllers
    Controllers --> Eloquent
    Eloquent --> MySQL
    Middleware --> Controllers
    Laravel --> Session
    Laravel --> Logs
    Gateway --> Controllers
    Controllers --> SMTP
```

## 📚 Related Documentation

- [System Requirements](system-requirements.md) - Prerequisites
- [Installation](installation.md) - Setup instructions
- [Application Architecture](architecture.md) - System design
- [Database Schema](database-schema.md) - Database structure

---

**Property:** PJC  
**Framework:** Laravel 8  
**PHP Version:** 7.3+ / 8.0+ / 8.2+  
**Database:** MySQL 5.7+ / 8.0+
