# Welcome to the ElectroStore Wiki! ⚡

ElectroStore is designed as a demonstration of building a full-fledged web application using Streamlit, focusing heavily on **Data Validation** and **Database Integration**. 

## 📑 Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Database Schema](#database-schema)
3. [Regex Data Validation Patterns](#regex-data-validation-patterns)
4. [Security Considerations](#security-considerations)

---

## Architecture Overview

The application follows a monolithic architecture where Streamlit handles both the frontend UI rendering and the backend logic. PostgreSQL is used as the persistent data store.

- **`app.py`**: The main application entry point containing UI components, routing (`session_state`), and business logic.
- **Database Connection**: Managed via `psycopg2` with credentials loaded securely from a `.env` file.

---

## Database Schema

The PostgreSQL database is initialized automatically upon the first run and consists of three core tables:

### `store_users`
Stores user credentials and profile information.
- `id` (SERIAL PRIMARY KEY)
- `name` (VARCHAR)
- `email` (VARCHAR, UNIQUE)
- `phone` (VARCHAR)
- `password` (VARCHAR, SHA-256 Hashed)

### `store_products`
Contains the catalog of available items.
- `id` (SERIAL PRIMARY KEY)
- `name` (VARCHAR)
- `price` (INT)
- `category` (VARCHAR)
- `img` (VARCHAR)

### `store_cart`
Manages the shopping cart items for users.
- `id` (SERIAL PRIMARY KEY)
- `user_email` (VARCHAR)
- `product_id` (INT)

---

## Regex Data Validation Patterns

Data integrity is maintained using strict Regular Expressions. The application validates input before processing or database insertion:

| Field | Pattern | Description |
| :--- | :--- | :--- |
| **Email** | `^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+$` | Validates standard email formats. |
| **Name** | `^[A-Z][a-zA-Z\-]+(?: [A-Z][a-zA-Z\-]+)+$` | First and Last name, capitalized. |
| **Phone** | `^(?:\+40\|0)7\d{8}$` | Validates Romanian mobile numbers. |
| **Card** | `^\d{16}$` | Exactly 16 digits for credit cards. |
| **Expiry** | `^(0[1-9]\|1[0-2])\/([0-9]{2})$` | MM/YY expiration date format. |
| **CVV** | `^\d{3,4}$` | 3 or 4 digits for card security code. |
| **Zip** | `^\d{6}$` | Exactly 6 digits for postal codes. |

**Password Requirements:**
- Minimum 8 characters
- At least 1 uppercase letter
- At least 1 lowercase letter
- At least 1 digit
- At least 1 special character (`@$!%*?&`)

---

## Security Considerations

- **Password Hashing**: Plain text passwords are NEVER stored. They are hashed using `hashlib.sha256` before being saved to the database. *(Note: For production, bcrypt or Argon2 is recommended).*
- **SQL Injection Prevention**: All database queries use parameterized inputs (e.g., `%s`) via `psycopg2` to prevent injection attacks.
- **Session Management**: User sessions are securely managed using Streamlit's native `st.session_state`.
