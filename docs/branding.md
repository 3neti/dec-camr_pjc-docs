# 🎨 Custom Branding

The CAMR PJC system supports comprehensive branding customization to match your organization's visual identity. This includes logo management, color schemes, custom CSS, and template modifications.

---

## 📋 Overview

### Branding Components

The CAMR system allows customization of:

- **Logo and imagery** - Company logo, favicon, login page branding
- **Color scheme** - Primary colors, navigation colors, button styles
- **Typography** - Header fonts, body fonts, sizes
- **Custom CSS** - Advanced styling overrides
- **Template structure** - Bootstrap-based responsive design

### Key Technologies

| Technology | Purpose | Version |
|------------|---------|---------|
| **Bootstrap** | Responsive framework | 5.x |
| **Bootstrap Icons** | Icon library | Latest |
| **Custom CSS** | Brand-specific styling | Custom |
| **Blade Templates** | Server-side rendering | Laravel 8 |

---

## 🎨 Logo Customization

### Logo Upload via Web Settings

See [Web Page Settings](web-settings.md) for detailed logo upload instructions.

**Quick Summary:**

```php
// Logo displayed in header
<img src="data:image/jpeg;base64,{{$WebPageSettingsdata->image_logo}}" 
     style="width:{{$WebPageSettingsdata->header_navigation_width}}px;">
```

### Logo Locations

| Location | Size | Format | Purpose |
|----------|------|--------|---------|
| **Navigation Header** | 70px width | Base64 BLOB | Main navigation logo |
| **Login Page** | 100px width | Base64 BLOB | Login screen branding |
| **Favicon** | 16x16 / 32x32 | Base64 BLOB | Browser tab icon |
| **Reports** | Variable | Base64 BLOB | Report header branding |

---

## 🎨 Color Scheme Customization

### Custom CSS Files

The system uses two custom CSS files for branding:

```
public/
├── style/
│   ├── custom_style_common.css      # Common styles for all properties
│   └── custom_style_robinsons.css   # Property-specific styles (PJC)
```

### Main Color Variables

**File**: `public/style/custom_style_robinsons.css`

```css
/* Primary Navigation Colors */
.navbar_header_bg {
    background-color: #2c3e50;  /* Dark blue-gray header */
}

.sidebar_bg {
    background-color: #34495e;  /* Sidebar background */
}

.navbar_icon {
    color: #3498db;  /* Icon color (blue) */
}

.navbar_header_title {
    color: #ecf0f1;  /* Header title text (light) */
}

.top_navbar_text {
    color: #ffffff;  /* Top navigation text */
}

/* Button Colors */
.btn-primary {
    background-color: #3498db;  /* Primary blue */
    border-color: #2980b9;
}

.btn-success {
    background-color: #27ae60;  /* Green */
}

.btn-warning {
    background-color: #f39c12;  /* Orange */
}

.btn-danger {
    background-color: #e74c3c;  /* Red */
}

/* Table/DataTables Styling */
.table-striped tbody tr:nth-of-type(odd) {
    background-color: #f8f9fa;
}

/* Form Elements */
.form-control:focus {
    border-color: #3498db;
    box-shadow: 0 0 0 0.2rem rgba(52, 152, 219, 0.25);
}
```

### Navigation Styling

```css
/* Sidebar Navigation */
.sidebar-nav .nav-link {
    color: #ecf0f1;
}

.sidebar-nav .nav-link:hover {
    background-color: #2c3e50;
    color: #3498db;
}

.sidebar-nav .nav-link.active {
    background-color: #2c3e50;
    color: #3498db;
}

/* Toggle Sidebar Button */
.toggle_sidebar {
    color: #3498db;
    font-size: 1.5rem;
}
```

---

## 📝 Typography Customization

### Font Configuration

**Google Fonts** (loaded in header):

```html
<link href="https://fonts.googleapis.com/css?family=Open+Sans:300,300i,400,400i,600,600i,700,700i|Nunito:300,300i,400,400i,600,600i,700,700i|Poppins:300,300i,400,400i,500,500i,600,600i,700,700i" rel="stylesheet">
```

### Typography Classes

```css
/* Header Typography */
h1, h2, h3, h4, h5, h6 {
    font-family: 'Nunito', sans-serif;
    font-weight: 600;
    color: #2c3e50;
}

/* Body Typography */
body {
    font-family: 'Open Sans', sans-serif;
    font-size: 14px;
    color: #333333;
}

/* Navigation Typography */
.navbar_header_title {
    font-family: 'Poppins', sans-serif;
    font-size: 1.2rem;
    font-weight: 600;
}

/* Card Titles */
.card-title {
    font-family: 'Nunito', sans-serif;
    font-size: 1.1rem;
    font-weight: 600;
    color: #2c3e50;
}
```

---

## 🎨 Icon Customization

### Bootstrap Icons

The system uses **Bootstrap Icons** for all interface icons:

```html
<!-- Icon Library -->
<link href="{{asset('template/assets/vendor/bootstrap-icons/bootstrap-icons.css')}}" rel="stylesheet">
```

### Common Icon Classes

| Icon Class | Usage | Example |
|------------|-------|---------|
| `bi-speedometer` | Meters, Dashboard | Meter list icon |
| `bi-cpu` | Gateways | Gateway management |
| `bi-building` | Sites/Buildings | Site navigation |
| `bi-door-closed` | Locations/Rooms | EE room icon |
| `bi-file-earmark-bar-graph` | Reports | Report generation |
| `bi-gear` | Settings | Configuration |
| `bi-person-circle` | Users | User profile |
| `bi-box-arrow-right` | Logout | Sign out |

### Custom Icon Colors

```css
/* Icon Styling */
.navbar_icon {
    color: #3498db;
    font-size: 1.2rem;
}

.form_button_icon {
    font-size: 0.9rem;
    margin-right: 5px;
}

.btn_icon_table {
    font-size: 1rem;
    padding: 0.25rem 0.5rem;
}

.btn_icon_table_edit {
    color: #f39c12;  /* Orange for edit */
}

.btn_icon_table_delete {
    color: #e74c3c;  /* Red for delete */
}
```

---

## 🖼️ Template Structure

### Main Layout

**File**: `resources/views/layouts/header.blade.php`

```php
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>{{ $title }}</title>
    
    <!-- Favicons -->
    <link href="data:image/jpeg;base64,{{$WebPageSettingsdata->image_logo}}" rel="icon">
    
    <!-- Vendor CSS Files -->
    <link href="{{asset('template/assets/vendor/bootstrap/css/bootstrap.min.css')}}" rel="stylesheet">
    <link href="{{asset('template/assets/vendor/bootstrap-icons/bootstrap-icons.css')}}" rel="stylesheet">
    
    <!-- Template Main CSS File -->
    <link href="{{asset('template/assets/css/style.css')}}" rel="stylesheet">
    
    <!-- Custom CSS -->
    <link href="{{asset('style/custom_style_common.css')}}" rel="stylesheet">
    <link href="{{asset('style/custom_style_robinsons.css')}}" rel="stylesheet">
</head>
```

### Navigation Structure

**File**: `resources/views/layouts/navigation.blade.php`

```php
<!-- Header -->
<header id="header" class="header fixed-top d-flex align-items-center navbar_header_bg">
    <div class="d-flex align-items-center justify-content-between">
        <i class="bi bi-list toggle-sidebar-btn toggle_sidebar"></i>
        <div class="logo d-flex align-items-center">
            <img src="data:image/jpeg;base64,{{$WebPageSettingsdata->image_logo}}" 
                 class="rounded" 
                 style="width:{{$WebPageSettingsdata->header_navigation_width}}px;">
            <span class="d-lg-block navbar_header_title">
                {{$WebPageSettingsdata->navigation_header_title}}
            </span>
        </div>
    </div>
    
    <nav class="header-nav ms-auto">
        <ul class="d-flex align-items-center">
            <li class="nav-item dropdown pe-3">
                <a class="nav-link nav-profile d-flex align-items-center pe-0" 
                   href="#" data-bs-toggle="dropdown">
                    <span class="bi bi-person-circle rounded-circle nav_user_logo"></span>
                    <span class="d-none d-md-block dropdown-toggle ps-2 top_navbar_text">
                        {{$data->user_real_name}}
                    </span>
                </a>
            </li>
        </ul>
    </nav>
</header>

<!-- Sidebar -->
<aside id="sidebar" class="sidebar sidebar_bg">
    <ul class="sidebar-nav" id="sidebar-nav">
        <li class="nav-item">
            <a class="nav-link collapsed navbar_bg" href="{{ route('site') }}">
                <i class="bi bi-building navbar_icon"></i>
                <span>Building</span>
            </a>
        </li>
        <!-- More menu items -->
    </ul>
</aside>
```

---

## 🎨 Responsive Design

### Bootstrap Breakpoints

```css
/* Extra small devices (phones, less than 576px) */
@media (max-width: 575.98px) {
    .navbar_header_title {
        display: none;
    }
}

/* Small devices (tablets, 576px and up) */
@media (min-width: 576px) and (max-width: 767.98px) {
    .sidebar {
        width: 250px;
    }
}

/* Medium devices (desktops, 768px and up) */
@media (min-width: 768px) {
    .sidebar {
        width: 280px;
    }
}

/* Large devices (large desktops, 1200px and up) */
@media (min-width: 1200px) {
    .main {
        margin-left: 300px;
    }
}
```

---

## 🔧 Customization Workflow

### Step-by-Step Branding Update

```mermaid
flowchart TB
    A[Branding Requirements] --> B{Component Type}
    B -->|Logo| C[Upload via Web Settings]
    B -->|Colors| D[Edit CSS Files]
    B -->|Typography| E[Update Font References]
    B -->|Layout| F[Modify Blade Templates]
    
    C --> G[Test in Browser]
    D --> G
    E --> G
    F --> G
    
    G --> H{Approved?}
    H -->|No| I[Adjust Styling]
    H -->|Yes| J[Deploy to Production]
    
    I --> G
```

### CSS Modification Process

1. **Edit CSS file**
   ```bash
   nano public/style/custom_style_robinsons.css
   ```

2. **Clear browser cache**
   ```
   Ctrl+Shift+R (Windows/Linux)
   Cmd+Shift+R (Mac)
   ```

3. **Test across browsers**
   - Chrome
   - Firefox
   - Safari
   - Edge

4. **Verify responsive design**
   - Mobile (< 576px)
   - Tablet (576px - 991px)
   - Desktop (>= 992px)

---

## 📚 Related Documentation

- [Web Page Settings](web-settings.md) - Logo and header customization
- [Configuration Overview](configuration.md) - System configuration
- [Installation Guide](installation.md) - Asset compilation

---

**Property:** PJC  
**Framework:** Laravel 8  
**Frontend:** Bootstrap 5 + Custom CSS  
**Icons:** Bootstrap Icons
