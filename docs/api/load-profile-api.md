# Load Profile API

## 📋 Overview

The **Load Profile API** enables RTU gateways to upload load profile CSV files containing detailed time-series energy consumption data. Load profiles provide granular interval data (typically 15-minute intervals) for advanced energy analysis and billing.

**Controller:** `app/Http/Controllers/LoadProfileController.php`  
**Endpoint:** `POST /api/load_profile`  
**Authentication:** None (internal network only)  
**Data Format:** CSV file upload (multipart/form-data)

---

## 🎯 Purpose

### What is a Load Profile?

A **load profile** is a time-series dataset showing energy consumption at regular intervals:

```
Timestamp,           kW,    kVA,   kVAR,  PF
2024-11-07 00:00,    28.5,  30.0,  5.0,   0.95
2024-11-07 00:15,    29.2,  30.7,  5.2,   0.95
2024-11-07 00:30,    27.8,  29.3,  4.8,   0.95
2024-11-07 00:45,    28.1,  29.6,  4.9,   0.95
...
```

### Use Cases
- **Demand analysis** - Identify peak consumption periods
- **Load forecasting** - Predict future energy needs
- **Rate optimization** - Analyze time-of-use rates
- **Power quality** - Detect voltage sags, harmonics
- **Billing verification** - Validate monthly consumption

---

## 📡 API Endpoint

### Upload Load Profile

**Endpoint:** `POST /api/load_profile`  
**Content-Type:** `multipart/form-data`

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `file_contents` | File | Yes | CSV file with load profile data |
| `dest_dir` | String | Yes | Destination directory (site code) |
| `overwrite` | Integer | No | 1 = overwrite existing, 0 = keep existing |

**Request Example:**
```bash
curl -X POST http://camr-server.local/api/load_profile \
  -F "file_contents=@meter_001_20241107.csv" \
  -F "dest_dir=NW" \
  -F "overwrite=1"
```

**Response:**
*(Silent success - no response body on success)*

**Error Response:**
```json
{
  "message": "The file contents must be a file of type: csv, txt.",
  "errors": {
    "file_contents": [
      "CSV file is Required"
    ]
  }
}
```

---

## 🔧 Implementation

### Controller Method

**File:** `app/Http/Controllers/LoadProfileController.php`

```php
public function LoadProfile(Request $request) {
    $dest_dir = trim($request->dest_dir);
    @$overwrite = $request->overwrite;
    
    $dir = ("$dest_dir");
    $date_upload = date("Y-m-d");
    $time_upload = date("H:i:s");
    
    // Validate CSV file
    $request->validate([
        'file_contents' => 'required|mimes:csv,txt'
    ], [
        'file_contents.required' => 'CSV file is Required',
    ]);
    
    if ($request->hasFile('file_contents')) {
        $path = "files/" . $dir;
        $file = $request->file('file_contents');
        @$file_name = @$file->getClientOriginalName();
        
        if (!File::exists($path)) {
            // Create directory if it doesn't exist
            Storage::makeDirectory($path);
            
            // Get device IP address
            $device_ip_address = request()->ip();
            
            // Save file
            if ($overwrite == 1) {
                $upload = $file->storeAs($path, $file_name);
            } else {
                $upload = $file->storeAs($path, $file_name);
            }
        }
    }
}
```

---

## 📁 File Storage Structure

### Storage Path Pattern

```
storage/app/files/{site_code}/{filename}.csv
```

**Example:**
```
storage/app/files/
├── NW/
│   ├── METER-001_20241107.csv
│   ├── METER-002_20241107.csv
│   └── METER-003_20241107.csv
├── SW/
│   ├── METER-010_20241107.csv
│   └── METER-011_20241107.csv
└── EW/
    └── METER-020_20241107.csv
```

### File Naming Convention

**Recommended format:**
```
{meter_name}_{date}.csv
```

**Examples:**
- `METER-001_20241107.csv`
- `MAIN-NW-1F_2024-11-07.csv`
- `LP_METER001_20241107_0000.csv`

---

## 📄 CSV File Format

### Standard Format

**Headers:**
```csv
Timestamp,kW,kVA,kVAR,PF,Voltage,Current,Frequency
```

**Data Rows:**
```csv
2024-11-07 00:00:00,28.5,30.0,5.0,0.95,230.2,42.5,60.0
2024-11-07 00:15:00,29.2,30.7,5.2,0.95,230.5,43.1,60.0
2024-11-07 00:30:00,27.8,29.3,4.8,0.95,229.8,41.9,60.0
```

### Minimal Format

**Headers:**
```csv
Timestamp,kW
```

**Data Rows:**
```csv
2024-11-07 00:00:00,28.5
2024-11-07 00:15:00,29.2
2024-11-07 00:30:00,27.8
```

### Interval Duration

**Common intervals:**
- **15 minutes** - Standard for demand billing (96 intervals/day)
- **30 minutes** - Alternative for some utilities (48 intervals/day)
- **1 hour** - Coarse analysis (24 intervals/day)
- **5 minutes** - Detailed analysis (288 intervals/day)

---

## 🔄 Gateway Upload Workflow

```mermaid
sequenceDiagram
    participant Gateway
    participant Meters
    participant Storage
    participant API
    participant FileSystem
    
    Note over Gateway: Every 24 hours at 00:00
    
    Gateway->>Meters: Collect 24-hour load profile
    Meters-->>Gateway: Interval data (96 records)
    
    Gateway->>Storage: Write to local CSV
    Storage-->>Gateway: meter_001_20241107.csv
    
    Gateway->>API: POST /api/load_profile
    Note over Gateway,API: Form data:<br/>file_contents=CSV<br/>dest_dir=NW<br/>overwrite=1
    
    API->>API: Validate CSV format
    API->>FileSystem: Create directory if needed
    API->>FileSystem: Save CSV file
    FileSystem-->>API: Success
    
    API-->>Gateway: HTTP 200 (silent)
    
    Gateway->>Storage: Delete local CSV
    
    Note over Gateway: Next upload in 24 hours
```

---

## ✅ Validation Rules

### File Validation

```php
$request->validate([
    'file_contents' => 'required|mimes:csv,txt'
], [
    'file_contents.required' => 'CSV file is Required',
]);
```

**Rules:**
- ✅ **Required** - File must be provided
- ✅ **MIME types** - Must be CSV or TXT
- ✅ **File extension** - `.csv` or `.txt`

**Rejected:**
- ❌ Excel files (`.xls`, `.xlsx`)
- ❌ JSON files (`.json`)
- ❌ Binary files

### Directory Validation

**Parameter:** `dest_dir`

**Requirements:**
- Should match site/building code
- Will be created if doesn't exist
- Trimmed of whitespace

**Valid examples:**
- `NW` (North Wing)
- `TOWER-A`
- `BLDG-1`

---

## 🔐 Security Considerations

### No Authentication
- **Design:** Internal network only
- **Risk:** Anyone on network can upload files
- **Mitigation:** Firewall rules to restrict access

### File Upload Risks

**Mitigations in place:**
1. **MIME type validation** - Only CSV/TXT allowed
2. **Storage isolation** - Files stored outside web root
3. **Directory structure** - Organized by site code

**Recommendations:**
1. **File size limit** - Add max file size validation
2. **Rate limiting** - Prevent upload flooding
3. **Virus scanning** - Scan uploaded files
4. **Filename sanitization** - Prevent path traversal

### Firewall Configuration

```bash
# Allow only gateway subnet
iptables -A INPUT -p tcp --dport 80 -s 192.168.100.0/24 -j ACCEPT
iptables -A INPUT -p tcp --dport 80 -j DROP
```

---

## 📊 Load Profile Analysis

### Processing Load Profiles

**After upload, load profiles can be:**

1. **Imported to database**
   ```sql
   LOAD DATA INFILE '/path/to/meter_001.csv'
   INTO TABLE load_profile
   FIELDS TERMINATED BY ','
   LINES TERMINATED BY '\n'
   IGNORE 1 ROWS;
   ```

2. **Analyzed with Python**
   ```python
   import pandas as pd
   df = pd.read_csv('meter_001_20241107.csv')
   peak_demand = df['kW'].max()
   avg_demand = df['kW'].mean()
   ```

3. **Visualized**
   - Daily load curves
   - Weekly patterns
   - Monthly comparisons
   - Heat maps

### Key Metrics

**From load profile data:**

| Metric | Calculation | Purpose |
|--------|-------------|----------|
| **Peak Demand** | Max kW in period | Demand charges |
| **Average Demand** | Mean kW in period | Baseline load |
| **Load Factor** | Avg / Peak | Efficiency indicator |
| **Off-Peak Usage** | kWh during off-peak | Rate optimization |
| **Ramp Rate** | ΔkW / Δt | Grid stability |

---

## 🐛 Troubleshooting

### File upload fails

**Symptoms:** HTTP 422 error

**Causes:**
1. File not CSV format
2. File too large (PHP upload limit)
3. Missing `file_contents` parameter

**Solutions:**
```ini
# php.ini
upload_max_filesize = 10M
post_max_size = 10M
```

### Directory not created

**Symptoms:** File not saved

**Causes:**
1. Permissions issue on `storage/app/files/`
2. Disk full

**Solutions:**
```bash
chmod -R 775 storage/app/files/
chown -R www-data:www-data storage/app/files/
```

### Overwrite not working

**Symptom:** Old file remains

**Cause:** Logic issue - both `if` branches do same thing

**Current code:**
```php
if ($overwrite == 1) {
    $upload = $file->storeAs($path, $file_name);
} else {
    $upload = $file->storeAs($path, $file_name);  // Same!
}
```

**Should be:**
```php
if ($overwrite == 1 || !File::exists($path . '/' . $file_name)) {
    $upload = $file->storeAs($path, $file_name);
}
```

---

## 💡 Best Practices

### Gateway Implementation

1. **Daily uploads** - Upload previous day's data at 00:00
2. **Retry logic** - Retry failed uploads 3 times
3. **Local storage** - Keep 7 days of CSV files locally
4. **Compression** - Consider gzip for large files
5. **Checksums** - Include MD5 hash for validation

### File Naming

**Include in filename:**
- Meter identifier
- Date (YYYYMMDD)
- Optional: Time range

**Examples:**
```
METER-001_20241107.csv
MAIN-NW_2024-11-07_0000-2359.csv
LP_METER001_20241107.csv
```

### CSV Format

1. **Include headers** - First row with column names
2. **ISO timestamps** - `YYYY-MM-DD HH:MM:SS`
3. **Consistent intervals** - Same interval throughout file
4. **Complete days** - 96 records for 15-min intervals
5. **No gaps** - Fill missing data with NULL or 0

---

## 📚 Related Documentation

- [Gateway Device API](gateway-device-api.md) - Main gateway API endpoints
- [Gateway Management](../modules/gateway-management.md) - Gateway configuration
- [Data Flow](../data-flow.md) - Complete data flow documentation
- [Database Schema](../database-schema.md) - load_profile table structure

---

**Controller:** LoadProfileController  
**Endpoint:** `POST /api/load_profile`  
**Storage:** `storage/app/files/{site_code}/`  
**Format:** CSV with timestamp and electrical parameters  
**Authentication:** None (internal network only)
