# CAR-RENTAL-PROJECT
## Project Overview

Build a Car Rental Website where users can browse available cars, rent cars for specific dates, and manage their bookings. 
Admins can manage cars, users, and rentals.

## Technology Stack
 ```
Frontend: React.js
Backend: Node.js + Express.js
Database: MongoDB
API Testing: Postman
```
if you  want Postman to test api ,then you can use ( tool used to test APIs without creating a frontend).

## User Features

### Authentication
```
Register
Login
Logout
```
### Cars
```
View all available cars
Search cars by brand
Filter by price
```
### Booking
```
Rent a car
Select rental dates
View booking history
Cancel booking
```
### Profile
```
Update profile
View rented cars
```

## Admin Features

### Dashboard
```
View total users
View total cars
View total bookings
```
### Car Management
```
Add car
Edit car
Delete car
```
### Booking Management
```
View all bookings
Approve booking
Cancel booking
```
## Database Collections
```
### Users
{
  "_id": "",
  "name": "",
  "email": "",
  "password": "",
  "role": "user"
}
```
### Cars
```
{
  "_id": "",
  "carName": "Toyota Innova",
  "brand": "Toyota",
  "model": "2024",
  "pricePerDay": 2500,
  "image": "",
  "status": "available"
}
```
### Bookings
```
{
  "_id": "",
  "userId": "",
  "carId": "",
  "startDate": "",
  "endDate": "",
  "totalAmount": 5000,
  "status": "confirmed"
}
```
## Folder Structure

```
car-rental-system/
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── config/
│   └── server.js
│
├── frontend/
│   ├── src/
│   ├── pages/
│   ├── components/
│   └── services/
│
└── README.md
```
