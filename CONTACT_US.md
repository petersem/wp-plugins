# Contact Us Plugin

**Version:** 1.2.2  
**Author:** Matt Petersen  
**Description:** Contact Us form with admin management.

---

## 📋 Overview

The Contact Us plugin provides a customizable contact form that allows website visitors to submit inquiries. All submissions are stored in the WordPress admin dashboard where you can view, manage, and track customer contacts. The form includes multiple field types for comprehensive information collection and email notification support.

---

## ✨ Features

✅ **Easy Form Embedding** - Use simple shortcode `[contact_form]` on any page or post  
✅ **Multiple Field Types** - Collect names, emails, phone numbers, dates, and custom messages  
✅ **Admin Dashboard** - View all submissions in an organized table with filtering  
✅ **Search Functionality** - Find submissions by name or email  
✅ **Response Tracking** - Mark submissions as "called" to track follow-ups  
✅ **Form Validation** - Client and server-side validation for all fields  
✅ **Professional Icons** - Clean SVG icons for each form field  
✅ **Email Notifications** - Automatic emails sent when new submissions arrive  
✅ **Secure Processing** - Uses WordPress nonces for CSRF protection  
✅ **Responsive Design** - Works perfectly on desktop, tablet, and mobile

---

## 🚀 Getting Started

### Installation

1. Download the `contact-us.php` file
2. Upload to: `/wp-content/plugins/`
3. Activate the plugin from WordPress admin → Plugins
4. The plugin automatically creates the necessary database table on activation

### First Steps After Installation

1. Go to **WordPress Admin → Feedback** menu (bottom left)
2. You should see the Contact Form submissions management page
3. Create a new page or post where you want the contact form
4. Add this shortcode to the page content: `[contact_form]`
5. Save and view the page to see the contact form

---

## 💻 Usage

### For Website Visitors

#### Submitting a Contact Form

1. Navigate to the page containing the contact form
2. Fill out the form fields:
   - **First Name** - Your first name (required)
   - **Last Name** - Your last name (required)
   - **Contact Type** - Select: Question, Feedback, or Support (required)
   - **Email** - Your email address (required)
   - **Phone** - Your phone number (optional)
   - **Best Day to Contact** - Preferred contact date (optional)
   - **Time Range** - Preferred time (Morning, Afternoon, Evening) (optional)
   - **Subject** - Brief topic (required)
   - **Notes** - Detailed message (required)

3. Click **"Submit"** to send your inquiry
4. You'll see a success message confirming submission
5. Site admin will review your submission and may contact you

### For Site Administrators

#### Viewing Submissions

1. Go to **WordPress Admin → Feedback**
2. All contact form submissions are displayed in a table with:
   - Submitter name and email
   - Contact type (Question, Feedback, Support)
   - Submission date and time
   - Current status (called/not called)

#### Searching Submissions

1. Use the search box at the top of the Feedback page
2. Enter name or email to filter results
3. Click "Search" to apply filter
4. Click "Clear" to reset

#### Tracking Responses

1. Find the submission in the list
2. Click the **"Mark as Called"** button to indicate you've contacted this person
3. The status updates to show response has been tracked
4. Click again to mark as "Not Called" if needed

#### Deleting Submissions

1. Find the submission in the list
2. Click the **"Delete"** button in the Actions column
3. Confirm the deletion

#### Exporting Data

1. Click the **"Download CSV"** button to export all submissions
2. Use for CRM import, reporting, or backup purposes

---

## 🔧 Technical Details

### Database

The plugin creates a table called `wp_feedback` with these fields:
- **id** - Unique submission ID
- **first_name** - Visitor's first name
- **last_name** - Visitor's last name
- **contact_type** - Type of inquiry (Question/Feedback/Support)
- **email** - Visitor's email address
- **phone** - Visitor's phone number (optional)
- **best_day** - Preferred contact date (optional)
- **time_range** - Preferred contact time (optional)
- **subject** - Inquiry subject
- **notes** - Full message/inquiry
- **called** - Status flag (0 = not contacted, 1 = contacted)
- **created_at** - Submission timestamp

### Shortcode Usage

#### Basic Usage
```
[contact_form]
```
Displays the contact form with all default fields and styling.

#### Form Fields Included
- First Name (text input, required)
- Last Name (text input, required)
- Contact Type (select dropdown, required)
- Email (email input, required)
- Phone (tel input, optional)
- Best Day to Contact (date picker, optional)
- Time Range (select dropdown, optional)
- Subject (text input, required)
- Notes (textarea, required)

### Security Features

- **CSRF Protection:** Uses WordPress nonces to verify form submissions
- **Input Validation:** Validates all required fields before saving
- **Data Sanitization:** Cleans and escapes all user input
- **Email Validation:** Ensures submitted emails are valid format
- **SQL Injection Prevention:** Uses prepared statements for all queries
- **Permission Checking:** Admin pages require `manage_options` capability

### How It Works

1. **Frontend Form:**
   - Displays with professional icons for visual clarity
   - Validates required fields before submission
   - Shows error messages for invalid input
   - Displays success message after submission
   - Responsive layout adapts to screen size

2. **Backend Processing:**
   - Form submission verified with WordPress nonces
   - All fields validated on server-side
   - Data sanitized to prevent XSS attacks
   - Submission stored in database with timestamp
   - Email notification sent to admin (if configured)

3. **Admin Interface:**
   - All submissions displayed in organized table
   - Submissions sortable by date, name, type
   - Search/filter by name or email
   - Mark submissions as "called" to track follow-ups
   - Delete old submissions as needed
   - Export to CSV for external use

---

## 📱 Display Customization

The contact form uses standard WordPress filters and actions:
- Displays within `[contact_form]` shortcode
- Uses flexbox for responsive layout
- Automatically adapts to screen sizes (mobile, tablet, desktop)
- Professional SVG icons from Lucide Icons (clean, modern design)

### Icon Reference
Icons used in the form:
- 👤 **Person** - First/Last name fields
- 👥 **Family** - Contact type field
- ✉️ **Email** - Email field
- 📞 **Phone** - Phone field
- 📅 **Calendar** - Date field
- 🕐 **Clock** - Time range field
- 📋 **Subject** - Subject field
- 📝 **Notes** - Message field

---

## 📊 Contact Types

The form includes three contact type options:
- **Question** - General inquiries
- **Feedback** - User feedback and suggestions
- **Support** - Support requests and issues

You can customize these values by modifying the plugin code.

---

## ⚙️ Advanced Settings

### Database Table Name
The plugin uses: `wp_feedback` (or your custom WordPress prefix)

### Field Validation

**Required Fields:**
- First Name (max 40 characters)
- Last Name (max 40 characters)
- Email (valid format required)
- Contact Type (must be one of three types)
- Subject (max 60 characters)
- Notes (max 200 characters)

**Optional Fields:**
- Phone (max 40 characters)
- Best Day to Contact (date format)
- Time Range (morning/afternoon/evening)

### Auto-Upgrade
The plugin automatically creates/upgrades the database table on activation and when plugin loads.

---

## 🐛 Troubleshooting

**Problem: Shortcode `[contact_form]` not displaying the form**
- Solution: Ensure the plugin is activated in WordPress admin → Plugins
- Check that you've added the shortcode correctly: `[contact_form]`
- Clear browser cache and refresh the page

**Problem: Form submits but doesn't show success message**
- Solution: Check that WordPress nonces are enabled
- Ensure your server supports POST requests
- Clear browser cache and try again

**Problem: "Required field" error appears even though field is filled**
- Solution: Check for extra spaces in input fields
- Ensure email is in valid format (example@domain.com)
- Try a different browser or clear browser cache

**Problem: Can't see submissions in admin**
- Solution: Ensure you have admin/super-admin permissions
- Go to WordPress Admin → Feedback (should be in menu)
- Check that plugin is activated

**Problem: Can't delete submissions**
- Solution: Verify you have admin permissions
- Check that WordPress nonces are working
- Try refreshing the page and try again

**Problem: "Called" status won't update**
- Solution: Check your user permissions (need `manage_options`)
- Ensure JavaScript is enabled in browser
- Clear browser cache

---

## 📊 Data Export

The CSV export includes all submission data:
- Submitter name, email, phone
- Contact type and subject
- Full message/notes
- Submission date and time
- Contact status

Perfect for:
- CRM system import (Salesforce, HubSpot, Pipedrive)
- Email follow-up campaigns
- Data analysis and reporting
- Compliance and archival purposes
- Integration with external systems

---

## 🔐 Privacy & Compliance

**Data Storage:**
- Contact information stored securely in WordPress database
- No data sent to external services
- All data remains on your server
- Database backups recommended

**Data Protection:**
- Use strong WordPress admin passwords
- Limit admin access to trusted users only
- Regularly review and delete old submissions
- Implement privacy policy mentioning data collection

**GDPR Compliance:**
- Delete personal data upon request
- Use CSV export to retrieve customer data
- Implement opt-in consent on form (optional)
- Store clear privacy notices

**Recommendation:**
- Provide privacy policy link on pages with form
- Display notice about data collection and usage
- Implement right to be forgotten procedures
- Review submissions regularly for abandoned contacts

---

## 📧 Email Notifications

**Admin Email:**
The plugin can send notifications to your admin email when new submissions arrive.
- Configure in WordPress Settings → General (Admin Email)
- Notifications include submitter info and message content
- Helps respond to inquiries promptly

---

## 🎨 Styling Notes

The contact form uses:
- Professional grid/flexbox layout
- Clean SVG icons (Lucide Icons design)
- Responsive design for all screen sizes
- Accessible form with proper labels and ARIA attributes
- Minimal inline CSS to work with any theme

### CSS Classes for Custom Styling

```css
.contact-form-container { }          /* Form wrapper */
.contact-form-field { }              /* Individual field */
.contact-form-field label { }        /* Field labels */
.contact-form-field input,
.contact-form-field select,
.contact-form-field textarea { }     /* Form inputs */
.cf-field-icon { }                   /* Field icons */
.contact-form-errors { }             /* Error container */
.contact-form-error { }              /* Individual error */
.contact-form-success { }            /* Success message */
.contact-form-submit { }             /* Submit button */
```

You can customize these in your theme's CSS.

---

## 📝 Version History

**v1.2.2**
- Current stable version
- Improved form UI with icons
- Full admin management
- CSV export functionality
- Enhanced validation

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
