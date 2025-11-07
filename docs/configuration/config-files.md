# 📄 Meter Configuration Files

The CAMR PJC system uses XML configuration files to define Modbus register mappings for different meter models. These files tell gateways how to read specific data points (voltage, current, power, energy) from each meter manufacturer's unique register layout.

---

## 📋 Overview

### Purpose

Configuration files serve as device protocol adapters:

- **Modbus register mapping** - Map register addresses to data fields
- **Data type specification** - Define int16, int32, float, etc.
- **Scaling factors** - Convert raw register values to engineering units
- **Multi-device support** - One gateway can read multiple meter brands

### Supported Meter Models

| Manufacturer | Model | Protocol | Common Registers |
|--------------|-------|----------|------------------|
| **Schneider Electric** | PM5560 | Modbus TCP/RTU | Voltage, Current, Power, Energy |
| **Siemens** | 7KM2200 | Modbus TCP/RTU | Line Voltage, kW, kWh, PF |
| **GE / Multilin** | EPM6000 | Modbus TCP | 3-Phase Voltage, Current, Demand |

### File Storage

Configuration files are stored in the `meter_configuration_file` database table, not as physical files on disk.

---

## 🏗️ Database Schema

```sql
-- Table: meter_configuration_file
CREATE TABLE meter_configuration_file (
    config_id INT AUTO_INCREMENT PRIMARY KEY,
    meter_model TEXT,                    -- Meter model identifier (e.g., "PM5560")
    config_file TEXT NOT NULL,           -- XML filename or content
    created_by_user_idx INT NOT NULL,
    created_at DATETIME NULL,
    modified_by_user_idx INT NULL,
    updated_at DATETIME NULL
);
```

**Key Fields:**

- **config_id** - Auto-incrementing primary key
- **meter_model** - Meter model name (currently defaults to 'N/A')
- **config_file** - XML filename (e.g., "schneider_pm5560.xml") or full XML content
- **created_by_user_idx** - User ID who uploaded the file
- **modified_by_user_idx** - User ID who last modified the file

!!! note "Storage Strategy"
    The `config_file` field can store either a filename (referencing a file in storage) or the full XML content directly. Current implementation stores the filename only.

---

## 📝 XML Configuration File Structure

### Example: Schneider PM5560

```xml
<?xml version="1.0" encoding="UTF-8"?>
<MeterConfiguration>
    <Model>PM5560</Model>
    <Manufacturer>Schneider Electric</Manufacturer>
    <Protocol>Modbus TCP</Protocol>
    <SlaveID>1</SlaveID>
    
    <Registers>
        <!-- Voltage Registers -->
        <Register>
            <Name>Line_Voltage_L1</Name>
            <Address>3027</Address>
            <Type>float32</Type>
            <Function>3</Function>  <!-- Read Holding Register -->
            <Unit>V</Unit>
            <Scale>1.0</Scale>
        </Register>
        
        <Register>
            <Name>Line_Voltage_L2</Name>
            <Address>3029</Address>
            <Type>float32</Type>
            <Function>3</Function>
            <Unit>V</Unit>
            <Scale>1.0</Scale>
        </Register>
        
        <Register>
            <Name>Line_Voltage_L3</Name>
            <Address>3031</Address>
            <Type>float32</Type>
            <Function>3</Function>
            <Unit>V</Unit>
            <Scale>1.0</Scale>
        </Register>
        
        <!-- Current Registers -->
        <Register>
            <Name>Current_L1</Name>
            <Address>3001</Address>
            <Type>float32</Type>
            <Function>3</Function>
            <Unit>A</Unit>
            <Scale>1.0</Scale>
        </Register>
        
        <Register>
            <Name>Current_L2</Name>
            <Address>3003</Address>
            <Type>float32</Type>
            <Function>3</Function>
            <Unit>A</Unit>
            <Scale>1.0</Scale>
        </Register>
        
        <Register>
            <Name>Current_L3</Name>
            <Address>3005</Address>
            <Type>float32</Type>
            <Function>3</Function>
            <Unit>A</Unit>
            <Scale>1.0</Scale>
        </Register>
        
        <!-- Power Registers -->
        <Register>
            <Name>Active_Power</Name>
            <Address>3053</Address>
            <Type>float32</Type>
            <Function>3</Function>
            <Unit>kW</Unit>
            <Scale>0.001</Scale>  <!-- Convert W to kW -->
        </Register>
        
        <Register>
            <Name>Reactive_Power</Name>
            <Address>3055</Address>
            <Type>float32</Type>
            <Function>3</Function>
            <Unit>kVAR</Unit>
            <Scale>0.001</Scale>
        </Register>
        
        <Register>
            <Name>Apparent_Power</Name>
            <Address>3057</Address>
            <Type>float32</Type>
            <Function>3</Function>
            <Unit>kVA</Unit>
            <Scale>0.001</Scale>
        </Register>
        
        <!-- Energy Registers -->
        <Register>
            <Name>Active_Energy</Name>
            <Address>3203</Address>
            <Type>int64</Type>
            <Function>3</Function>
            <Unit>kWh</Unit>
            <Scale>0.001</Scale>
        </Register>
        
        <!-- Power Quality -->
        <Register>
            <Name>Power_Factor</Name>
            <Address>3077</Address>
            <Type>float32</Type>
            <Function>3</Function>
            <Unit></Unit>
            <Scale>1.0</Scale>
        </Register>
        
        <Register>
            <Name>Frequency</Name>
            <Address>3109</Address>
            <Type>float32</Type>
            <Function>3</Function>
            <Unit>Hz</Unit>
            <Scale>1.0</Scale>
        </Register>
    </Registers>
</MeterConfiguration>
```

### XML Schema Elements

| Element | Description | Example Values |
|---------|-------------|----------------|
| **Model** | Meter model identifier | PM5560, 7KM2200, EPM6000 |
| **Manufacturer** | Meter manufacturer | Schneider Electric, Siemens, GE |
| **Protocol** | Communication protocol | Modbus TCP, Modbus RTU |
| **SlaveID** | Default Modbus slave address | 1 (can be overridden per meter) |
| **Register/Name** | Data point identifier | Active_Power, Voltage_L1 |
| **Register/Address** | Modbus register address | 3053 (40054 in Modbus notation) |
| **Register/Type** | Data type | float32, int16, int32, int64 |
| **Register/Function** | Modbus function code | 3 (Read Holding), 4 (Read Input) |
| **Register/Unit** | Engineering unit | V, A, kW, kWh, Hz |
| **Register/Scale** | Scaling multiplier | 0.001 (to convert W→kW) |

---

## 🔧 CRUD Operations

### ConfigurationFileController Methods

```php
// File: app/Http/Controllers/ConfigurationFileController.php

class ConfigurationFileController extends Controller
{
    // Display configuration file list
    public function ConfigurationFile() {
        $title = 'Configuration File List';
        $WebPageSettingsdata = WebPageSettingsModel::first();
        $data = User::where('user_id', '=', Session::get('loginID'))->first();
        return view("amr.configuration_file", compact('data','title', 'WebPageSettingsdata'));
    }

    // Fetch configuration file list for DataTables
    public function getConfigurationFileList(Request $request) {
        $data = ConfigurationFileModel::select('config_id', 'config_file', 'created_at', 'updated_at');
        
        return DataTables::of($data)
            ->addIndexColumn()
            ->addColumn('action', function($row) {
                return '
                <div class="action_table_menu_switch">
                    <a href="#" data-id="'.$row->config_id.'" class="bi bi-pencil-fill btn_icon_table btn_icon_table_edit" id="editconfiguration_file" title="Update Company Information"></a>
                    <a href="#" data-id="'.$row->config_id.'" class="bi-trash3-fill btn_icon_table btn_icon_table_delete" id="deleteconfiguration_file" title="Delete Company Information"></a>
                </div>';
            })
            ->rawColumns(['action'])
            ->make(true);
    }

    // Fetch configuration file information
    public function ConfigurationFile_info(Request $request) {
        $ConfigFileID = $request->ConfigFileID;
        $data = ConfigurationFileModel::find($ConfigFileID, ['config_file']);
        return response()->json($data);
    }

    // Create new configuration file
    public function create_configuration_file_post(Request $request) {
        $request->validate([
            'configuration_file_name' => 'required|unique:meter_configuration_file,config_file',
        ], [
            'configuration_file_name.required' => 'File Name is Required',
        ]);

        $ConfigurationFileList = new ConfigurationFileModel();
        $ConfigurationFileList->meter_model = 'N/A';  // Hardcoded default
        $ConfigurationFileList->config_file = $request->configuration_file_name;
        $ConfigurationFileList->created_by_user_idx = Session::get('loginID');
        $result = $ConfigurationFileList->save();

        if ($result) {
            return response()->json(['success'=>'Configuration File Information Successfully Created!']);
        } else {
            return response()->json(['success'=>'Error on Insert Configuration File Information']);
        }
    }

    // Update configuration file
    public function update_configuration_file_post(Request $request) {
        $request->validate([
            'configuration_file_name' => 'required|unique:meter_configuration_file,config_file,'.$request->ConfigFileID.',config_id',
        ], [
            'configuration_file_name.required' => 'File Name is Required',
        ]);

        $ConfigurationFileList = ConfigurationFileModel::find($request->ConfigFileID);
        $ConfigurationFileList->config_file = $request->configuration_file_name;
        $ConfigurationFileList->modified_by_user_idx = Session::get('loginID');
        $result = $ConfigurationFileList->update();

        if ($result) {
            return response()->json(['success'=>'Configuration File Successfully Updated!']);
        } else {
            return response()->json(['success'=>'Error on Update Company Information']);
        }
    }

    // Delete configuration file
    public function delete_configuration_file_confirmed(Request $request) {
        $ConfigFileID = $request->ConfigFileID;
        ConfigurationFileModel::find($ConfigFileID)->delete();
        return 'Deleted';
    }
}
```

---

## 📡 Modbus Protocol Reference

### Modbus Function Codes

| Function Code | Name | Purpose |
|---------------|------|---------|
| **03 (0x03)** | Read Holding Registers | Read read/write registers (most common) |
| **04 (0x04)** | Read Input Registers | Read read-only registers |
| **06 (0x06)** | Write Single Register | Write one register (configuration) |
| **16 (0x10)** | Write Multiple Registers | Write multiple registers |

### Modbus Data Types

| Type | Size (bytes) | Register Count | Range |
|------|--------------|----------------|-------|
| **int16** | 2 | 1 | -32,768 to 32,767 |
| **uint16** | 2 | 1 | 0 to 65,535 |
| **int32** | 4 | 2 | -2.1B to 2.1B |
| **uint32** | 4 | 2 | 0 to 4.2B |
| **float32** | 4 | 2 | IEEE 754 floating point |
| **int64** | 8 | 4 | Very large integers |

### Register Address Notation

```
Modbus Register Notation:
- Holding Registers: 40001-49999 (Function Code 3)
- Input Registers: 30001-39999 (Function Code 4)

XML uses zero-based addressing:
- Modbus 40054 → XML Address 3053 (40054 - 40001 = 53, zero-indexed)
- Modbus 30028 → XML Address 3027 (30028 - 30001 = 27, zero-indexed)
```

---

## 🎯 Gateway Integration

### How Gateways Use Configuration Files

1. **Gateway polls API** for configuration file associated with meter
2. **Parse XML** to extract register addresses, data types, and scales
3. **Build Modbus query** for each register
4. **Read register values** via Modbus TCP/RTU
5. **Apply scaling factors** to convert to engineering units
6. **POST data to server** via `/api/gateway-data` endpoint

### Configuration File Assignment

Configuration files are assigned to meters in the meter creation/edit interface:

```php
// In meter creation form
<select name="config_file_id">
    <option value="">Select Configuration File</option>
    @foreach($config_files as $file)
        <option value="{{ $file->config_id }}">{{ $file->config_file }}</option>
    @endforeach
</select>
```

---

## 🚨 Troubleshooting

### Problem: Gateway cannot read meter data

**Cause**: Incorrect register addresses in XML config file

**Solution**:
1. Consult meter's Modbus register map documentation
2. Verify register addresses match manufacturer specification
3. Test with Modbus polling tool (e.g., ModScan, QModMaster)
4. Update XML file and re-upload

### Problem: Data values are scaled incorrectly

**Cause**: Wrong scaling factor in XML

**Solution**:
```xml
<!-- If meter returns watts but you want kilowatts -->
<Scale>0.001</Scale>  <!-- Divide by 1000 -->

<!-- If meter returns 0.01V units -->
<Scale>0.01</Scale>   <!-- Multiply by 0.01 -->
```

### Problem: Float values reading as garbage

**Cause**: Byte order (endianness) mismatch

**Solution**:
- Schneider PM5560: Big-endian (most significant word first)
- Siemens 7KM: Little-endian (least significant word first)
- Add `<ByteOrder>big</ByteOrder>` or `<ByteOrder>little</ByteOrder>` to XML

### Problem: Cannot create duplicate configuration file

**Cause**: Unique constraint on `config_file` column

**Solution**:
```sql
-- Check existing files
SELECT * FROM meter_configuration_file;

-- Delete duplicate or rename
DELETE FROM meter_configuration_file WHERE config_id = ?;
```

---

## 📊 Common Meter Models

### Schneider Electric PM5560

- **Protocol**: Modbus TCP/RTU
- **Default Slave ID**: 1
- **Register Base**: 40001 (Holding Registers)
- **Voltage**: 3027-3032 (float32)
- **Current**: 3001-3006 (float32)
- **Power**: 3053-3068 (float32)
- **Energy**: 3203-3220 (int64)

### Siemens 7KM2200

- **Protocol**: Modbus TCP/RTU
- **Default Slave ID**: 1
- **Register Base**: 30001 (Input Registers)
- **Voltage**: 1-6 (float32)
- **Current**: 13-18 (float32)
- **Power**: 25-36 (float32)
- **Energy**: 801-816 (uint32)

### GE Multilin EPM6000

- **Protocol**: Modbus TCP
- **Default Slave ID**: 1
- **Register Base**: 40001 (Holding Registers)
- **Voltage**: 1500-1505 (float32)
- **Current**: 1510-1515 (float32)
- **Power**: 1520-1530 (float32)
- **Energy**: 1600-1610 (uint64)

---

## 📚 Related Documentation

- [Configuration Overview](../configuration.md) - Complete configuration guide
- [Gateway Device API](../api/gateway-device-api.md) - Gateway polling endpoints
- [Meter Management](../modules/meter-management.md) - Meter CRUD operations
- [Gateway Management](../modules/gateway-management.md) - Gateway configuration

---

**Property:** PJC  
**Framework:** Laravel 8  
**Controller:** ConfigurationFileController  
**Model:** ConfigurationFileModel  
**Table:** meter_configuration_file
