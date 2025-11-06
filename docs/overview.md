# System Overview

## 📋 Introduction

The **Centralized Automated Meter Reading (CAMR) System** for PJC Properties is a comprehensive web-based application designed to monitor, collect, and report electricity consumption data across multiple property locations.

## 🎯 Business Objectives

The CAMR system addresses key business needs:

1. **Automated Data Collection** - Eliminate manual meter reading
2. **Real-time Monitoring** - Track consumption patterns continuously
3. **SAP Integration** - Seamless data export to enterprise systems
4. **Offline Detection** - Quickly identify non-communicating devices
5. **Hierarchical Organization** - Manage complex property structures
6. **Access Control** - Role-based permissions for different user types

## 🏗️ System Architecture

### High-Level Architecture

```mermaid
flowchart TB
    subgraph Field
        M1[Meter 1]
        M2[Meter 2]
        M3[Meter 3]
        RTU[Gateway/RTU]
    end
    
    subgraph Web Server
        Laravel[Laravel Application]
        Auth[Authentication]
        Controllers[Controllers]
        Models[Eloquent Models]
    end
    
    subgraph Database
        MySQL[(MySQL DB)]
    end
    
    subgraph Users
        Admin[Administrator]
        User[Regular User]
    end
    
    M1 --> RTU
    M2 --> RTU
    M3 --> RTU
    RTU -->|HTTP POST| Laravel
    Laravel --> MySQL
    Admin --> Auth
    User --> Auth
    Auth --> Controllers
    Controllers --> Models
    Models --> MySQL
```

### Component Overview

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Web Application** | Laravel 8 | Core business logic and UI |
| **Database** | MySQL | Data persistence |
| **Frontend** | Blade Templates + JavaScript | User interface |
| **Gateway Devices** | RTU Hardware | Field data collection |
| **Authentication** | Laravel Session | User access control |
| **Reporting** | Laravel Excel | Report generation |

## 📊 Data Hierarchy

The system organizes data in a hierarchical structure:

```mermaid
flowchart TB
    Company[Company]
    Division[Division]
    Site[Site]
    Building[Building]
    Location[Meter Location / EE Room]
    Gateway[Gateway]
    Meter[Meter]
    Data[Meter Data]
    
    Company --> Division
    Division --> Site
    Site --> Building
    Building --> Location
    Site --> Gateway
    Gateway --> Meter
    Location --> Meter
    Meter --> Data
```

### Hierarchy Explanation

1. **Company** - Top-level organization (e.g., PJC)
2. **Division** - Business division or department
3. **Site** - Physical property location (mall, building complex)
4. **Building** - Individual structure within a site
5. **Meter Location (EE Room)** - Electrical equipment room
6. **Gateway** - RTU device collecting meter data
7. **Meter** - Individual electricity meter
8. **Meter Data** - Time-series consumption readings

## 🔄 Data Flow

### Data Collection Flow

```mermaid
flowchart LR
    Meter[Electricity Meter]
    Gateway[Gateway Device]
    API[Device API Endpoint]
    Controller[Controller]
    Database[(Database)]
    
    Meter -->|RS485/Modbus| Gateway
    Gateway -->|HTTP POST| API
    API --> Controller
    Controller -->|Eloquent ORM| Database
```

### Report Generation Flow

```mermaid
flowchart LR
    User[User]
    WebUI[Web Interface]
    Controller[Report Controller]
    Model[Eloquent Model]
    Database[(Database)]
    Excel[Excel Export]
    
    User -->|Request Report| WebUI
    WebUI --> Controller
    Controller --> Model
    Model --> Database
    Database -->|Query Results| Model
    Model --> Controller
    Controller --> Excel
    Excel -->|Download| User
```

## 🔑 Key Features

### Site Management
- Create and manage multiple property sites
- Configure site-specific settings
- Track site status and connectivity

### Gateway Management
- Register RTU devices
- Monitor gateway health and connectivity
- Configure data collection parameters
- Enable/disable features (SSH, CSV update, load profile)

### Meter Management
- Add meters to gateways
- Configure meter parameters
- Track meter status
- Import meters via Excel

### Building & Location Management
- Organize meters by building structure
- Define EE rooms and locations
- Maintain hierarchical relationships

### Reporting
- **SAP Report** - Formatted for SAP integration
- **RAW Report** - Unprocessed meter data
- **Site Report** - Site-level analysis
- **Consumption Report** - Usage analysis
- **Demand Report** - Peak demand tracking
- **Offline Report** - Non-communicating devices
- **Site As-Built** - Infrastructure documentation

### User Management
- Role-based access (Admin/User)
- Site-specific permissions
- Activity logging

## 💾 Database Schema

### Core Tables

| Table | Purpose |
|-------|---------|
| `meter_site_table` | Site information |
| `meter_rtu_table` | Gateway/RTU devices |
| `meter_details_table` | Meter configuration |
| `meter_data_table` | Time-series meter readings |
| `live_meter_data` | Latest meter values |
| `meter_building_table` | Building information |
| `meter_location_table` | EE room locations |
| `meter_company_table` | Company records |
| `meter_division_table` | Division records |
| `user_tb` | User accounts |
| `user_access_group` | Site access permissions |
| `web_page_settings` | UI customization |
| `activity_log` | Audit trail |

### Relationships

- Site → has many Gateways
- Site → has many Buildings
- Building → has many Meter Locations
- Gateway → has many Meters
- Meter Location → has many Meters
- Meter → has many Meter Data records

## 🔐 Security Features

1. **Authentication** - Session-based login system
2. **Authorization** - Role-based access control
3. **Site Access Control** - Users restricted to assigned sites
4. **Activity Logging** - Audit trail of all actions
5. **Password Reset** - Email-based password recovery

## 🌐 Web Interface

### Key Pages

- **Login** - User authentication
- **Site List** - View and manage sites
- **Site Dashboard** - Detailed site view with tabs:
  - Gateways
  - Meters
  - Buildings
  - EE Rooms
  - Reports
- **Report Pages** - Generate and download reports
- **User Management** - Admin user controls
- **Configuration** - System settings

## 📡 Gateway Device API

The system provides HTTP endpoints for gateway devices to:

- Post meter readings
- Submit load profile data
- Report device status
- Receive configuration updates

**Base Endpoint:** `/api/gateway-device`

See [Gateway Device API](api/gateway-device-api.md) for details.

## 🛠️ Technology Stack

### Backend
- **Framework:** Laravel 8
- **Language:** PHP 7.3+ / 8.0+
- **Database:** MySQL 5.7+
- **ORM:** Eloquent

### Frontend
- **Templating:** Blade
- **JavaScript:** jQuery, DataTables
- **CSS:** Bootstrap 4

### Key Packages
- **maatwebsite/excel** - Excel import/export
- **yajra/laravel-datatables-oracle** - Server-side tables
- **spatie/laravel-activitylog** - Activity logging
- **phpoffice/phpspreadsheet** - Spreadsheet operations

## 📈 Typical Workflows

### Adding a New Site

1. Admin logs in
2. Navigate to Site Management
3. Create new site with details
4. Add gateways to site
5. Add meters to gateways
6. Optionally add buildings and locations
7. Assign users to site

### Generating SAP Report

1. User logs in
2. Select site from dropdown
3. Navigate to SAP Report
4. Choose date range
5. Select buildings/meters
6. Generate report
7. Download Excel file

### Monitoring Offline Devices

1. User logs in
2. Navigate to Offline Report
3. View offline gateways list
4. View offline meters list
5. Download reports for action

## 🔧 Configuration

Key configuration areas:

- **Environment** - `.env` file settings
- **Database** - Connection and credentials
- **Email** - SMTP settings for notifications
- **Company/Division** - Organizational structure
- **Report Settings** - Default report parameters
- **Web Settings** - Branding and UI customization

See [Configuration](configuration.md) for details.

## 📚 Next Steps

- **Installation** - See [Installation Guide](installation.md)
- **Architecture** - Read [Application Structure](architecture.md)
- **Modules** - Explore [Core Modules](modules/site-management.md)
- **Database** - Review [Database Schema](database-schema.md)

---

**Property:** PJC  
**Database:** `meter_reading_pjc`  
**Framework:** Laravel 8
