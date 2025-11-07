# Gateway Device API

## 📋 Overview

The **Gateway Device API** provides HTTP endpoints for RTU (Remote Terminal Unit) gateways to communicate with the CAMR server. These endpoints enable gateways to:
- Synchronize time with the server
- Download configuration updates
- Upload meter data
- Check for pending commands

**Controller:** `app/Http/Controllers/CAMRGatewayDeviceController.php`  
**Authentication:** None (internal network only)  
**Protocol:** HTTP/HTTPS  
**Data Format:** Plain text, CSV, URL-encoded form data

---

## 🔑 Key Characteristics

### No Authentication Required
- Endpoints are designed for **internal network access only**
- Gateways identify themselves via MAC address in URL
- **Security:** Firewalls should restrict access to internal network

### Polling-Based Architecture
- Gateways poll endpoints every **15 minutes**
- Server responds with configuration flags (0 or 1)
- If flag = 1, gateway downloads updated configuration
- Gateway resets flag after successful download

### Simple Protocol
- Plain text responses (not JSON)
- CSV format for meter lists
- Minimal overhead for embedded devices

---

## 📡 API Endpoints

### Summary Table

| # | Endpoint | Method | Purpose | Response Format |
|---|----------|--------|---------|------------------|
| 1 | `/gateway_device/check_time/{mac}` | GET | Server time sync | Plain text timestamp |
| 2 | `/gateway_device/csv_update_status/{mac}` | GET | Check if meter list needs update | `0` or `1` |
| 3 | `/gateway_device/csv_download/{mac}` | GET | Download meter configuration CSV | CSV content |
| 4 | `/gateway_device/csv_update_status_reset/{mac}` | POST | Reset CSV update flag | Success (silent) |
| 5 | `/gateway_device/site_code_update_status/{mac}` | GET | Check if site code needs update | `0` or `1` |
| 6 | `/gateway_device/site_code_download/{mac}` | GET | Download site code | Plain text |
| 7 | `/gateway_device/site_code_update_status_reset/{mac}` | POST | Reset site code flag | Success (silent) |
| 8 | `/gateway_device/http_post_server` | POST | Upload meter data | `OK, timestamp` |
| 9 | `/gateway_device/gateway_ssh/{mac}` | GET | Check SSH enable status | `0` or `1` |
| 10 | `/gateway_device/force_load_profile_status/{mac}` | GET | Check force LP flag | `0` or `1` |
| 11 | `/gateway_device/force_load_profile_status_reset/{mac}` | POST | Reset force LP flag | Success (silent) |

**Note:** `{mac}` = Gateway MAC address (e.g., `AA:BB:CC:DD:EE:FF`)

---

## 🔧 Endpoint Details

### 1. Check Server Time

**Endpoint:** `GET /gateway_device/check_time/{mac}`  
**Purpose:** Synchronize gateway clock with server time

**Request:**
```
GET /gateway_device/check_time/AA:BB:CC:DD:EE:FF HTTP/1.1
Host: camr-server.local
```

**Response:**
```
2024-11-07 10:30:45
```

**Implementation:**
```php
public function check_time(Request $request) {
    $server_time = date('Y-m-d H:i:s');
    echo $server_time;
}
```

**Gateway Usage:**
- Polls every 15 minutes
- Updates internal real-time clock
- Ensures timestamps on meter data are accurate

---

### 2. Check CSV Update Status

**Endpoint:** `GET /gateway_device/csv_update_status/{mac}`  
**Purpose:** Check if meter list needs to be updated

**Request:**
```
GET /gateway_device/csv_update_status/AA:BB:CC:DD:EE:FF HTTP/1.1
Host: camr-server.local
```

**Response:**
```
1
```
*(0 = no update needed, 1 = update available)*

**Implementation:**
```php
public function csv_update_status(Request $request) {
    $mac_address = request()->segment(5);
    
    $data = GatewayModel::select('update_rtu')
        ->where('gateway_mac', $mac_address)
        ->get();
    
    echo $data[0]['update_rtu'];
}
```

**Workflow:**
1. Admin toggles "CSV Update" in Gateway Management
2. Database sets `update_rtu = 1` for gateway
3. Gateway polls this endpoint every 15 minutes
4. Gateway receives `1` → proceeds to download CSV

---

### 3. Download Meter Configuration CSV

**Endpoint:** `GET /gateway_device/csv_download/{mac}`  
**Purpose:** Download list of meters assigned to this gateway

**Request:**
```
GET /gateway_device/csv_download/AA:BB:CC:DD:EE:FF HTTP/1.1
Host: camr-server.local
```

**Response:**
```csv
METER-001,schneider_pm5560.xml,1
METER-002,schneider_pm5560.xml,2
METER-003,siemens_7km2200.xml,3
METER-004,schneider_pm5560.xml,4
```

**CSV Format:**
```
meter_name,config_file,modbus_address
```

**Implementation:**
```php
public function csv_download(Request $request) {
    $mac_address = request()->segment(5);
    $clientIpAddress = $request->ip();
    
    $gateway_info = GatewayModel::select('rtu_id', 'update_rtu')
        ->where('gateway_mac', $mac_address)
        ->get();
    
    $gatewayID = $gateway_info[0]['rtu_id'];
    $update_rtu = $gateway_info[0]['update_rtu'];
    
    if ($update_rtu == 1) {
        $gateway_meter_list = MeterModel::join('meter_configuration_file', 'meter_configuration_file.config_id', '=', 'meter_details.config_idx')
            ->where('meter_details.rtu_idx', $gatewayID)
            ->where('meter_details.meter_status', 'Active')
            ->skip(0)
            ->take(32)  // Max 32 meters per gateway
            ->get([
                'meter_details.meter_id',
                'meter_details.meter_name',
                'meter_details.meter_default_name',
                'meter_configuration_file.config_file'
            ]);
        
        foreach ($gateway_meter_list as $meter_list_col) {
            // Handle special cases for meter naming
            if ($meter_list_col['meter_name'] == $meter_list_col['meter_default_name']) {
                $meter_name = $meter_list_col['meter_name'];
                $addressable_meter = $meter_list_col['meter_default_name'];
            } elseif ($meter_list_col['meter_default_name'] == '1') {
                $meter_name = '1';
                $addressable_meter = $meter_list_col['meter_default_name'];
            } else {
                $meter_name = $meter_list_col['meter_name'];
                $addressable_meter = $meter_list_col['meter_default_name'];
            }
            
            echo "$meter_name,{$meter_list_col['config_file']},$addressable_meter\n";
        }
    }
}
```

**Max Meters:** 32 per gateway (hardcoded limit)

**Gateway Usage:**
1. Receives CSV content
2. Parses meter list
3. Updates local meter collection script
4. Restarts data collection with new configuration

---

### 4. Reset CSV Update Status

**Endpoint:** `POST /gateway_device/csv_update_status_reset/{mac}`  
**Purpose:** Confirm CSV download completed, reset flag

**Request:**
```
POST /gateway_device/csv_update_status_reset/AA:BB:CC:DD:EE:FF HTTP/1.1
Host: camr-server.local
```

**Response:**
*(Silent - no response body)*

**Implementation:**
```php
public function csv_update_status_reset(Request $request) {
    $mac_address = request()->segment(5);
    $clientIpAddress = $request->ip();
    
    $gateway_info = GatewayModel::select('rtu_id')
        ->where('gateway_mac', $mac_address)
        ->get();
    
    $gatewayID = $gateway_info[0]['rtu_id'];
    
    $site = GatewayModel::find($gatewayID);
    $site->update_rtu = 0;
    $result = $site->update();
}
```

**Workflow:**
- Gateway calls after successfully processing CSV
- Server sets `update_rtu = 0` in database
- Future polls will return `0` until next update

---

### 5. Check Site Code Update Status

**Endpoint:** `GET /gateway_device/site_code_update_status/{mac}`  
**Purpose:** Check if building/site code needs to be updated

**Request:**
```
GET /gateway_device/site_code_update_status/AA:BB:CC:DD:EE:FF HTTP/1.1
```

**Response:**
```
1
```

**Implementation:**
```php
public function site_code_update_status(Request $request) {
    $mac_address = request()->segment(5);
    
    $data = GatewayModel::select('update_rtu_location')
        ->where('gateway_mac', $mac_address)
        ->get();
    
    echo $data[0]['update_rtu_location'];
}
```

---

### 6. Download Site Code

**Endpoint:** `GET /gateway_device/site_code_download/{mac}`  
**Purpose:** Download building code for meter data location field

**Request:**
```
GET /gateway_device/site_code_download/AA:BB:CC:DD:EE:FF HTTP/1.1
```

**Response:**
```
location = "NW"
```

**Implementation:**
```php
public function site_code_download(Request $request) {
    $mac_address = request()->segment(5);
    $clientIpAddress = $request->ip();
    
    $gateway_info = GatewayModel::select('rtu_id', 'update_rtu_location', 'site_code')
        ->where('gateway_mac', $mac_address)
        ->get();
    
    $gatewayID = $gateway_info[0]['rtu_id'];
    $update_rtu_location = $gateway_info[0]['update_rtu_location'];
    $_rtu_site_code = $gateway_info[0]['site_code'];
    
    if ($update_rtu_location == 1) {
        $rtu_site_code = '"' . $_rtu_site_code . '"';
        echo "location = $rtu_site_code\n";
    }
}
```

**Gateway Usage:**
- Updates `location` field in meter data POST
- Ensures data is tagged with correct building code

---

### 7. Reset Site Code Update Status

**Endpoint:** `POST /gateway_device/site_code_update_status_reset/{mac}`  
**Purpose:** Confirm site code updated successfully

**Implementation:**
```php
public function site_code_update_status_reset(Request $request) {
    $mac_address = request()->segment(5);
    $gateway_info = GatewayModel::select('rtu_id')
        ->where('gateway_mac', $mac_address)
        ->get();
    
    $gatewayID = $gateway_info[0]['rtu_id'];
    
    $site = GatewayModel::find($gatewayID);
    $site->update_rtu_location = 0;
    $result = $site->update();
}
```

---

### 8. Upload Meter Data (Primary Endpoint)

**Endpoint:** `POST /gateway_device/http_post_server`  
**Purpose:** Upload meter readings to server

**Request Parameters (40+ parameters):**
```
save_to_meter_data=1
meter_id=METER-001
location=NW
datetime=2024-11-07%2010:30:45
vrms_a=230.5
vrms_b=231.2
vrms_c=229.8
irms_a=45.3
irms_b=46.1
irms_c=44.8
freq=60.0
pf=0.95
watt=28500
va=30000
var=5000
wh_del=1500000
wh_rec=0
wh_net=1500000
wh_total=1500000
varh_neg=0
varh_pos=100000
varh_net=100000
varh_total=100000
vah_total=1600000
max_del_kw_dmd=35.5
max_del_kw_dmd_time=2024-11-07 14:00:00
max_rec_kw_dmd=0
max_rec_kw_dmd_time=
max_pos_kvar_dmd=8.5
max_pos_kvar_dmd_time=2024-11-07 14:00:00
max_neg_kvar_dmd=0
max_neg_kvar_dmd_time=
v_ph_angle_a=0
v_ph_angle_b=-120
v_ph_angle_c=120
i_ph_angle_a=-15
i_ph_angle_b=-135
i_ph_angle_c=105
relay_status=1
gateway_mac=AA:BB:CC:DD:EE:FF
soft_rev=2.1.5
```

**Response:**
```
OK, 2024-11-07 10:30:50
```

**Key Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `save_to_meter_data` | 0/1 | 1 = save to historical, 0 = save to live only |
| `meter_id` | String | Meter identifier |
| `location` | String | Site/building code |
| `datetime` | Datetime | Reading timestamp |
| `vrms_a/b/c` | Float | Phase voltages (RMS) |
| `irms_a/b/c` | Float | Phase currents (RMS) |
| `freq` | Float | Frequency (Hz) |
| `pf` | Float | Power factor |
| `watt` | Float | Active power (W) |
| `va` | Float | Apparent power (VA) |
| `var` | Float | Reactive power (VAR) |
| `wh_total` | Float | Total energy (Wh) - for billing |
| `max_del_kw_dmd` | Float | Maximum delivered demand (kW) |
| `gateway_mac` | String | Gateway MAC address |
| `soft_rev` | String | Gateway firmware version |

**Implementation:**
```php
public function http_post_server(Request $request) {
    $save_to_meter_data = $request->save_to_meter_data;
    $meter_id = $request->meter_id;
    $location = $request->location;
    $_datetime = $request->datetime;
    $datetime = str_replace('%20', ' ', $_datetime);
    
    // Extract all 40+ parameters
    $vrms_a = $request->vrms_a + 0;
    $vrms_b = $request->vrms_b + 0;
    // ... (40+ more parameters)
    
    // Save to meter_data (historical) or live_meter_data
    if ($save_to_meter_data == 1) {
        $MeterData = new MeterDataModel();
        $MeterData->location = $location;
        $MeterData->meter_id = $meter_id;
        $MeterData->datetime = $datetime;
        // ... assign all parameters
        $result = $MeterData->save();
    }
    
    $server_time = date('Y-m-d H:i:s');
    echo "OK, $server_time";
}
```

**Data Storage:**
- `save_to_meter_data = 1` → Saves to `meter_data` (historical)
- `save_to_meter_data = 0` → Saves to `live_meter_data` (latest only)

---

### 9. Check SSH Status (Optional)

**Endpoint:** `GET /gateway_device/gateway_ssh/{mac}`  
**Purpose:** Check if remote SSH should be enabled

**Response:** `0` or `1`

**Note:** This feature is commented out in the code for most installations (security)

---

### 10. Check Force Load Profile Status

**Endpoint:** `GET /gateway_device/force_load_profile_status/{mac}`  
**Purpose:** Check if load profile download should be forced

**Response:** `0` or `1`

**Implementation:**
```php
public function force_load_profile_status(Request $request) {
    $mac_address = request()->segment(5);
    
    $data = GatewayModel::select('update_rtu_force_lp')
        ->where('gateway_mac', $mac_address)
        ->get();
    
    echo $data[0]['update_rtu_force_lp'];
}
```

---

### 11. Reset Force Load Profile Status

**Endpoint:** `POST /gateway_device/force_load_profile_status_reset/{mac}`  
**Purpose:** Confirm load profile download completed

**Implementation:**
```php
public function force_load_profile_status_reset(Request $request) {
    $mac_address = request()->segment(5);
    $gateway_info = GatewayModel::select('rtu_id')
        ->where('gateway_mac', $mac_address)
        ->get();
    
    $gatewayID = $gateway_info[0]['rtu_id'];
    
    $site = GatewayModel::find($gatewayID);
    $site->update_rtu_force_lp = 0;
    $result = $site->update();
}
```

---

## 🔄 Typical Gateway Polling Cycle

```mermaid
sequenceDiagram
    participant Gateway
    participant API
    participant Database
    
    Note over Gateway: Every 15 minutes
    
    Gateway->>API: GET /check_time/{mac}
    API-->>Gateway: 2024-11-07 10:30:45
    
    Gateway->>API: GET /csv_update_status/{mac}
    API->>Database: SELECT update_rtu
    Database-->>API: 1
    API-->>Gateway: 1
    
    Gateway->>API: GET /csv_download/{mac}
    API->>Database: SELECT meters
    Database-->>API: Meter list
    API-->>Gateway: CSV content
    
    Gateway->>Gateway: Update configuration
    
    Gateway->>API: POST /csv_update_status_reset/{mac}
    API->>Database: UPDATE update_rtu = 0
    
    Note over Gateway: Collect meter data
    
    Gateway->>API: POST /http_post_server (METER-001)
    API->>Database: INSERT meter_data
    API-->>Gateway: OK, timestamp
    
    Gateway->>API: POST /http_post_server (METER-002)
    API->>Database: INSERT meter_data
    API-->>Gateway: OK, timestamp
```

---

## 🔐 Security Considerations

### Network Security
- **No authentication** - Endpoints trust MAC address
- **Internal network only** - Use firewall rules
- **VPN recommended** - For remote gateway access

### Firewall Rules
```
# Allow only internal network
iptables -A INPUT -p tcp --dport 80 -s 192.168.0.0/16 -j ACCEPT
iptables -A INPUT -p tcp --dport 80 -j DROP
```

### MAC Address Spoofing
- **Risk:** Attackers could spoof MAC address
- **Mitigation:** Use HTTPS + client certificates (future enhancement)
- **Current:** Relies on physical network security

---

## 🐛 Troubleshooting

### Gateway not updating configuration

**Symptoms:** CSV flag set to 1, but gateway doesn't download

**Checks:**
1. Verify gateway is polling: Check server logs
2. Check MAC address format: `AA:BB:CC:DD:EE:FF` (uppercase, colons)
3. Verify `update_rtu = 1` in database
4. Check gateway error logs
5. Test endpoint manually: `curl http://server/gateway_device/csv_update_status/MAC`

### Meter data not appearing

**Symptoms:** Gateway POSTs data but nothing in database

**Checks:**
1. Check `meter_id` matches database
2. Verify `location` field is correct
3. Check `save_to_meter_data` flag (0 or 1)
4. Review server error logs
5. Test endpoint manually with curl

### Time drift issues

**Symptoms:** Data timestamps are wrong

**Solution:**
1. Gateway should poll `/check_time/{mac}` every 15 minutes
2. Gateway should update internal clock
3. Check gateway NTP configuration as backup

---

## 📚 Related Documentation

- [Gateway Management](../modules/gateway-management.md) - Gateway admin interface
- [Data Flow](../data-flow.md) - Complete data flow diagrams
- [Load Profile API](load-profile-api.md) - CSV file upload for load profiles
- [Database Schema](../database-schema.md) - meter_data table structure

---

**Controller:** CAMRGatewayDeviceController  
**Total Endpoints:** 11  
**Authentication:** None (internal network)  
**Polling Interval:** 15 minutes  
**Max Meters per Gateway:** 32
