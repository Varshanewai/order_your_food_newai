# 🍽️ Order Your Food

> A hyperlocal food ordering platform that connects customers directly with local restaurants — no delivery middleman, just pure ordering convenience.

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)

---

## 🌟 About The Project

**Order Your Food** is built for local areas where big food delivery apps (like Swiggy/Zomato) don't operate. It gives small, local restaurants a digital presence and allows customers to browse menus and place orders online — directly to the restaurant.

No delivery service. No commission headaches. Just a simple, clean bridge between hungry customers and local food joints.

---

## ✨ Features

- 🏪 **Restaurant Listing** — Browse all local restaurants in your area on one platform
- 📋 **Menu Display** — View full menus with items, descriptions, and prices
- 🛒 **Food Ordering** — Place orders directly to the restaurant
- 👤 **User Authentication** — Secure signup/login for customers
- 🍴 **Restaurant Dashboard** — Restaurants can manage their menu and incoming orders
- 📍 **Local Area Focus** — Designed specifically for areas with no existing food delivery service
- 📱 **Responsive Design** — Works seamlessly on mobile and desktop

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js, React, CSS Modules |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT (JSON Web Tokens) |
| Deployment | — (Coming Soon) |

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js (v18 or above)
- MongoDB (local or Atlas)
- npm or yarn

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/order_your_food_newai/order_your_food_newai.git
cd order_your_food_newai
```

2. **Install dependencies**
```bash
# Install frontend dependencies
npm install

# Install backend dependencies
cd server
npm install
```

3. **Set up environment variables**

Create a `.env` file in the root directory:
```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
NEXT_PUBLIC_API_URL=http://localhost:5000
PORT=5000
```

4. **Run the development server**
```bash
# Run frontend (Next.js)
npm run dev

# Run backend (in separate terminal)
cd server
node index.js
```

5. Open [http://localhost:3000](http://localhost:3000) in your browser 🎉

---

## 📁 Project Structure

```
order_your_food_newai/
├── app/                  # Next.js app directory
│   ├── (auth)/           # Login & Signup pages
│   ├── restaurants/      # Restaurant listing & detail pages
│   ├── menu/             # Menu pages
│   └── orders/           # Order management
├── components/           # Reusable UI components
├── server/               # Node.js + Express backend
│   ├── models/           # MongoDB schemas (User, Restaurant, Order)
│   ├── routes/           # API routes
│   └── middleware/       # Auth middleware
├── public/               # Static assets
└── README.md
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | User registration |
| POST | `/api/auth/login` | User login |
| GET | `/api/restaurants` | Get all restaurants |
| GET | `/api/restaurants/:id` | Get restaurant by ID |
| GET | `/api/menu/:restaurantId` | Get restaurant menu |
| POST | `/api/orders` | Place a new order |
| GET | `/api/orders/:userId` | Get user's orders |

---

## 💡 Use Case

This platform is specifically designed for **tier-3 cities and small towns** in India where:
- Swiggy and Zomato don't operate
- Local restaurants have no digital presence
- Customers want to order food online but have no platform to do so

---

## 🗺️ Roadmap

- [ ] Deploy on Vercel + Railway
- [ ] Add real-time order status updates (Socket.io)
- [ ] SMS notifications for order confirmation
- [ ] Restaurant ratings and reviews
- [ ] Admin panel for platform management

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👩‍💻 Author

Made with ❤️ for local communities who deserve better food ordering options.

> ⭐ If you like this project, give it a star on GitHub!
