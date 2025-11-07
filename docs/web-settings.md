# 🎨 Web Page Settings

The CAMR PJC system provides comprehensive web interface customization through the **Web Page Settings** feature. This allows administrators to customize the application's branding, logo, header title, and dimensions to match organizational identity without code modifications.

---

## 📋 Overview

### Purpose

Web Page Settings enable:

- **Logo customization** - Upload custom company logo (LONGBLOB storage)
- **Header title customization** - Change navigation header text
- **Dimension control** - Adjust logo sizes for header and login page
- **Default settings** - Restore to default DEC branding with one click
- **Real-time updates** - Changes apply immediately across all pages

### Key Features

| Feature | Description | Default Value |
|---------|-------------|---------------|
| **Navigation Header Title** | Text displayed in main navigation bar | "Centralized Automated Meter Reading" |
| **Logo Image** | Company logo (JPEG/PNG, base64-encoded BLOB) | DEC logo |
| **Header Logo Width** | Logo width in navigation header (pixels) | 70px |
| **Login Logo Width** | Logo width on login page (pixels) | 100px |
| **Default Web Settings** | Flag to indicate if using default settings | 1 (default) |

---

## 🏗️ Database Schema

### web_page_settings Table

```sql
CREATE TABLE web_page_settings (
    default_web_settings INT NULL DEFAULT 1,
    navigation_header_title VARCHAR(255) NULL DEFAULT 'Lighting Automation System',
    image_logo LONGBLOB,                                    -- Base64-encoded image
    header_navigation_width DOUBLE NULL DEFAULT 70,
    login_page_logo_width DOUBLE NULL,
    created_at DATETIME NULL,
    created_by_user_idx INT NULL,
    updated_at DATETIME NULL,
    modified_by_user_idx INT NULL
);
```

**Key Characteristics:**

- **No primary key** - Single-row table (only one configuration)
- **LONGBLOB storage** - Stores base64-encoded image data directly in database
- **Nullable fields** - Allows partial updates
- **default_web_settings flag** - 1 = using defaults, 0 = custom settings

!!! note "Single-Row Table"
    This table contains only ONE row. Updates always target `WebPageSettingsModel::first()`.

---

## 🔧 Controller Implementation

### CAMRWebpageController

```php
// File: app/Http/Controllers/CAMRWebpageController.php

class CAMRWebpageController extends Controller
{
    // Fetch current web settings
    public function web_settings_info(Request $request) {
        $data = WebPageSettingsModel::first();
        return response()->json($data);
    }

    // Update web settings (with logo upload)
    public function update_web_navigation_header_title_settings_post(Request $request) {
        
        $default_web_settings = $request->default_web_settings;
        
        // If "Restore to Default" checkbox is checked
        if ($default_web_settings == 'on') {
            
            $WebPageSettings = WebPageSettingsModel::first();
            $WebPageSettings->default_web_settings = 1;
            $WebPageSettings->navigation_header_title = 'Centralized Automated Meter Reading';
            $WebPageSettings->header_navigation_width = '70';
            $WebPageSettings->login_page_logo_width = '100';
            $WebPageSettings->image_logo = "iVBORw0KGgoAAAANSUhEUg...";  // Default DEC logo
            $result = $WebPageSettings->update();
            
        } else {
            
            // Custom settings with optional logo upload
            if ($request->hasFile('image_logo')) {
                
                $request->validate([
                    'image_logo'                    => 'image|mimes:jpg,png,jpeg|max:10048',
                    'navigation_header_title'       => 'required',
                    'header_navigation_width'       => 'required',
                    'login_page_logo_width'         => 'required',
                ]);
         
                $file = $request->file('image_logo');
                $file->storeAs('files/', time() . '_' . $file->getClientOriginalName(), 'public');

                // Convert image to base64 for BLOB storage
                $logo = file_get_contents($file->getRealPath());
                $image_blob = base64_encode($logo);
                        
                $WebPageSettings = WebPageSettingsModel::first();
                $WebPageSettings->default_web_settings = 0;
                $WebPageSettings->navigation_header_title = $request->navigation_header_title;
                $WebPageSettings->header_navigation_width = $request->header_navigation_width;
                $WebPageSettings->login_page_logo_width = $request->login_page_logo_width;
                $WebPageSettings->image_logo = $image_blob;
                $result = $WebPageSettings->update();
            }
        }
                        
        if ($result) {
            return response()->json(['success' => 'Successfully Saved!'], 200);
        }
    }
}
```

---

## 🎨 Frontend Implementation

### Usage in Blade Templates

**Header Navigation:**

```php
<div class="logo d-flex align-items-center">
    <img src="data:image/jpeg;base64,{{$WebPageSettingsdata->image_logo}}" 
         class="rounded" 
         style="width:{{$WebPageSettingsdata->header_navigation_width}}px;">
    
    <span class="d-lg-block navbar_header_title">
        {{$WebPageSettingsdata->navigation_header_title}}
    </span>
</div>
```

**Favicon:**

```php
<link href="data:image/jpeg;base64,{{$WebPageSettingsdata->image_logo}}" rel="icon">
```

---

## 🖼️ Logo Upload Process

### Workflow

```mermaid
flowchart LR
    A[Select Image] --> B[Validate Format]
    B --> C[Check File Size]
    C --> D[Store to Disk]
    D --> E[Read File Content]
    E --> F[Base64 Encode]
    F --> G[Store in Database]
    G --> H[Immediate UI Update]
```

### File Requirements

- **Formats**: JPG, PNG, JPEG
- **Max Size**: 10MB (10,048 KB)
- **Storage**: LONGBLOB (base64-encoded)
- **Backup**: `storage/app/public/files/`

---

## 📚 Related Documentation

- [Custom Branding](branding.md) - Advanced branding customization
- [Configuration Overview](configuration.md) - System configuration
- [User Management](user-management.md) - Admin access control

---

**Property:** PJC  
**Framework:** Laravel 8  
**Controller:** CAMRWebpageController  
**Model:** WebPageSettingsModel
