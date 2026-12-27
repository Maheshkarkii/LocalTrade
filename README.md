# LocalTrade · Community marketplace for Nepal

LocalTrade connects people in Nepal with nearby producers. Customers browse local products and reserve them directly from sellers, including farmers, craftspeople and small shops.

The Flutter mobile app connects to an Express API backed by MongoDB.

---

## 🏗️ Project Architecture

### Backend (Node.js/Express)
- **Architecture:** Model-View-Controller (MVC).
- **Database:** MongoDB Atlas with Mongoose ODM.
- **Security:** JWT-based Authentication, Role-Based Access Control (RBAC), Password Hashing (bcrypt), and Middleware for rate-limiting & security headers (Helmet).
- **Storage:** Cloudinary for high-performance image hosting.
- **Notifications:** Firebase Admin SDK for real-time push notifications.

### Frontend (Flutter)
- **Framework:** Flutter (Material 3).
- **State Management:** Provider pattern for scalable state handling.
- **Networking:** HTTP package with interceptors for JWT handling.
- **Local Storage:** Flutter Secure Storage for tokens and Shared Preferences for user settings.

---

## 🛠️ Technical Setup & Operations

Before you begin, please review the **[REQUIREMENTS.txt](REQUIREMENTS.txt)** for a full list of system prerequisites (Node.js, Flutter, etc.) and external service requirements (MongoDB, Cloudinary, Firebase).

### 1. Environment Configuration
LocalTrade requires several environment variables to function.
1. Navigate to the `backend` directory.
2. Create a `.env` file based on `.env.example`:
   ```bash
   cp .env.example .env
   ```
3. Open the `.env` file and fill in your credentials. Detailed descriptions of each key can be found in **[REQUIREMENTS.txt](REQUIREMENTS.txt)** and **[backend/.env.example](backend/.env.example)**.

### 2. Database Setup (MongoDB Atlas)
1.  **Create Cluster:** Sign up at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) and create a free shared cluster.
2.  **Network Access:** In the Atlas dashboard, go to "Network Access" and click **Add IP Address**. For development, you can "Allow Access from Anywhere" (`0.0.0.0/0`).
3.  **Database Access:** Create a database user with **Read and Write** permissions. Remember the password.
4.  **Connection String:** Click **Connect** > **Drivers** and copy the URI. Replace `<password>` with your user's password.
5.  **Environment Variable:** Add this URI to your backend `.env` file as `MONGODB_URI`.

### 3. Image Storage (Cloudinary)
1.  Sign up for a free account at [Cloudinary](https://cloudinary.com).
2.  From your Dashboard, copy the **Cloud Name**, **API Key**, and **API Secret**.
3.  Add these to your backend `.env` file.

### 4. Push Notifications (Firebase)
1.  Create a project in the [Firebase Console](https://console.firebase.google.com).
2.  **Service Account:** Go to **Project Settings** > **Service Accounts** and click **Generate New Private Key**.
3.  **Backend Config:** Open the downloaded JSON and map the values to your backend `.env` (Project ID, Client Email, Private Key).
4.  **Frontend Config:** Use the [FlutterFire CLI](https://firebase.flutter.dev/docs/cli/) to configure the Flutter app:
    ```bash
    flutterfire configure
    ```

### 5. Backend Operations
Navigate to the `/backend` directory:
```bash
cd backend
npm install
```

#### Seeding & Resetting Data
Use a disposable development database for these commands. The reset command deletes existing records. Configure development accounts locally and keep their credentials out of version control.
```bash
# Populate mock vendors and products
node seed-data.js

# Reset database (Deletes all vendors/products/orders and resets Admin)
npm run clear:data
```

---

## 🚀 Installation & Running

### Backend
1. Create `.env` from `.env.example`.
2. `npm install`
3. `npm run dev` (Runs on `http://localhost:5000`)

### Frontend
1. Navigate to `/frontend/LocalTrade_app`.
2. `flutter pub get`
3. Ensure the backend URL is correctly set in `lib/core/constants/app_constants.dart`.
4. `flutter run`

---

## 📄 Documentation & Guides

- **[REQUIREMENTS.txt](REQUIREMENTS.txt):** Consolidated system requirements and environment keys.
- **[API Documentation](API_DOCUMENTATION.md):** Detailed endpoint list, request formats, and auth logic.
- **[Deployment Guide](DEPLOYMENT_GUIDE.md):** Steps for production hosting (Render/Railway).
- **[Testing Checklist](TESTING_CHECKLIST.md):** QA procedures for new features.

---

## 🤝 Contributing
1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the Branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

## 🎓 Academic Project
This project was developed for a final year university submission, demonstrating a production-grade implementation of a community-focused marketplace.

## ⚖️ License
Distributed under the MIT License. See `LICENSE` for more information.

