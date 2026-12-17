Tour Package Management System
A web-based tourism management application designed to bring essential travel and booking services together in one platform. The system includes modules for managing customers, employees, tourism locations, hotels, transportation bookings, food orders, feedback, and related administration tasks.
Features
Customer Features
Customer registration, login, and profile management
Browse tourism locations and places
View hotel information and facilities
Hotel booking and booking receipts
Cab booking and booking receipts
Food ordering and order receipts
Submit feedback
View relevant travel and tourism information
Administration Features
Dashboard for system administration
Employee login and profile management
Manage hotels, hotel facilities, and hotel images
Manage tourism locations and places
Manage items and food categories
View booking, cancellation, and order reports
Manage customer feedback
Support for chat-related functionality
> The exact availability of each feature may depend on the current project configuration and database.
Technology Stack
Backend: PHP
Database: MySQL (configure according to your local database setup)
Frontend: HTML, CSS, JavaScript
Supporting libraries: Composer dependencies and PHPMailer
Project Structure
```text
Tour-package-management-system/
├── PHPMailer/          # Email-related library
├── images/             # General image assets
├── imgfacility/        # Facility images
├── imgfeedback/        # Feedback-related images
├── imggallery/         # Gallery images
├── imghotel/           # Hotel images
├── imgitem/            # Item images
├── imglocation/        # Tourism location images
├── imgvehicletype/     # Vehicle type images
├── js/                 # JavaScript files
├── mailer/             # Mail-related files
├── vendor/             # Composer dependencies
├── composer.json
├── index.php           # Main entry point
├── databaseconnection.php
└── dbconnection.php
```
Requirements
Before running the project, install:
PHP 7.4 or a compatible version supported by the project
MySQL or MariaDB
Apache web server (XAMPP, WAMP, or a similar local server)
Composer, if dependencies need to be installed
Installation and Setup
Clone the repository
```bash
   git clone https://github.com/Shxnaka/Tour-package-management-system.git
   ```
Move the project into your web server directory
For XAMPP, copy the project folder into:
```text
   C:\xampp\htdocs\
   ```
Create the database
Open phpMyAdmin.
Create a new MySQL database for the project.
Import the project's SQL database file, if one is included in the repository.
Configure the database connection
Open `databaseconnection.php` and/or `dbconnection.php` and update the database host, database name, username, and password to match your local MySQL configuration.
Install Composer dependencies
From the project directory, run:
```bash
   composer install
   ```
If the project already includes its required `vendor` directory, this step may not be necessary.
Run the application
Start Apache and MySQL from XAMPP, then open:
```text
   http://localhost/Tour-package-management-system/
   ```
Configuration Notes
Check the database connection files before running the application.
Configure email/SMTP settings in the relevant mailer files if email functionality is required.
Do not commit real database passwords, SMTP credentials, API keys, or other secrets to GitHub.
If the database export is not included, add a sanitized SQL export so other users can set up the project.
Screenshots
Add screenshots of the application here to help users understand the interface.
```text
Example:
![Home Page](images/homepage.png)
![Admin Dashboard](images/dashboard.png)
```
Replace the example image paths with the actual screenshot paths in your repository.
Contributing
Contributions, suggestions, and improvements are welcome. You can fork the repository, create a feature branch, and submit a pull request.
Author
Shxnaka
GitHub: @Shxnaka
License
No license is currently specified. If you want others to use, modify, or distribute this project, add an appropriate `LICENSE` file to the repository.
