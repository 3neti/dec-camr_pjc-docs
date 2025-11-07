# Site Access Control

## 📋 Overview

**Site Access Control** manages which sites Regular Users can access. Admin users with `user_access='ALL'` bypass this and access all sites automatically.

**Controller:** `app/Http/Controllers/UserSiteAccessController.php`  
**Model:** `UserSiteAccessModel` (table: `user_access_group`)  
**Relationship:** Many-to-Many (Users ↔ Sites)

---

## 🔑 Key Concepts

### Access Levels

**ALL Access (Admin):**
- No site assignments needed
- Sees all sites automatically via `leftjoin` in queries
- Site Access Control interface hidden

**Selected Access (Regular User):**
- Must be explicitly assigned sites
- Only sees assigned sites via `join` with `user_access_group`
- Managed through checkbox interface

---

## 🗄️ Database Structure

### user_access_group Table

| Field | Type | Description |
|-------|------|-------------|
| user_access_id | INT | Primary key |
| user_idx | INT | Foreign key to user_tb |
| site_idx | INT | Foreign key to meter_site |
| access_list_src | VARCHAR | Source system ('CAMR') |
| created_by_user_idx | INT | Admin who assigned |

**Composite Key:** (user_idx, site_idx)

---

## 🔧 Site Assignment Flow

### 1. Open Site Access Interface

**Triggered By:**
- Clicking building icon on Regular User row
- Only visible if `user_access='Selected'`

**Query:**
```php
// Left join to show ALL sites with checkmark if assigned
$data = SiteModel::leftJoin('user_access_group', function($q) use ($userID) {
    $q->on('meter_site.site_id', '=', 'user_access_group.site_idx')
      ->where('user_idx', '=', $userID);
})
->leftjoin('meter_building_table', ...)
->get();
```

**Result:** DataTable with all sites, checkboxes checked if user has access

### 2. Modify Assignments

**Checkbox Logic:**
```javascript
// Checked = User has access
<input type='checkbox' 
       value='site_id' 
       checked='checked'  // If site_idx NOT NULL
       onclick='enableUpdateUserAccess()' />
```

**Enable Save Button:**
- JavaScript tracks changes
- Save button enabled when checkbox state changes

### 3. Save Changes

**Process:**
```php
// 1. DELETE all existing assignments
UserSiteAccessModel::where('user_idx', $userID)->delete();

// 2. INSERT new assignments
foreach ($checked_site_ids as $site_id) {
    $access = new UserSiteAccessModel();
    $access->user_idx = $userID;
    $access->site_idx = $site_id;
    $access->created_by_user_idx = Session::get('loginID');
    $access->access_list_src = 'CAMR';
    $access->save();
}
```

**Approach:** Delete-and-Reinsert (not Update)
- Simple logic
- Avoids orphaned records
- No need to track diffs

---

## 🎯 How Access Control Works

### Query Pattern for Regular Users

**Site List:**
```php
if($user->user_access == 'ALL'){
    // Admin: leftjoin (no filter)
    $sites = SiteModel::leftjoin(...)->get();
}else{
    // Regular: join with user_access_group (filtered)
    $sites = SiteModel::join('user_access_group', ...)
        ->where('user_access_group.user_idx', $user_id)
        ->get();
}
```

**Reports:**
```php
// SAP Report, RAW Report, etc.
if($user->user_access == 'ALL'){
    $site_data = SiteModel::leftjoin(...)->get();
}else{
    $site_data = SiteModel::join('user_access_group', ...)
        ->where('user_idx', $user_id)
        ->get();
}
```

**Result:** Regular users only see dropdown options for assigned sites

---

## 💡 Common Scenarios

### 1. Assign User to Multiple Sites
```
1. Click building icon for user
2. Check multiple site checkboxes:
   ☑ Site A (Main Mall)
   ☑ Site B (Tower 1)
   ☑ Site C (Tower 2)
3. Click Save
4. User now sees 3 sites in all dropdowns
```

### 2. Remove All Site Access
```
1. Click building icon for user
2. Uncheck all checkboxes
3. Click Save
4. User sees NO sites → Cannot access system effectively
```

### 3. Transfer Site Access
```
1. User A is leaving, User B is replacing
2. Open User A's site access → Note assigned sites
3. Open User B's site access
4. Check same sites for User B
5. Remove User A or set to inactive
```

---

## 🔐 Security Implications

### Access Control Enforcement

**Database Level:**
- All queries filter by `user_access_group`
- No way for Regular User to see unassigned sites

**Session-Based:**
- User ID stored in session: `Session::get('loginID')`
- Every query checks current user's assignments

### Preventing Privilege Escalation

**Cannot Bypass:**
- Regular user cannot change `user_access` to 'ALL'
- Only Admins can modify user accounts
- Site assignments checked on every page load

**Audit Trail:**
```php
$access->created_by_user_idx = Session::get('loginID');
```
- Tracks which admin made assignment
- Can review who granted access

---

## 🐛 Troubleshooting

### User Cannot See Any Sites
**Causes:**
1. No sites assigned (`user_access_group` empty)
2. User has `user_access='Selected'` but no assignments
3. Sites were deleted from database

**Solution:**
1. Admin opens Site Access Control
2. Assign at least one site
3. User logs out and back in

### User Sees Wrong Sites
**Causes:**
1. Incorrect assignments in `user_access_group`
2. User promoted to Admin but still has old assignments
3. Session cached old data

**Solution:**
1. Verify assignments in Site Access Control
2. If Admin: Change `user_access` to 'ALL'
3. Have user clear browser cache and re-login

### Cannot Remove Site Assignment
**Symptom:** Checkbox won't uncheck or save fails

**Checks:**
1. JavaScript enabled in browser
2. Network tab shows POST request
3. Check server error logs
4. Verify user has `user_access='Selected'`

---

## 📚 Related Documentation

- [User Accounts](user-management.md) - Create/edit users
- [Authentication](authentication.md) - Session management
- [Site Management](modules/site-management.md) - Site CRUD operations
- [Database Schema](database-schema.md) - user_access_group table

---

**Controller:** UserSiteAccessController  
**Model:** UserSiteAccessModel  
**Table:** user_access_group  
**Pattern:** Many-to-Many (Users ↔ Sites)  
**Update Strategy:** Delete-and-Reinsert
