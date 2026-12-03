# Android E-Commerce App

A native Android shopping app with local persistence: shop products, manage a cart, place orders, and (for admins) manage users, inventory, and all orders.

Course-style project written in Java. Data stays on the device in a Room database — there is no remote backend.

## Features

- Sign up and log in (usernames must be unique)
- Browse products and open a product detail page
- Add items to a cart, update quantities, and check out
- View your order history
- Admin tools (admin users only):
  - User list with add / edit / delete and admin-role toggle
  - Inventory: add, edit, and delete products and quantities
  - View all orders

## Stack

- Java 8
- Android SDK (minSdk 26, compile/targetSdk 34)
- AndroidX AppCompat, Material, ConstraintLayout, RecyclerView
- Room 2.6.1 (SQLite) with Gson
- Gradle wrapper included

Package: `com.example.e_commerce_app`. Database name: `E_COMMERCE_DATABASE` (tables for users, products, and carts).

## How to run

1. Clone the repo and open the project in Android Studio (Giraffe or later is fine).
2. Let Gradle sync.
3. Connect a device or start an emulator running API 26+.
4. Run the `app` configuration, or from the project root: `./gradlew assembleDebug` (APK goes to `app/build/outputs/apk/debug/`).
5. On first launch, create an account with **Sign Up**, then log in. An admin user is also seeded when the user table is empty (see `MainActivity.java`).

## Project layout

```
app/src/main/java/com/example/e_commerce_app/
├── MainActivity.java                 # Login screen
├── SignUpActivity.java               # User registration
├── LoginActivity.java                # Home screen after login
├── AllProductsListed.java            # Product catalog
├── ProductPage.java                  # Product detail view
├── MyCart.java                       # User's shopping cart
├── Cart.java                         # Cart entity
├── MyOrders.java                     # User's order history
├── AllOrders.java                    # Admin view of all orders
├── Inventory.java                    # Admin product management
├── Users.java                        # Admin user list
├── AdminSettings.java                # Admin settings screen
├── db/
│   ├── AppDatabase.java              # Room database setup
│   └── ECommerceDAO.java             # Data access object
└── ...
```

## Notes

- Passwords are stored and compared in plaintext in Room. That is fine for a local class project, but would need hashing before any real use.
