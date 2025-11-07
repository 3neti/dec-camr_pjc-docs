# 🏢 Company & Division Management

The CAMR PJC system supports organizational hierarchy through two entities: **Companies** and **Divisions**. These structures allow multi-tenant meter reading management where different organizational units can be tracked and reported on separately.

---

## 📋 Overview

### Purpose

Companies and Divisions provide organizational context for meters, sites, and reports:

- **Companies** - Top-level organizational entities (e.g., "Robinson's Land Corporation")
- **Divisions** - Sub-organizations within companies (e.g., "Retail Malls", "Office Buildings")
- **Hierarchy** - Sites belong to divisions, which belong to companies

### Use Cases

- **Multi-property management** - Track meters across different property types
- **Report segmentation** - Generate reports per division or company
- **Access control** - Restrict users to specific divisions (future enhancement)
- **Cost allocation** - Separate billing for different business units

---

## 🏗️ Database Schema

### Company Table Structure

```sql
-- Table: meter_company_table
CREATE TABLE meter_company_table (
    company_id INT AUTO_INCREMENT PRIMARY KEY,
    company_code VARCHAR(255) NULL,           -- Optional company code
    company_name VARCHAR(255) NOT NULL UNIQUE,  -- Company name (unique)
    created_by_user_idx INT NOT NULL,
    created_at DATETIME NULL,
    modified_by_user_idx INT NULL,
    updated_at DATETIME NULL
);
```

**Key Fields:**

- **company_id** - Auto-incrementing primary key
- **company_code** - Optional alphanumeric code (not currently enforced)
- **company_name** - Unique company identifier, used in dropdowns and reports
- **created_by_user_idx** - User ID who created the company
- **modified_by_user_idx** - User ID who last modified the company

### Division Table Structure

```sql
-- Table: meter_division_table
CREATE TABLE meter_division_table (
    division_id INT AUTO_INCREMENT PRIMARY KEY,
    division_code VARCHAR(255) NOT NULL UNIQUE,  -- Division code (unique)
    division_name VARCHAR(255) NOT NULL UNIQUE,  -- Division name (unique)
    created_by_user_idx INT NOT NULL,
    created_at DATETIME NULL,
    modified_by_user_idx INT NULL,
    updated_at DATETIME NULL
);
```

**Key Fields:**

- **division_id** - Auto-incrementing primary key
- **division_code** - Unique alphanumeric identifier (required)
- **division_name** - Unique division name
- **created_by_user_idx** - User ID who created the division
- **modified_by_user_idx** - User ID who last modified the division

!!! note "Foreign Key Relationship"
    Currently, the division table does NOT have a foreign key to the company table. Divisions are independent entities. If company-division association is needed, it should be added via a junction table or additional foreign key column.

---

## 🔧 CRUD Operations

### Company Management

#### CompanyController Methods

```php
// File: app/Http/Controllers/CompanyController.php

class CompanyController extends Controller
{
    // Display company list interface
    public function Company() {
        $title = 'Company List';
        $WebPageSettingsdata = WebPageSettingsModel::first();
        $data = User::where('user_id', '=', Session::get('loginID'))->first();
        return view("amr.company", compact('data','title', 'WebPageSettingsdata'));
    }

    // Fetch company list for DataTables
    public function getCompanyList(Request $request) {
        $data = CompanyModel::select('company_id', 'company_name', 'created_at', 'updated_at');
        
        return DataTables::of($data)
            ->addIndexColumn()
            ->addColumn('action', function($row) {
                return '
                <div class="action_table_menu_switch">
                    <a href="#" data-id="'.$row->company_id.'" class="bi bi-pencil-fill btn_icon_table btn_icon_table_edit" id="editCompany" title="Update Company Information"></a>
                    <a href="#" data-id="'.$row->company_id.'" class="bi-trash3-fill btn_icon_table btn_icon_table_delete" id="deleteCompany" title="Delete Company Information"></a>
                </div>';
            })
            ->rawColumns(['action'])
            ->make(true);
    }

    // Fetch company information for editing
    public function company_info(Request $request) {
        $CompanyID = $request->CompanyID;
        $data = CompanyModel::find($CompanyID, ['company_name','company_code']);
        return response()->json($data);
    }

    // Create new company
    public function create_company_post(Request $request) {
        $request->validate([
            'company_name' => 'required|unique:meter_company_table,company_name',
        ], [
            'company_name.required' => 'Company Name is Required',
        ]);

        $CompanyList = new CompanyModel();
        $CompanyList->company_name = $request->company_name;
        $CompanyList->created_by_user_idx = Session::get('loginID');
        $result = $CompanyList->save();

        if ($result) {
            return response()->json(['success'=>'Company Information Successfully Created!']);
        } else {
            return response()->json(['success'=>'Error on Insert Company Information']);
        }
    }

    // Update company
    public function update_company_post(Request $request) {
        $request->validate([
            'company_name' => 'required|unique:meter_company_table,company_name,'.$request->CompanyID.',company_id',
        ], [
            'company_name.required' => 'Company Name is Required',
        ]);

        $CompanyList = CompanyModel::find($request->CompanyID);
        $CompanyList->company_name = $request->company_name;
        $CompanyList->modified_by_user_idx = Session::get('loginID');
        $result = $CompanyList->update();

        if ($result) {
            return response()->json(['success'=>'Company Information Successfully Updated!']);
        } else {
            return response()->json(['success'=>'Error on Update Company Information']);
        }
    }

    // Delete company
    public function delete_company_confirmed(Request $request) {
        $CompanyID = $request->CompanyID;
        CompanyModel::find($CompanyID)->delete();
        return 'Deleted';
    }
}
```

### Division Management

#### DivisionController Methods

```php
// File: app/Http/Controllers/DivisionController.php

class DivisionController extends Controller
{
    // Display division list interface
    public function division() {
        $title = 'Division List';
        $WebPageSettingsdata = WebPageSettingsModel::first();
        $data = User::where('user_id', '=', Session::get('loginID'))->first();
        return view("amr.division", compact('data','title', 'WebPageSettingsdata'));
    }

    // Fetch division list for DataTables
    public function getDivisionList(Request $request) {
        $data = DivisionModel::select('division_id', 'division_code', 'division_name', 'created_at', 'updated_at');
        
        return DataTables::of($data)
            ->addIndexColumn()
            ->addColumn('action', function($row) {
                return '
                <div class="action_table_menu_switch">
                    <a href="#" data-id="'.$row->division_id.'" class="bi bi-pencil-fill btn_icon_table btn_icon_table_edit" id="editDivision" title="Update Division Information"></a>
                    <a href="#" data-id="'.$row->division_id.'" class="bi-trash3-fill btn_icon_table btn_icon_table_delete" id="deleteDivision" title="Delete Division Information"></a>
                </div>';
            })
            ->rawColumns(['action'])
            ->make(true);
    }

    // Fetch division information for editing
    public function division_info(Request $request) {
        $DivisionID = $request->DivisionID;
        $data = DivisionModel::find($DivisionID, ['division_name','division_code']);
        return response()->json($data);
    }

    // Create new division
    public function create_division_post(Request $request) {
        $request->validate([
            'division_code' => 'required|unique:meter_division_table,division_code',
            'division_name' => 'required|unique:meter_division_table,division_name',
        ], [
            'division_code.required' => 'Division Code is Required',
            'division_name.required' => 'Division Name is Required',
        ]);

        $DivisionList = new DivisionModel();
        $DivisionList->division_code = $request->division_code;
        $DivisionList->division_name = $request->division_name;
        $DivisionList->created_by_user_idx = Session::get('loginID');
        $result = $DivisionList->save();

        if ($result) {
            return response()->json(['success'=>'Division Information Successfully Created!']);
        } else {
            return response()->json(['success'=>'Error on Insert Division Information']);
        }
    }

    // Update division
    public function update_division_post(Request $request) {
        $request->validate([
            'division_code' => 'required|unique:meter_division_table,division_code,'.$request->DivisionID.',division_id',
            'division_name' => 'required|unique:meter_division_table,division_name,'.$request->DivisionID.',division_id',
        ], [
            'division_code.required' => 'Division Code is Required',
            'division_name.required' => 'Division Name is Required',
        ]);

        $DivisionList = DivisionModel::find($request->DivisionID);
        $DivisionList->division_code = $request->division_code;
        $DivisionList->division_name = $request->division_name;
        $DivisionList->modified_by_user_idx = Session::get('loginID');
        $result = $DivisionList->update();

        if ($result) {
            return response()->json(['success'=>'Division Information Successfully Updated!']);
        } else {
            return response()->json(['success'=>'Error on Update Division Information']);
        }
    }

    // Delete division
    public function delete_division_confirmed(Request $request) {
        $DivisionID = $request->DivisionID;
        DivisionModel::find($DivisionID)->delete();
        return 'Deleted';
    }
}
```

---

## 📊 Eloquent Models

### CompanyModel

```php
// File: app/Models/CompanyModel.php

namespace App\Models;

use Spatie\Activitylog\Traits\LogsActivity;
use Spatie\Activitylog\Contracts\Activity;
use Illuminate\Database\Eloquent\Model;
use Session;

class CompanyModel extends Model
{
    use LogsActivity;
    
    public function tapActivity(Activity $activity, string $eventName) {
        $activity->causer_id = Session::get('loginID');
    }
    
    protected $table = 'meter_company_table';
    
    protected $fillable = [
        'company_code',
        'company_name',
        'created_at',
        'created_by_user_idx',
        'updated_at',
        'modified_by_user_idx'
    ];
    
    protected $primaryKey = 'company_id';
    
    protected static $logName = 'Company Details';
    protected static $logOnlyDirty = true;
    
    protected static $logAttributes = [
        'company_code',
        'company_name',
        'created_at',
        'created_by_user_idx',
        'updated_at',
        'modified_by_user_idx'
    ];
}
```

### DivisionModel

```php
// File: app/Models/DivisionModel.php

namespace App\Models;

use Spatie\Activitylog\Traits\LogsActivity;
use Spatie\Activitylog\Contracts\Activity;
use Illuminate\Database\Eloquent\Model;
use Session;

class DivisionModel extends Model
{
    use LogsActivity;
    
    public function tapActivity(Activity $activity, string $eventName) {
        $activity->causer_id = Session::get('loginID');
    }
    
    protected $table = 'meter_division_table';
    
    protected $fillable = [
        'division_code',
        'division_name',
        'created_at',
        'created_by_user_idx',
        'updated_at',
        'modified_by_user_idx'
    ];
    
    protected $primaryKey = 'division_id';
    
    protected static $logName = 'Division Details';
    protected static $logOnlyDirty = true;
    
    protected static $logAttributes = [
        'division_code',
        'division_name',
        'created_at',
        'created_by_user_idx',
        'updated_at',
        'modified_by_user_idx'
    ];
}
```

---

## 🎯 User Interface

### Company List Page

**Route**: `/company`  
**Blade View**: `resources/views/amr/company.blade.php`

**Features:**

- DataTables-powered list with server-side processing
- Create, edit, delete operations via Ajax
- Inline edit/delete buttons
- Real-time validation
- Activity logging via Spatie

**Columns Displayed:**

- Company Name
- Created At
- Updated At
- Actions (Edit/Delete icons)

### Division List Page

**Route**: `/division`  
**Blade View**: `resources/views/amr/division.blade.php`

**Features:**

- DataTables-powered list with server-side processing
- Create, edit, delete operations via Ajax
- Division Code and Division Name displayed
- Inline edit/delete buttons
- Real-time validation
- Activity logging via Spatie

**Columns Displayed:**

- Division Code
- Division Name
- Created At
- Updated At
- Actions (Edit/Delete icons)

---

## ✅ Validation Rules

### Company Validation

```php
// Create
'company_name' => 'required|unique:meter_company_table,company_name'

// Update (excluding current record)
'company_name' => 'required|unique:meter_company_table,company_name,'.$CompanyID.',company_id'
```

### Division Validation

```php
// Create
'division_code' => 'required|unique:meter_division_table,division_code'
'division_name' => 'required|unique:meter_division_table,division_name'

// Update (excluding current record)
'division_code' => 'required|unique:meter_division_table,division_code,'.$DivisionID.',division_id'
'division_name' => 'required|unique:meter_division_table,division_name,'.$DivisionID.',division_id'
```

---

## 🔄 Activity Logging

Both Company and Division models use **Spatie Activity Log** package to track changes.

### Logged Events

- **created** - When a company/division is created
- **updated** - When a company/division is modified
- **deleted** - When a company/division is deleted

### Activity Log Structure

```php
// Activity log entry example
{
    "causer_id": 1,              // User who made the change
    "subject_id": 5,             // Company/Division ID
    "subject_type": "App\\Models\\CompanyModel",
    "description": "updated",
    "properties": {
        "attributes": {          // New values
            "company_name": "New Company Name"
        },
        "old": {                 // Old values
            "company_name": "Old Company Name"
        }
    },
    "created_at": "2024-01-15 10:30:00"
}
```

---

## 🚨 Troubleshooting

### Problem: Cannot delete company/division (foreign key constraint)

**Cause**: Sites or meters reference the company/division

**Solution**:
```sql
-- Check for references
SELECT * FROM meter_site_table WHERE company_id = ?;
SELECT * FROM meter_site_table WHERE division_id = ?;

-- Delete or reassign sites first before deleting company/division
```

### Problem: Duplicate company name error

**Cause**: Company names must be unique

**Solution**:
```sql
-- Find duplicate
SELECT company_name, COUNT(*) FROM meter_company_table GROUP BY company_name HAVING COUNT(*) > 1;

-- Rename or delete duplicate
UPDATE meter_company_table SET company_name = 'Company Name (2)' WHERE company_id = ?;
```

### Problem: Division code format validation needed

**Cause**: No format validation on division_code

**Solution**:
```php
// Add regex validation to controller
'division_code' => 'required|unique:meter_division_table,division_code|regex:/^[A-Z0-9-]+$/'
```

---

## 📚 Related Documentation

- [Configuration Overview](../configuration.md) - Complete configuration guide
- [Site Management](../modules/site-management.md) - Site-to-division relationship
- [Database Schema](../database-schema.md) - Complete database structure
- [User Management](../user-accounts.md) - User access control

---

**Property:** PJC  
**Framework:** Laravel 8  
**Controllers:** CompanyController, DivisionController  
**Models:** CompanyModel, DivisionModel
