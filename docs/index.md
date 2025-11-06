# CAMR PJC Documentation

Welcome to the **Centralized Automated Meter Reading (CAMR) System** documentation for **PJC Properties**.

## 🎯 Purpose

This documentation provides comprehensive guidance for developers, system administrators, and maintainers of the CAMR PJC system. Created as part of a **turnover process**, it covers everything from installation to advanced troubleshooting.

## 📋 What is CAMR?

The CAMR system is a Laravel 8-based web application that:

- **Monitors** electricity consumption across multiple properties
- **Collects** meter data from remote gateway devices (RTUs)
- **Generates** reports for SAP integration and analysis
- **Manages** sites, gateways, meters, and organizational hierarchies
- **Provides** real-time monitoring and offline detection

## ✨ Key Features

### 📊 Core Management Modules
- **Site Management** - Manage properties and locations
- **Gateway Management** - Configure and monitor RTU devices
- **Meter Management** - Track individual electricity meters
- **Building Management** - Organize meters by building structure
- **Location Management** - Map meters to specific EE rooms

### 📈 Reporting Capabilities
- **SAP Reports** - Formatted data for SAP system integration
- **RAW Reports** - Unprocessed meter data exports
- **Site Reports** - Per-site consumption analysis
- **Consumption Reports** - Detailed usage analysis
- **Demand Reports** - Peak demand tracking
- **Offline Reports** - Detection of offline gateways and meters
- **Site As-Built** - Infrastructure documentation

### 🔐 User Management
- Role-based access control
- Site-specific user permissions
- Activity logging and audit trails

### 🌐 Web Interface
- Customizable branding
- Responsive design
- DataTables for interactive data views

## 🏗️ System Architecture

```mermaid
flowchart TB
    Gateway[Gateway/RTU Devices]
    WebApp[CAMR Web Application]
    Database[(MySQL Database)]
    Users[Users/Administrators]
    SAP[SAP System]
    
    Gateway -->|Meter Data| WebApp
    WebApp -->|Store| Database
    Users -->|Manage & Monitor| WebApp
    WebApp -->|Generate Reports| SAP
    
    subgraph Laravel Application
        WebApp
    end
```

## 🚀 Quick Start

1. **[System Requirements](system-requirements.md)** - Check prerequisites
2. **[Installation Guide](installation.md)** - Set up the application
3. **[Overview](overview.md)** - Understand the architecture
4. **[Core Modules](modules/site-management.md)** - Learn key features

## 📚 Documentation Sections

### Getting Started
- [System Requirements](system-requirements.md)
- [Installation Guide](installation.md)
- [Overview](overview.md)

### System Architecture
- [Application Structure](architecture.md)
- [Technology Stack](technology-stack.md)
- [Data Flow](data-flow.md)

### Core Modules
- [Site Management](modules/site-management.md)
- [Gateway Management](modules/gateway-management.md)
- [Meter Management](modules/meter-management.md)
- [Building Management](modules/building-management.md)
- [Meter Location Management](modules/meter-location-management.md)

### Reporting
- [SAP Report](reports/sap-report.md)
- [RAW Report](reports/raw-report.md)
- [Site Report](reports/site-report.md)
- [Consumption Report](reports/consumption-report.md)
- [Demand Report](reports/demand-report.md)
- [Offline Report](reports/offline-report.md)
- [Site As-Built](reports/site-as-built.md)

## 🔑 Key Concepts

| Term | Description |
|------|-------------|
| **CAMR** | Centralized Automated Meter Reading system |
| **RTU** | Remote Terminal Unit (Gateway device) |
| **Gateway** | Device that collects data from meters |
| **Load Profile** | Time-series electricity consumption data |
| **Site** | Physical property location (mall, building) |
| **Building** | Structure within a site |
| **Meter Location** | Specific EE room within a building |
| **EE Room** | Electrical Equipment room |
| **SAP** | Systems, Applications & Products (ERP system) |

## 💡 Need Help?

- **Troubleshooting** - See [Maintenance Guide](maintenance/troubleshooting.md)
- **API Reference** - Check [Gateway Device API](api/gateway-device-api.md)
- **Glossary** - Visit [Appendices](appendices/glossary.md)

---

**Database:** `meter_reading_pjc`  
**Framework:** Laravel 8  
**Property:** PJC  
**Version:** 1.0
