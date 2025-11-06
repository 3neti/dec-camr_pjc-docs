# System Requirements

## 📋 Overview

This page outlines the system requirements for installing and running the CAMR PJC application.

## 🖥️ Server Requirements

### Minimum Requirements

- **Operating System:** Linux (Ubuntu 20.04+ recommended) or Windows Server
- **Web Server:** Apache 2.4+ or Nginx 1.18+
- **PHP Version:** 7.3, 7.4, 8.0, or 8.2
- **Database:** MySQL 5.7+ or 8.0+
- **RAM:** 2GB minimum (4GB+ recommended)
- **Disk Space:** 10GB minimum
- **Network:** Stable internet connection for gateway communication

### PHP Extensions Required

```bash
- OpenSSL PHP Extension
- PDO PHP Extension
- Mbstring PHP Extension
- Tokenizer PHP Extension
- XML PHP Extension
- Ctype PHP Extension
- JSON PHP Extension
- BCMath PHP Extension
- Fileinfo PHP Extension
- GD PHP Extension (for image processing)
- Zip PHP Extension
```

## 💻 Development Environment

### Local Development

- **Composer:** 2.0+ for dependency management
- **Node.js:** 14+ and NPM for asset compilation
- **Git:** For version control

### Recommended Tools

- **IDE:** PHPStorm, VS Code, or Sublime Text
- **Database Client:** MySQL Workbench, phpMyAdmin, or TablePlus
- **API Testing:** Postman or Insomnia

## 🌐 Browser Requirements

### Supported Browsers

- **Google Chrome:** Version 90+
- **Mozilla Firefox:** Version 88+
- **Microsoft Edge:** Version 90+
- **Safari:** Version 14+

!!! note "Note"
    Internet Explorer is not supported.

## 📡 Gateway Device Requirements

### RTU/Gateway Specifications

- HTTP/HTTPS communication capability
- Stable network connectivity
- Configured to POST data to application endpoints
- Support for JSON payload format

## 🔐 Security Requirements

- **SSL Certificate:** Recommended for production
- **Firewall:** Configured to allow HTTP/HTTPS traffic
- **SSH Access:** For server management (if Linux)
- **Database Access:** Restricted to application server only

## 📚 Next Steps

- [Installation Guide](installation.md)
- [Configuration](configuration.md)

---

**Property:** PJC  
**Framework:** Laravel 8
