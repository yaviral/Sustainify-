
# ♻️ Sustainify — Smart Scrap Management & Recycling Platform

**Sustainify** is a web-based scrap management and recycling platform designed to simplify the process of selling, collecting, and managing recyclable waste. It connects users with pickup personnel and administrators, making scrap collection more organized, accessible, and efficient.

The platform provides scrap price listings, estimated price calculations, pickup scheduling, and dedicated dashboards for managing users, scrap items, and pickup requests.

## ✨ Key Features

### 1. Scrap Catalog & Pricing
- Browse available scrap categories and their corresponding rates.
- View scrap item prices.
- Calculate the estimated value of scrap before scheduling a pickup.
- Admin functionality to add and manage scrap items and their rates.

### 2. Pickup Management
- Schedule scrap pickups conveniently.
- Track scheduled and completed pickup requests.
- Manage pickup assignments and personnel.
- Review and process pickup applications.
- Dedicated interfaces for pickup personnel.

### 3. User Authentication & Account Management
- Separate authentication workflows for users and pickup personnel.
- Login and registration functionality.
- OTP-based verification.
- Password reset and recovery functionality.
- Dedicated profile management pages.

### 4. Admin Dashboard
- Manage scrap items and pricing.
- Review pickup requests and applications.
- Manage pickup personnel and assignments.
- Oversee platform operations.

## 🛠️ Tech Stack

- **Node.js** — Backend runtime
- **Express.js** — Server-side framework
- **EJS** — Dynamic page rendering
- **JavaScript** — Application logic
- **CSS** — Styling and UI
- **MongoDB / Mongoose** — Data storage and modeling (if configured)

## 📁 Project Structure

```text
Sustainify--main/
│
├── .gitignore
├── .vscode/
│   └── settings.json
│
├── Public/
│   ├── CSS/
│   │   └── Page stylesheets
│   └── assets/
│       └── img/
│           └── UI graphics and scrap item images
│
├── models/
│   ├── PickUser.js
│   ├── ScrapItem.js
│   ├── UserAuth.js
│   └── pickup.js
│
├── views/
│   └── EJS templates
│
├── app.js
├── package.json
└── package-lock.json
```

### Core Models

| File | Description |
|---|---|
| `PickUser.js` | Pickup personnel model |
| `ScrapItem.js` | Scrap item and pricing model |
| `UserAuth.js` | User authentication model |
| `pickup.js` | Pickup request and assignment model |

## 🚀 Getting Started

### Prerequisites

Make sure you have installed:

- [Node.js](https://nodejs.org/)
- npm
- MongoDB (if required by the application)

### Installation

**1. Clone the repository**

```bash
git clone <repository-url>
```

**2. Navigate to the project directory**

```bash
cd Sustainify--main
```

**3. Install dependencies**

```bash
npm install
```

**4. Configure environment variables**

If required, create a `.env` file in the root directory and configure the necessary environment variables, such as database credentials, authentication secrets, and email/OTP credentials.

**5. Start the application**

```bash
node app.js
```

If a development script is configured in `package.json`, you can alternatively run:

```bash
npm run dev
```

**6. Open the application**

Visit:

```text
http://localhost:3000
```

*Note: The port may vary depending on the configuration in `app.js`.*

## 🌱 Project Vision

Sustainify aims to make recycling more accessible by bringing scrap sellers, collection personnel, and administrators onto a unified platform.

By simplifying scrap valuation and pickup scheduling, the platform encourages responsible waste disposal and contributes towards a cleaner, more sustainable environment.

## 🔮 Future Enhancements

- Real-time pickup tracking.
- Online payment integration.
- Interactive analytics and reporting dashboard.
- Location-based pickup assignment.
- Notifications for pickup status updates.
- AI-powered scrap classification and price estimation.
- Dedicated mobile application.

## 🤝 Contributing

Contributions, suggestions, and feature improvements are welcome!

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push the branch to your fork.
5. Open a Pull Request.

## 📜 License

This project is available for educational and development purposes. Add an appropriate license before distributing it.

---

### ♻️ Sustainify — Turning Waste Into Worth.
