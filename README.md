# Ride-Booking-Backend-System
Designed and implemented a backend for a ride-booking app similar to Uber using Spring Boot

🚖 Application Project Overview (Uber Clone)
📌 Project Identity
Tagline: A robust, geospatial-aware Ride Hailing Backend built with Spring Boot. Core Mission: To connect Riders with Drivers efficiently using real-time location data and dynamic pricing algorithms.

🏗️ High-Level Architecture
This project follows a Layered Architecture designed for scalability and clean separation of concerns:

⚠️ Failed to render Mermaid diagram: Parse error on line 2
graph TD
    Client[Client Apps (Web/Mobile)] -->|HTTP/REST| Controller[Controller Layer (API)]
    Controller -->|DTOs| Service[Service Layer (Business Logic)]
    Service -->|Entities| Repository[Repository Layer (Data Access)]
    Service -->|Uses| Strategy[Strategy Manager (Algorithms)]
    Repository -->|SQL| Database[(PostgreSQL + PostGIS)]
1. Presentation Layer (Controllers)
Exposes REST APIs for different actors:
RiderController: For booking rides, rating drivers, etc.
DriverController: For accepting rides, managing availability.
AuthController: For login/signup (JWT-based).
2. Business Logic (Services)
Orchestrates the flow.
RideService: Manages the lifecycle of a ride (REQUESTED -> CONFIRMED -> STARTED -> ENDED).
AuthService: Handles user registration and security.
3. The "Brain" (Strategy Pattern)
The app uses the Strategy Design Pattern to make critical business rules swappable at runtime. This is a highlight of the project.

Matching Strategy (
RideStrategyManager
):
Logic: Decides which driver gets the ride request.
Current Implementation:
Nearest Driver: Default behavior.
Highest Rated Driver: Prioritized for Riders with a rating > 4.0.
Pricing Strategy (RideFareCalculationStrategy):
Logic: Calculates how much the ride costs.
Current Implementation:
Default Fare: Standard calculation based on distance/time.
Surge Pricing: Automatically activates between 6 PM - 9 PM (Multiplier effect).
Payment Strategy:
Supports Wallet and Cash payments seamlessly.
4. Data Layer
Database: PostgreSQL.
Geospatial Tech: Uses Hibernate Spatial and JTS (Java Topology Suite).
Why? Standard databases verify text/numbers. This setup allows queries like "Find all drivers within a 5km radius of this latitude/longitude point" efficiently.
🛠️ Technical Stack
Component	Technology	Role
Language	Java 21	Modern LTS Java version
Framework	Spring Boot 3.5.3	Core backend framework
Database	PostgreSQL	Relational Database
ORM	Spring Data JPA + Hibernate Spatial	Database interaction & Geospatial queries
Security	Spring Security + JWT	Stateless Authentication
Mapping	ModelMapper	Entity <-> DTO Conversion
Utils	Lombok	Reduces boilerplate code
🔑 Key Workflows
🚦 The "Book a Ride" Flow
Rider sends a booking request with Pickup & Drop locations.
System calculates fare using the current Pricing Strategy (checks time for Surge).
System finds suitable drivers using the Matching Strategy (checks Rider rating).
Driver accepts the request.
Ride is created and tracked in real-time.
🛡️ Security
Role-Based Access Control (RBAC): Distinct roles for ADMIN, RIDER, and DRIVER.
JWT Authentication: Secure, stateless token exchange for every API call.
