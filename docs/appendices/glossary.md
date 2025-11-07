# 📚 Glossary

Comprehensive glossary of terms, acronyms, and technical terminology used in the CAMR PJC system documentation.

---

## A

**Active Energy**  
Total electrical energy consumed over time, measured in kilowatt-hours (kWh). The cumulative sum of instantaneous power.

**Active Power**  
Real power being consumed by electrical equipment, measured in kilowatts (kW). The product of voltage, current, and power factor.

**Admin User**  
User account with `user_type = "Admin"`. Has full system access including user management, configuration, and all site access.

**API (Application Programming Interface)**  
Set of endpoints allowing gateways to communicate with the CAMR server. See [Gateway Device API](../api/gateway-device-api.md).

**APP_KEY**  
Laravel application encryption key stored in `.env` file. Used for session encryption and security. Generated via `php artisan key:generate`.

**Apparent Power**  
Total power in an AC circuit, measured in kilovolt-amperes (kVA). The product of voltage and current without considering power factor.

**Artisan**  
Laravel's command-line interface (CLI) tool for running migrations, clearing cache, and other maintenance tasks.

---

## B

**Base64 Encoding**  
Method of encoding binary data (like images) into ASCII text. Used for storing logos in `web_page_settings.image_logo` LONGBLOB field.

**Blade**  
Laravel's templating engine for creating views. Files end with `.blade.php`.

**Bootstrap**  
Frontend CSS framework used for responsive design. CAMR uses Bootstrap 5.

**Bootstrap Icons**  
Icon library used throughout the CAMR interface (e.g., `bi-speedometer`, `bi-building`).

**Building**  
Physical structure within a site containing multiple meter locations. Managed via `BuildingModel` and `meter_building_table`.

---

## C

**CAMR**  
**C**entralized **A**utomated **M**eter **R**eading. The system name for this meter reading platform.

**Company**  
Top-level organizational entity. Managed via `CompanyModel` and `meter_company_table`.

**Configuration File**  
XML file defining Modbus register mappings for different meter models (e.g., `schneider_pm5560.xml`). Stored in `meter_configuration_file` table.

**Consumption Report**  
Report showing energy consumption (kWh) aggregated by hour, day, week, or month.

**CT (Current Transformer)**  
Device that steps down high current to measurable levels. Ratio determines meter multiplier (e.g., 20:5 = multiplier of 20).

**Cutoff Time**  
Specific timestamp for capturing report data. SAP Report uses **10:14:59 AM** cutoff.

---

## D

**DataTables**  
JavaScript library (`yajra/laravel-datatables-oracle`) for creating interactive, server-side processed tables.

**Demand**  
Peak power consumption measured in kilowatts (kW), typically over 15-minute intervals.

**Demand Report**  
Report analyzing peak demand periods and maximum kW consumption.

**Division**  
Sub-organization within a company (e.g., "Retail Malls", "Office Buildings"). Managed via `DivisionModel` and `meter_division_table`.

---

## E

**EE Room**  
**E**lectrical **E**quipment room. Physical location where meters are installed. See **Meter Location**.

**Eloquent**  
Laravel's Object-Relational Mapping (ORM) system for database interactions.

**Environment File (.env)**  
Configuration file containing environment-specific settings (database credentials, SMTP, APP_KEY). Never committed to version control.

---

## F

**Favicon**  
Small icon displayed in browser tabs. CAMR uses the logo from `web_page_settings.image_logo`.

**Foreign Key**  
Database constraint linking tables. Example: `meter_table.gateway_id_idx` references `meter_gateway_table.gateway_id`.

---

## G

**Gateway**  
Hardware device (also called **RTU**) that polls meters via Modbus and sends data to CAMR server via API. Managed via `GatewayModel` and `meter_gateway_table`.

**Gateway Device API**  
Set of API endpoints (`/api/gateway-*`) for gateway-to-server communication.

---

## H

**Heartbeat**  
Periodic signal sent by gateway to indicate it's online. Updates `last_log_update` timestamp.

---

## I

**Index (Database)**  
Database optimization structure for faster queries. Example: `idx_meter_data_composite` on `(meter_id, datetime)`.

---

## K

**kVA (Kilovolt-Ampere)**  
Unit of apparent power. 1 kVA = 1000 volt-amperes.

**kVAR (Kilovolt-Ampere Reactive)**  
Unit of reactive power. Power that oscillates between source and load.

**kW (Kilowatt)**  
Unit of active power. 1 kW = 1000 watts.

**kWh (Kilowatt-Hour)**  
Unit of energy consumption. 1 kWh = 1000 watts consumed for 1 hour.

---

## L

**Laravel**  
PHP web framework used to build CAMR. Version 8 in this project.

**Load Profile**  
Time-series data showing consumption patterns. Can be uploaded via CSV to `/api/load-profile-upload`.

**LONGBLOB**  
MySQL data type for storing large binary data (up to 4GB). Used for `web_page_settings.image_logo`.

**LoginID**  
Session key storing authenticated user's `user_id` from `users_account` table.

---

## M

**MAC Address**  
Media Access Control address. Unique identifier for gateway network interface. Used to identify gateways in API calls.

**Meter**  
Electrical measurement device reading voltage, current, power, and energy. Managed via `MeterModel` and `meter_table`.

**Meter Location**  
Specific physical location (EE room) within a building where meters are installed. Managed via `MeterLocationModel` and `meter_location_table`.

**Meter Multiplier**  
Scaling factor (1, 20, 200, 1000) applied to meter readings to account for CT/PT ratios.

**Migration**  
Database versioning system in Laravel. Files in `database/migrations/` define table structures.

**Modbus**  
Industrial communication protocol for reading data from meters. Supports TCP and RTU variants.

**Multiplier**  
See **Meter Multiplier**.

---

## O

**Offline**  
Status when `DATEDIFF(NOW(), last_log_update) >= 1` (24+ hours since last data). Applies to gateways and meters.

**Offline Report**  
Report listing all offline equipment with days-offline calculation.

**Online**  
Status when `DATEDIFF(NOW(), last_log_update) < 1` (data within last 24 hours).

---

## P

**PJC**  
Property company name (client organization for this CAMR installation).

**Polling**  
Process of gateway querying meters for data, typically every 15 minutes.

**Power Factor**  
Ratio of active power to apparent power (kW/kVA). Indicates electrical efficiency.

**PT (Potential Transformer)**  
Device that steps down high voltage to measurable levels. Ratio affects meter multiplier.

---

## R

**RAW Report**  
Unprocessed meter data export with customizable columns (40+ parameters).

**Reactive Energy**  
Energy stored and released by inductive/capacitive loads, measured in kVARh.

**Reactive Power**  
Power oscillating between source and load, measured in kVAR.

**Register (Modbus)**  
Memory location in a Modbus device containing a data value (voltage, current, etc.).

**RTU (Remote Terminal Unit)**  
See **Gateway**. Hardware device collecting meter data remotely.

---

## S

**SAP Report**  
Monthly consumption report formatted for SAP system integration. Uses **10:14:59 AM** cutoff.

**Session**  
User's authenticated state. Stored in `sessions` table (Laravel session driver).

**SESSION_LIFETIME**  
Duration (in minutes) before automatic logout. Set to **120 minutes** (2 hours).

**Site**  
Physical location (mall, office building, property) containing gateways, meters, and buildings. Managed via `SiteModel` and `meter_site_table`.

**Site As-Built**  
Infrastructure documentation listing all gateways and meters at a site. No time-series data.

**Site Report**  
Site-wide consumption summary for a specific date range.

**SMTP**  
Simple Mail Transfer Protocol. Used for sending email notifications (user creation, password reset).

**Spatie Activity Log**  
Laravel package (`spatie/laravel-activitylog`) for tracking model changes (create, update, delete).

---

## T

**Three-Phase Power**  
Electrical system with three voltage phases (L1, L2, L3), common in industrial/commercial settings.

---

## U

**User Account**  
Login credentials for accessing CAMR. Two types: **Admin** (`user_access="ALL"`) and **Regular User** (`user_access="Selected"`).

**User Access Group**  
Junction table (`user_access_group`) linking users to authorized sites.

---

## V

**Volt (V)**  
Unit of electrical voltage.

---

## W

**Web Page Settings**  
Single-row configuration table (`web_page_settings`) for logo, header title, and branding.

**WebPageSettingsModel**  
Eloquent model for `web_page_settings` table. No primary key (single-row table).

---

## X

**XML (Extensible Markup Language)**  
Format used for meter configuration files defining Modbus register mappings.

---

## 📊 Acronyms Quick Reference

| Acronym | Full Term | Description |
|---------|-----------|-------------|
| **API** | Application Programming Interface | Gateway communication endpoints |
| **CAMR** | Centralized Automated Meter Reading | System name |
| **CT** | Current Transformer | Current scaling device |
| **CRUD** | Create, Read, Update, Delete | Basic database operations |
| **CSV** | Comma-Separated Values | Data export format |
| **EE Room** | Electrical Equipment Room | Meter location |
| **kVA** | Kilovolt-Ampere | Apparent power unit |
| **kVAR** | Kilovolt-Ampere Reactive | Reactive power unit |
| **kW** | Kilowatt | Active power unit |
| **kWh** | Kilowatt-Hour | Energy consumption unit |
| **MAC** | Media Access Control | Network device identifier |
| **ORM** | Object-Relational Mapping | Database abstraction layer |
| **PJC** | [Property Company Name] | Client organization |
| **PT** | Potential Transformer | Voltage scaling device |
| **RTU** | Remote Terminal Unit | Gateway device |
| **SAP** | Systems, Applications, and Products | ERP system for billing |
| **SMTP** | Simple Mail Transfer Protocol | Email sending protocol |
| **SQL** | Structured Query Language | Database query language |
| **TLS** | Transport Layer Security | Email encryption |
| **XML** | Extensible Markup Language | Configuration file format |

---

## 📚 Related Documentation

- [Developer Notes](developer-notes.md) - Technical implementation details
- [Overview](../overview.md) - System introduction
- [Technology Stack](../technology-stack.md) - Complete technology list

---

**Property:** PJC  
**Framework:** Laravel 8  
**Last Updated:** 2024-11-07  
**Total Terms:** 60+ terms and acronyms
