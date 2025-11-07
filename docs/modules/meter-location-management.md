# Meter Location Management

## 📋 Overview

The **Meter Location Management** module tracks **EE rooms** (Electrical Equipment rooms) where meters and gateways are physically installed. Locations provide finer-grained organization than buildings, allowing precise tracking of equipment placement within a site.

**Controller:** `app/Http/Controllers/CAMRMeterLocationController.php`  
**Model:** `app/Models/MeterLocationModel.php`  
**Database Table:** `meter_location_table`  
**Also Known As:** EE Rooms, Electrical Rooms, MDF/IDF Rooms

---

## 🎯 Key Features

### Core Functionality
- **Accordion Interface** (expandable list within site dashboard)
- **DataTables View** (alternative tabular display)
- **CRUD Operations** (Create, Read, Update, Delete)
- **Unique Validation** (per site - different sites can have same location codes)
- **Gateway Assignment** (track which gateway is in which room)
- **Meter Assignment** (track which meters are in which room)
- **Hierarchy:** Site → Building → **Location** → Gateway → Meter

### Use Cases
- **EE Rooms:** "EE-1F", "EE-2F", "EE-Basement"
- **MDF/IDF:** "MDF-Main", "IDF-Floor3", "IDF-WestWing"
- **Meter Rooms:** "MR-North", "MR-South", "MR-Parking"
- **Equipment Rooms:** "ER-HVAC", "ER-Lighting", "ER-Elevator"

---

## 🔧 Core Methods

### 1. Get Locations (Accordion)

**Method:** `get_ee_room_location_accordion(Request $request)`  
**Route:** `GET /get_ee_room_location_accordion` (AJAX)  
**Purpose:** Return location list for accordion interface

```php
public function get_ee_room_location_accordion(Request $request) {
    $siteID = $request->siteID;
    
    $data = MeterLocationModel::where('site_idx', $siteID)
        ->orderBy('location_code', 'asc')
        ->get([
            'location_id',
            'location_code',
            'location_description'
        ]);
    
    return response()->json($data);
}
```

**Response Example:**
```json
[
    {"location_id": 1, "location_code": "EE-1F", "location_description": "EE Room - 1st Floor"},
    {"location_id": 2, "location_code": "EE-2F", "location_description": "EE Room - 2nd Floor"},
    {"location_id": 3, "location_code": "MDF", "location_description": "Main Distribution Frame"}
]
```

### 2. Get Locations (DataTables)

**Method:** `get_MeterLocation(Request $request)`  
**Route:** `GET /get_MeterLocation` (AJAX)  
**Purpose:** Return location list for DataTables display

```php
public function get_MeterLocation(Request $request) {
    $siteID = $request->siteID;
    
    if ($request->ajax()) {
        $data = MeterLocationModel::where('site_idx', $siteID)
            ->orderBy('location_code', 'asc')
            ->get([
                'location_id',
                'location_code',
                'location_description'
            ]);
        
        return DataTables::of($data)
            ->addIndexColumn()
            ->addColumn('action', function($row) {
                $actionBtn = '
                <div align="center" class="action_table_menu_gateway">
                    <a href="#" title="Click to Edit" data-id="'.$row->location_id.'" class="btn-warning btn-circle bi bi-pencil-fill btn_icon_accordion btn_icon_table_edit" id="editMeterLocation"></a>
                    <a href="#" title="Click to Delete" data-id="'.$row->location_id.'" class="btn-danger btn-circle bi-trash3-fill btn_icon_accordion btn_icon_table_delete" id="deleteMeterLocation"></a>
                </div>';
                return $actionBtn;
            })
            ->rawColumns(['action'])
            ->make(true);
    }
}
```

### 3. Get Location Info

**Method:** `meter_location_info(Request $request)`  
**Route:** `GET /meter_location_info` (AJAX)  
**Purpose:** Get single location details for edit form

```php
public function meter_location_info(Request $request) {
    $meterlocationID = $request->meterlocationID;
    
    $raw_query_location_info = "SELECT a.location_id, a.site_idx, a.location_code, a.location_description 
                                FROM meter_location_table AS a
                                WHERE a.location_id = ?";
    
    $location_info = DB::select($raw_query_location_info, [$meterlocationID]);
    
    return response()->json($location_info);
}
```

---

## 📝 CRUD Operations

### Create Location

**Method:** `create_meter_location_post(Request $request)`  
**Route:** `POST /create_meter_location_post`

**Validation Rules:**
```php
$request->validate([
    'location_code' => ['required', Rule::unique('meter_location_table')->where(
        fn ($query) => $query
            ->where('location_code', $request->location_code)
            ->where('site_idx', $request->siteID)
    )],
    'location_description' => ['required', Rule::unique('meter_location_table')->where(
        fn ($query) => $query
            ->where('location_description', $request->location_description)
            ->where('site_idx', $request->siteID)
    )]
], [
    'location_code.required' => 'Location Code is Required',
    'location_description.required' => 'Location Description is Required'
]);
```

**Key Point:** Uniqueness is **scoped to site** - different sites can have "EE-1F"

**Process:**
```php
$eeroomlocation = new MeterLocationModel();
$eeroomlocation->location_code = $request->location_code;
$eeroomlocation->location_description = $request->location_description;
$eeroomlocation->site_idx = $request->siteID;
$eeroomlocation->created_by_user_idx = Session::get('loginID');
$result = $eeroomlocation->save();

if ($result) {
    return response()->json(['success' => 'Meter Location Information Successfully Created!']);
}
```

### Update Location

**Method:** `update_meter_location_post(Request $request)`  
**Route:** `POST /update_meter_location_post`

**Process:**
```php
$eeroomlocation = MeterLocationModel::find($request->meterlocationID);
$eeroomlocation->location_code = $request->location_code;
$eeroomlocation->location_description = $request->location_description;
$eeroomlocation->modified_by_user_idx = Session::get('loginID');
$result = $eeroomlocation->update();

if ($result) {
    return response()->json(['success' => 'Building Information Successfully Updated!']);
}
```

**Note:** Response message says "Building" but updates "Location" - minor text inconsistency

### Delete Location

**Method:** `delete_meter_location_confirmed(Request $request)`  
**Route:** `POST /delete_meter_location_confirmed`

```php
public function delete_meter_location_confirmed(Request $request) {
    $meterlocationID = $request->meterlocationID;
    MeterLocationModel::find($meterlocationID)->delete();
    
    // Commented out: Cascade delete meters and gateways
    // MeterModel::where('location_idx', $meterlocationID)->delete();
    // GatewayModel::where('location_idx', $meterlocationID)->delete();
    
    return 'Deleted';
}
```

**Cascade Considerations:**
- Meters with this `location_idx` will have orphaned reference
- Gateways with this `location_idx` will have orphaned reference
- **Recommendation:** Check for associated equipment before deletion

---

## 🏗️ Database Structure

**Table:** `meter_location_table`

| Column | Type | Description |
|--------|------|-------------|
| `location_id` | INT | Primary key |
| `location_code` | VARCHAR | Short code (e.g., "EE-1F", "MDF") |
| `location_description` | VARCHAR | Full name (e.g., "EE Room - 1st Floor") |
| `site_idx` | INT | Foreign key to `meter_site.site_id` |
| `created_by_user_idx` | INT | User who created |
| `modified_by_user_idx` | INT | User who last modified |
| `created_at` | TIMESTAMP | Creation timestamp |
| `updated_at` | TIMESTAMP | Last update timestamp |

**Relationships:**
- **GatewayModel:** `location_idx` → `meter_location_table.location_id`
- **MeterModel:** `location_idx` → `meter_location_table.location_id`

**Indexes:**
- Primary key on `location_id`
- Foreign key on `site_idx`
- Unique constraint on (`location_code`, `site_idx`)
- Unique constraint on (`location_description`, `site_idx`)

---

## 🎨 User Interface

### Accordion Display

**Location:** Site Dashboard → Location Tab

**Features:**
- Click to expand/collapse
- Edit button (pencil icon)
- Delete button (trash icon)
- Shows location code and description
- Lists gateways and meters at this location (when expanded)

### DataTables Display

**Alternative View:** Tabular list with search/sort/pagination

**Columns:**
1. # (Row index)
2. Location Code
3. Location Description
4. Actions (Edit/Delete)

### Create/Edit Form

**Modal Form Fields:**
- **Location Code** (required, unique per site)
  - Example: "EE-1F", "MDF", "IDF-3"
  - Validation: No special characters (except hyphen), max 20 chars
  
- **Location Description** (required, unique per site)
  - Example: "EE Room - 1st Floor", "Main Distribution Frame"
  - Validation: Max 100 chars

**Form Behavior:**
- Opens in Bootstrap modal
- AJAX submit (no page reload)
- Success: Toast notification + accordion/table refresh
- Error: Display validation errors

---

## 🔐 Security

- **Authentication:** Session-based (`isLoggedIn` middleware)
- **Access Control:** Site-based (users manage locations at assigned sites only)
- **Validation:** Prevents duplicate location codes within same site
- **Activity Logging:** Tracks created_by and modified_by user

---

## 💡 Best Practices

### Naming Conventions

**Location Codes:**
- Use consistent pattern: `[Type]-[Identifier]`
- Examples:
  - EE rooms: "EE-1F", "EE-2F", "EE-B1" (floor-based)
  - MDFs/IDFs: "MDF", "IDF-North", "IDF-3F"
  - Functional: "ER-HVAC", "MR-Parking", "ER-Elevator"

**Location Descriptions:**
- Be specific about floor and area
- Include building if multi-building site
- Examples: "EE Room - 1st Floor North Wing", "Main Distribution Frame - Basement"

### When to Create Locations

**Create a location for:**
- Each physical EE room
- Each MDF/IDF room
- Each meter room or closet
- Any distinct equipment room

**Granularity:**
- One location per physical room (don't subdivide rooms)
- Group nearby closets if they're connected
- Create separate locations for different floors

### Organization Strategy

**By Floor:**
```
EE-B1  : Basement
EE-1F  : 1st Floor
EE-2F  : 2nd Floor
EE-RF  : Roof
```

**By Wing:**
```
EE-North : North Wing EE Room
EE-South : South Wing EE Room
EE-East  : East Wing EE Room
```

**By Function:**
```
ER-HVAC   : HVAC Equipment Room
ER-Light  : Lighting Panel Room
ER-Elev   : Elevator Machine Room
```

---

## 🐛 Troubleshooting

### Issue: Can't create location with same code

**Cause:** Location code already exists at this site

**Solution:** Use different code or update existing location

### Issue: Deleting location orphans gateways/meters

**Cause:** Gateways and meters reference this `location_idx`

**Solution:**
1. List all gateways at this location: `SELECT * FROM meter_rtu WHERE location_idx = ?`
2. List all meters at this location: `SELECT * FROM meter_details WHERE location_idx = ?`
3. Reassign equipment to different location or set `location_idx = NULL`
4. Then delete location

### Issue: Location not showing in dropdown

**Cause:** Location belongs to different site

**Solution:** Verify `site_idx` matches current site

### Issue: Can't find equipment at location

**Cause:** Gateway or meter's `location_idx` is NULL or wrong

**Solution:**
1. Edit gateway/meter
2. Assign correct location
3. Equipment will appear in location's equipment list

---

## 📊 Common Queries

### Get All Locations for Site

```php
$locations = MeterLocationModel::where('site_idx', $siteID)
    ->orderBy('location_code')
    ->get();
```

### Get Gateways at Location

```php
$gateways = GatewayModel::where('location_idx', $locationID)
    ->with('meters')
    ->get();
```

### Get Meters at Location

```php
$meters = MeterModel::where('location_idx', $locationID)
    ->with(['gateway', 'location'])
    ->get();
```

### Count Equipment per Location

```sql
SELECT 
    l.location_code,
    l.location_description,
    COUNT(DISTINCT g.rtu_id) as gateway_count,
    COUNT(DISTINCT m.meter_id) as meter_count
FROM meter_location_table l
LEFT JOIN meter_rtu g ON g.location_idx = l.location_id
LEFT JOIN meter_details m ON m.location_idx = l.location_id
WHERE l.site_idx = ?
GROUP BY l.location_id;
```

---

## 📚 Related Documentation

- [Site Management](site-management.md) - Parent site
- [Gateway Management](gateway-management.md) - Gateways at locations
- [Meter Management](meter-management.md) - Meters at locations
- [Building Management](building-management.md) - Buildings (coarser granularity)
- [Database Schema](../database-schema.md) - meter_location_table structure

---

**Controller:** CAMRMeterLocationController  
**Routes:** `/get_ee_room_location_accordion`, `/get_MeterLocation`, `/create_meter_location_post`  
**UI Patterns:** Accordion + DataTables  
**Hierarchy:** Site → Building → **Location** → Gateway → Meter  
**Validation:** Unique per site (code + description)
