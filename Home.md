

Project Name: HopeConnect  
Course: Advanced Software Engineering – Spring 2025  
students Name: Mira Shahed(12011077)
               Waseem Ikhlaif(12042431)
               Khaleel Qanabeeta(12029120)

HopeConnect is a RESTful API backend built to support orphaned children in Gaza post-war. It connects donors, sponsors, and volunteers with orphanages, ensuring transparency, accountability, and effective resource management.

 Technology Stack

| Component         | Technology Used     | Reason for Choice                                                                 |
|------------------|---------------------|----------------------------------------------------------------------------------|
| Backend Framework| Node.js + Express   | Lightweight, non-blocking I/O, easy REST API development, vast ecosystem         |
| Database         | MySQL               | Reliable, relational DB, excellent with Sequelize ORM                            |
| ORM              | Sequelize           | Simplifies database interaction, supports associations, migrations               |
| Authentication   | JWT + bcrypt        | Secure token-based login, encrypted password storage                             |
| Version Control  | Git + GitHub        | Distributed collaboration, change tracking                                       |
| Environment Mgmt | dotenv              | Secure environment variable management                                           |
| Logging          | Morgan              | HTTP request logging for easier debugging                                        |
| API Docs (Planned)| Swagger/Postman     | To document and test the endpoints                                               |


 System Architecture

The system follows a (modular MVC-like) architecture:

- Models: Define the data schema (User, Orphan, Donation, Volunteer, Emergency, Logistics).
- Controllers/Routes: Manage API endpoints for CRUD operations and logic.
- Database: MySQL with Sequelize ORM.
- App Entry (app.js): Initializes middleware, routes, DB sync, and server.


 Authentication

- Register/Login:  # ## ### # 
  Users register with name, email, password, and role. Passwords are hashed using bcrypt.
- JWT Tokens:
  After login, a JWT is issued and used for subsequent authenticated requests.


 API Modules & Features

 Users
- Create, read, update, delete users.
- Roles: admin, donor, volunteer, orphanage_manager.

 Orphans
- Add/update/delete orphan profiles.
- View orphan list or by specific ID.

 Donations
- Create donation records.
- Filter by user or category (General, Education, Medical).
- Update/delete donations.

 Emergencies
- Contribute to urgent cases.
- Notify donors via email.
- Track raised amount for each case.

 Logistics
- Pickup requests for physical donations.
- Assign drivers and track deliveries.
- Filter active routes.

  Volunteers
- Register, update, and list volunteers.
- Match them to specific orphanage needs.

---

 Testing Strategy

> While full testing scripts are not present, we followed this strategy:

- Manual Testing: Via Postman for all endpoints.
- Error Handling: All routes include `try/catch` and send descriptive error responses.
- Validation: Inputs validated server-side (e.g., checking required fields).


 Environment Variables

Stored securely in `.env` file:

DB_NAME=helpgaza
DB_USER=root
DB_PASSWORD=
DB_HOST=localhost
PORT=5000
JWT_SECRET=your_secret_key


 API Endpoint Sample (Donation)

| Method | Endpoint                  | Description                  |
|--------|---------------------------|------------------------------|
| POST   | `/api/donation/createDonation` | Create a new donation      |
| GET    | `/api/donation/`          | Get all donations            |
| GET    | `/api/donation/:userId`   | Get donations by user ID     |
| PUT    | `/api/donation/:id`       | Update donation by ID        |
| DELETE | `/api/donation/:id`       | Delete donation by ID        |

> Similar structure applies to other modules: `/user`, `/orphan`, `/emergency`, `/logistic`, `/volunteer`


 External API Integration

(Planned): Integrate APIs for real-time data (e.g., currency exchange, weather alerts during emergency).



 Security & Best Practices

- Password hashing using bcrypt.
- JWT for secure user sessions.
- Role-based access considered in architecture.
- Sequelize prevents SQL injection.

 Conclusion

HopeConnect presents a modular, scalable backend to support real-world humanitarian causes using modern backend practices. With additional testing and frontend integration, this API can power a full-fledged platform for social good.


 Code Explanation by Module

 Database Configuration (config/db.js)

```js
const { Sequelize } = require("sequelize");
require("dotenv").config();

const sequelize = new Sequelize(
    process.env.DB_NAME,
    process.env.DB_USER,
    process.env.DB_PASSWORD,
    {
        host: process.env.DB_HOST,
        dialect: "mysql",
        logging: false,
        pool: {
            max: 10,
            min: 0,
            acquire: 30000,
            idle: 10000,
        },
    }
);

Explanation: Initializes Sequelize with MySQL using environment variables. Sets connection pool settings and disables SQL logging.



 Authentication Controller (controllers/authController.js)

```js
router.post("/register", async (req, res) => { ... });
router.post("/login", async (req, res) => { ... });
```
Explanation: 
- `/register`: Registers new users with hashed passwords.
- `/login`: Verifies credentials and returns a JWT for session-based authentication.

 Users Controller (controllers/UserControllers.js)

```js
router.get("/", async (req, res) => { ... });
router.get("/:id", async (req, res) => { ... });
router.put("/:id", async (req, res) => { ... });
router.delete("/:id", async (req, res) => { ... });
```
Explanation: Standard CRUD operations for user accounts.

 Orphans Controller (controllers/orphanController.js)

```js
router.get("/", async (req, res) => { ... });
router.get("/:id", async (req, res) => { ... });
router.post("/", async (req, res) => { ... });
router.put("/:id", async (req, res) => { ... });
router.delete("/:id", async (req, res) => { ... });

Explanation: Manages orphan profiles – listing, adding, editing, and deleting.

 Donations Controller (controllers/donationController.js)

```js
router.post("/createDonation", async (req, res) => { ... });
router.get("/", async (req, res) => { ... });
router.get("/:userId", async (req, res) => { ... });
router.get("/donationcategory", async (req, res) => { ... });
router.put("/:id", async (req, res) => { ... });
router.delete("/:id", async (req, res) => { ... });
```
Explanation:
- Handles donation creation, retrieval (all or by user), filtering by category, updating and deleting donations.


 Emergency Controller (controllers/emergencyController.js)

```js
router.get("/", async (req, res) => { ... });
router.post(":id/contribute", async (req, res) => { ... });
router.post("notifications/email", async (req, res) => { ... });
router.get("/:id", async (req, res) => { ... });
router.delete("/:id", async (req, res) => { ... });
```
Explanation: Manages emergency cases including contribution tracking and (planned) email notifications.

 Logistics Controller (controllers/logisticsController.js)

```js
router.get("/", async (req, res) => { ... });
router.post("/pickup", async (req, res) => { ... });
router.get("/track/:id", async (req, res) => { ... });
router.put("/assign/:id", async (req, res) => { ... });
router.get("/routes", async (req, res) => { ... });
router.delete("/:id", async (req, res) => { ... });
```
Explanation: Handles logistics of item donations – from pickup to driver assignment and delivery tracking.

 Volunteers Controller (controllers/volunteerController.js)

```js
router.get("/", async (req, res) => { ... });
router.get("/:id", async (req, res) => { ... });
router.post("/", async (req, res) => { ... });
router.put("/:id", async (req, res) => { ... });
router.delete("/:id", async (req, res) => { ... });
```
Explanation: Full volunteer lifecycle management.

 Models (models/*.js)

All models (User, Orphan, Donation, Emergency, Logistics, Volunteer) are Sequelize models defining table structures and relations.

- User: Includes roles and authentication data.
- Orphan: Profile information (age, education, health).
- Donation: Linked to User and Orphan, tracks amount, type, status.
- Emergency: Describes urgent fundraising campaigns.
- Logistics: For tracking physical donation movement.
- Volunteer: Stores user skills and availability.

 Main App File (app.js)

```js
const express = require("express");
// setup middleware, routes, and DB sync
sequelize.sync().then(() => {
    app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
});
```
Explanation:  
Initializes the server, middleware (CORS, JSON parser, logging), routes, and database sync.

