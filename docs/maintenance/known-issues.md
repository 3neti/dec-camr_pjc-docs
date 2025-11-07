# 🐛 Known Issues

This document lists known issues, limitations, and planned improvements for the CAMR PJC system. Use this as a reference when encountering unexpected behavior.

---

## 🔴 Critical Known Issues

### 1. SAP Report Cutoff Time is Hardcoded

**Issue**: SAP Report cutoff time (10:14:59 AM) is hardcoded in controller

**Impact**: Cannot be changed via configuration

**Location**: `app/Http/Controllers/SAPReportController.php` lines 107, 111, 243, 247

**Workaround**: Manual code modification required

**Status**: ⚠️ By Design (consult SAP team before changing)

```php
// Current implementation
$start_date = $request->year . '-' . $request->month . '-01 10:14:59';
```

**Recommended Fix**: Move to configuration table or .env variable

---

### 2. Division Table Has No Company Relationship

**Issue**: `meter_division_table` has no foreign key to `meter_company_table`

**Impact**: Cannot enforce company-division hierarchy

**Workaround**: Manual data management

**Status**: 🔧 Enhancement Needed

**Database Schema**:
```sql
-- Current: No FK constraint
CREATE TABLE meter_division_table (
    division_id INT PRIMARY KEY,
    division_code VARCHAR(255),
    division_name VARCHAR(255)
    -- Missing: company_id_fk
);
```

**Recommended Fix**:
```sql
ALTER TABLE meter_division_table 
ADD COLUMN company_id_fk INT,
ADD FOREIGN KEY (company_id_fk) REFERENCES meter_company_table(company_id);
```

---

### 3. Gateway API Has No Authentication

**Issue**: Gateway Device API endpoints have no authentication

**Impact**: Any device on network can POST data

**Status**: ⚠️ Security Concern (internal network only)

**Affected Endpoints**:
- `/api/gateway-data` - POST meter data
- `/api/gateway-heartbeat` - Heartbeat
- All other `/api/gateway-*` endpoints

**Workaround**: Network-level security (firewall, VPN)

**Recommended Fix**: Implement API key authentication

```php
// Proposed authentication
$request->validate([
    'api_key' => 'required|exists:gateway_api_keys,key'
]);
```

---

## 🟡 Medium Priority Issues

### 4. Max 32 Meters Per Gateway is Hardcoded

**Issue**: Gateway meter limit (32) is hardcoded

**Impact**: Cannot add more than 32 meters to a single gateway

**Location**: Likely in gateway management controller

**Workaround**: Add additional gateways

**Status**: 🔧 Enhancement Needed

**Recommended Fix**: Make configurable via web settings

---

### 5. meter_configuration_file.meter_model Always 'N/A'

**Issue**: `meter_model` field always set to 'N/A'

**Location**: `ConfigurationFileController.php` line 114

```php
$ConfigurationFileList->meter_model = 'N/A';  // Hardcoded
```

**Impact**: Cannot identify which meter models use which config files

**Workaround**: Use descriptive config_file names (e.g., "schneider_pm5560.xml")

**Status**: 🔧 Enhancement Needed

---

### 6. No Bulk Meter Import Function

**Issue**: Meters must be added one-by-one via UI

**Impact**: Time-consuming for large installations (500+ meters)

**Workaround**: Direct database INSERT (risky)

**Status**: 🔧 Enhancement Needed

**Recommended Fix**: Add CSV/Excel import feature

```php
// Proposed feature
public function import_meters(Request $request) {
    Excel::import(new MeterImport, $request->file('meters'));
}
```

---

### 7. DataTables Column Sorting May Be Slow

**Issue**: DataTables server-side sorting can be slow for large datasets

**Impact**: Sorting `meter_data` table (500+ meters, millions of rows) takes > 5 seconds

**Workaround**: Add composite indexes

```sql
CREATE INDEX idx_meter_data_composite ON meter_data(meter_id, datetime);
CREATE INDEX idx_meter_data_datetime ON meter_data(datetime);
```

**Status**: ⚠️ Performance Optimization Needed

---

## 🟢 Minor Issues

### 8. Web Page Settings Has No Primary Key

**Issue**: `web_page_settings` table has no primary key

**Impact**: Some ORM operations may behave unexpectedly

**Status**: ✅ Acceptable (single-row table by design)

```php
// Model handles this
protected $primaryKey = null;
```

---

### 9. Activity Log Timestamps in User's Timezone

**Issue**: Spatie activity logs use server timezone, not user timezone

**Impact**: Timestamps may be confusing for users in different timezones

**Workaround**: Document that all times are in server timezone (PHT)

**Status**: 🔧 Enhancement Needed

---

### 10. No Real-Time Dashboard Updates

**Issue**: Dashboard requires manual page refresh to see latest data

**Impact**: Users must refresh browser to see newest meter readings

**Workaround**: Manual refresh (F5)

**Status**: 🔧 Enhancement Needed (WebSocket/AJAX polling)

**Recommended Fix**: Implement AJAX auto-refresh every 60 seconds

```javascript
// Proposed solution
setInterval(function() {
    $('.dashboard-widget').load(location.href + ' .dashboard-widget');
}, 60000);  // Refresh every minute
```

---

## 🔵 Limitations & By Design

### 11. Single Web Page Settings Configuration

**Limitation**: Only one logo/header configuration for entire system

**By Design**: Multi-tenant branding not supported

**Workaround**: Use generic company branding

---

### 12. No Data Export Scheduling

**Limitation**: Reports must be manually generated

**By Design**: No cron jobs for automated report generation

**Workaround**: Manually generate and email reports

**Recommended Enhancement**: Laravel Task Scheduling

```php
// Proposed scheduled task
protected function schedule(Schedule $schedule) {
    $schedule->call(function () {
        // Generate monthly SAP report on 1st of month
        $report = new SAPReportController();
        $report->generate_monthly_report();
    })->monthly();
}
```

---

### 13. Load Profile CSV Format is Specific

**Limitation**: Load profile upload requires exact CSV format

**By Design**: No flexible parsing

**Impact**: Manual CSV formatting required

---

### 14. Meter Multipliers Limited to Fixed Values

**Limitation**: Multipliers limited to 1, 20, 200, 1000

**By Design**: Covers common CT/PT ratios

**Workaround**: Use closest multiplier and adjust calculations

**Rare Cases**: Contact developer for custom multipliers

---

## 📝 Planned Improvements

### Phase 1 (High Priority)

- [ ] Implement API authentication for gateway endpoints
- [ ] Add bulk meter import (CSV/Excel)
- [ ] Optimize database indexes for better performance
- [ ] Add user timezone support

### Phase 2 (Medium Priority)

- [ ] Implement real-time dashboard updates (AJAX/WebSocket)
- [ ] Add automated report scheduling
- [ ] Create company-division relationship
- [ ] Make gateway meter limit configurable

### Phase 3 (Low Priority)

- [ ] Add data export scheduling UI
- [ ] Implement multi-tenant branding
- [ ] Add flexible load profile CSV parsing
- [ ] Create admin dashboard with system health metrics

---

## 🔍 How to Report New Issues

### Issue Reporting Guidelines

1. **Check if issue is already known** (this document)
2. **Gather diagnostic information**:
   - Laravel version: `php artisan --version`
   - PHP version: `php -v`
   - MySQL version: `mysql --version`
   - Error logs: `storage/logs/laravel.log`
3. **Document steps to reproduce**
4. **Include screenshots if UI-related**
5. **Note any workarounds discovered**

### Contact Information

- **Development Team**: [developer-email@example.com]
- **System Administrator**: [admin-email@example.com]
- **Emergency Support**: [emergency-contact]

---

## 📊 Issue Statistics

| Priority | Count | Resolved |
|----------|-------|----------|
| Critical | 3 | 0 |
| Medium | 4 | 0 |
| Minor | 3 | 0 |
| Limitations | 4 | N/A (By Design) |
| **Total** | **14** | **0** |

---

## 📚 Related Documentation

- [Troubleshooting Guide](troubleshooting.md) - Problem diagnosis and resolution
- [Developer Notes](../appendices/developer-notes.md) - Technical implementation details
- [Database Schema](../database-schema.md) - Database structure
- [Gateway Device API](../api/gateway-device-api.md) - API documentation

---

**Property:** PJC  
**Framework:** Laravel 8  
**Last Updated:** 2024-11-07  
**Document Version:** 1.0
