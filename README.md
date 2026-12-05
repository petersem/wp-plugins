# Wordpress Plugins
A collection of WordPress plugins demonstrating best practices and various WordPress features.

## 📦 Plugins Included

### 1. **Subscription** (subscription.php)
Collects email subscriptions for event and product news.

**Features:**
- Email subscription management
- Subscriber list in admin dashboard
- Export subscribers as CSV
- Search/filter subscribers
- Subscribe/Unsubscribe functionality

**Usage:** See [SUBSCRIPTION.md](./SUBSCRIPTION.md) for complete documentation

---

### 2. **Contact Us** (contact-us.php)
Contact form with admin management and email notifications.

**Features:**
- Customizable contact form with multiple field types
- Admin dashboard for managing submissions
- Email notifications for new submissions
- Form validation and error handling
- Response tracking

**Usage:** See [CONTACT_US.md](./CONTACT_US.md) for complete documentation

---

### 3. **Sitemap** (sitemap.php)
Displays an auto-generated sitemap in the footer (uses standard WordPress footer hook outside Astra).

**Features:**
- Auto-generates site structure
- Uses active theme's button styling
- Responsive design

---

### 4. **Weather Ticker** (weather-ticker.php)
Displays weather information with settings page.

**Features:**
- Real-time weather display
- Customizable settings via admin page
- API integration

---

## 📚 Code Examples

The **example.php** file demonstrates:
- Shortcode implementation
- Direct placement on pages
- Settings menu page
- Admin menu page
- API calling
- wp_options table usage
- Custom table operations

---

## 🐳 Docker Dev Container

A Docker dev container is configured with PHP installed for local testing.

**To use:**
```bash
# Via VSCode command palette (Ctrl+Shift+P)
# Type: Dev Container: Reopen in Dev Container
```

**To run without PHP XDebugger:**
```bash
php -d xdebug.mode=off yourfile.php
```

---

## 🔄 GitHub Workflow

The GitHub workflow automatically:
1. Packages changed plugins into ZIP files
2. Uploads packages to the GitHub releases folder

---

## 📋 Styling Notes

- Sitemap and subscription buttons use the active theme's button styling
- Background areas use the page body background color
- Responsive design compatible with all modern themes