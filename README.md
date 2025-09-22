# Kibbler

![Demo](./kibbler.gif)

Kibbler is a modular PHP web application for pet device management, analytics, and monitoring. It features a clean separation of UI, business logic, and shared components, and integrates with Firebase and email services.

## Features
- Device dashboard with real-time status and battery monitoring
- Pet management (add/delete pet names)
- Analytics and solar panel data pages
- Modular structure for easy maintenance
- Email notifications (via PHPMailer)
- Firebase integration for device data

## Project Structure
```
Assets/         # Images, SVGs, and documentation
Controls/       # Server-side business logic (actions, email, etc.)
Includes/       # Shared PHP UI components (sidebars, etc.)
Pages/          # Main user-facing PHP pages
Scripts/        # Client-side JavaScript
Styles/         # CSS stylesheets
vendor/         # Composer-managed PHP dependencies
```

## Key Files
- `Pages/landing.php`         – Landing page
- `Pages/dashboard.php`       – Main dashboard
- `Pages/analytics.php`       – Analytics page
- `Pages/pets.php`            – Pet management
- `Pages/solar.php`           – Solar panel data
- `Controls/send_email.php`   – Email logic
- `Pages/firebase-credentials.json` – Firebase credentials

## Setup
1. **Install dependencies:**
   ```sh
   composer install
   ```
2. **Configure Firebase:**
   - Place your Firebase credentials in `Pages/firebase-credentials.json`.
3. **Configure Email:**
   - Edit `Controls/send_email.php` with your SMTP settings.
4. **Run locally:**
   - Use XAMPP or another PHP server to serve the project directory.

## Conventions
- Business logic in `Controls/`, not in `Pages/`
- Shared UI in `Includes/`
- Static assets in `Assets/`, JS in `Scripts/`, CSS in `Styles/`
- Use snake_case for files and variables

## Dependencies
- [PHPMailer](https://github.com/PHPMailer/PHPMailer)
- [Firebase PHP SDK](https://github.com/kreait/firebase-php)
- Other Composer packages (see `composer.json`)

## Notes
- No formal test suite is present
- Check `smtp_debug.log` for email issues
- See `Assets/docs/KIBBLER_DOCUMENTATION.pdf` for more details

---
