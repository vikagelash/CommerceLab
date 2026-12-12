## Overview

My Store is a Django-based web application that provides user and product management functionality. It allows users to register, manage their profiles, and browse products, while administrators have additional permissions to manage the product catalog.

## Technologies Used

- Python
- Django
- Django REST Framework
- SQL Database
- Session-based Authentication

## User Management

The application uses session-based authentication to identify logged-in users. When a user registers, their ID is stored in the session (`request.session['user_id']`), allowing the system to identify them during subsequent requests.

The user management system includes the following features:

- **User Registration (`RegisterUserView`)** – Allows new users to create an account. After successful registration, their information is saved in the database, their account is assigned non-administrator privileges, and their ID is stored in the session.
- **User Profile (`UserProfileView`)** – Displays the profile of the currently logged-in user. Users are redirected to their own profiles if they attempt to access another user's profile.
- **Profile Update (`UpdateUserView`)** – Allows users to update their personal information. The system verifies that users can only modify their own profiles.
- **Account Deletion (`DeleteUserView`)** – Requires confirmation before deleting an account. After deletion, the user's session is cleared, and they are redirected to the registration page.

## Product Management

The application uses Django APIView-based views to handle product-related operations, following the CRUD (Create, Read, Update, Delete) approach.

- **Add Product (`AddProductView`)** – Allows administrators to add new products to the database.
- **Product List (`ProductListView`)** – Retrieves and displays all available products.
- **Product Details (`ProductDetailView`)** – Displays detailed information about a selected product using its unique ID.
- **Update Product (`UpdateProductView`)** – Allows administrators to modify existing product information.
- **Delete Product (`DeleteProductView`)** – Requires confirmation before permanently deleting a product.

## Access Control

Product creation, updating, and deletion are restricted to administrators with superuser privileges.

Regular users can browse products but cannot perform administrative operations. The application checks user permissions before granting access to protected views.

## Key Features

- User registration and profile management
- Session-based user authentication
- Secure profile ownership checks
- Product catalog management
- CRUD operations for products
- Administrator-only product management
- Database integration
