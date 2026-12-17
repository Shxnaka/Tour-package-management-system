Tour Package Management System
A web-based tourism and travel management application that brings key travel services and administrative operations together in one platform. Customers can explore destinations, view accommodation information, make hotel and cab bookings, place food orders, and share feedback. Employees and administrators can access management features for maintaining the system's tourism-related records and operations.
> **Project note:** The application is built with PHP and MySQL. The availability of individual modules depends on the supplied database, local configuration, and the current state of the source code.
Table of Contents
Overview
Features
Technology Stack
Project Structure
Prerequisites
Installation and Setup
Configuration
Running the Application
Troubleshooting
Contributing
Security Notes
License
Author
Overview
The Tour Package Management System is designed to simplify common activities involved in organising and managing travel services. It provides customer-facing booking and information pages alongside administrative pages for managing tourism resources, accommodation, transport, food items, customer feedback, and related records.
The project uses a PHP-based server-side application, a MySQL database, and a browser-based interface built with HTML, CSS, and JavaScript.
Features
Customer Features
Account management: Customer registration, login, and profile management.
Tourism discovery: Browse tourism locations, places, and related travel information.
Hotel information: View hotel details, facilities, services, and available images.
Hotel reservations: Submit hotel bookings and view booking receipts.
Cab reservations: Make transportation or cab bookings and view booking receipts.
Food orders: Browse food items and categories, place orders, and view order receipts.
Feedback: Submit feedback about the services or travel experience.
Chat support: Access chat-related functionality where it is configured and available.
Employee Features
Employee login and profile access.
Employee account-related pages and password management.
Access to employee functions provided by the current application configuration.
Administration Features
Administrative dashboard for system management.
Employee and customer record management.
Hotel management, including hotel facilities and images.
Tourism location and tourism place management.
Food item and food category management.
Access to hotel booking, cab booking, cancellation, and food order records.
Booking, cancellation, and order reports.
Customer feedback review and management.
Chat-related administration and support pages.
> Some features may require specific database tables, email settings, or other configuration. The feature list describes the modules represented in the project; it should not be treated as a guarantee that every workflow is fully configured in every environment.
Technology Stack
Component	Technology
Backend	PHP
Database	MySQL / MariaDB
Database connectivity	PHP MySQLi
Frontend	HTML, CSS, JavaScript
Web server	Apache
Email library	PHPMailer
Dependency management	Composer
The repository's `composer.json` declares `phpmailer/phpmailer` with the version constraint `^6.5`.
Project Structure
The application contains PHP pages in the project root, along with supporting JavaScript, image assets, mail-related files, and Composer dependencies.
```text
Tour-package-management-system/
├── PHPMailer/          # PHPMailer library files
├── images/             # General image assets
├── imgfacility/        # Hotel facility images
├── imgfeedback/        # Feedback-related images
├── imggallery/         # Gallery images
├── imghotel/           # Hotel images
├── imgitem/            # Food/item images
├── imglocation/        # Tourism location images
├── imgvehicletype/     # Vehicle type images
├── js/                 # JavaScript files
├── mailer/             # Email-related application files
├── vendor/             # Composer dependencies
├── composer.json       # Composer dependency definitions
├── composer.lock       # Locked Composer dependency versions
├── index.php           # Application entry point
├── databaseconnection.php
└── dbconnection.php
```
Additional PHP files in the root implement the customer, employee, hotel, cab booking, food ordering, feedback, reporting, and chat-related pages.
Prerequisites
Install the following software before setting up the project:
PHP 7.4 or a later version compatible with the project source. Enable the `mysqli` extension.
MySQL or MariaDB database server.
Apache web server. XAMPP or WAMP can be used for a local development environment.
Composer for installing PHP dependencies when required.
Git to clone the repository (or download the repository ZIP file).
Installation and Setup
1. Clone the repository
```bash
git clone https://github.com/Shxnaka/Tour-package-management-system.git
```
2. Move the project into your web server directory
For XAMPP, copy or clone the project into:
```text
C:\xampp\htdocs\Tour-package-management-system
```
For WAMP or another Apache environment, use the equivalent document-root directory.
3. Create the database
Start MySQL and open phpMyAdmin or your preferred MySQL client.
Create a database for the application.
Import the database export (`.sql`) that matches this version of the project.
Database requirement: The application depends on a database schema containing the tables expected by its PHP pages. Make sure you have the correct SQL export before running the application. If a matching SQL file was not supplied with your copy of the project, request it from the repository maintainer. Creating an empty database alone is not sufficient.
4. Configure the database connections
Review both connection files:
`databaseconnection.php`
`dbconnection.php`
Update the host, database name, username, and password to match your local MySQL configuration. The current `databaseconnection.php` contains local development settings and refers to a database named `atithidevobhava`; change this value if your imported database uses a different name. Check `dbconnection.php` separately because it contains a different connection definition.
Do not use a privileged database account or an empty password in a production environment. Keep production credentials outside publicly committed source code.
5. Install Composer dependencies
Run the following command from the project directory:
```bash
composer install
```
The repository includes a `vendor/` directory, but running Composer is recommended when setting up a fresh environment or restoring dependencies. The declared PHPMailer dependency is managed through Composer.
6. Configure email settings (if required)
If the application's email features are needed, review the relevant files in the `mailer/` directory and configure the SMTP host, port, authentication username, password, and sender details for your mail provider.
Never commit real SMTP credentials, application passwords, API keys, or other secrets to the repository.
Running the Application
Start Apache and MySQL from XAMPP, WAMP, or your configured local environment.
Confirm that the database has been imported and both database connection files are configured correctly.
Open the application in a browser:
```text
http://localhost/Tour-package-management-system/
```
The main entry point is `index.php`.
Troubleshooting
Problem	What to check
Database connection error	Confirm MySQL is running and verify the host, database name, username, and password in both connection files.
Table or column not found	Import the database export that matches this source-code version. Check that the selected database is the one containing the imported tables.
Composer or autoload error	Run `composer install` from the project root and confirm that the `vendor/` directory is available.
Page not found	Confirm the project folder is inside the web server's document root and that the URL folder name matches the directory name.
Email is not sending	Check the SMTP settings, sender address, credentials, mail-provider requirements, and server connectivity.
Images are missing	Confirm that the required image folders are present and that the stored image paths match the deployed directory structure.
Contributing
Contributions, bug reports, and suggestions are welcome.
To contribute:
Fork the repository.
Create a feature branch for your changes.
Make and test your updates in a local environment.
Commit your changes with a clear commit message.
Open a pull request describing the changes and any relevant testing.
For significant changes, consider opening an issue first to discuss the proposed update.
Security Notes
Do not publish database passwords, SMTP credentials, API keys, or personal data.
Avoid using the MySQL `root` account for a deployed application. Create a dedicated database user with only the permissions the application needs.
Disable public error display in production and use appropriate server-side logging.
Before deploying this project publicly, review authentication, authorization, input validation, file uploads, session handling, and all booking or payment-related workflows.
Use HTTPS in any production deployment.
License
No license is currently specified in the repository. Until the project maintainer adds a license, do not assume that the source code may be reused, modified, or redistributed. Contact the author for permission or clarification.
Author
Shxnaka  
GitHub: @Shxnaka
---
For questions, bug reports, or feature suggestions, please use the repository's Issues page.
