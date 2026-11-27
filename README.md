# ZAIQA — Food Ordering & Delivery Management System

A mobile-friendly React (Vite) + Tailwind CSS + Firebase web application for managing WhatsApp/phone food orders, kitchen status workflow, delivery riders, customer database, and financial accounts/reports.

## Features
- **Authentication & Role-Based Access**: Firebase Email/Password auth with `admin` (Owner) and `rider` (Delivery Rider) roles stored in Firestore `users` collection.
- **Admin Dashboard**: Live daily metrics (Total Orders, Active Orders, Delivered, Revenue PKR, Active Riders) + live incoming orders feed with search & status filters.
- **Manual Order Entry**: Fast WhatsApp/phone order entry with sequential `ZAIQA-1001` IDs, phone auto-lookup, Repeat Customer badge, saved addresses, category item selector, delivery charges, and 8-step order status timeline.
- **Food Menu Management**: CRUD for Shawarma, Burgers, Pizza, Fries, Nuggets, and Other, with Firebase Storage image upload / URL fallback and Available / Out of Stock toggles.
- **Delivery Rider Management**: CRUD for riders, order assignment, daily delivery & cash collection stats, and Petrol / Delivery expense logging.
- **Customer Database**: Auto-created/updated on every order, saved delivery addresses, repeat customer badges, full previous order history, and CSV export.
- **Accounts & Financial Reports**: Date range filters (Today, This Week, This Month, Custom), Sales Breakdown (Cash, Online, Pending with quick Mark Paid), Business Expenses, Profit & Loss calculation, and Recharts Revenue vs. Expenses bar chart.

---

## Setup Instructions

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Firebase Environment Variables
Copy `.env.example` to `.env` and fill in your Firebase project credentials:
```env
VITE_FIREBASE_API_KEY=your-api-key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your-sender-id
VITE_FIREBASE_APP_ID=your-app-id
```

### 3. Deploy Firestore Security Rules
Copy the rules from `firestore.rules` into your Firebase Console (**Firestore Database → Rules**).

### 4. Create Initial Users
In Firebase Console:
1. Enable **Email/Password** sign-in under **Authentication → Sign-in method**.
2. Create an Admin user (e.g., `admin@zaiqa.com`) and copy their **User UID**.
3. In **Firestore Database**, create a collection named `users` and add a document with **Document ID = `<User UID>`**:
   ```json
   {
     "name": "ZAIQA Owner",
     "email": "admin@zaiqa.com",
     "role": "admin"
   }
   ```
4. For a Delivery Rider, create another Auth user and add a `users` document with:
   ```json
   {
     "name": "Ahmed Khan",
     "email": "ahmed@zaiqa.com",
     "role": "rider",
     "riderId": "<optional-rider-doc-id>"
   }
   ```

### 5. Run & Load Demo Data
```bash
npm run dev
```
Log in as Admin, navigate to **Accounts & Reports**, and click **Load Demo Data** to populate sample menu items, riders, customers, and orders.
