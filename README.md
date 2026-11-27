# RideXAI – Explainable Dynamic Ride-Sharing Optimizer with Online Service Guarantees

## 1. Team Members

**Project Team: C2C-29**

- Likitha – [System Design, Backend Development]
- [Alapati Thanuja] – [Frontend development]
- [Sunkara Himanish Sri Sai] – [Vehicle Matching, Constraint Validation]
- [Rudru Venkatesh] – [Dataset Management, System Integration]

## 2. Introduction

RideXAI is an explainable dynamic ride-sharing system designed to match incoming passenger requests with suitable fleet vehicles. The system considers important factors such as vehicle seating capacity, passenger requirements, pickup distance and maximum waiting time.

Unlike traditional vehicle assignment approaches, RideXAI provides explanations for vehicle selection and rejection, helping users understand why a particular vehicle is recommended. It also includes user authentication and a booking management system that stores confirmed bookings in a MySQL database.

## 3. Objectives

- To develop a dynamic ride-sharing vehicle-matching system.
- To identify suitable vehicles based on passenger and vehicle constraints.
- To minimize passenger pickup distance.
- To ensure vehicle seating capacity and maximum waiting-time constraints are satisfied.
- To provide explainable vehicle selection and rejection decisions.
- To implement secure user registration and login.
- To store and manage confirmed ride bookings using MySQL.
- To provide a simple and user-friendly web interface.

## 4. Database Details

RideXAI uses MySQL as its relational database management system.

**Database Name:** `ridexai_db`

### Users Table

Stores registered user information.

| Field | Description |
|---|---|
| id | Unique user ID |
| name | User's full name |
| email | Unique email address |
| password_hash | Hashed password |
| created_at | Account creation timestamp |

### Bookings Table

Stores confirmed ride-booking information.

| Field | Description |
|---|---|
| booking_id | Unique booking ID |
| user_id | ID of the registered user |
| vehicle_id | Selected vehicle ID |
| request_id | Ride request ID |
| passengers | Number of passengers |
| pickup_x, pickup_y | Pickup coordinates |
| dropoff_x, dropoff_y | Drop-off coordinates |
| max_wait_min | Maximum waiting time |
| pickup_distance | Calculated pickup distance |
| booking_status | Booking confirmation status |
| created_at | Booking timestamp |

The system also uses CSV files (`requests.csv` and `vehicles.csv`) to maintain sample ride-request and fleet-vehicle data.

## 5. System Architecture

RideXAI follows a frontend–backend–database architecture.
<p align="center">
  <img src="architecture1.png" alt="RideXAI System Architecture" width="65%">
</p>

### Frontend Layer
- HTML for page structure.
- CSS for styling and responsive user interfaces.
- JavaScript for user interactions, API requests and displaying matching results.

### Backend Layer
- Python with Flask for server-side application logic.
- Pandas for reading and processing CSV datasets.
- Matching module for selecting suitable vehicles.
- Constraint module for checking seating capacity and waiting-time limits.
- Distance module for calculating pickup distance.
- Explanation module for generating understandable matching decisions.

### Database Layer
- MySQL stores user accounts and confirmed bookings.
- CSV files store sample ride requests and vehicle information.

### Working Flow

1. User registers or logs into the application.
2. The system displays available ride requests.
3. The user selects a ride request.
4. The backend evaluates available vehicles against the defined constraints.
5. Feasible vehicles are identified and ranked based on pickup distance.
6. The system recommends the vehicle with the shortest pickup distance.
7. The user can book a feasible vehicle.
8. The booking is validated again and stored in MySQL.
9. The system displays booking confirmation and matching explanations.

## 6. Format and Organization of Code

The project follows a modular structure, separating frontend, backend, database and dataset files.

```text
RideXAI/
│
├── backend/
│   ├── data/
│   │   ├── requests.csv
│   │   └── vehicles.csv
│   │
│   ├── database/
│   │   └── schema.sql
│   │
│   └── src/
│       ├── app.py
│       ├── matching.py
│       ├── constraints.py
│       ├── distance.py
│       ├── explain.py
│       └── data_loader.py
│
├── frontend/
│   ├── index.html
│   ├── signup.html
│   ├── signup.js
│   ├── ride.html
│   ├── ride.js
│   ├── result.html
│   ├── result.js
│   ├── script.js
│   └── style.css
│
├── requirements.txt
├── README.md
└── .gitignore
```

### Main Backend Modules

- **app.py:** Handles Flask routes, authentication, API requests and booking operations.
- **matching.py:** Evaluates vehicles and identifies the best feasible vehicle.
- **constraints.py:** Checks passenger capacity and maximum waiting-time constraints.
- **distance.py:** Calculates the distance between a vehicle and passenger pickup location.
- **explain.py:** Generates explanations for vehicle matching decisions.
- **data_loader.py:** Supports loading project data.

## 7. Future Scope

- Integration with real-time GPS tracking and live vehicle locations.
- Use of real-world maps and road-network distances instead of simplified coordinate distances.
- Development of advanced optimization algorithms for large-scale fleet allocation.
- Integration of machine learning to predict passenger demand and waiting times.
- Real-time notifications for booking confirmation and vehicle arrival.
- Addition of ride cancellation and booking history features.
- Deployment on cloud infrastructure for improved scalability and availability.
- Development of a mobile application for passengers and drivers.

## 8. Conclusion

RideXAI demonstrates an explainable approach to dynamic ride-sharing by combining vehicle-matching algorithms, constraint validation, distance-based selection and database-driven booking management.

The system identifies feasible vehicles, recommends the most suitable option based on pickup distance and provides explanations for its decisions. With user authentication and MySQL-based booking storage, the project offers a functional foundation for a more transparent and efficient ride-sharing platform.

The proposed future enhancements can further improve scalability, real-time performance and practical usability.
