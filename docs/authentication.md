# Authentication

## 📋 Overview

The CAMR system uses **session-based authentication** with Laravel's built-in session management. User credentials are verified against the `user_tb` table, and successful logins store the user ID in the session.

**Controller:** `app/Http/Controllers/CAMRUserAuthController.php`  
**Model:** `User` (table: `user_tb`)  
**Session Key:** `loginID`

---

## 🔑 Authentication Flow

### Login Process

```mermaid
sequenceDiagram
    participant Browser
    participant Controller
    participant Database
    participant Session
    
    Browser->>Controller: POST /loginUser
    Note over Browser: user_name, password
    
    Controller->>Database: SELECT * FROM user_tb<br/>WHERE user_name = ?
    Database-->>Controller: User record or null
    
    alt User Found
        Controller->>Controller: Hash::check(password, user_password)
        alt Password Correct
            Controller->>Session: put('loginID', user_id)
            Controller-->>Browser: Redirect to /site
        else Password Incorrect
            Controller-->>Browser: Error: Incorrect Password
        end
    else User Not Found
        Controller-->>Browser: Error: Username not registered
    end
```

---

## 🔐 Login Implementation

### Validation

```php
$request->validate([
    'user_name'      => 'required|min:1|max:50',
    'InputPassword'  => 'required|min:6|max:50'
]);
```

### Credential Verification

```php
// 1. Find user by username
$user = User::where('user_name', '=', $request->user_name)->first();

if ($user) {
    // 2. Verify password (bcrypt hash)
    if(Hash::check($request->InputPassword, $user->user_password)) {
        // 3. Store user ID in session
        $request->session()->put('loginID', $user->user_id);
        
        // 4. Redirect to dashboard
        return redirect('site');
    } else {
        return back()->with('fail', 'Incorrect Password');
    }
} else {
    return back()->with('fail', 'This Username is not Registered.');
}
```

---

## 🚪 Logout Implementation

```php
public function logout(){
    if(Session::has('loginID')){
        // Remove user ID from session
        Session::pull('loginID');
        
        // Remove any cached data
        Session::pull('site_current_tab');
        
        // Redirect to login page
        return redirect('/');
    }
}
```

---

## 🛡️ Session Management

### Session Storage

**Session Key:** `loginID`  
**Value:** User ID (integer)

**Example:**
```php
// After successful login
Session::get('loginID');  // Returns: 5 (user_id)
```

### Session Checks

**Every Protected Route:**
```php
if(Session::has('loginID')){
    // User is logged in - proceed
    $user = User::where('user_id', '=', Session::get('loginID'))->first();
} else {
    // Redirect to login
    return redirect('/');
}
```

**Pattern Used Throughout:**
- Site Management: `if(Session::has('loginID'))`
- Gateway Management: `if(Session::has('loginID'))`
- Reports: `if(Session::has('loginID'))`
- User Management: `if(Session::has('loginID'))`

---

## 🔒 Security Features

### Password Security

**Hashing:**
- Algorithm: bcrypt (Laravel Hash facade)
- Salt: Automatically generated per password
- Cost: Laravel default (configurable in config/hashing.php)

**Storage:**
```php
// During user creation
$user->user_password = Hash::make($plain_password);

// During verification
Hash::check($plain_password, $user->user_password);  // Returns true/false
```

### Session Security

**PHP Session Configuration:**
- Session lifetime: `config/session.php`
- Session driver: file (default) or database/redis
- HttpOnly: Prevents JavaScript access to session cookie
- Secure: HTTPS-only cookies (production)

**Session Expiration:**
- Default: 120 minutes (2 hours)
- Configurable: `SESSION_LIFETIME` in `.env`
- After expiration: User must log in again

---

## 👤 User Context

### Retrieving Current User

**Throughout Application:**
```php
$data = User::where('user_id', '=', Session::get('loginID'))->first();

// Access user properties
$user_name = $data->user_name;
$user_type = $data->user_type;        // Admin or Regular
$user_access = $data->user_access;    // ALL or Selected
```

### Authorization Checks

**Admin-Only Actions:**
```php
if($data->user_access == 'ALL'){
    // Admin user - full access
    $sites = SiteModel::leftjoin(...)->get();
} else {
    // Regular user - filtered access
    $sites = SiteModel::join('user_access_group', ...)
        ->where('user_idx', $data->user_id)
        ->get();
}
```

---

## 🔄 Password Reset Flow

### Admin-Initiated Reset

```
1. Admin edits user account
2. Admin enters new password
3. System:
   - Hashes new password with bcrypt
   - Updates user_tb.user_password
   - Sends email notification to user
4. User receives email with new plain-text password
5. User logs in with new password
```

**Security Note:** Plain-text password only sent via email, never stored.

### Self-Service Password Reset

**Current Implementation:** Not available  
**Workaround:** User contacts admin for password reset

**Future Enhancement:**
```
1. User clicks "Forgot Password"
2. Enters email address
3. Receives password reset link
4. Clicks link, enters new password
5. Password updated
```

---

## 🚨 Error Handling

### Login Errors

**Username Not Found:**
```
Error: "This Username is not Registered."
Action: Check spelling, contact admin
```

**Incorrect Password:**
```
Error: "Incorrect Password"
Action: Try again, use password reset
```

**Session Expired:**
```
Effect: Redirect to login page
Action: Log in again
```

---

## 💡 Best Practices

### For Administrators

1. **Password Policies:**
   - Require minimum 6 characters
   - Include mix of letters and numbers
   - Change default passwords immediately

2. **User Management:**
   - Remove inactive users promptly
   - Review user access quarterly
   - Use unique usernames

3. **Session Management:**
   - Set appropriate session timeout
   - Monitor concurrent sessions
   - Force logout on password change

### For Users

1. **Password Security:**
   - Don't share passwords
   - Use unique password for CAMR
   - Change password if compromised

2. **Session Security:**
   - Log out when done
   - Don't save password in browser on shared computers
   - Close browser after logout on public computers

---

## 🐛 Troubleshooting

### Cannot Log In
**Checks:**
1. Verify username (case-sensitive)
2. Check password (6-20 characters)
3. Ensure cookies enabled
4. Clear browser cache
5. Try different browser

### Session Lost Unexpectedly
**Causes:**
1. Session timeout (default 2 hours)
2. Server restart
3. Browser closed session cookies
4. Session driver misconfiguration

**Solutions:**
1. Increase `SESSION_LIFETIME` in .env
2. Use database session driver (persistent)
3. Configure session properly for load balancers

### Logged Out on Every Page
**Cause:** Session not persisting

**Checks:**
1. `APP_KEY` set in .env
2. Session directory writable: `storage/framework/sessions`
3. Session driver configured: `config/session.php`
4. Domain matches session cookie domain

---

## 📚 Related Documentation

- [User Accounts](user-management.md) - User CRUD operations
- [Site Access Control](site-access-control.md) - Permission management
- [Configuration](configuration.md) - Session configuration

---

**Controller:** CAMRUserAuthController  
**Session Key:** loginID  
**Password Hashing:** bcrypt  
**Session Timeout:** 120 minutes (default)  
**Auth Method:** Session-based (not token-based)
