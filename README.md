# Flight Reservation System

A full-stack airline booking application built as an ENSF 480 term project. Customers search flights, pick seats and book tickets; staff and administrators manage flight data.

## Tech Stack

- **Frontend:** React 18, React Router
- **Backend:** Java 17, Spring Boot 3.2, Spring Data JPA, Spring Mail
- **Database:** MySQL

## Features

- Book as a guest or with an account
- Search by origin and destination, choose a fare class (ordinary, comfort, business) and select a seat
- Payment screen with tax and optional travel insurance
- View and cancel bookings, or cancel by ticket ID as a guest
- Emails for new tickets, payment receipts and cancellations
- Membership with promotional news emails and a free flight
- **Flight attendants / airline agents:** browse passengers on flights
- **System admins:** manage aircraft, airports, flights, crews and users, and send news emails

## Project Structure

```text
480-Term-Project-main/
├── databaseInitalize.sql   # creates the database and local database user
├── java/backend/           # Spring Boot API
└── my-app/                 # React client
```

## Getting Started

Prerequisites: JDK 17, Maven, MySQL, Node.js and npm.

**1. Database** (this drops and recreates the `ENSF480` database):

```bash
cd 480-Term-Project-main
mysql -u root -p < databaseInitalize.sql
```

**2. Backend** (port 8080). Supply your own settings through environment variables instead of editing `application.properties`:

```bash
export SPRING_DATASOURCE_PASSWORD="<password set in the SQL script>"
export SPRING_MAIL_USERNAME="<your email address>"
export SPRING_MAIL_PASSWORD="<your app password>"
cd java/backend
mvn spring-boot:run
```

**3. Frontend** (port 3000), in a second terminal from `480-Term-Project-main`:

```bash
cd my-app
npm install
npm start
```

## API Overview

| Base path | Purpose |
|---|---|
| `/api/flights` | List, add and delete flights; change crew |
| `/aircraft` | List, add and delete aircraft |
| `/airport` | List, add and delete airports |
| `/seat` | List and add seats; seats by flight |
| `/ticket` | Book, list and cancel tickets |
| `/demo` | Users: register, log in, delete, membership and news |

## Note

This is a course project and is not hardened for production use. Do not enter real payment or personal details.
