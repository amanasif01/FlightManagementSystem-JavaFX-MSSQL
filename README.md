# Flight Management System (AMS)

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX-blue?style=for-the-badge&logo=java&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

An enterprise-grade Airline Management System (AMS) designed for efficient flight scheduling, passenger booking, and administrative oversight. Built with a robust JavaFX frontend and a relational database backend, this system provides a seamless experience for both administrators and travelers.

## 🚀 Key Features

- **User Authentication**: Secure multi-role login system for Administrators and Passengers.
- **Flight Scheduling**: Comprehensive management of flight routes, timings, airlines, and pricing.
- **Real-time Booking**: Interactive seat selection and ticket reservation system.
- **Boarding Pass Generation**: Automated generation of boarding passes for confirmed bookings.
- **Dynamic Search**: Filter flights by source, destination, date, and airline.
- **Admin Dashboard**: Specialized tools for managing the flight catalog and user database.

## 🛠️ Tech Stack

- **Frontend**: JavaFX (with FXML and Scene Builder)
- **Backend**: Java (JDK 17+)
- **Database**: MySQL / SQL Server
- **Connectivity**: JDBC (Java Database Connectivity)

## 🗄️ Database Schema

The system relies on a well-structured relational database including tables for:
- `Users`: Identity and role management.
- `Flight`: Detailed flight schedules and availability.
- `Airline`: Carrier information.
- `Booking`: Reservation records.
- `BoardingPass`: Generated travel documents.

## 📥 Getting Started

### Prerequisites
- JDK 17 or higher
- MySQL Server
- JavaFX SDK

### Setup
1. **Clone the repository**:
   ```bash
   git clone https://github.com/amanasif01/FlightManagementSystem.git
   ```
2. **Database Configuration**:
   - Execute the `AMS.sql` script in your MySQL environment to set up the database and initial data.
3. **Run the Application**:
   - Configure your IDE (IntelliJ/Eclipse) with the JavaFX library and run `application.Main`.

---
Developed by [Aman Asif](https://github.com/amanasif01)
