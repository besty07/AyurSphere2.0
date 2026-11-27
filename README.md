<div align="center">

<img src="AyurSphere-mern/frontend/public/images/logo-final.png" alt="AyurSphere logo" width="140" />

# AyurSphere

**A virtual herbal garden for discovering medicinal plants, learning their Ayurvedic uses and shopping for herbal products.**

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20.19%2B-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)

</div>

---

## About

AyurSphere is a full-stack MERN application that brings together an encyclopedia of Ayurvedic medicinal plants, a small herbal store and a voice assistant that suggests home remedies.

## Features

### For users

- **Plant library** with search, category filters and a *Plant of the Day*
- **Detailed plant pages** covering overview, ailments, parts used, usage methods and Ayurvedic profile (*rasa*, *virya*, *vipaka*, *dosha*)
- **Favourites** and **sharing** of plant pages
- **Plant submissions** that go to an admin for approval
- **Store** with herbal products (powder, tablets, tincture, capsules), a cart and checkout
- **Map-based address picker** using Leaflet, OpenStreetMap and browser geolocation
- **Profile** with photo upload, personal details and order history

### For admins

- Add and delete plants
- Approve or reject user submissions
- View the user directory
- View all orders

### AyurBot voice assistant

Ask a health question by voice and get a spoken and written reply in English.

```
Microphone → Sarvam AI (speech to text) → Llama 3 8B via OpenRouter → Sarvam AI (text to speech) → Reply
```

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 18, Vite 5, React Router 6, Framer Motion, React Leaflet, CSS |
| Backend | Node.js, Express 4, Multer, Morgan |
| Database | MongoDB with Mongoose |
| Authentication | JSON Web Tokens, bcrypt |
| AI services | Sarvam AI, OpenRouter |

## Project Structure

```
AyurSphere-mern/
├── backend/
│   └── src/
│       ├── config/         # Database connection
│       ├── controllers/    # Request handlers
│       ├── middleware/     # Auth, admin check, uploads
│       ├── models/         # User, Plant, Product, Cart, Order, Favorite
│       ├── routes/         # API routes
│       ├── scripts/        # Maintenance and migration scripts
│       ├── utils/          # Seed and update scripts
│       ├── app.js
│       └── server.js
└── frontend/
    ├── public/images/      # Plant and product images
    └── src/
        ├── api/            # Fetch helper and session storage
        ├── components/     # Cart, voice assistant, map picker, modals
        ├── pages/          # Landing, portal, dashboard, admin and more
        └── styles/
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) **20.19 or newer**
- A [MongoDB](https://www.mongodb.com/) database, either local or MongoDB Atlas
- API keys from [Sarvam AI](https://www.sarvam.ai/) and [OpenRouter](https://openrouter.ai/) (only needed for the voice assistant)

### 1. Clone the repository

```bash
git clone https://github.com/besty07/AyurSphere2.0.git
cd AyurSphere2.0/AyurSphere-mern
```

### 2. Set up the backend

```bash
cd backend
npm install
```

Create a file named `.env` inside `backend/`:

```env
MONGODB_URI=mongodb://localhost:27017/ayursphere
JWT_SECRET=replace-with-a-long-random-string
PORT=4000
CLIENT_ORIGIN=http://localhost:5173

# Voice assistant
SARVAM_API_KEY=your-sarvam-api-key
OPENROUTER_API_KEY=your-openrouter-api-key
```

> Keep `PORT=4000`. The frontend expects the API on that port.

### 3. Load sample data

Run these from the `backend/` folder, in order:

```bash
npm run seed                              # adds 40 plants (skipped if plants already exist)
node src/scripts/migrateKnowledge.js      # adds detailed plant information
node src/utils/updateAllProducts.js       # creates 4 products for every plant
```

> ⚠️ `updateAllProducts.js` **deletes all existing products** before recreating them.
>
> `migrateKnowledge.js` has hand-written details for 17 plants and fills the others with general template text. It overwrites the detail fields of every plant.

### 4. Start the backend

```bash
npm run dev
```

The API runs at `http://localhost:4000`. Check it at `http://localhost:4000/health`.

### 5. Start the frontend

In a second terminal, from `AyurSphere-mern/`:

```bash
cd frontend
npm install
npm run dev
```

Open **http://localhost:5173**.

### 6. Create an admin account

1. Register a normal account in the app.
2. Promote it in the MongoDB shell, replacing `your-username`:

   ```js
   db.users.updateOne({ username: "your-username" }, { $set: { role: "admin" } })
   ```

3. Sign in again through the **Admin** portal.

## Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `MONGODB_URI` | Yes | MongoDB connection string |
| `JWT_SECRET` | Yes | Secret used to sign login tokens |
| `PORT` | No | API port, default `4000` |
| `CLIENT_ORIGIN` | No | Frontend origin allowed by CORS |
| `SARVAM_API_KEY` | For voice | Speech to text and text to speech |
| `OPENROUTER_API_KEY` | For voice | Language model responses |

## API Reference

All routes except `/health` start with `/api`. Protected routes need the header `Authorization: Bearer <token>`.

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| GET | `/health` | Public | Health check |
| POST | `/auth/signup` | Public | Register |
| POST | `/auth/login` | Public | Log in |
| GET | `/auth/me` | User | Current user |
| GET | `/plants` | User | List plants (`search`, `category`) |
| GET | `/plants/:id` | Public | Plant details |
| POST | `/plants` | User | Submit a plant |
| PUT / DELETE | `/plants/:id` | Admin | Update or delete a plant |
| GET | `/products` | Public | List products (`plantId`) |
| GET | `/products/:id` | Public | Product details |
| POST | `/products` | User | Create a product |
| PUT / DELETE | `/products/:id` | User | Update or delete a product |
| GET / POST | `/favorites` | User | List or add favourites |
| DELETE | `/favorites/:plantId` | User | Remove a favourite |
| GET | `/cart` | User | View cart |
| POST | `/cart/add` | User | Add an item |
| PATCH | `/cart/update` | User | Change quantity |
| DELETE | `/cart/remove/:productId` | User | Remove an item |
| DELETE | `/cart/clear` | User | Empty the cart |
| POST | `/orders/checkout` | User | Place an order |
| GET | `/orders/me` | User | Order history |
| GET | `/orders/all` | Admin | All orders |
| GET / PUT | `/users/profile` | User | View or update profile |
| POST | `/users/send-otp` | User | Request an OTP |
| GET | `/users` | Admin | All users |
| POST | `/voice` | Public | Voice question (`audio` file) |

## Current Limitations

This is a prototype and is not ready for production use.

- OTP verification is simulated. Use `123456` when changing your password.
- No payment gateway is connected.
- GST (5%) and shipping (₹50) are placeholder values.
- Some image URLs point to `http://localhost:4000`, so deployment needs a configurable API address.

## Documentation

- [API documentation](AyurSphere-mern/API_Documentation.md)
- [Detailed project report](AyurSphere-mern/DetailedProjectReport.pdf)

## Disclaimer

AyurSphere is for educational purposes only. Its plant information and assistant replies are not medical advice. Consult a qualified healthcare practitioner before using any herbal remedy.
