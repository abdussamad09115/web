# BUK Accommodation Hub

## Project Description

BUK Accommodation Hub is a web-based student off-campus accommodation discovery and verification system developed for Bayero University Kano (BUK).

The system provides a platform where students can discover and compare off-campus accommodation listings. Landlords can register and submit accommodation information, while administrators review submitted listings before they become available to students.

The system also supports accommodation search, booking requests, simulated test payments, ratings, reviews and private discrepancy reporting.

## Technologies Used

- **Backend:** PHP
- **Database:** MariaDB / MySQL
- **Database Connection:** PHP PDO
- **Frontend:** HTML and CSS
- **Local Development Environment:** XAMPP
- **Web Server:** Apache

## Main Features

- Student, landlord and administrator accounts.
- Landlord accommodation registration and submission.
- Administrator review and approval of accommodation listings.
- Accommodation search and filtering.
- Accommodation photographs and supporting documents.
- Booking requests and landlord booking decisions.
- Simulated test-mode payments.
- Accommodation ratings and reviews.
- Private discrepancy reporting.

## Project Structure

The project contains the following main directories:

| Directory | Description |
|---|---|
| `admin/` | Administrator functions |
| `assets/` | CSS and image resources |
| `config/` | Application and database configuration |
| `database/` | Database schema and migration scripts |
| `includes/` | Shared application files and functions |
| `landlord/` | Landlord dashboard and functions |
| `student/` | Student dashboard and functions |
| `uploads/` | Upload access rules |

## Requirements

To run the project locally, you need:

- Windows operating system.
- XAMPP.
- Apache web server.
- PHP with the required extensions enabled, including PDO MySQL, GD, Fileinfo and Mbstring.
- MariaDB / MySQL database.

## Local Installation and Restoration

1. Install XAMPP on your computer.
2. Download or clone this repository.
3. Place the project folder inside the XAMPP `htdocs` directory.
4. Start Apache and MySQL from the XAMPP Control Panel.
5. Open phpMyAdmin.
6. Create the required database.
7. Import the database backup file `buk_accommodation_hub_local.sql`.
8. Restore the required private configuration and storage files.
9. Check the local application configuration and update any computer-specific paths where necessary.
10. Open the application through:

   `http://localhost/buk-accommodation-hub/`

## Important Backup Information

The application uses a local configuration and private storage directory outside the public website folder.

The following items must also be preserved separately for a complete restoration:

- Database backup (`buk_accommodation_hub_local.sql`).
- Private database connection configuration (`connection.json`).
- Uploaded accommodation photographs.
- Uploaded supporting documents.

**Important:** The current configuration contains fixed Windows XAMPP paths and local database verification settings. When restoring the application on another computer, these settings and the required private files must be configured to match the new environment. Downloading the source code alone may not be sufficient to run the application immediately.

Private configuration files, passwords and other sensitive information should not be committed to a public repository.

## Project Purpose

This repository is maintained as a source-code backup and version-control record of the BUK Accommodation Hub undergraduate final-year project.

It allows the application source code to be preserved, downloaded and restored for future development and maintenance.
