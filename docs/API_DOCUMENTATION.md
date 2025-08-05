# Bus Ticket Booking System - API Documentation

## Overview
This document provides comprehensive documentation for all public APIs in the Bus Ticket Booking System. The backend is built using Spring Boot and provides RESTful APIs for user authentication, bus management, booking operations, payment processing, and administrative functions.

**Base URL:** `http://localhost:8080`

## Table of Contents
- [Authentication APIs](#authentication-apis)
- [Admin APIs](#admin-apis)
- [Bus Management APIs](#bus-management-apis)
- [Booking APIs](#booking-apis)
- [Payment APIs](#payment-apis)
- [Seat Management APIs](#seat-management-apis)
- [City Management APIs](#city-management-apis)
- [User Dashboard APIs](#user-dashboard-apis)
- [PDF Generation APIs](#pdf-generation-apis)
- [Error Handling](#error-handling)

## Authentication APIs

### 1. User Registration
Register a new user in the system.

**Endpoint:** `POST /api/users/register`

**Request Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "password": "SecurePassword123",
  "role": "USER"
}
```

**Response:**
```json
{
  "message": "User registered successfully"
}
```

**Status Codes:**
- `200 OK` - User registered successfully
- `400 Bad Request` - Invalid input data
- `409 Conflict` - Email already exists

**Example Usage:**
```bash
curl -X POST http://localhost:8080/api/users/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john.doe@example.com",
    "password": "SecurePassword123",
    "role": "USER"
  }'
```

### 2. User Login
Authenticate a user and receive a JWT token.

**Endpoint:** `POST /api/users/login`

**Request Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "email": "john.doe@example.com",
  "password": "SecurePassword123"
}
```

**Response:**
```json
{
  "accessToken": "eyJhbGciOiJIUzUxMiJ9...",
  "tokenType": "Bearer"
}
```

**Status Codes:**
- `200 OK` - Login successful
- `401 Unauthorized` - Invalid credentials

**Example Usage:**
```bash
curl -X POST http://localhost:8080/api/users/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john.doe@example.com",
    "password": "SecurePassword123"
  }'
```

### 3. Get Current User
Retrieve information about the currently authenticated user.

**Endpoint:** `GET /api/users/current`

**Request Headers:**
```
Authorization: Bearer <jwt-token>
```

**Response:**
```json
{
  "id": 1,
  "email": "john.doe@example.com"
}
```

**Status Codes:**
- `200 OK` - User information retrieved
- `401 Unauthorized` - Not authenticated

### 4. Update User Profile
Update the current user's profile information.

**Endpoint:** `POST /api/users/updateProfile`

**Request Headers:**
```
Content-Type: application/json
Authorization: Bearer <jwt-token>
```

**Request Body:**
```json
{
  "name": "John Smith",
  "email": "john.smith@example.com",
  "password": "NewPassword123"
}
```

**Response:**
```json
{
  "message": "Profile updated successfully"
}
```

## Admin APIs

All admin APIs require `ADMIN` role and proper authentication.

### 1. Admin Dashboard
Get dashboard statistics and information.

**Endpoint:** `GET /api/admin/dashboard`

**Request Headers:**
```
Authorization: Bearer <admin-jwt-token>
```

**Response:**
```json
{
  "adminName": "admin@example.com",
  "stats": {
    "totalBuses": 25,
    "totalUsers": 150,
    "totalBookings": 300
  },
  "buses": [
    {
      "id": 1,
      "busName": "Express Bus",
      "busNumber": "EX-123",
      "routeFrom": "City A",
      "routeTo": "City B",
      "departureTime": "2024-04-10T08:00:00",
      "arrivalTime": "2024-04-10T10:00:00",
      "price": 50.0,
      "cityFrom": {
        "id": 1,
        "name": "City A"
      },
      "cityTo": {
        "id": 2,
        "name": "City B"
      }
    }
  ]
}
```

### 2. Manage Cities

#### List All Cities
**Endpoint:** `GET /api/admin/cities`

**Response:**
```json
[
  {
    "id": 1,
    "name": "New York"
  },
  {
    "id": 2,
    "name": "Los Angeles"
  }
]
```

#### Get City by ID
**Endpoint:** `GET /api/admin/cities/{id}`

**Response:**
```json
{
  "id": 1,
  "name": "New York"
}
```

#### Create City
**Endpoint:** `POST /api/admin/cities`

**Request Body:**
```json
{
  "name": "Chicago"
}
```

**Response:**
```json
{
  "id": 3,
  "name": "Chicago"
}
```

#### Update City
**Endpoint:** `PUT /api/admin/cities/{id}`

**Request Body:**
```json
{
  "name": "Updated City Name"
}
```

#### Delete City
**Endpoint:** `DELETE /api/admin/cities/{id}`

**Response:**
```json
"City deleted successfully"
```

### 3. Manage Buses

#### List All Buses
**Endpoint:** `GET /api/admin/buses`

**Response:**
```json
[
  {
    "id": 1,
    "busName": "Express Bus",
    "busNumber": "EX-123",
    "routeFrom": "New York",
    "routeTo": "Los Angeles",
    "departureTime": "2024-04-10T08:00:00",
    "arrivalTime": "2024-04-10T16:00:00",
    "price": 150.0,
    "cityFrom": {
      "id": 1,
      "name": "New York"
    },
    "cityTo": {
      "id": 2,
      "name": "Los Angeles"
    }
  }
]
```

#### Create Bus
**Endpoint:** `POST /api/admin/buses`

**Request Body:**
```json
{
  "busName": "Super Express",
  "busNumber": "SE-456",
  "routeFrom": "Chicago",
  "routeTo": "Miami",
  "departureTime": "2024-04-15T09:00:00",
  "arrivalTime": "2024-04-15T18:00:00",
  "price": 200.0,
  "cityFromId": 3,
  "cityToId": 4
}
```

#### Update Bus
**Endpoint:** `PUT /api/admin/buses/{id}`

#### Delete Bus
**Endpoint:** `DELETE /api/admin/buses/{id}`

### 4. Manage Users

#### List All Users
**Endpoint:** `GET /api/admin/users`

#### Get User by ID
**Endpoint:** `GET /api/admin/users/{id}`

#### Update User
**Endpoint:** `PUT /api/admin/users/{id}`

#### Delete User
**Endpoint:** `DELETE /api/admin/users/{id}`

### 5. Manage Bookings

#### List All Bookings
**Endpoint:** `GET /api/admin/bookings`

**Response:**
```json
[
  {
    "id": 1,
    "busId": 1,
    "userId": 5,
    "userName": "John Doe",
    "busName": "Express Bus",
    "routeFrom": "New York",
    "routeTo": "Los Angeles",
    "boardingPoint": "New York Central",
    "droppingPoint": "LA Downtown",
    "bookingDate": "2024-04-01T10:30:00",
    "passengers": [
      {
        "id": 1,
        "name": "John Doe",
        "age": 30,
        "gender": "MALE"
      }
    ]
  }
]
```

#### Get Booking by ID
**Endpoint:** `GET /api/admin/bookings/{id}`

#### Update Booking
**Endpoint:** `PUT /api/admin/bookings/{id}`

#### Delete Booking
**Endpoint:** `DELETE /api/admin/bookings/{id}`

### 6. Manage Payments

#### List All Payments
**Endpoint:** `GET /api/admin/payments`

**Response:**
```json
[
  {
    "id": 1,
    "bookingId": 1,
    "amount": 150.0,
    "paymentProvider": "stripe",
    "paymentDate": "2024-04-01T10:35:00",
    "status": "COMPLETED"
  }
]
```

## Bus Management APIs

### 1. Search Buses
Search for available buses based on route and date.

**Endpoint:** `GET /api/buses/search`

**Query Parameters:**
- `from` (required): Departure city ID
- `to` (required): Destination city ID  
- `date` (required): Travel date (YYYY-MM-DD format)

**Example:**
```
GET /api/buses/search?from=1&to=2&date=2024-04-10
```

**Response:**
```json
[
  {
    "id": 1,
    "busName": "Express Bus",
    "busNumber": "EX-123",
    "routeFrom": "New York",
    "routeTo": "Los Angeles",
    "departureTime": "2024-04-10T08:00:00",
    "arrivalTime": "2024-04-10T16:00:00",
    "price": 150.0,
    "availableSeats": 25
  }
]
```

### 2. Get Bus Details
**Endpoint:** `GET /api/buses/{id}`

**Response:**
```json
{
  "id": 1,
  "busName": "Express Bus",
  "busNumber": "EX-123",
  "routeFrom": "New York",
  "routeTo": "Los Angeles",
  "departureTime": "2024-04-10T08:00:00",
  "arrivalTime": "2024-04-10T16:00:00",
  "price": 150.0,
  "cityFrom": {
    "id": 1,
    "name": "New York"
  },
  "cityTo": {
    "id": 2,
    "name": "Los Angeles"
  }
}
```

## Booking APIs

### 1. Create Booking
Create a new bus booking.

**Endpoint:** `POST /api/bookings`

**Request Headers:**
```
Content-Type: application/json
Authorization: Bearer <jwt-token> (optional for guest bookings)
```

**Request Body:**
```json
{
  "busId": 1,
  "boardingPoint": "New York Central",
  "droppingPoint": "LA Downtown",
  "passengers": [
    {
      "name": "John Doe",
      "age": 30,
      "gender": "MALE"
    },
    {
      "name": "Jane Doe",
      "age": 28,
      "gender": "FEMALE"
    }
  ]
}
```

**Response:**
```json
{
  "id": 1,
  "message": "Booking created successfully"
}
```

### 2. Get Booking by ID
**Endpoint:** `GET /api/bookings/{id}`

**Response:**
```json
{
  "id": 1,
  "bus": {
    "id": 1,
    "busName": "Express Bus",
    "busNumber": "EX-123",
    "routeFrom": "New York",
    "routeTo": "Los Angeles",
    "departureTime": "2024-04-10T08:00:00",
    "price": 150.0
  },
  "user": {
    "id": 5,
    "name": "John Doe",
    "email": "john.doe@example.com"
  },
  "boardingPoint": "New York Central",
  "droppingPoint": "LA Downtown",
  "bookingDate": "2024-04-01T10:30:00",
  "passengers": [
    {
      "id": 1,
      "name": "John Doe",
      "age": 30,
      "gender": "MALE"
    }
  ]
}
```

### 3. Update Booking
**Endpoint:** `PUT /api/bookings/{id}`

**Request Headers:**
```
Authorization: Bearer <jwt-token>
```

### 4. Delete Booking
**Endpoint:** `DELETE /api/bookings/{id}`

### 5. Get User Bookings
Get all bookings for the authenticated user.

**Endpoint:** `GET /api/bookings/user`

**Request Headers:**
```
Authorization: Bearer <jwt-token>
```

**Response:**
```json
[
  {
    "id": 1,
    "bus": {
      "busName": "Express Bus",
      "routeFrom": "New York",
      "routeTo": "Los Angeles",
      "departureTime": "2024-04-10T08:00:00"
    },
    "boardingPoint": "New York Central",
    "droppingPoint": "LA Downtown",
    "bookingDate": "2024-04-01T10:30:00",
    "passengers": [
      {
        "name": "John Doe",
        "age": 30,
        "gender": "MALE"
      }
    ]
  }
]
```

## Payment APIs

### 1. Process Payment
Process payment for a booking.

**Endpoint:** `POST /api/payments`

**Request Body:**
```json
{
  "bookingId": 1,
  "amount": 300.0,
  "paymentProvider": "stripe"
}
```

**Response:**
```json
{
  "message": "Payment processed successfully",
  "paymentId": 1,
  "status": "COMPLETED"
}
```

### 2. Payment Callback
Handle payment provider callbacks.

**Endpoint:** `POST /api/payments/callback`

## Seat Management APIs

### 1. View Seats
Get seat layout and availability for a bus.

**Endpoint:** `GET /api/buses/{busId}/seats`

**Response:**
```json
{
  "bus": {
    "id": 1,
    "busName": "Express Bus",
    "busNumber": "EX-123"
  },
  "seats": [
    {
      "id": 1,
      "seatNumber": "A1",
      "status": "AVAILABLE"
    },
    {
      "id": 2,
      "seatNumber": "A2",
      "status": "BOOKED"
    }
  ],
  "maxRows": 10
}
```

### 2. Book Seats
Reserve specific seats for a bus.

**Endpoint:** `POST /api/buses/{busId}/seats/book`

**Query Parameters:**
- `selectedSeats`: Comma-separated list of seat numbers (e.g., "A1,A2,B1")

**Example:**
```
POST /api/buses/1/seats/book?selectedSeats=A1,A2
```

**Response:**
```json
{
  "message": "Seats booked successfully",
  "bookedSeats": ["A1", "A2"]
}
```

## City Management APIs

### 1. List Cities
Get all available cities.

**Endpoint:** `GET /api/cities`

**Response:**
```json
[
  {
    "id": 1,
    "name": "New York"
  },
  {
    "id": 2,
    "name": "Los Angeles"
  }
]
```

## User Dashboard APIs

### 1. Get User Dashboard Data
**Endpoint:** `GET /api/user/dashboard`

**Request Headers:**
```
Authorization: Bearer <jwt-token>
```

**Response:**
```json
{
  "user": {
    "id": 5,
    "name": "John Doe",
    "email": "john.doe@example.com"
  },
  "recentBookings": [
    {
      "id": 1,
      "busName": "Express Bus",
      "routeFrom": "New York",
      "routeTo": "Los Angeles",
      "departureTime": "2024-04-10T08:00:00",
      "bookingDate": "2024-04-01T10:30:00"
    }
  ],
  "upcomingTrips": [
    {
      "id": 2,
      "busName": "Super Express",
      "routeFrom": "Chicago",
      "routeTo": "Miami",
      "departureTime": "2024-04-15T09:00:00"
    }
  ]
}
```

## PDF Generation APIs

### 1. Download Booking PDF
Generate and download a PDF receipt for a booking.

**Endpoint:** `GET /api/bookings/{bookingId}/pdf`

**Response:**
- Content-Type: `application/pdf`
- Content-Disposition: `attachment; filename="booking_{bookingId}.pdf"`
- Binary PDF data

**Example Usage:**
```bash
curl -X GET http://localhost:8080/api/bookings/1/pdf \
  -H "Authorization: Bearer <jwt-token>" \
  --output booking_1.pdf
```

## Error Handling

### Standard Error Response Format
```json
{
  "timestamp": "2024-04-01T10:30:00.000+00:00",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed for field 'email'",
  "path": "/api/users/register"
}
```

### Common HTTP Status Codes
- `200 OK` - Request successful
- `201 Created` - Resource created successfully
- `400 Bad Request` - Invalid request data
- `401 Unauthorized` - Authentication required
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Resource not found
- `409 Conflict` - Resource already exists
- `500 Internal Server Error` - Server error

### Authentication Requirements
- **Public endpoints:** Registration, login, bus search, city list
- **User endpoints:** Booking operations, user dashboard, profile updates
- **Admin endpoints:** All admin/* endpoints require ADMIN role

### Rate Limiting
- API requests are limited to 100 requests per minute per IP address
- Authenticated users have higher limits (500 requests per minute)

### Data Validation Rules
- **Email:** Must be valid email format and unique
- **Password:** Minimum 8 characters, must contain letters and numbers
- **Phone:** Must be valid phone number format
- **Dates:** Must be in ISO format (YYYY-MM-DDTHH:mm:ss)
- **Required fields:** All fields marked as required must be provided