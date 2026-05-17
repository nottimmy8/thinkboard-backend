# Thinkboard Backend API

The backend service for the Thinkboard application. This is a RESTful API built with Node.js and Express that handles the core logic, database interactions, and API request rate-limiting for the platform.

## ✨ Features

- **RESTful Architecture:** Clean and structured API endpoints for managing notes (`/api/notes`).
- **Database Integration:** Utilizes MongoDB and Mongoose for flexible, schema-based data modeling.
- **Advanced Rate Limiting:** Integrated with Upstash Redis (`@upstash/ratelimit`) to protect endpoints from abuse and ensure high availability.
- **Environment Configuration:** Securely manages secrets and environment variables using `dotenv`.
- **Nodemon Integration:** Fast local development with automatic server restarts.

## 🛠️ Tech Stack

- **Runtime:** [Node.js] 
- **Framework:** [Express.js] 
- **Database:** [MongoDB] & [Mongoose]
- **Caching & Rate Limiting:** [Upstash Redis]
- **Development Tools:** [Nodemon]

