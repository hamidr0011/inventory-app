# Inventory App

A full-stack mobile application for viewing real-time inventory data. Built with **React Native (Expo)** on the frontend and **Express.js + MySQL** on the backend, this project demonstrates a clean client-server architecture for mobile application development.

---

## Project Structure

```
1_inventory/
├── server.js            # Express.js REST API server
├── database.sql         # MySQL schema & seed data
├── package.json         # Backend dependencies
└── mobile/
    ├── App.js           # React Native application entry point
    ├── app.json         # Expo app configuration
    ├── babel.config.js  # Babel configuration
    └── package.json     # Frontend dependencies
```

---

## Features

- **REST API** — Express.js server exposing a `GET /inventory` endpoint
- **MySQL Database** — Persistent inventory storage with auto-incremented IDs
- **React Native Mobile App** — Cross-platform mobile client (iOS & Android)
- **Auto IP Detection** — Automatically detects the backend host via Expo's `hostUri`, no manual IP configuration required
- **Live Reload** — Pull-to-refresh style "Reload Data" button for on-demand data fetching
- **Dynamic Record Rendering** — Generically renders any column returned by the API as labeled key-value cards

---

## Tech Stack

| Layer      | Technology                              | Version   |
|------------|-----------------------------------------|-----------|
| Mobile     | React Native                            | 0.81.5    |
| Mobile     | Expo                                                                 
| Backend    | Node.js + Express.js                    | ^5.2.1    |
| Backend    | mysql2                                  | ^3.20.0   |
| Backend    | cors                                    | ^2.8.6    |
| Database   | MySQL                                   | —         |

---

## Prerequisites

Before running this project, ensure you have the following installed:

- [Node.js](https://nodejs.org/) (v18+)
- [MySQL](https://dev.mysql.com/downloads/) (v8+)
- [Expo Go](https://expo.dev/client) app on your mobile device **or** an Android/iOS emulator
- Both your development machine and mobile device on the **same Wi-Fi network**

---

## Getting Started

### 1. Set Up the Database

Open your MySQL client and run the following script:

```sql
CREATE DATABASE IF NOT EXISTS inventory_db;
USE inventory_db;

CREATE TABLE IF NOT EXISTS inventory (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  item_name  VARCHAR(255),
  quantity   INT
);

INSERT INTO inventory (item_name, quantity) VALUES ('Macbook Pro', 15);
```

> Or simply run the provided file:
> ```bash
> mysql -u root -p < database.sql
> ```

---

### 2. Start the Backend Server

```bash
# From the project root (1_inventory/)
npm install
node server.js
```

Expected output:
```
Connected to MySQL: inventory_db
Server running on port 3001
```

The API will be available at `http://localhost:3001`.

---

### 3. Start the Mobile App

```bash
# Navigate to the mobile directory
cd mobile

npm install
npx expo start
```

Scan the QR code with the **Expo Go** app on your phone, or press `a` for Android / `i` for iOS emulator.

> **Note:** Make sure your phone and laptop are connected to the **same Wi-Fi network**. The app auto-detects the backend IP using Expo's `hostUri`.

---

## API Reference

### `GET /inventory`

Returns all records from the inventory table.

**Response:**
```json
[
  {
    "id": 1,
    "item_name": "Macbook Pro",
    "quantity": 15
  }
]
```

| Status | Description                      |
|--------|----------------------------------|
| `200`  | Successfully returned records    |
| `500`  | Internal server / database error |

---

## Database Schema

```sql
CREATE TABLE inventory (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  item_name  VARCHAR(255),
  quantity   INT
);
```

| Column      | Type         | Description                |
|-------------|--------------|----------------------------|
| `id`        | INT (PK, AI) | Unique identifier          |
| `item_name` | VARCHAR(255) | Name of the inventory item |
| `quantity`  | INT          | Current stock quantity     |

---

## Configuration

### Backend (`server.js`)

| Setting  | Default Value  | Description         |
|----------|----------------|---------------------|
| Host     | `localhost`    | MySQL host          |
| User     | `root`         | MySQL username      |
| Password | *(empty)*      | MySQL password      |
| Database | `inventory_db` | MySQL database name |
| Port     | `3001`         | Express server port |

> To change the MySQL password, update the `password` field in the `createConnection` config inside `server.js`.

### Mobile (`mobile/App.js`)

| Constant       | Default      | Description                 |
|----------------|--------------|-----------------------------|
| `BACKEND_PORT` | `3001`       | Port the backend listens on |
| `API_PATH`     | `/inventory` | Endpoint path               |

---

## App Screens

The app features a single, clean screen with the following components:

- **Title** — "Inventory Mobile"
- **Backend URL indicator** — Shows the auto-detected backend address
- **Reload Data button** — Manually re-fetches data from the API
- **Status message** — Displays loading state, record count, or error messages
- **Record cards** — Each inventory item is rendered as a styled card with labeled fields

---

## Troubleshooting

| Problem                      | Solution                                                                                       |
|------------------------------|-----------------------------------------------------------------------------------------------|
| `Failed to load data`        | Confirm the backend is running (`node server.js`) and the device is on the same Wi-Fi         |
| `Database connection failed` | Verify MySQL is running and credentials in `server.js` are correct                            |
| `Auto detect failed`         | Start Expo via `npx expo start` (not `npx expo start --tunnel`) so `hostUri` is set correctly |
| Port conflict on 3001        | Change `BACKEND_PORT` in `App.js` and the `app.listen` port in `server.js` to a free port    |

---

## License

This project is developed for academic purposes as part of the **Mobile Application Development (MAD)** course.

---

> **Course:** Mobile Application Development (MAD)
> **Task:** 1 — Inventory App
> **Instructor:** Sadaf Tanvir
