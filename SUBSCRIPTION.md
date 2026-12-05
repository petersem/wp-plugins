# Subscription Plugin

**Version:** 1.1.6  
**Author:** Matt Petersen  
**Description:** Collects email subscriptions for event and product news.

---

## 📋 Overview

The Subscription plugin adds an email subscription feature to your WordPress site. It displays a toggle button in the footer that allows visitors to subscribe and unsubscribe from your mailing list. All subscriptions are stored securely in a custom database table and can be managed from the WordPress admin dashboard.

---

## ✨ Features

✅ **Easy Subscription Management** - Visitors can subscribe and unsubscribe directly from the site footer  
✅ **Admin Dashboard** - View all subscribers in an organized table in WordPress admin  
✅ **Search & Filter** - Quickly find subscribers by email address  
✅ **Export Data** - Download subscriber list as CSV for use in email campaigns  
✅ **Email Validation** - Prevents duplicate subscriptions and validates email addresses  
✅ **Secure Processing** - Uses WordPress nonces for CSRF protection  
✅ **Responsive Design** - Works seamlessly on desktop and mobile devices

---

## 🚀 Getting Started

### Installation

1. Download the `subscription.php` file
2. Upload to: `/wp-content/plugins/`
3. Activate the plugin from WordPress admin → Plugins
4. The plugin automatically creates the necessary database table on activation

### First Steps After Installation

1. Go to **WordPress Admin → Subscribers** menu (bottom left)
2. You should see the Subscribers management page
3. Test the subscription form by clicking the "Subscribe" button in your site footer

---

## 💻 Usage

### For Website Visitors

#### Subscribing
1. Click the **"Subscribe"** button in the footer
2. The subscription form will appear
3. Enter your email address
4. Click **"Subscribe"** to confirm
5. You'll see a success message confirming your subscription

#### Unsubscribing
1. Click the **"Subscribe"** button in the footer
2. Enter your email address
3. Click **"Unsubscribe"**
4. You'll see a confirmation message

### For Site Administrators

#### Managing Subscribers

1. **View all subscribers:**
   - Go to **WordPress Admin → Subscribers**
   - All subscribed emails are displayed in a table with subscription date

2. **Search for a subscriber:**
   - Use the search box to find subscribers by email address
   - Click "Search" to filter results
   - Click "Clear" to reset the search

3. **Delete a subscriber:**
   - Find the subscriber in the list
   - Click the "Delete" button in the Actions column
   - Confirm the deletion when prompted

4. **Export subscriber list:**
   - Click the **"Download CSV"** button at the top
   - A CSV file will download with all subscribers
   - Use this for email campaigns, analytics, or backup

---

## 🔧 Technical Details

### Database

The plugin creates a table called `wp_subscription_subscribers` with:
- **id** - Unique subscriber ID
- **email** - Subscriber email address (unique)
- **subscribed_at** - Date and time of subscription

### Security Features

- **CSRF Protection:** Uses WordPress nonces to verify requests
- **Email Validation:** Checks that emails are valid before saving
- **Duplicate Prevention:** Prevents the same email from subscribing twice
- **SQL Injection Prevention:** Uses prepared statements for all database queries
- **Permission Checking:** Admin pages require `manage_options` capability

### How It Works

1. **Frontend Form:**
   - Displays in the footer with a toggle button
   - Form is hidden by default, shown when user clicks "Subscribe"
   - Automatically scrolls to form when shown
   - Displays user-friendly messages for all actions

2. **Backend Processing:**
   - Form submission is validated with WordPress nonces
   - Email is sanitized and validated
   - Duplicate entries are detected
   - Data is stored in custom database table with timestamp

3. **Admin Interface:**
   - Subscribers are listed in reverse chronological order
   - Full CRUD operations (Create, Read, Update via frontend, Delete)
   - CSV export includes all subscriber data

---

## 📱 Display Customization

The subscription form appears in the footer using WordPress action hooks:
- **Primary:** `astra_footer` (for Astra theme compatibility)
- **Fallback:** `wp_footer` (for other themes)

The plugin automatically:
- Detects the page background color
- Applies it to the subscription panel
- Adapts to different theme styles
- Works with responsive layouts

---

## ⚙️ Advanced Settings

### Database Table Name
The plugin uses: `wp_subscription_subscribers` (or your custom WordPress prefix)

### Database Version
Current: `1.0.0`

The plugin automatically upgrades the database schema if needed when plugin is loaded or updated.

---

## 🐛 Troubleshooting

**Problem: Subscribe button doesn't appear in footer**
- Solution: The plugin uses `wp_footer` hook as fallback. Ensure your theme properly calls `wp_footer()`
- For Astra theme, it uses the `astra_footer` hook priority 0

**Problem: Form doesn't submit**
- Solution: Check that WordPress nonces are enabled. Clear browser cache and try again.
- Ensure you have an active internet connection

**Problem: "Email already subscribed" message appears**
- Solution: This is normal - the same email can only be subscribed once
- Use the unsubscribe form to remove the email first, then re-subscribe

**Problem: Can't delete subscribers from admin panel**
- Solution: Ensure you have admin/super-admin permissions
- Check that WordPress nonces are working correctly

---

## 📊 Data Export

The CSV export includes:
- Subscriber ID
- Email address
- Subscription date and time

Perfect for:
- Email marketing campaigns (import into Mailchimp, ConvertKit, etc.)
- Analytics and reporting
- Data backups
- Compliance documentation

---

## 🔐 Privacy & Compliance

**Data Storage:**
- Emails are stored securely in your WordPress database
- No data is sent to external services
- All data remains on your server

**Data Protection:**
- Implement GDPR compliance by honoring unsubscribe requests
- Use the unsubscribe form to remove emails
- Export and delete data as needed for compliance

**Recommendation:**
- Include a link to unsubscribe in email campaigns
- Provide a privacy policy mentioning email collection
- Display opt-in consent text before subscription

---

## 🎨 Styling Notes

The subscription form uses:
- Flexbox for responsive layout
- Adapts to screen size automatically
- Uses theme colors and styling
- Minimal inline CSS to avoid conflicts

### CSS Classes for Custom Styling

```css
#footer-subscription-button-wrapper { }  /* Button container */
#footer-subscription-toggle { }          /* Subscribe button */
#footer-subscription-content { }         /* Form container */
.subscription-form { }                   /* Form element */
.subscription-form input[type="email"]   /* Email input */
.subscription-form button { }            /* Form buttons */
.subscription-success { }                /* Success messages */
.subscription-error { }                  /* Error messages */
.subscription-notice { }                 /* Notice messages */
```

You can customize these in your theme's CSS.

---

## 📝 Version History

**v1.1.6**
- Current stable version
- Full admin management features
- CSV export functionality
- Improved styling and UX

---

## 🆘 Support

For issues or questions:
1. Check the Troubleshooting section above
2. Review the [main README.md](./README.md)
3. Visit the plugin GitHub repository
4. Contact: Matt Petersen (GitHub: @petersem)

---

## 📄 License

GitHub Plugin URI: https://github.com/petersem/wp-plugins  
GitHub Branch: main
