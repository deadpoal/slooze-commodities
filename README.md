# Slooze Commodities Management System

A modern React-based Commodities Management System with role-based access control, built as a take-home challenge for Slooze.

![Slooze](https://img.shields.io/badge/Slooze-Take%20Home%20Challenge-6366f1?style=for-the-badge)

## 🚀 Features

### ✅ Authentication & Access (5 Points)
- Login page with email/password validation
- Role-based authentication (Manager & Store Keeper)
- Secure session management with localStorage

### ✅ Dashboard (30 Points)
- Statistics overview (Total Products, Low Stock, Orders, Revenue)
- Sales chart visualization
- Category distribution breakdown
- Recent activity feed
- **Manager-only access** with role-based gating

### ✅ Product Management (10 + 15 Points)
- View all products in table or grid view
- Search products by name or SKU
- Filter by category and stock status
- Add new products with form validation
- Edit existing products
- Delete products with confirmation

### ✅ UI Enhancements (15 Points)
- Light/Dark mode toggle with localStorage persistence
- Smooth theme transitions
- Responsive design for all screen sizes

### ✅ Role-Based Menu Restrictions (25 Bonus Points)
- Dynamic sidebar menu based on user role
- Protected routes with role validation
- Unauthorized page for access denial
- Dashboard hidden from Store Keepers

## 🔒 Role-Based Access

| Feature | Manager | Store Keeper |
|---------|---------|--------------|
| Login | ✅ | ✅ |
| Dashboard | ✅ | ❌ |
| View Products | ✅ | ✅ |
| Add/Edit Products | ✅ | ✅ |
| Role-Based UI | ✅ | ✅ |

## 🛠️ Tech Stack

- **React 18** - Modern UI framework
- **Vite** - Fast build tool
- **React Router v6** - Client-side routing
- **Lucide React** - Beautiful icons
- **CSS Variables** - Theming system
- **localStorage** - State persistence

## 📦 Installation & Setup

```bash
# Clone the repository (if applicable)
# cd into project directory

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

## 🔐 Demo Credentials

| Role | Email | Password |
|------|-------|----------|
| **Manager** | manager@slooze.com | password123 |
| **Store Keeper** | storekeeper@slooze.com | password123 |

## 📁 Project Structure

```
src/
├── components/
│   ├── Auth/
│   │   └── ProtectedRoute.jsx    # Route protection
│   └── Layout/
│       ├── Header.jsx            # Top navigation
│       ├── Sidebar.jsx           # Side navigation
│       └── Layout.jsx            # Main layout wrapper
├── context/
│   ├── AuthContext.jsx           # Authentication state
│   └── ThemeContext.jsx          # Theme management
├── data/
│   └── mockData.js               # Sample data
├── pages/
│   ├── LoginPage.jsx             # Login form
│   ├── DashboardPage.jsx         # Manager dashboard
│   ├── ProductsPage.jsx          # Products listing
│   ├── ProductFormPage.jsx       # Add/Edit product
│   └── UnauthorizedPage.jsx      # Access denied
├── services/
│   ├── authService.js            # Auth API mock
│   └── productService.js         # Products API mock
├── App.jsx                       # Main app with routing
├── main.jsx                      # Entry point
└── index.css                     # Global styles & themes
```

## 🎨 Design Decisions & Assumptions

1. **Mock API**: Since no backend was provided, API calls are simulated with localStorage and in-memory data storage.

2. **Session Persistence**: User sessions are stored in localStorage and survive page refreshes.

3. **Theme Persistence**: Light/Dark mode preference is saved to localStorage.

4. **Product Categories**: Pre-defined categories for commodities (Grains, Fruits, Dairy, etc.)

5. **Currency**: Indian Rupees (₹) used for pricing

6. **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile

## 🎯 Points Breakdown

| Feature | Points | Status |
|---------|--------|--------|
| Login | 5 | ✅ Complete |
| Dashboard | 30 | ✅ Complete |
| View Products | 10 | ✅ Complete |
| Add/Edit Products | 15 | ✅ Complete |
| Light/Dark Mode | 15 | ✅ Complete |
| Role-Based Menu (Bonus) | 25 | ✅ Complete |
| **Total** | **100** | ✅ |

## 📝 Future Improvements

- Add unit tests with Vitest/Jest
- Implement real backend API integration
- Add product image upload
- Implement pagination for products
- Add export functionality (CSV/PDF)
- Add more dashboard analytics

## 👨‍💻 Author

Built with ❤️ for the Slooze Take Home Challenge

---

© Slooze. All Rights Reserved.
