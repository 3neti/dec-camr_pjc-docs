# Database Schema

## 📋 Overview

This document provides comprehensive documentation of the CAMR PJC database schema. The database `meter_reading_pjc` consists of 17 tables that manage organizational hierarchy, sites, gateways, meters, meter readings, users, and system configuration.

## 🗄️ Database Information

- **Database Name:** `meter_reading_pjc`
- **Character Set:** `utf8mb4`
- **Collation:** `utf8mb4_unicode_ci`
- **Total Tables:** 17
- **Migrations:** 17 migration files

## 🏗️ Entity Relationship Diagram

### High-Level Relationships

```mermaid
flowchart TB
    Company[meter_company_table]
    Division[meter_division_table]
    Site[meter_site]
    Building[meter_building_table]
    Location[meter_location_table]
    Gateway[meter_rtu]
    Meter[meter_details]
    MeterData[meter_data]
    LiveData[live_meter_data]
    LoadProfile[load_profile]
    User[user_tb]
    UserAccess[user_access_group]
    Config[meter_configuration_file]
    
    Company -->|has many| Division
    Division -->|has many| Site
    Site -->|has many| Building
    Site -->|has many| Gateway
    Building -->|has many| Location
    Location -->|has many| Meter
    Gateway -->|has many| Meter
    Meter -->|has many| MeterData
    Meter -->|has one| LiveData
    Meter -->|has many| LoadProfile
    Config -->|used by| Meter
    User -->|has many| UserAccess
    Site -->|has many| UserAccess
```

## 📊 Table Inventory

### Organizational Tables
| Table | Purpose | Primary Key |
|-------|---------|-------------|
| `meter_company_table` | Company records | `company_id` |
| `meter_division_table` | Business divisions | `division_id` |

### Core Entity Tables
| Table | Purpose | Primary Key |
|-------|---------|-------------|
| `meter_site` | Property sites | `site_id` |
| `meter_building_table` | Buildings within sites | `building_id` |
| `meter_location_table` | EE rooms/locations | `location_id` |
| `meter_rtu` | Gateway/RTU devices | `rtu_id` |
| `meter_details` | Meter configuration | `meter_id` |

### Data Tables
| Table | Purpose | Primary Key |
|-------|---------|-------------|
| `meter_data` | Historical meter readings | `id` (BIGINT) |
| `live_meter_data` | Latest meter values | `id` (BIGINT) |
| `load_profile` | Load profile time-series | `id` (BIGINT) |

### User Management Tables
| Table | Purpose | Primary Key |
|-------|---------|-------------|
| `user_tb` | User accounts | `user_id` |
| `user_access_group` | Site access permissions | `user_access_id` |
| `sessions` | Laravel session storage | `id` (string) |

### System Tables
| Table | Purpose | Primary Key |
|-------|---------|-------------|
| `meter_configuration_file` | Meter model configs | `config_id` |
| `web_page_settings` | UI customization | - |
| `activity_log` | Audit trail | `id` |

---

## 📑 Detailed Table Schemas

### 1. meter_company_table

**Purpose:** Stores company information for the organizational hierarchy.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `company_id` | INT | NO | AUTO_INCREMENT | Primary key |
| `company_code` | VARCHAR(255) | YES | NULL | Company code identifier |
| `company_name` | VARCHAR(255) | NO | - | Company name |
| `created_by_user_idx` | INT | NO | - | User who created record |
| `created_at` | DATETIME | YES | NULL | Creation timestamp |
| `modified_by_user_idx` | INT | YES | NULL | User who last modified |
| `updated_at` | DATETIME | YES | NULL | Last update timestamp |

**Indexes:**
- PRIMARY KEY (`company_id`)

**Relationships:**
- Has many `meter_site` (via `company_idx`)

---

### 2. meter_division_table

**Purpose:** Business divisions or departments within the organization.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `division_id` | INT | NO | AUTO_INCREMENT | Primary key |
| `division_code` | VARCHAR(255) | NO | - | Division code |
| `division_name` | VARCHAR(255) | NO | - | Division name |
| `created_by_user_idx` | INT | NO | - | User who created record |
| `created_at` | DATETIME | YES | NULL | Creation timestamp |
| `modified_by_user_idx` | INT | YES | NULL | User who last modified |
| `updated_at` | DATETIME | YES | NULL | Last update timestamp |

**Indexes:**
- PRIMARY KEY (`division_id`)

**Relationships:**
- Has many `meter_site` (via `division_idx`)

---

### 3. meter_site

**Purpose:** Physical property locations (malls, buildings).

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `site_id` | INT | NO | AUTO_INCREMENT | Primary key |
| `division_idx` | INT | NO | - | Foreign key to division_table |
| `company_idx` | INT | NO | - | Foreign key to company_table |
| `building_idx` | INT | YES | 0 | Foreign key to meter_building_table |
| `site_code` | VARCHAR(100) | YES | NULL | Building code as site code |
| `created_by_user_idx` | INT | NO | - | User who created record |
| `created_at` | DATETIME | YES | NULL | Creation timestamp |
| `modified_by_user_idx` | INT | YES | 0 | User who last modified |
| `updated_at` | DATETIME | YES | NULL | Last update timestamp |
| `last_log_update` | DATETIME | YES | NULL | Last log update time |
| `deleted_at` | VARCHAR(50) | YES | NULL | Soft delete timestamp |

**Indexes:**
- PRIMARY KEY (`site_id`)

**Relationships:**
- Belongs to `meter_company_table` (via `company_idx`)
- Belongs to `meter_division_table` (via `division_idx`)
- Has many `meter_building_table` (via `site_idx`)
- Has many `meter_rtu` (via `site_idx`)
- Has many `meter_details` (via `site_idx`)
- Has many `user_access_group` (via `site_idx`)

---

### 4. meter_building_table

**Purpose:** Buildings or structures within a site.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `building_id` | INT | NO | AUTO_INCREMENT | Primary key |
| `site_idx` | INT | NO | - | Foreign key to meter_site |
| `building_code` | VARCHAR(255) | NO | - | Building code identifier |
| `building_description` | VARCHAR(255) | NO | - | Building description |
| `cut_off` | INT | YES | NULL | Billing cut-off day |
| `device_ip_range` | VARCHAR(255) | YES | NULL | IP range for devices |
| `ip_network` | VARCHAR(255) | YES | NULL | Network address |
| `ip_netmask` | VARCHAR(255) | YES | NULL | Network mask |
| `ip_gateway` | VARCHAR(255) | YES | NULL | Gateway IP |
| `created_at` | DATETIME | YES | NULL | Creation timestamp |
| `created_by_user_idx` | INT | YES | NULL | User who created record |
| `updated_at` | DATETIME | YES | NULL | Last update timestamp |
| `modified_by_user_idx` | INT | YES | NULL | User who last modified |

**Indexes:**
- PRIMARY KEY (`building_id`)

**Relationships:**
- Belongs to `meter_site` (via `site_idx`)
- Has many `meter_location_table` (via `building_id`)

---

### 5. meter_location_table

**Purpose:** Specific locations (EE rooms) within buildings where meters are installed.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `location_id` | INT | NO | AUTO_INCREMENT | Primary key |
| `site_idx` | INT | NO | - | Foreign key to meter_site |
| `building_id` | INT | YES | 0 | Foreign key to meter_building_table |
| `location_code` | VARCHAR(255) | NO | - | Location code |
| `location_description` | VARCHAR(255) | NO | - | Location description (EE room) |
| `created_at` | TIMESTAMP | YES | NULL | Creation timestamp |
| `created_by_user_idx` | INT | YES | NULL | User who created record |
| `updated_at` | TIMESTAMP | YES | NULL | Last update timestamp |
| `modified_by_user_idx` | INT | YES | NULL | User who last modified |

**Indexes:**
- PRIMARY KEY (`location_id`)

**Relationships:**
- Belongs to `meter_site` (via `site_idx`)
- Belongs to `meter_building_table` (via `building_id`)
- Has many `meter_details` (via `location_idx`)
- Has many `meter_rtu` (via `location_idx`)

---

### 6. meter_rtu

**Purpose:** Gateway/RTU devices that collect meter data.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `rtu_id` | INT | NO | AUTO_INCREMENT | Primary key |
| `site_idx` | INT | NO | - | Foreign key to meter_site |
| `location_idx` | INT | YES | NULL | Foreign key to meter_location_table |
| `site_code` | VARCHAR(100) | YES | NULL | Site code reference |
| `gateway_sn` | VARCHAR(255) | NO | - | Gateway serial number |
| `gateway_mac` | VARCHAR(255) | NO | - | Gateway MAC address |
| `gateway_ip` | VARCHAR(255) | NO | - | Gateway IP address |
| `connection_type` | VARCHAR(50) | NO | - | Connection type (e.g., LAN) |
| `ip_netmask` | VARCHAR(255) | YES | NULL | Network mask |
| `ip_gateway` | VARCHAR(255) | YES | NULL | Gateway IP |
| `rtu_server_ip` | VARCHAR(50) | YES | NULL | RTU server IP |
| `gateway_description` | VARCHAR(255) | YES | NULL | Gateway description |
| `update_rtu` | INT | YES | 0 | Enable CSV update flag |
| `update_rtu_location` | INT | YES | 0 | Enable site code update flag |
| `update_rtu_ssh` | INT | YES | 0 | Enable SSH flag |
| `update_rtu_force_lp` | INT | YES | 0 | Force load profile flag |
| `idf_number` | VARCHAR(255) | YES | NULL | IDF number |
| `switch_name` | VARCHAR(255) | YES | NULL | Network switch name |
| `idf_port` | VARCHAR(255) | YES | NULL | Switch port number |
| `created_at` | VARCHAR(20) | YES | NULL | Creation timestamp |
| `created_by_user_idx` | INT | NO | - | User who created record |
| `updated_at` | VARCHAR(20) | YES | NULL | Last update timestamp |
| `modified_by_user_idx` | INT | YES | NULL | User who last modified |
| `last_log_update` | VARCHAR(20) | YES | '0000-00-00 00:00:00' | Last communication time |
| `soft_rev` | VARCHAR(100) | YES | 0 | Software revision |

**Indexes:**
- PRIMARY KEY (`rtu_id`)

**Relationships:**
- Belongs to `meter_site` (via `site_idx`)
- Belongs to `meter_location_table` (via `location_idx`)
- Has many `meter_details` (via `rtu_idx`)

---

### 7. meter_details

**Purpose:** Individual electricity meter configuration and metadata.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `meter_id` | INT | NO | AUTO_INCREMENT | Primary key |
| `site_idx` | INT | NO | - | Foreign key to meter_site |
| `rtu_idx` | INT | NO | - | Foreign key to meter_rtu |
| `location_idx` | INT | NO | - | Foreign key to meter_location_table |
| `building_idx` | INT | YES | 0 | Foreign key to meter_building_table |
| `config_idx` | INT | NO | - | Foreign key to meter_configuration_file |
| `site_code` | VARCHAR(100) | NO | - | Site code reference |
| `meter_name` | VARCHAR(255) | NO | - | Meter name/identifier |
| `meter_name_addressable` | INT | NO | 1 | Addressable flag |
| `meter_load_profile` | VARCHAR(50) | NO | 'NO' | Load profile enabled (YES/NO) |
| `meter_default_name` | VARCHAR(255) | NO | - | Default meter name |
| `meter_type` | VARCHAR(255) | YES | NULL | Meter type |
| `meter_brand` | VARCHAR(255) | YES | NULL | Meter brand/manufacturer |
| `meter_role` | VARCHAR(100) | NO | 'Client Meter' | Meter role |
| `usage_type` | VARCHAR(20) | NO | 'Electric Meter' | Usage type |
| `meter_remarks` | VARCHAR(255) | YES | NULL | Additional remarks |
| `customer_name` | VARCHAR(255) | YES | NULL | Customer/tenant name |
| `meter_multiplier` | DOUBLE | NO | 1 | Meter multiplier for CT/PT |
| `meter_status` | VARCHAR(50) | NO | - | Meter status |
| `last_log_update` | VARCHAR(30) | NO | '0000-00-00 00:00:00' | Last reading time |
| `soft_rev` | VARCHAR(50) | YES | 0 | Software revision |
| `created_at` | DATETIME | YES | NULL | Creation timestamp |
| `created_by_user_idx` | INT | NO | - | User who created record |
| `updated_at` | DATETIME | NO | - | Last update timestamp |
| `modified_by_user_idx` | INT | NO | - | User who last modified |

**Indexes:**
- PRIMARY KEY (`meter_id`)

**Relationships:**
- Belongs to `meter_site` (via `site_idx`)
- Belongs to `meter_rtu` (via `rtu_idx`)
- Belongs to `meter_location_table` (via `location_idx`)
- Belongs to `meter_building_table` (via `building_idx`)
- Belongs to `meter_configuration_file` (via `config_idx`)
- Has many `meter_data` (via `meter_id`)
- Has one `live_meter_data` (via `meter_id`)
- Has many `load_profile` (via `meter_id`)

---

### 8. meter_data

**Purpose:** Historical time-series meter reading data.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | BIGINT | NO | AUTO_INCREMENT | Primary key |
| `location` | VARCHAR(30) | NO | 'Home' | Location identifier |
| `meter_id` | VARCHAR(30) | NO | - | Meter identifier |
| `datetime` | DATETIME | NO | - | Reading timestamp |
| `vrms_a` | DOUBLE | NO | - | Voltage RMS Phase A (V) |
| `vrms_b` | DOUBLE | NO | - | Voltage RMS Phase B (V) |
| `vrms_c` | DOUBLE | NO | - | Voltage RMS Phase C (V) |
| `irms_a` | DOUBLE | NO | - | Current RMS Phase A (A) |
| `irms_b` | DOUBLE | NO | - | Current RMS Phase B (A) |
| `irms_c` | DOUBLE | NO | - | Current RMS Phase C (A) |
| `freq` | DOUBLE | NO | - | Frequency (Hz) |
| `pf` | DOUBLE | NO | - | Power factor |
| `watt` | DOUBLE | NO | - | Active power (kW) |
| `va` | DOUBLE | NO | - | Apparent power (kVA) |
| `var` | DOUBLE | NO | - | Reactive power (kVAR) |
| `wh_del` | DOUBLE | NO | - | Delivered energy (kWh) |
| `wh_rec` | DOUBLE | NO | - | Received energy (kWh) |
| `wh_net` | DOUBLE | NO | - | Net energy (kWh) |
| `wh_total` | DOUBLE | NO | - | Total energy (kWh) |
| `varh_neg` | DOUBLE | NO | - | Negative reactive energy (kVARh) |
| `varh_pos` | DOUBLE | NO | - | Positive reactive energy (kVARh) |
| `varh_net` | DOUBLE | NO | - | Net reactive energy (kVARh) |
| `varh_total` | DOUBLE | NO | - | Total reactive energy (kVARh) |
| `vah_total` | DOUBLE | NO | - | Total apparent energy (kVAh) |
| `max_rec_kw_dmd` | DOUBLE | NO | - | Max received kW demand |
| `max_rec_kw_dmd_time` | DATETIME | YES | NULL | Time of max received demand |
| `max_del_kw_dmd` | DOUBLE | NO | - | Max delivered kW demand |
| `max_del_kw_dmd_time` | DATETIME | YES | NULL | Time of max delivered demand |
| `max_pos_kvar_dmd` | DOUBLE | NO | - | Max positive kVAR demand |
| `max_pos_kvar_dmd_time` | DATETIME | YES | NULL | Time of max positive demand |
| `max_neg_kvar_dmd` | DOUBLE | NO | - | Max negative kVAR demand |
| `max_neg_kvar_dmd_time` | DATETIME | YES | NULL | Time of max negative demand |
| `v_ph_angle_a` | DOUBLE | NO | - | Voltage phase angle A (degrees) |
| `v_ph_angle_b` | DOUBLE | NO | - | Voltage phase angle B (degrees) |
| `v_ph_angle_c` | DOUBLE | NO | - | Voltage phase angle C (degrees) |
| `i_ph_angle_a` | DOUBLE | NO | - | Current phase angle A (degrees) |
| `i_ph_angle_b` | DOUBLE | NO | - | Current phase angle B (degrees) |
| `i_ph_angle_c` | DOUBLE | NO | - | Current phase angle C (degrees) |
| `mac_addr` | TEXT | NO | - | Gateway MAC address |
| `soft_rev` | TEXT | NO | - | Software revision |
| `relay_status` | INT | NO | - | Relay status |
| `dt` | TIMESTAMP | NO | CURRENT_TIMESTAMP | Data import timestamp |
| `genset_status` | INT | YES | NULL | Generator set status |

**Indexes:**
- PRIMARY KEY (`id`)
- INDEX `meter_data_index` (`meter_id`, `datetime`, `location`)

**Relationships:**
- Belongs to `meter_details` (via `meter_id` as string)

!!! note "Important"
    This table can grow very large as it stores historical data. Consider partitioning by date for better performance.

---

### 9. live_meter_data

**Purpose:** Latest meter reading values (snapshot of current state).

| Column | Type | Description |
|--------|------|-------------|
| *(Same columns as meter_data except `dt` and `genset_status`)* | | |

**Note:** This table has the same structure as `meter_data` but contains only the most recent reading for each meter. It's used for dashboard displays and real-time monitoring.

**Indexes:**
- PRIMARY KEY (`id`)

---

### 10. load_profile

**Purpose:** Load profile time-series data from meters.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | BIGINT | NO | AUTO_INCREMENT | Primary key |
| `meter_id` | TEXT | NO | - | Meter identifier |
| `datetime` | TEXT | YES | NULL | Reading timestamp |
| `event_id` | TEXT | NO | - | Event identifier |
| `ch_1` | FLOAT | NO | - | Channel 1: 1.5.0_kW |
| `ch_2` | DOUBLE | NO | - | Channel 2: 1-1:1.30.2_kWh |
| `ch_3` | DOUBLE | NO | - | Channel 3: 1-1:3.30.2_kvarh |
| `ch_4` | DOUBLE | NO | - | Channel 4: 2.5.0_kW |
| `ch_5` | DOUBLE | NO | - | Channel 5: 1-1:2.30.2_kWh |
| `ch_6` | DOUBLE | NO | - | Channel 6: 1-1:4.30.2_kvarh |
| `ch_7` | DOUBLE | NO | - | Channel 7 |
| `ch_8` | DOUBLE | NO | - | Channel 8 |
| `time_import` | TIMESTAMP | NO | CURRENT_TIMESTAMP | Import timestamp |

**Indexes:**
- PRIMARY KEY (`id`)

**Relationships:**
- Belongs to `meter_details` (via `meter_id` as string)

---

### 11. meter_configuration_file

**Purpose:** Meter model configuration files.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `config_id` | INT | NO | AUTO_INCREMENT | Primary key |
| `meter_model` | TEXT | NO | - | Meter model name |
| `config_file` | TEXT | NO | - | Configuration file content/path |
| `created_by_user_idx` | INT | NO | - | User who created record |
| `created_at` | DATETIME | YES | NULL | Creation timestamp |
| `modified_by_user_idx` | INT | YES | NULL | User who last modified |
| `updated_at` | DATETIME | YES | NULL | Last update timestamp |

**Indexes:**
- PRIMARY KEY (`config_id`)

**Relationships:**
- Has many `meter_details` (via `config_idx`)

---

### 12. user_tb

**Purpose:** User account information.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `user_id` | INT | NO | AUTO_INCREMENT | Primary key |
| `user_id_sap` | TEXT | NO | 'N/A' | SAP user ID |
| `user_name` | VARCHAR(100) | NO | - | Username for login |
| `user_real_name` | VARCHAR(100) | NO | - | Full name |
| `user_job_title` | VARCHAR(100) | YES | NULL | Job title |
| `user_password` | VARCHAR(255) | NO | - | Hashed password |
| `user_type` | VARCHAR(100) | NO | - | User type (Administrator/User) |
| `user_expiration` | DATE | NO | '9999-12-31' | Account expiration date |
| `user_list_src` | VARCHAR(100) | NO | 'AMR' | User list source |
| `user_access` | VARCHAR(100) | NO | 'Selected' | Access type (All/Selected) |
| `user_email_address` | VARCHAR(100) | YES | NULL | Email address |
| `user_site_list_ids` | TEXT | YES | NULL | Comma-separated site IDs |
| `created_at` | DATETIME | YES | NULL | Creation timestamp |
| `created_by_user_idx` | INT | NO | - | User who created record |
| `updated_at` | DATETIME | YES | NULL | Last update timestamp |
| `modified_by_user_idx` | INT | YES | NULL | User who last modified |

**Indexes:**
- PRIMARY KEY (`user_id`)

**Relationships:**
- Has many `user_access_group` (via `user_idx` as string)

---

### 13. user_access_group

**Purpose:** User-to-site access permissions.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `user_access_id` | INT | NO | AUTO_INCREMENT | Primary key |
| `user_idx` | TEXT | NO | - | User ID from SAP/user_tb |
| `user_name` | TEXT | YES | NULL | User name |
| `user_expiration` | DATE | YES | NULL | Access expiration date |
| `site_idx` | INT | NO | - | Foreign key to meter_site |
| `created_at` | DATETIME | YES | NULL | Creation timestamp |
| `created_by_user_idx` | INT | YES | NULL | User who created record |
| `updated_at` | DATETIME | YES | NULL | Last update timestamp |
| `updated_by_user_idx` | INT | YES | NULL | User who last modified |
| `access_list_src` | TEXT | YES | NULL | Access list source |

**Indexes:**
- PRIMARY KEY (`user_access_id`)

**Relationships:**
- Belongs to `user_tb` (via `user_idx`)
- Belongs to `meter_site` (via `site_idx`)

---

### 14. web_page_settings

**Purpose:** Web interface customization and branding.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `default_web_settings` | INT | YES | 1 | Default settings flag |
| `navigation_header_title` | VARCHAR(255) | YES | 'Lighting Automation System' | Navigation header title |
| `image_logo` | LONGBLOB | YES | NULL | Logo image binary data |
| `header_navigation_width` | DOUBLE | YES | 70 | Header width percentage |
| `login_page_logo_width` | DOUBLE | YES | NULL | Login logo width |
| `created_at` | DATETIME | YES | NULL | Creation timestamp |
| `created_by_user_idx` | INT | YES | NULL | User who created record |
| `updated_at` | DATETIME | YES | NULL | Last update timestamp |
| `modified_by_user_idx` | INT | YES | NULL | User who last modified |

**No Primary Key** - Single row configuration table.

---

### 15. activity_log

**Purpose:** Audit trail of user actions (using Spatie Activity Log package).

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | BIGINT | NO | AUTO_INCREMENT | Primary key |
| `log_name` | VARCHAR(255) | YES | NULL | Log category name |
| `description` | TEXT | NO | - | Action description |
| `subject_type` | VARCHAR(255) | YES | NULL | Subject model class |
| `subject_id` | BIGINT | YES | NULL | Subject model ID |
| `causer_type` | VARCHAR(255) | YES | NULL | Causer model class (User) |
| `causer_id` | BIGINT | YES | NULL | Causer model ID (User ID) |
| `properties` | LONGTEXT | YES | NULL | JSON properties |
| `created_at` | TIMESTAMP | YES | NULL | Creation timestamp |
| `updated_at` | TIMESTAMP | YES | NULL | Last update timestamp |

**Indexes:**
- PRIMARY KEY (`id`)
- INDEX (`log_name`)
- INDEX (`subject_type`, `subject_id`)
- INDEX (`causer_type`, `causer_id`)

---

### 16. sessions

**Purpose:** Laravel session storage.

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | VARCHAR(255) | NO | - | Session ID (primary key) |
| `user_id` | BIGINT | YES | NULL | User ID (foreign key) |
| `ip_address` | VARCHAR(45) | YES | NULL | User IP address |
| `user_agent` | TEXT | YES | NULL | Browser user agent |
| `payload` | TEXT | NO | - | Session data (serialized) |
| `last_activity` | INT | NO | - | Last activity timestamp |

**Indexes:**
- PRIMARY KEY (`id`)
- INDEX (`user_id`)
- INDEX (`last_activity`)

---

## 🔗 Relationship Summary

### One-to-Many Relationships

```
Company (1) ──── (N) Site
Division (1) ──── (N) Site
Site (1) ──── (N) Building
Site (1) ──── (N) Gateway
Site (1) ──── (N) Location
Site (1) ──── (N) User Access
Building (1) ──── (N) Location
Gateway (1) ──── (N) Meter
Location (1) ──── (N) Meter
Config File (1) ──── (N) Meter
Meter (1) ──── (N) Meter Data
Meter (1) ──── (N) Load Profile
User (1) ──── (N) User Access
```

### One-to-One Relationships

```
Meter (1) ──── (1) Live Meter Data
```

## 📝 Common Queries

### Get All Meters for a Site with Gateway Info

```sql
SELECT 
    m.meter_id,
    m.meter_name,
    m.customer_name,
    g.gateway_sn,
    g.gateway_ip,
    b.building_description,
    l.location_description
FROM meter_details m
JOIN meter_rtu g ON m.rtu_idx = g.rtu_id
LEFT JOIN meter_building_table b ON m.building_idx = b.building_id
LEFT JOIN meter_location_table l ON m.location_idx = l.location_id
WHERE m.site_idx = ?
ORDER BY m.meter_name;
```

### Get Latest Readings for All Meters

```sql
SELECT 
    m.meter_name,
    m.customer_name,
    l.datetime,
    l.wh_total,
    l.watt,
    l.pf
FROM meter_details m
JOIN live_meter_data l ON m.meter_name = l.meter_id
WHERE m.site_idx = ?
ORDER BY m.meter_name;
```

### Get Meter Data for Date Range

```sql
SELECT 
    meter_id,
    datetime,
    wh_del,
    wh_rec,
    wh_total,
    max_del_kw_dmd
FROM meter_data
WHERE meter_id = ?
  AND datetime BETWEEN ? AND ?
ORDER BY datetime;
```

### Get User's Accessible Sites

```sql
SELECT 
    s.site_id,
    s.site_code,
    c.company_name,
    d.division_name
FROM meter_site s
JOIN meter_company_table c ON s.company_idx = c.company_id
JOIN meter_division_table d ON s.division_idx = d.division_id
JOIN user_access_group ua ON s.site_id = ua.site_idx
WHERE ua.user_idx = ?
  AND s.deleted_at IS NULL
ORDER BY s.site_code;
```

### Get Offline Gateways (No communication in 24 hours)

```sql
SELECT 
    g.rtu_id,
    g.gateway_sn,
    g.gateway_ip,
    g.last_log_update,
    s.site_code
FROM meter_rtu g
JOIN meter_site s ON g.site_idx = s.site_id
WHERE g.last_log_update < DATE_SUB(NOW(), INTERVAL 24 HOUR)
   OR g.last_log_update = '0000-00-00 00:00:00'
ORDER BY g.last_log_update;
```

## 🔧 Database Maintenance

### Partitioning Recommendations

For large installations, consider partitioning `meter_data` by date:

```sql
ALTER TABLE meter_data
PARTITION BY RANGE (YEAR(datetime)) (
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p2026 VALUES LESS THAN (2027),
    PARTITION p_future VALUES LESS THAN MAXVALUE
);
```

### Indexing Recommendations

Additional indexes for performance:

```sql
-- For faster site lookups
CREATE INDEX idx_site_code ON meter_site(site_code);

-- For faster meter lookups
CREATE INDEX idx_meter_name ON meter_details(meter_name);

-- For faster gateway lookups
CREATE INDEX idx_gateway_sn ON meter_rtu(gateway_sn);
CREATE INDEX idx_gateway_ip ON meter_rtu(gateway_ip);
```

### Data Retention Policy

Consider archiving old `meter_data` records:

```sql
-- Archive data older than 2 years to archive table
CREATE TABLE meter_data_archive LIKE meter_data;

INSERT INTO meter_data_archive
SELECT * FROM meter_data
WHERE datetime < DATE_SUB(NOW(), INTERVAL 2 YEAR);

DELETE FROM meter_data
WHERE datetime < DATE_SUB(NOW(), INTERVAL 2 YEAR);
```

## 📚 Related Documentation

- [Models](models.md) - Eloquent model definitions
- [Installation](installation.md) - Database setup
- [Site Management](modules/site-management.md) - Using the site management module
- [Gateway Management](modules/gateway-management.md) - Managing gateways

---

**Property:** PJC  
**Database:** `meter_reading_pjc`  
**Total Tables:** 17  
**Framework:** Laravel 8
