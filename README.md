````markdown
# Zenithis – Backend Technical Test

Welcome to the **Zenithis Backend Technical Test**.  
This repository is the base for all candidates participating in the selection process for the Backend Developer role.  

---

## 📌 Instructions

1. **Clone this repository** to your local machine.
   ```bash
   git clone git@github.com:Zenethis-CMR/zenithis-test-technique-backend.git
   cd zenithis-test-technique-backend
````

2. **Create a branch with your full name** (example: `feature-john_doe`) and work only on this branch.

   ```bash
   git checkout -b feature-your_name
   ```

3. All your work must be committed **to your branch only**.

   * **No work should be done on `main`.**
   * All commits must be pushed **before the deadline (16h00)**.
   * Any commit made after the deadline will result in **disqualification**.

---

## 🛠️ Technologies

* **Language/Framework:** Laravel (PHP)
* **Database:** MySQL / MongoDB (choose based on task)
* **Authentication:** JWT

---

## 🚀 Tasks Overview

### 1. Core Backend (API CRUD)

* Build a REST API to manage **Users** and **Trips**.
* Endpoints: Create, Read, Update, Delete (CRUD).
* Authentication with **login + JWT**.
* Rule: a user can only modify **their own trips**.
* Bonus: pagination & search by date.

---

### 2. Advanced Backend – Architecture & Optimisation

* Mini API for **carpool booking** (`users`, `trips`, `bookings`).
* A user can reserve a seat on a trip.
* Reservation must fail if the trip is full.
* Manage concurrency & transactions to prevent overbooking.

---

### 3. Algorithms & Logic

* Implement **shortest path** between two points (Dijkstra or A\*).
* Implement **dynamic pricing** (surge pricing) based on demand.
* Handle a **queue system** for simultaneous reservations with priority.

---

### 4. Performance & Scalability (to answer in Google Doc)

* Optimise a slow SQL/Mongo query.
* Add a caching system (Redis or other).
* Explain how you would scale the app from **100 → 100,000 users**.

---

### 5. DevOps

* Write a **Dockerfile** for your API.
* Deploy it to a test server (or describe a CI/CD pipeline).
* Configure a basic logging system (Winston, ELK, etc.).

---

### 6. Security & Compliance (1-to-1 discussion)

* SQL/NoSQL injection prevention.
* Hashing (bcrypt/Argon2) vs Encryption (AES).
* Brute force protection.
* Secrets management in production.

---

### 7. Soft Skills & Product Vision (1-to-1 discussion)

* Collaboration with frontend for endpoint design.
* API documentation best practices.
* Handling urgent client requests without breaking stability.

---

## 📄 Deliverables

At the end of the test, you must provide a **Google Doc** containing:

1. The link to your **public GitHub branch**.
2. Your answers to the **theoretical questions** (Performance & Scalability).

---

## ⏰ Deadline

* The test must be completed by **16h00 sharp**.
* Candidates finishing earlier should notify the recruitment team.
* Any commit after 16h00 will lead to **disqualification**.

---

## ⚠️ Important Notes

* Do **not refresh** the test link once opened (the timer will reset).
* All deployment accesses (clusters, domains) will be provided during the test.
* Work must be individual and on your dedicated branch.

---

### ✅ Good luck!

We wish you the best for this technical test.
The Zenithis Recruitment Team

```
