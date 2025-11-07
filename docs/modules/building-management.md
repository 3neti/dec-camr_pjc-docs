# Building Management

## 📋 Overview

The **Building Management** module organizes sites into logical building subdivisions. In multi-building properties (e.g., malls with multiple wings), this module allows grouping of meters and infrastructure by building. Buildings are displayed in an accordion interface within the site dashboard.

**Controller:** `app/Http/Controllers/CAMRBuildingController.php`  
**Model:** `app/Models/BuildingModel.php`  
**Database Table:** `meter_building_table`  
**Relationship:** Site → Buildings (one-to-many)

---

## 🎯 Key Features

### Core Functionality
- **Accordion Interface** (expandable list within site dashboard)
- **CRUD Operations** (Create, Read, Update, Delete)
- **Unique Validation** (per site - different sites can have same building codes)
- **Meter Cascade Update** (updating building updates all associated meters)
- **Simple Structure** (code + description)

### Use Cases
- **Shopping Malls:** North Wing, South Wing, East Wing, West Wing
- **Office Complexes:** Tower A, Tower B, Tower C
- **Industrial Parks:** Building 1, Building 2, Building 3
- **Campuses:** Admin Building, Production Building, Warehouse

---

## 🔧 Core Methods

### 1. Get Buildings (Accordion)

**Method:** `get_building_accordion(Request $request)`  
**Route:** `GET /get_building_accordion` (AJAX)  
**Purpose:** Return building list for accordion interface

```php
public function get_building_accordion(Request $request) {
    $data = BuildingModel::where('meter_site_id', $request->siteID)
        ->orderBy('building_code', 'asc')
        ->get([
            'id',
            'building_code',
            'building_description'
        ]);
    
    return response()->json($data);
}
```

**Response Example:**
```json
[
    {"id": 1, "building_code": "NW", "building_description": "North Wing"},
    {"id": 2, "building_code": "SW", "building_description": "South Wing"},
    {"id": 3, "building_code": "EW", "building_description": "East Wing"}
]
```

### 2. Get Building Info

**Method:** `building_info(Request $request)`  
**Route:** `GET /building_info` (AJAX)  
**Purpose:** Get single building details for edit form

```php
public function building_info(Request $request) {
    $buildingID = $request->buildingID;
    $data = BuildingModel::find($buildingID);
    return response()->json($data);
}
```

---

## 📝 CRUD Operations

### Create Building

**Method:** `create_building_post(Request $request)`  
**Route:** `POST /create_building_post`

**Validation Rules:**
```php
$request->validate([
    'building_code' => ['required', Rule::unique('meter_building_table')->where(
        fn ($query) => $query
            ->where('building_code', $request->building_code)
            ->where('meter_site_id', $request->siteID)
    )],
    'building_description' => ['required', Rule::unique('meter_building_table')->where(
        fn ($query) => $query
            ->where('building_description', $request->building_description)
            ->where('meter_site_id', $request->siteID)
    )]
], [
    'building_code.required' => 'Building Code is Required',
    'building_description.required' => 'Building Description is Required'
]);
```

**Key Point:** Uniqueness is **scoped to site** - different sites can have "Building A"

**Process:**
```php
$bldg = new BuildingModel();
$bldg->building_code = $request->building_code;
$bldg->building_description = $request->building_description;
$bldg->meter_site_id = $request->siteID;
$result = $bldg->save();

if ($result) {
    return response()->json(['success' => 'Building Information Successfully Created!']);
}
```

### Update Building

**Method:** `update_building_post(Request $request)`  
**Route:** `POST /update_building_post`

**Important Feature:** Updates cascade to meters

```php
// Update building record
$bldg = BuildingModel::find($request->buildingID);
$bldg->building_code = $request->building_code;
$bldg->building_description = $request->building_description;
$result = $bldg->update();

// Update all meters with this building
$MeterUpdateBuildingInfo = MeterModel::where('building_id', '=', $request->buildingID)
    ->update([
        'building_code' => $request->building_code,
        'building_description' => $request->building_description
    ]);
```

**Why?** Meters store denormalized building info for faster queries

### Delete Building

**Method:** `delete_building_confirmed(Request $request)`  
**Route:** `POST /delete_building_confirmed`

```php
public function delete_building_confirmed(Request $request) {
    $buildingID = $request->buildingID;
    BuildingModel::find($buildingID)->delete();
    return 'Deleted';
}
```

**Cascade Considerations:**
- Meters with this `building_id` will have orphaned reference
- **Recommendation:** Check for associated meters before deletion

---

## 🏗️ Database Structure

**Table:** `meter_building_table`

| Column | Type | Description |
|--------|------|-------------|
| `id` | INT | Primary key (also called `building_id`) |
| `building_code` | VARCHAR | Short code (e.g., "NW", "A", "B1") |
| `building_description` | VARCHAR | Full name (e.g., "North Wing") |
| `meter_site_id` | INT | Foreign key to `meter_site.site_id` |
| `created_at` | TIMESTAMP | Creation timestamp |
| `updated_at` | TIMESTAMP | Last update timestamp |

**Indexes:**
- Primary key on `id`
- Foreign key on `meter_site_id`
- Unique constraint on (`building_code`, `meter_site_id`)
- Unique constraint on (`building_description`, `meter_site_id`)

**Note:** The table also stores site-level config (IP ranges, cutoff) from initial design

---

## 🎨 User Interface

### Accordion Display

**Location:** Site Dashboard → Building Tab

**Layout:**
```html
<div class="accordion" id="buildingAccordion">
    <!-- Building 1 -->
    <div class="accordion-item">
        <h2 class="accordion-header">
            <button class="accordion-button" data-bs-toggle="collapse" data-bs-target="#building1">
                NW - North Wing
                <span class="badge">Actions</span>
            </button>
        </h2>
        <div id="building1" class="accordion-collapse collapse">
            <div class="accordion-body">
                <!-- Building details -->
            </div>
        </div>
    </div>
    
    <!-- Building 2 -->
    <!-- ... -->
</div>
```

**Features:**
- Click to expand/collapse
- Edit button (pencil icon)
- Delete button (trash icon)
- Shows building code and description

### Create/Edit Form

**Modal Form Fields:**
- **Building Code** (required, unique per site)
  - Example: "NW", "A", "B1"
  - Validation: No special characters, max 10 chars
  
- **Building Description** (required, unique per site)
  - Example: "North Wing", "Tower A", "Building 1"
  - Validation: Max 100 chars

**Form Behavior:**
- Opens in Bootstrap modal
- AJAX submit (no page reload)
- Success: Toast notification + accordion refresh
- Error: Display validation errors

---

## 🔐 Security

- **Authentication:** Session-based (`isLoggedIn` middleware)
- **Access Control:** Site-based (users manage buildings at assigned sites only)
- **Validation:** Prevents duplicate building codes within same site
- **Activity Logging:** All CRUD operations logged

---

## 💡 Best Practices

### Naming Conventions

**Building Codes:**
- Keep short (2-5 characters)
- Use consistent pattern across sites
- Examples: "NW", "SW", "EW", "WW" or "A", "B", "C" or "B1", "B2", "B3"

**Building Descriptions:**
- Be descriptive but concise
- Include orientation or function
- Examples: "North Wing", "Admin Tower", "Production Building 1"

### When to Use Buildings

**Use buildings when:**
- Site has multiple physical structures
- Need to organize meters by section
- Generating building-specific reports

**Don't use buildings when:**
- Site is single building (create one "Main Building")
- Meters are better organized by EE rooms (use locations instead)

---

## 🐛 Troubleshooting

### Issue: Can't create building with same code

**Cause:** Building code already exists at this site

**Solution:** Use different code or update existing building

### Issue: Deleting building breaks meter references

**Cause:** Meters have `building_id` foreign key

**Solution:**
1. Check for associated meters first
2. Reassign meters to different building
3. Or set meters' `building_id` to NULL
4. Then delete building

### Issue: Building not showing in reports

**Cause:** No meters assigned to building

**Solution:** Assign at least one meter with this `building_id`

---

## 📚 Related Documentation

- [Site Management](site-management.md) - Parent site
- [Meter Management](meter-management.md) - Meters within buildings
- [Location Management](meter-location-management.md) - EE rooms (finer granularity)
- [Database Schema](../database-schema.md) - meter_building_table structure

---

**Controller:** CAMRBuildingController  
**Routes:** `/get_building_accordion`, `/create_building_post`, `/update_building_post`  
**UI Pattern:** Accordion interface within site dashboard  
**Validation:** Unique per site (code + description)
