# Hotel Management System

A lightweight, desktop-based **Hotel Management System** built using Java and Swing. This application provides a graphical user interface (GUI) to handle fundamental hotel operations, splitting functionality between a customer/user viewpoint and an administrative dashboard.

---

## 🚀 Features

The application operates under two separate roles: **User** and **Admin**.

### **User Module**

* **Dynamic Login:** Simple name-based session tracking.
* **Check Availability:** View a real-time list of available rooms (Rooms 1–10 initialized by default).
* **Make Bookings:** Select and reserve an open room.
* **Manage Bookings:** View current reservations or cancel a booking if plans change.
* **Simulated Payments:** A quick validation mechanism to confirm payment for active bookings.

### **Admin Module**

* **Secure Access:** Password-protected administrative panel (Default: `admin123`).
* **Guest Check-In/Check-Out:** Manage ongoing guest transitions which update room statuses.
* **Global Overview:** View all current customer bookings across the system.
* **Database Simulation:** Includes a utility option simulating an external database commit.

---

## 🛠️ Project Structure

The project relies on a clean separation of concerns, decoupling the presentation layer from the core business logic:

```text
├── HotelBookingGUI.java  # The Java Swing presentation layer (UI & Event Handling)
├── BookingService.java  # Core business logic layer managing rooms and reservations
├── HotelRoom.java       # Data model representing individual hotel rooms (assumed)
└── Booking.java         # Data model representing a reservation record (assumed)

```

---

## 💻 Getting Started

### Prerequisites

* **Java Development Kit (JDK):** Version 8 or higher.
* An IDE (like IntelliJ IDEA, Eclipse, NetBeans) or a terminal setup.

### How to Run

1. **Clone the Repository**
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
cd YOUR_REPOSITORY_NAME

```


2. **Compile the Java Files**
Open your terminal in the project directory and compile all source files:
```bash
javac *.java

```


3. **Run the Application**
Launch the graphical interface by running the main GUI class:
```bash
java HotelBookingGUI

```



---

## 🔒 Default Credentials

* **Admin Password:** `admin123`
* **User Login:** Enter any string/name to simulate a unique customer session.

---

## 📝 Future Scope / TODOs

* [ ] Integrate a persistent database (e.g., MySQL, SQLite) instead of relying on in-memory collections (`ArrayList`).
* [ ] Implement full user registration and encrypted password hashing for admins/users.
* [ ] Add advanced room categorization (e.g., Suite, Deluxe, Single) with distinct pricing tiers.
