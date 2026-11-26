# 🛍️ E-Commerce Product Catalog & Cart Application

A modern Flutter-based E-Commerce application that allows users to browse products, search items, filter categories, manage shopping carts, and simulate checkout. The application uses Provider for state management and FakeStoreAPI for fetching product data.

## 🚀 Project Overview

This project demonstrates how to build a shopping application using Flutter with API integration, reusable widgets, local data persistence, and responsive user interfaces.

## ✨ Key Features

### 🔐 1. User Authentication
- Login screen with email and password validation.
- Show and hide password functionality.
- Save login session using SharedPreferences.

### 🛒 2. Product Catalog
- Fetch products from FakeStoreAPI.
- Search products by name and description.
- Filter products by category.
- Grid view and List view options.
- Sort products by price and rating.
- Light and Dark theme support.
- Pull-to-refresh functionality.

### 📦 3. Product Details
- Display product images and descriptions.
- Show product price and ratings.
- Display stock information.
- Add products to the shopping cart.
- Increase or decrease product quantity.

### 🛍️ 4. Shopping Cart
- View selected products.
- Update product quantities.
- Remove products from cart.
- Calculate subtotal and tax.
- Display total order amount.
- Clear cart confirmation.
- Checkout simulation.

### 💾 5. Local Storage
- Save login session.
- Store cart information.
- Remember theme preferences.
- Maintain saved data after restarting the app.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Flutter | Mobile application development |
| Dart | Programming language |
| Provider | State management |
| REST API | Fetch product information |
| FakeStoreAPI | Product data source |
| SharedPreferences | Local data storage |
| Material 3 | User interface design |
| Git & GitHub | Version control |

## 🏗️ Project Structure

```text
lib/
│
├── main.dart
│
├── models/
│   ├── product.dart
│   └── cart_item.dart
│
├── services/
│   ├── api_service.dart
│   └── storage_service.dart
│
├── providers/
│   ├── auth_provider.dart
│   ├── product_provider.dart
│   ├── cart_provider.dart
│   └── theme_provider.dart
│
├── views/
│   ├── login_screen.dart
│   ├── product_list_screen.dart
│   ├── product_detail_screen.dart
│   └── cart_screen.dart
│
└── widgets/
    ├── product_card.dart
    ├── cart_item_tile.dart
    ├── loading_shimmer.dart
    └── error_view.dart
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/fathimanadin824-glitch/card_application_app.git
```

### 2. Open Project Folder

```bash
cd card_application_app
```

### 3. Install Dependencies

```bash
flutter pub get
```

### 4. Run the Application

```bash
flutter run
```

### 5. Run Tests

```bash
flutter test
```

## 🌐 API Integration

This application uses FakeStoreAPI to retrieve product information.

API Endpoint:

https://fakestoreapi.com/products

The API provides product names, prices, descriptions, images, categories, and ratings.

## 📸 Application Screenshots

Add your actual application screenshots here.

```text
screenshots/
├── login.png
├── home.png
├── product_details.png
└── cart.png
```

Example:

```markdown
![Home Screen](screenshots/home.png)
```

## 🎯 Learning Outcomes

- Flutter application development.
- REST API integration.
- Provider state management.
- Reusable Flutter widgets.
- Local data persistence.
- Shopping cart calculations.
- Responsive UI design.

## 👩‍💻 Developer

**Fathima Nadin PT**

Flutter Developer

GitHub: https://github.com/fathimanadin824-glitch

---

⭐ Thank you for visiting my project! Feel free to explore the repository.   ```
