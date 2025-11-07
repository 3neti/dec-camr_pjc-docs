# 📧 Email Configuration

The CAMR PJC system uses Laravel's mail services to send email notifications for user account creation, password resets, and system alerts. The email configuration is centralized in the `.env` file and `config/mail.php`, with support for multiple mail drivers including SMTP, Sendmail, and Mailgun.

---

## 📋 Overview

### Email Use Cases

The CAMR system sends emails for:

- **User account creation** - Welcome email with login credentials
- **Password resets** - Secure password reset links
- **System notifications** - Admin alerts for critical issues (optional)
- **Report delivery** - Scheduled report emails (future enhancement)

### Supported Mail Drivers

| Driver | Use Case | Configuration Complexity |
|--------|----------|-------------------------|
| **SMTP** | Production (Gmail, Outlook, dedicated SMTP) | Medium |
| **Sendmail** | Linux servers with sendmail installed | Low |
| **Mailgun** | High-volume transactional emails | Medium |
| **SES** | AWS Simple Email Service | High |
| **Log** | Development/testing (writes to logs) | None |

The CAMR system is configured for **SMTP** by default, optimized for Gmail.

---

## 🔧 SMTP Configuration

### Environment Variables (.env)

```bash
# Mail driver type
MAIL_MAILER=smtp

# SMTP server hostname
MAIL_HOST=smtp.gmail.com

# SMTP port (587 for TLS, 465 for SSL)
MAIL_PORT=587

# SMTP authentication credentials
MAIL_USERNAME=your_email@example.com
MAIL_PASSWORD=your_app_specific_password

# Encryption method (tls recommended)
MAIL_ENCRYPTION=tls

# From address for all outgoing emails
MAIL_FROM_ADDRESS=your_email@example.com
MAIL_FROM_NAME="Centralized Automated Meter Reading"
```

### Gmail SMTP Setup

**Step 1: Enable 2-Factor Authentication**

1. Go to [Google Account Security](https://myaccount.google.com/security)
2. Enable **2-Step Verification** if not already enabled

**Step 2: Generate App-Specific Password**

1. Visit [App Passwords](https://myaccount.google.com/apppasswords)
2. Select **Mail** and **Other (Custom name)**
3. Enter "CAMR PJC System"
4. Click **Generate**
5. Copy the 16-character password

**Step 3: Configure .env**

```bash
MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your.email@gmail.com
MAIL_PASSWORD=abcd efgh ijkl mnop  # 16-char app password (remove spaces)
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=your.email@gmail.com
MAIL_FROM_NAME="CAMR PJC System"
```

**Step 4: Clear Configuration Cache**

```bash
php artisan config:clear
```

### Other SMTP Providers

#### Microsoft Outlook / Office 365

```bash
MAIL_HOST=smtp.office365.com
MAIL_PORT=587
MAIL_USERNAME=your.email@outlook.com
MAIL_PASSWORD=your_password
MAIL_ENCRYPTION=tls
```

#### Generic SMTP Server

```bash
MAIL_HOST=mail.yourcompany.com
MAIL_PORT=587  # or 465 for SSL
MAIL_USERNAME=smtp_user
MAIL_PASSWORD=smtp_password
MAIL_ENCRYPTION=tls  # or ssl
```

---

## 📝 Mail Configuration File

### config/mail.php Structure

```php
<?php

return [
    // Default mailer
    'default' => env('MAIL_MAILER', 'smtp'),

    // Mailer configurations
    'mailers' => [
        'smtp' => [
            'transport' => 'smtp',
            'host' => env('MAIL_HOST', 'smtp.mailgun.org'),
            'port' => env('MAIL_PORT', 587),
            'encryption' => env('MAIL_ENCRYPTION', 'tls'),
            'username' => env('MAIL_USERNAME'),
            'password' => env('MAIL_PASSWORD'),
            'timeout' => null,
            'auth_mode' => null,
        ],
        
        'sendmail' => [
            'transport' => 'sendmail',
            'path' => '/usr/sbin/sendmail -bs',
        ],
        
        'log' => [
            'transport' => 'log',
            'channel' => env('MAIL_LOG_CHANNEL'),
        ],
    ],

    // Global "From" address
    'from' => [
        'address' => env('MAIL_FROM_ADDRESS', 'hello@example.com'),
        'name' => env('MAIL_FROM_NAME', 'Example'),
    ],

    // Markdown mail settings
    'markdown' => [
        'theme' => 'default',
        'paths' => [
            resource_path('views/vendor/mail'),
        ],
    ],
];
```

!!! tip "Configuration Precedence"
    The `env()` function reads from `.env` file. If `.env` value is missing, the second parameter provides a default fallback.

---

## ✉️ Email Templates

### Password Reset Email

The CAMR system uses Laravel's built-in `ResetPassword` notification for password resets.

**File**: `app/Notifications/ResetPassword.php` (if customized)

```php
<?php

namespace App\\Notifications;

use Illuminate\\Notifications\\Notification;
use Illuminate\\Notifications\\Messages\\MailMessage;

class ResetPassword extends Notification
{
    public $token;

    public function __construct($token)
    {
        $this->token = $token;
    }

    public function via($notifiable)
    {
        return ['mail'];
    }

    public function toMail($notifiable)
    {
        return (new MailMessage)
            ->subject('CAMR Password Reset Request')
            ->line('You are receiving this email because we received a password reset request for your account.')
            ->action('Reset Password', url(config('app.url').route('password.reset', $this->token, false)))
            ->line('If you did not request a password reset, no further action is required.');
    }
}
```

### User Creation Email

**Email Trigger**: When admin creates a new user account

```php
// File: app/Http/Controllers/UserController.php (simplified)
use Illuminate\\Support\\Facades\\Mail;

// After user creation
Mail::raw("Your CAMR account has been created.\\nUsername: {$user->username}\\nPassword: {$temporary_password}", function($message) use ($user) {
    $message->to($user->email)
            ->subject('CAMR Account Created');
});
```

!!! note "Email Template Customization"
    Laravel uses Blade templates for email views. To customize, publish the mail views:
    ```bash
    php artisan vendor:publish --tag=laravel-mail
    ```

---

## 🧪 Testing Email Configuration

### Method 1: Laravel Tinker

```bash
php artisan tinker

# Test basic email
>>> use Illuminate\\Support\\Facades\\Mail;
>>> Mail::raw('Test email from CAMR PJC', function($message) {
...     $message->to('recipient@example.com')
...             ->subject('CAMR Test Email');
... });

# Check for errors
>>> Mail::failures();  // Should return empty array
```

### Method 2: Artisan Command (Custom)

Create a test command for convenience:

```php
// File: app/Console/Commands/TestEmail.php
<?php

namespace App\\Console\\Commands;

use Illuminate\\Console\\Command;
use Illuminate\\Support\\Facades\\Mail;

class TestEmail extends Command
{
    protected $signature = 'email:test {recipient}';
    protected $description = 'Send a test email';

    public function handle()
    {
        $recipient = $this->argument('recipient');
        
        try {
            Mail::raw('This is a test email from CAMR PJC system.', function($message) use ($recipient) {
                $message->to($recipient)
                        ->subject('CAMR Test Email');
            });
            
            $this->info("Test email sent to {$recipient}");
        } catch (\\Exception $e) {
            $this->error("Failed to send email: " . $e->getMessage());
        }
    }
}
```

**Usage:**

```bash
php artisan email:test recipient@example.com
```

### Method 3: SMTP Connection Test

```bash
# Test SMTP connectivity
telnet smtp.gmail.com 587

# If successful, you'll see:
# Trying 142.250.xxx.xxx...
# Connected to smtp.gmail.com.
# Escape character is '^]'.
# 220 smtp.gmail.com ESMTP ...

# Press Ctrl+] then type 'quit' to exit
```

---

## 🔐 Security Best Practices

### Protecting SMTP Credentials

1. **Never commit .env to version control**
   ```bash
   # Verify .env is in .gitignore
   grep ".env" .gitignore
   ```

2. **Use app-specific passwords (Gmail)**
   - Never use your main account password
   - Use 16-character app-specific password
   - Rotate passwords every 90 days

3. **Restrict .env file permissions**
   ```bash
   chmod 600 .env
   chown www-data:www-data .env  # Adjust user/group as needed
   ```

4. **Enable TLS encryption**
   ```bash
   MAIL_ENCRYPTION=tls  # Not 'ssl' or 'null'
   ```

### Email Validation

Always validate email addresses before sending:

```php
// In controller or validation rules
$request->validate([
    'email' => 'required|email:rfc,dns'
]);
```

---

## 🚨 Troubleshooting

### Problem: "Connection could not be established with host smtp.gmail.com"

**Cause**: Firewall blocking port 587 or invalid credentials

**Solution**:
```bash
# 1. Test SMTP port connectivity
telnet smtp.gmail.com 587

# 2. Verify credentials in .env
grep MAIL_ .env

# 3. Regenerate Gmail app password
# Visit: https://myaccount.google.com/apppasswords

# 4. Clear Laravel config cache
php artisan config:clear
```

### Problem: "Expected response code 250 but got code '530'"

**Cause**: Authentication failure (invalid username/password)

**Solution**:
```bash
# Verify MAIL_USERNAME matches MAIL_FROM_ADDRESS
grep MAIL_USERNAME .env
grep MAIL_FROM_ADDRESS .env

# Ensure app password has no spaces
MAIL_PASSWORD=abcdefghijklmnop  # Correct
MAIL_PASSWORD="abcd efgh ijkl mnop"  # Wrong
```

### Problem: Emails going to spam folder

**Cause**: Missing SPF/DKIM records or untrusted sender

**Solution**:
1. **Use verified email domain** - Gmail/Outlook are trusted
2. **Add SPF record** (if using custom domain)
   ```
   TXT @ v=spf1 include:_spf.google.com ~all
   ```
3. **Configure DKIM** (requires mail provider setup)
4. **Avoid spam trigger words** in subject/body

### Problem: "Too many login attempts" (Gmail)

**Cause**: Gmail rate limiting

**Solution**:
```bash
# Wait 15-30 minutes
# Or use a different Gmail account
# Or switch to a dedicated SMTP service (Mailgun, SendGrid)
```

### Problem: Emails not sending (no error)

**Cause**: Using `MAIL_MAILER=log` driver

**Solution**:
```bash
# Check .env
grep MAIL_MAILER .env

# Should be:
MAIL_MAILER=smtp  # Not 'log'

# Clear config
php artisan config:clear
```

---

## 📊 Email Configuration Checklist

### Pre-Production

- [ ] SMTP credentials configured in .env
- [ ] APP_URL set to production domain
- [ ] MAIL_FROM_ADDRESS matches SMTP username
- [ ] TLS encryption enabled (MAIL_ENCRYPTION=tls)
- [ ] Test email sent successfully
- [ ] Password reset flow tested
- [ ] .env file permissions set to 600

### Production Monitoring

- [ ] Monitor `storage/logs/laravel.log` for mail errors
- [ ] Set up email delivery notifications (optional)
- [ ] Configure mail rate limiting if needed
- [ ] Document SMTP credentials in secure location

---

## 🌐 Alternative Mail Drivers

### Mailgun (High Volume)

```bash
# .env configuration
MAIL_MAILER=mailgun
MAILGUN_DOMAIN=mg.yourcompany.com
MAILGUN_SECRET=key-xxxxxxxxxx
MAILGUN_ENDPOINT=api.mailgun.net

# Install Mailgun package
composer require symfony/mailgun-mailer symfony/http-client
```

### Amazon SES

```bash
# .env configuration
MAIL_MAILER=ses
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_DEFAULT_REGION=us-east-1

# Install AWS SDK
composer require aws/aws-sdk-php
```

### Log Driver (Development Only)

```bash
# .env configuration
MAIL_MAILER=log
MAIL_LOG_CHANNEL=stack

# Emails written to storage/logs/laravel.log
# Useful for local development
```

---

## 📚 Related Documentation

- [Configuration Overview](../configuration.md) - Complete configuration guide
- [Environment Setup](environment.md) - .env file reference
- [User Management](../user-accounts.md) - User creation workflow
- [Authentication](../authentication.md) - Password reset flow
- [Installation Guide](../installation.md) - Initial system setup

---

**Property:** PJC  
**Framework:** Laravel 8  
**Mail Config File:** config/mail.php
