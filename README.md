
# 🏨 Hostel Room Allotment System

A Spring Boot-based backend application that automates hostel room allocation based on student preferences. The system finds the best available room, considers alternative room options, and manages a waiting list when rooms are unavailable.

## 🚀 Features

- Student Registration and Management
- Room Management (2, 3, and 4 Seater)
- Gender-Based Room Allocation
- AC and Non-AC Room Preferences
- Automatic Room Allocation
- Alternative Room Matching
- Waiting List Management
- Automatic Reallocation on Cancellation

## 🛏️ Room Categories

| Room Capacity | Room Options |
|:---:|:---:|
| 2 Seater | AC / Non-AC |
| 3 Seater | AC / Non-AC |
| 4 Seater | AC / Non-AC |

## ⚙️ Allocation Process

1. Student registers and logs into the system.
2. Student selects gender and room preferences.
3. System searches for an exact room match.
4. If unavailable, the system searches for an alternative room.
5. If no suitable room is available, the student is added to the waiting list.
6. When a room becomes vacant, the next eligible student is considered for allocation.

## 🧠 DSA Implementation

| Algorithm / Data Structure | Usage |
|:---|:---|
| Greedy Algorithm | Finding the best available room based on preferences |
| Priority Queue | Managing the waiting list |

## 🛠️ Tech Stack

- Java 24
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- Postman

## 📂 Project Structure

```text
com.hostel
│
├── controller
├── service
├── repository
├── entity
├── dto
├── enums
├── exception
└── util
```

## 🔧 Installation & Setup

### Prerequisites

- Java 24+
- MySQL 8.0+
- Maven

### 1. Clone the Repository

```bash
git clone <https://github.com/Seeekerror/HostelRoomAllotmentApplication>
```

### 2. Navigate to Project Directory

```bash
cd HostelRoomAllotmentApplication
```

### 3. Create MySQL Database

```sql
CREATE DATABASE hostel_db;
```

### 4. Configure Database

Update `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/hostel_db
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### 5. Run the Application

```bash
mvn spring-boot:run
```

Application URL:

```text
http://localhost:8080
```

## 🔮 Future Enhancements

- JWT Authentication and Authorization
- Admin Dashboard
- Room Occupancy Tracking
- Allocation History
- Advanced Room Allocation Optimization

## 🎯 Objective

To automate the traditional manual hostel room allocation process through a preference-based system, reducing administrative effort and improving room utilization.

---

**Developed using Java and Spring Boot.**
