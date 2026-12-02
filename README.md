# Vandara Air API

> *Wander Farther with Vandara*

RESTful backend for **Vandara Air**, a flight booking platform. It handles user authentication, airports, aircraft, flights and flight schedules, and bookings with passenger details, with role-based access for travelers and admins.

This API powers the [Vandara Air web app](https://github.com/Briestro/VandaraAir-frontend).

## Tech Stack

- **Node.js** and **Express 5**
- **MongoDB** with **Mongoose**
- **JWT** authentication (`jsonwebtoken`) and **bcryptjs** password hashing
- **Passport.js** with a Google OAuth 2.0 strategy (optional)

## Features

- User registration and login with JWT access tokens
- Role-based access control for users and admins
- Airport, aircraft, flight, and flight instance management for admins
- Flight search by origin, destination (airport code or city), and maximum price
- Bookings with passenger details
- Admin tools for managing users and promoting admins

## Getting Started

### Prerequisites

- Node.js 20 or later
- A MongoDB database (local or [MongoDB Atlas](https://www.mongodb.com/atlas))

### Installation

```bash
git clone https://github.com/Briestro/VandaraAir-backend.git
cd VandaraAir-backend
npm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
PORT=4000
MONGODB_STRING=your_mongodb_connection_string
JWT_SECRET_KEY=your_jwt_secret
clientID=your_google_oauth_client_id
clientSecret=your_google_oauth_client_secret
```

`clientID` and `clientSecret` are only needed for the optional Google OAuth routes. The server needs some value for both to start, and `clientSecret` is also used as the session secret.

### Run

```bash
npm start
```

The API runs at `http://localhost:4000`. Check `GET /airports` to confirm it is up.

## API Endpoints

Protected routes require the header `Authorization: Bearer <token>`.

### Users — `/users`

| Method | Endpoint | Access | Description |
| ------ | -------- | ------ | ----------- |
| POST | `/register` | Public | Register a new user |
| POST | `/login` | Public | Log in and receive an access token |
| POST | `/logout` | User | Log out |
| GET | `/:id` | User | Get a user's details |
| GET | `/` | Admin | List all users |
| PATCH | `/:id/update-profile` | User | Update profile |
| PATCH | `/:id/update-password` | User | Update password |
| PATCH | `/:id/set-as-admin` | Admin | Promote a user to admin |
| DELETE | `/:id/delete-user` | Admin | Delete a user |

### Airports — `/airports`

| Method | Endpoint | Access | Description |
| ------ | -------- | ------ | ----------- |
| GET | `/` | Public | List airports |
| GET | `/:id` | Public | Get an airport |
| POST | `/create-airport` | Admin | Create an airport |
| PATCH | `/update-airport` | Admin | Update an airport |
| DELETE | `/delete-airport` | Admin | Delete an airport |

### Flights — `/flights`

| Method | Endpoint | Access | Description |
| ------ | -------- | ------ | ----------- |
| GET | `/search` | Public | Search flights by origin, destination, and price |
| GET | `/` | Public | List flights |
| GET | `/:id` | Public | Get a flight |
| POST | `/create-flight` | Admin | Create a flight |
| PATCH | `/update-flight` | Admin | Update a flight |
| DELETE | `/delete-flight` | Admin | Delete a flight |

### Aircraft — `/aircraft`

| Method | Endpoint | Access | Description |
| ------ | -------- | ------ | ----------- |
| GET | `/` | Public | List aircraft |
| GET | `/:id` | Public | Get an aircraft |
| POST | `/create-aircraft` | Admin | Create an aircraft |
| PATCH | `/update-aircraft/:id` | Admin | Update an aircraft |
| DELETE | `/delete-aircraft/:id` | Admin | Delete an aircraft |

### Flight Instances — `/flight-instance`

| Method | Endpoint | Access | Description |
| ------ | -------- | ------ | ----------- |
| GET | `/` | Public | List scheduled flight instances |
| GET | `/:id` | Public | Get a flight instance |
| POST | `/create-flight-instance` | Admin | Schedule a flight instance |
| PATCH | `/update-flight-instance/:id` | Admin | Update a flight instance |
| DELETE | `/delete-flight-instance/:id` | Admin | Delete a flight instance |

### Bookings — `/bookings`

| Method | Endpoint | Access | Description |
| ------ | -------- | ------ | ----------- |
| POST | `/create-booking` | User | Create a booking |
| GET | `/` | User | List bookings |
| GET | `/:id` | User | Get a booking |
| DELETE | `/:id` | User | Delete a booking |
| POST | `/:id/passengers` | User | Add a passenger to a booking |

## Data Models

`User` · `Airport` · `Aircraft` · `Flight` · `FlightInstance` · `Booking` · `Passenger`

## Project Structure

```
├── controllers/   # Request handling logic
├── models/        # Mongoose schemas
├── routes/        # Route definitions
├── auth.js        # JWT creation and verification middleware
├── passport.js    # Google OAuth strategy
└── index.js       # App entry point
```

## Deployment

The API runs on **Render** with a **MongoDB Atlas** database. The frontend is hosted separately on Vercel.

## My Contributions

I built the **Airports** and **Flights** modules of this API:

- **Airports:** create, update, delete (admin only), list all, and get by ID, with a check that blocks duplicate IATA codes
- **Flights:** create, update, delete (admin only), list all, and get by ID, with validation that the origin and destination differ, that both airports exist, and that flight numbers are unique
- **Flight search:** filter by origin and destination (airport code or city, case-insensitive) and maximum price, with results sorted by price and airport details included

## Team

Built as a four-person bootcamp group project.

- Jesiah A. Catindig
- Daimler Chrysler N. Lumbera
- Brian Kelly V. Roque
- Nathaniel B. Rosell
