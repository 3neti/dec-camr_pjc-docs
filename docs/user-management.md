# User Accounts

## 📋 Overview

The **User Accounts** module manages user authentication and access control for the CAMR system. It handles user creation, updates, role assignment, and password management with email notifications.

**Controller:** `app/Http/Controllers/UserController.php`  
**Model:** `UserAccountModel` (table: `user_tb`)  
**Authentication:** Session-based with `loginID`

---

## 🔑 Key Features

### 1. User Roles & Access Levels

**User Type:**
- **Admin** - Full system access, can manage all users
- **Regular** - Limited access, assigned to specific sites

**User Access:**
- **ALL** - Access to all sites (Admin users)
- **Selected** - Access only to assigned sites (Regular users)

### 2. User Attributes

| Field | Type | Description |
|-------|------|-------------|
| user_id | INT | Primary key (auto-increment) |
| user_real_name | VARCHAR | Full name (unique) |
| user_name | VARCHAR | Username for login (unique) |
| user_email_address | VARCHAR | Email (unique, optional) |
| user_password | VARCHAR | Hashed password (bcrypt) |
| user_job_title | VARCHAR | Job position |
| user_type | ENUM | Admin/Regular |
| user_access | ENUM | ALL/Selected |
| created_by_user_idx | INT | Creator user ID |
| modified_by_user_idx | INT | Last modifier user ID |

---

## 🔧 User Management Operations

### Create User

**Validation Rules:**
```php
'user_real_name'      => 'required|unique:user_tb',
'user_name'           => 'required|unique:user_tb',
'user_email_address'  => 'required|unique',
'user_password'       => 'required|min:6|max:20',
'user_type'           => 'required',  // Admin or Regular
'user_access'         => 'required'   // ALL or Selected
```

**Password Hashing:**
```php
$UserList->user_password = Hash::make($request->user_password);
```

**Email Notification:**
```php
// Automatically sends welcome email with credentials
Mail::to($email)->send(new ResetPassword(
    'User Account Created',
    'Your credentials below',
    $name, $user_id, $user_name, $password
));
```

### Update User

**Two Scenarios:**

1. **Update WITHOUT password change:**
   - Validates name, username, email
   - Password field empty = no change

2. **Update WITH password change:**
   - All validations + password validation
   - Sends password reset email

**Audit Trail:**
```php
$UserList->modified_by_user_idx = Session::get('loginID');
```

### Delete User

**Simple Deletion:**
```php
UserAccountModel::find($userID)->delete();
```

**Note:** No cascading delete - ensure user has no dependencies before deleting.

---

## 🎭 Admin vs Regular User

### Admin User (user_access = 'ALL')

**DataTable Actions:**
- ✏️ Edit user
- 🗑️ Delete user
- **NO** site access button (has access to all sites)

**Permissions:**
- View all sites
- Generate reports for any site
- Manage all gateways/meters
- Create/edit/delete users

### Regular User (user_access = 'Selected')

**DataTable Actions:**
- 🏢 Assign sites (building icon)
- ✏️ Edit user
- 🗑️ Delete user

**Permissions:**
- View only assigned sites
- Generate reports for assigned sites only
- Manage equipment at assigned sites only
- Cannot manage users

**Site Assignment:**
- Must be explicitly assigned via Site Access Control
- Stored in `user_access_group` table
- Can be assigned to multiple sites

---

## 📧 Email Notifications

### Account Creation
**Subject:** Centralized Automated Meter Reading: User Account Created  
**Body:** 
```
Your User Account for Centralized Automated Meter Reading 
has been created successfully.

Credentials:
Username: john.doe
Password: abc123456
```

### Password Reset
**Subject:** Centralized Automated Meter Reading: Password Reset  
**Body:**
```
Your password has been changed successfully.

New Credentials:
Username: john.doe
Password: newpass123
```

**Triggered When:**
- Admin resets user password
- User updates own password

---

## 🔐 Security Features

### Password Requirements
- **Minimum:** 6 characters
- **Maximum:** 20 characters
- **Hashing:** bcrypt via Laravel Hash facade
- **Storage:** Never store plain text

### Unique Constraints
- **user_real_name** - Prevents duplicate names
- **user_name** - Prevents duplicate usernames
- **user_email_address** - Prevents duplicate emails (if not empty)

### Email Validation
```php
Rule::unique('user_tb')->where(
    fn ($query) => $query
        ->where('user_email_address', $request->email)
        ->where('user_email_address', '!=', '')
        ->where('user_id', '!=', $current_user_id)
)
```
- Allows empty emails (optional field)
- Enforces uniqueness only for non-empty emails

---

## 💡 Common Workflows

### 1. Create New Tenant User
```
1. Admin logs in
2. Navigate to User Management
3. Click "Add User"
4. Fill form:
   - Name: John Doe
   - Username: john.doe
   - Email: john@example.com
   - Password: (auto-generated or manual)
   - Type: Regular
   - Access: Selected
5. Save → Email sent to john@example.com
6. Assign Sites → Opens Site Access Control
7. Check assigned sites
8. Save
```

### 2. Reset Forgotten Password
```
1. Admin receives password reset request
2. Navigate to User Management
3. Find user, click Edit
4. Enter new password
5. Save → Email sent to user
6. User logs in with new password
```

### 3. Promote User to Admin
```
1. Edit user
2. Change:
   - User Type: Admin
   - User Access: ALL
3. Save
4. Remove all site assignments (no longer needed)
```

---

## 🐛 Troubleshooting

### User Cannot Log In
**Checks:**
1. Verify username is correct (case-sensitive)
2. Check if password was recently changed
3. Confirm user account exists in database
4. Check session configuration

### Email Not Received
**Checks:**
1. Verify email configuration (config/mail.php)
2. Check spam folder
3. Verify email address is valid
4. Check server mail logs

### Cannot Create User
**Common Errors:**
- `user_real_name already exists` - Name must be unique
- `user_name already exists` - Username must be unique
- `user_email_address already exists` - Email already used

---

## 📚 Related Documentation

- [Site Access Control](site-access-control.md) - Assign sites to users
- [Authentication](authentication.md) - Login/logout flows
- [Database Schema](database-schema.md) - user_tb table structure

---

**Controller:** UserController  
**Model:** UserAccountModel  
**Table:** user_tb  
**Auth Method:** Session-based (loginID)  
**Password:** bcrypt hashing
