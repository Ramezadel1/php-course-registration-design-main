# PHP Course Registration Design

A simple PHP registration flow with Bootstrap styling, session-based user storage, and server-side validation.

## Project Structure

- `register.php` - Main registration form. Submits user input to `handelers/handelRegister.php`.
- `handelers/handelRegister.php` - Handles form submission, sanitizes input, validates fields, stores user data in session, and redirects.
- `profile.php` - Displays the logged-in user's name and email. Redirects back to `register.php` if no session user exists.
- `design.php` - Static Bootstrap signup page template included for design reference.
- `core/request.php` - Request helper functions for method detection and input sanitization.
- `core/validations.php` - Validation helpers for required input, length rules, email format, and matching fields.
- `core/sessions.php` - Session helper functions for storing, retrieving, and removing session values.

## Features

- Server-side validation for:
  - required name, email, password, and confirm password
  - minimum and maximum length rules
  - valid email format
  - matching password confirmation
- Session-based user profile storage
- Bootstrap 5 frontend styling

## Requirements

- PHP 7.4 or newer
- A local development server such as XAMPP, WAMP, or built-in PHP server

## Installation & Usage

1. Place the project folder inside your web server document root. For XAMPP, use `C:\xampp\htdocs\`.
2. Start Apache/PHP server.
3. Open a browser and navigate to:
   - `http://localhost/test/php-course-registration-design-main/register.php`
4. Fill out the registration form and submit.
5. If validation passes, you will be redirected to `profile.php`.

## Notes

- The project uses PHP sessions to keep the user logged in during the session.
- There is no database or persistent storage; the user profile is only stored in session data.
- `design.php` is a simple design mockup with an unconnected form.

## Improvements

Recommended future enhancements:

- add database support for user persistence
- add login/logout functionality
- improve UI feedback for success messages
- add password hashing and stronger security checks
