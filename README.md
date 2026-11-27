# BloodBridge

BloodBridge is a web-based **Blood Donor Management and Emergency Blood Finder** built as a course project. It helps people find registered donors by blood group and proximity, and gives administrators a place to manage donor records and blood requests.

## Problem and aim

During an emergency, people often search social media posts or contact personal networks to find blood. Contact details and availability can be outdated, and it can take time to tell who is nearby. BloodBridge brings donor registration, administrator verification, and distance-based search into one application.

## Features by role

| Role | What you can do |
| --- | --- |
| Donor | Register with a blood group, contact information, and NID for verification. View and update your profile, including donation information such as your last donation date and total donations. |
| General user | Create an account, update your profile, find nearby donors, and submit a blood request with patient, hospital, date, and contact details. |
| Administrator | View dashboard statistics, manage donor and user records, verify donors, and review blood requests. |

The main pages include Home, About Us, Find Blood, donor and general user registration, login, profile pages, and the admin dashboard. The course prototype also includes forgot-password and reset-password screens.

## How nearby donor search works

1. Select a blood group and allow the browser to obtain your current location.
2. The frontend sends the blood group and coordinates to PHP using the Fetch API.
3. The search query selects verified, available donors with the requested blood group. It calculates distance from their stored coordinates using the Haversine formula and keeps matches within **5 km**, nearest first.
4. The server returns JSON and the frontend updates the results dynamically with donor details and distance.

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | HTML5, custom CSS, and vanilla JavaScript |
| Backend | PHP with an MVC-style structure and a front controller at `public/index.php` |
| Database | MySQL-compatible schema, PDO, and prepared statements for parameterized queries |
| Asynchronous requests | AJAX with the Fetch API and JSON responses |
| Validation | JavaScript form validation and PHP server-side validation |
| Authentication | PHP sessions, user roles, `password_hash()`, and `password_verify()` |
| Location | Browser Geolocation API, OpenStreetMap Nominatim for reverse geocoding, and Haversine distance in SQL |

## Development tools

| Tool | Purpose |
| --- | --- |
| VS Code | Editing PHP, HTML, CSS, and JavaScript |
| Apache and XAMPP | Running the application locally |
| phpMyAdmin or MySQL CLI | Importing the database schema and inspecting local records |
| PHP development server | Running a local demo from the command line |
| draw.io / diagrams.net | Editing the ER and use-case diagrams |
| Git and GitHub | Version control and repository hosting |

## Run locally

1. Install PHP 8.x with the `pdo_mysql` extension and start MySQL or MariaDB. XAMPP also works.
2. Clone the repository and import the schema from the project root. The SQL creates the `bloodbridge` database.

   ```bash
   git clone https://github.com/MSR00753/BloodBridge.git
   cd BloodBridge
   mysql -u root -p < database/schema.sql
   ```

   If your MySQL root account has an empty password, omit `-p`. With XAMPP, you can also import `database/schema.sql` in phpMyAdmin. The sample database config uses `localhost`, user `root`, and an empty password. Update `config/database.php` locally if your settings differ.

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

## Privacy and demo scope

Use fictional records when running this course prototype. Donor registration collects sensitive information, including NID, contact details, and location. Before a public deployment, the search response should expose only approximate distance and contact details the donor has agreed to share. The prototype's password recovery flow requires verified email or OTP delivery before production use.

## Roadmap

- Add verified password recovery, an auditable donor verification process, and tighter controls on access to personal data.
- Expand donation history, blood request tracking, and emergency alerts with email, SMS, or push notifications.
- Explore hospital integration, donation certificates, donor feedback, and reporting.
- Explore maps, multilingual support, a mobile app, and improved donor matching.

## Design documentation

- [Course proposal](proposal.md)
- [ER diagram](diagrams/BloodLink_ER_Diagram.drawio)
- [Use-case diagram](diagrams/UseCase_Diagram.drawio)
- [Design details](diagrams/details.md)
