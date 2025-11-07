# Offline Report

## 📋 Overview

The **Offline Report** identifies gateways and meters that haven't communicated with the server for 24+ hours. This is crucial for maintenance and ensuring data completeness.

**Controller:** `app/Http/Controllers/OfflineReportController.php`  
**Purpose:** Equipment health monitoring  
**Templates:** `Offline Gateway.xlsx`, `Offline Meter.xlsx`  
**Output:** Excel (.xlsx) file

---

## 🎯 Purpose

### Critical for Operations
- **Preventive Maintenance** - Identify failing equipment
- **Data Completeness** - Ensure billing accuracy
- **SLA Compliance** - Track uptime metrics
- **Troubleshooting** - Quickly locate issues

---

## 🔑 Offline Detection Logic

```sql
-- Gateway is offline if:
DATEDIFF(NOW(), last_log_update) >= 1 
OR last_log_update = '0000-00-00 00:00:00'

-- Examples:
-- Last update: Nov 6, 10:00 AM
-- Current time: Nov 7, 11:00 AM
-- DATEDIFF = 1 day → Offline

-- Last update: Nov 7, 09:00 AM
-- Current time: Nov 7, 11:00 AM  
-- DATEDIFF = 0 days → Online
```

---

## 🔧 Implementation

### 1. Offline Gateway Report

**Query:**
```php
$raw_query_offline = "SELECT
    `meter_rtu`.`rtu_id`,
    `meter_rtu`.`gateway_sn`,
    `meter_rtu`.`gateway_mac`,
    `meter_rtu`.`gateway_ip`,
    `meter_rtu`.`idf_number`,
    `meter_rtu`.`switch_name`,
    `meter_rtu`.`idf_port`,
    `meter_rtu`.`last_log_update`,
    `meter_rtu`.`soft_rev`,
    `meter_location_table`.`location_code`, 
    `meter_location_table`.`location_description` 
FROM `meter_rtu`
INNER JOIN `meter_location_table` 
    ON `meter_location_table`.`location_id` = `meter_rtu`.`location_idx`
WHERE `meter_rtu`.`site_idx` = ?
AND DATEDIFF(NOW(), meter_rtu.last_log_update) >= 1 
OR (meter_rtu.last_log_update = '0000-00-00 00:00:00' AND meter_rtu.site_idx = ?)";
```

**Excel Columns:**
- Gateway S/N
- Gateway IP
- Gateway MAC
- IDF Number (network closet)
- Switch Name
- IDF Port
- Location Code
- Location Description
- Last Log Update

### 2. Offline Meter Report

**Query:**
```php
$raw_query_offline = "SELECT
    `meter_details`.`meter_id`,
    `meter_details`.`meter_name`,
    `meter_details`.`customer_name`,
    `meter_details`.`meter_role`,
    `meter_details`.`meter_status`,
    `meter_details`.`last_log_update`,
    `meter_details`.`meter_remarks`,
    `meter_details`.`meter_default_name`,
    `meter_configuration_file`.`config_file`,
    `meter_location_table`.`location_code`,
    `meter_location_table`.`location_description`,
    `meter_rtu`.`gateway_sn`
FROM meter_details
LEFT JOIN `meter_location_table` 
    ON `meter_location_table`.`location_id` = `meter_details`.`location_idx`
LEFT JOIN `meter_rtu` 
    ON `meter_rtu`.`rtu_id` = `meter_details`.`rtu_idx`
LEFT JOIN `meter_configuration_file` 
    ON `meter_configuration_file`.`config_id` = `meter_details`.`config_idx`
WHERE `meter_details`.`site_idx` = ?
AND DATEDIFF(NOW(), meter_details.last_log_update) >= 1 
OR (meter_details.last_log_update = '0000-00-00 00:00:00' AND meter_details.site_idx = ?)";
```

**Excel Columns:**
- Meter Name
- Customer Name
- Gateway S/N
- Meter Role
- Meter Status
- Meter Remarks
- Modbus Address
- Config File
- Location Code
- Location Description
- Last Log Update

---

## 📊 Report Usage

### Daily Operations Checklist
1. **Morning Review** - Run offline reports for all sites
2. **Prioritize** - Focus on Main meters and critical tenants
3. **Troubleshoot** - Check network, gateway, meter issues
4. **Document** - Update meter_remarks with findings
5. **Follow-up** - Track resolution times

### Root Cause Categories
- **Network Issues** - Switch port down, cable fault
- **Gateway Offline** - Power loss, firmware crash
- **Meter Communication** - Modbus timeout, RS-485 fault
- **Planned Maintenance** - Expected downtime

---

## 🐛 Troubleshooting Workflow

### Gateway Offline
1. **Ping gateway IP** - Check network connectivity
2. **Check switch port** - Verify link status
3. **Power cycle gateway** - Remote PDU or site visit
4. **Check logs** - Review gateway system logs
5. **Firmware update** - If recurring crashes

### Meter Offline (Gateway Online)
1. **Check Modbus address** - Verify in meter config
2. **RS-485 wiring** - Test continuity
3. **Meter power** - Verify auxiliary supply
4. **Gateway restart** - Reboot gateway
5. **Meter replacement** - If hardware fault

---

## 💡 Best Practices

### 1. Automated Alerts
Set up scheduled task to email offline report daily:
```bash
# crontab entry
0 8 * * * php /path/to/artisan offline:report --email=ops@example.com
```

### 2. SLA Tracking
- **Target:** <1% offline time per month
- **Measure:** (Offline hours / Total hours) × 100
- **Report:** Monthly uptime statistics

### 3. Preventive Maintenance
- Review offline patterns
- Replace aging equipment
- Redundant network paths for critical sites

---

## 📚 Related Documentation

- [Site Management](../modules/site-management.md) - Online/offline status dashboard
- [Gateway Management](../modules/gateway-management.md) - Gateway configuration
- [Meter Management](../modules/meter-management.md) - Meter troubleshooting

---

**Controller:** OfflineReportController  
**Templates:** Offline Gateway.xlsx, Offline Meter.xlsx  
**Threshold:** 24 hours (1 day)  
**Output:** Excel (.xlsx)
