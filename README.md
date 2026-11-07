# E-Commerce Product Catalog & Cart Application

A lightweight, feature-packed Flutter E-Commerce application built with modern clean architecture, Provider state management, FakeStoreAPI integration, local persistence, and Material 3 design.

---

## 🌟 Key Features

1. **Authentication (Login Screen)**:
   - Email & password format validation.
   - Show/Hide password toggle.
   - User session persistence using `SharedPreferences`.

2. **Product Catalog (Home Screen)**:
   - Live product fetching from `https://fakestoreapi.com/products`.
   - Dynamic real-time Search Bar (filters title & description instantly).
   - Category filter chips row ("All", "electronics", "jewelery", etc.).
   - View mode toggle (Grid View vs List View).
   - Sorting options (Price: Low to High, High to Low, Rating).
   - Light & Dark theme toggle.
   - Cart badge with real-time total item count.
   - Pull-to-refresh (`RefreshIndicator`).

3. **Product Details Screen**:
   - Hero transition for product images.
   - Star rating bar and customer review count.
   - In-stock badge and price tags.
   - Full product description.
   - Sticky bottom action bar with quantity selector (+ / -) and Add to Cart action.

4. **Cart Screen**:
   - Itemized list with quantity controls and delete action.
   - Dynamic Order Summary (Subtotal, 5% Tax, and Grand Total).
   - Empty cart state with quick link to catalog.
   - Clear cart confirmation dialog.
   - Checkout simulation dialog.

5. **Bonus Capabilities**:
   - **Local Persistence**: `SharedPreferences` saves authentication state, cart items, and theme mode across app restarts.
   - **Automated Tests**: Comprehensive unit tests for state logic & models, plus widget tests.

---

## 🏗️ Architecture & Project Structure

```text
lib/
├── main.dart                      # App entry point, MultiProvider & Theme setup
├── models/
│   ├── product.dart               # Product & Rating data models
│   └── cart_item.dart             # CartItem model with total calculation
├── services/
│   ├── api_service.dart           # HTTP client for FakeStoreAPI
│   └── storage_service.dart       # SharedPreferences persistence layer
├── providers/
│   ├── auth_provider.dart         # Auth state & validation logic
│   ├── product_provider.dart      # Catalog, search, filtering & sorting state
│   ├── cart_provider.dart         # Cart state, quantities & price calculation
│   └── theme_provider.dart        # Light/Dark mode state
├── views/
│   ├── login_screen.dart          # Login form view
│   ├── product_list_screen.dart   # Product catalog & search view
│   ├── product_detail_screen.dart # Detailed product info view
│   └── cart_screen.dart           # Shopping cart & checkout view
└── widgets/
    ├── product_card.dart          # Reusable grid/list product card
    ├── cart_item_tile.dart        # Reusable cart row tile
    ├── loading_shimmer.dart       # Shimmer placeholder skeleton loader
    └── error_view.dart            # Offline / API error display
```

---

## 🚀 How to Run the Project

1. **Get Dependencies**:
   ```bash
   flutter pub get
   ```

2. **Run Analysis**:
   ```bash
   flutter analyze
   ```

3. **Run Unit & Widget Tests**:
   ```bash
   flutter test
   ```

4. **Run Application**:
   ```bash
   flutter run
   ```
