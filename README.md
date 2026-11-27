# BloodBridge

BloodBridge is a PHP and MySQL course project that connects people who need blood with registered donors nearby. It includes donor and user accounts, location-based search, blood requests, and an admin dashboard.

## Features

- Register as a donor or general user, sign in, and update your profile.
- Find verified, available donors with the requested blood group within 5 km. Results are sorted by distance using the Haversine formula.
- Submit blood requests with patient, hospital, date, and contact details.
- Use the admin dashboard to manage user and donor records, verify donors, and review blood requests.

## Tech stack

PHP with PDO and session-based authentication, MySQL or MariaDB, HTML, CSS, and vanilla JavaScript. Donor search uses browser geolocation and OpenStreetMap Nominatim for reverse geocoding.

## Run locally

1. Install PHP 8.x with the `pdo_mysql` extension and start MySQL or MariaDB. XAMPP also works.
2. Clone the repository and import the schema from the project root. The SQL creates the `bloodbridge` database.

   ```bash
   git clone https://github.com/MSR00753/BloodBridge.git
   cd BloodBridge
   mysql -u root -p < database/schema.sql
   ```

   With XAMPP, you can import `database/schema.sql` in phpMyAdmin. The sample database config uses `localhost`, user `root`, and an empty password. Update `config/database.php` locally if your settings differ.

3. Start PHP's development server from the repository root.

   ```bash
   php -S localhost:8000
   ```

4. Open [http://localhost:8000/public/index.php](http://localhost:8000/public/index.php). If you use XAMPP's Apache instead, put the repository in `htdocs/BloodBridge` and open [http://localhost/BloodBridge/public/index.php](http://localhost/BloodBridge/public/index.php).
5. Register a general user to try the standard flow. To enable the admin dashboard, register a separate general user, then promote that account in your local database. Replace the example email with the one you registered.

   ```sql
   UPDATE bloodbridge.users
   SET role = 'admin'
   WHERE email = 'admin@example.test' AND role = 'user';
   ```

   Sign in again as that account. To exercise nearby donor search, use a verified donor with availability enabled and stored coordinates within 5 km of your search location. Grant the browser location access when prompted.

## Project layout

| Path | Contents |
| --- | --- |
| `public/` | Front controller, styles, scripts, and images |
| `controllers/` | Authentication, profiles, search, requests, and admin actions |
| `models/` | Database access for user and donor records |
| `views/` | Public pages, account forms, and admin screens |
| `config/` | Session, routing, and database configuration |
| `database/schema.sql` | Database tables and relationships |
| `diagrams/` | Editable draw.io ER and use-case diagrams |
| `proposal.md` | Original course proposal and planned scope |

## Demo scope

Run this course prototype locally with fictional records. Password recovery is a prototype without email or OTP verification, and donor search returns contact details. Public deployment would require verified account recovery and consent controls for donor data.
