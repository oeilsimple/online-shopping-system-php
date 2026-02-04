# Online Shopping System

A comprehensive e-commerce web application built with PHP and MySQL, featuring a complete online shopping experience with advanced admin management capabilities.

## Overview

This online shopping system provides a full-featured e-commerce platform that allows customers to browse products, manage their shopping cart, place orders, and track their purchases. The system includes a sophisticated admin panel for managing products, users, orders, and overall store operations.

## Features

### Customer Features
- **User Registration & Authentication** - Secure user registration and login system
- **Product Browsing** - Browse products by categories with search and filter functionality
- **Shopping Cart** - Add/remove items, update quantities, and manage cart contents
- **Product Reviews** - Rate and review products
- **Order Management** - Place orders and track order history
- **Wishlist** - Save favorite products for later
- **Newsletter Subscription** - Stay updated with latest offers and products
- **Responsive Design** - Mobile-friendly interface

### Admin Features
- **Dashboard** - Comprehensive overview of store statistics
- **Product Management** - Add, edit, delete, and manage product inventory
- **User Management** - Manage customer accounts and permissions
- **Order Management** - Process and track customer orders
- **Supplier Management** - Manage product suppliers
- **Sales Analytics** - Daily sales reports and analytics
- **Category Management** - Organize products into categories

## Technology Stack

### Backend
- **PHP** - Server-side scripting language
- **MySQL** - Database management system
- **Apache** - Web server (via XAMPP/WAMPP)

### Frontend
- **HTML5** - Markup language
- **CSS3** - Styling and responsive design
- **JavaScript** - Client-side interactivity
- **jQuery** - JavaScript library for DOM manipulation
- **Bootstrap** - CSS framework for responsive design

### Additional Libraries & Tools
- **Material Dashboard** - Admin panel UI framework
- **Font Awesome** - Icon library
- **Slick Carousel** - Product image sliders
- **SweetAlert** - Enhanced alert dialogs
- **PayForm** - Payment form validation

## Project Structure

```
online-shopping-system/
├── admin/                          # Admin panel
│   ├── admin/                      # Core admin functionality
│   │   ├── assets/                 # Admin assets (CSS, JS, images)
│   │   ├── includes/               # Database connection files
│   │   ├── index.php               # Admin dashboard
│   │   ├── products_list.php       # Product management
│   │   ├── manageuser.php          # User management
│   │   ├── orders.php              # Order management
│   │   └── ...                     # Other admin modules
│   ├── assets/                     # Admin UI assets
│   ├── login.php                   # Admin login
│   └── server/                     # Server-side processing
├── css/                            # Frontend stylesheets
├── js/                             # JavaScript files
├── img/                            # Website images
├── product_images/                 # Product image uploads
├── database/                       # Database schema
│   └── onlineshop.sql              # Database structure
├── index.php                       # Homepage
├── products.php                    # Product listing
├── product.php                     # Product details
├── cart.php                        # Shopping cart
├── checkout.php                    # Checkout process
├── login.php                       # User login
├── register.php                    # User registration
├── config.php                      # Database configuration
└── db.php                          # Database connection
```

## Database Schema

The system uses a MySQL database with the following main tables:
- `admin_info` - Admin user credentials
- `brands` - Product brands
- `categories` - Product categories
- `products` - Product information
- `register` - Customer accounts
- `orders` - Order information
- `cart` - Shopping cart items
- `user_info` - Extended user information

## Installation

### Prerequisites
- XAMPP or WAMPP server
- Web browser
- Text editor (optional)

### Setup Instructions

1. **Install XAMPP/WAMPP**
   - Download and install XAMPP from [https://www.apachefriends.org/](https://www.apachefriends.org/)

2. **Start Services**
   - Open XAMPP Control Panel
   - Start Apache and MySQL services

3. **Download Project**
   ```bash
   cd C:\xampp\htdocs\
   git clone https://github.com/oeilsimple/online-shopping-system-php.git
   ```

4. **Database Setup**
   - Open [http://localhost/phpmyadmin](http://localhost/phpmyadmin)
   - Create a new database named `onlineshop`
   - Import the SQL file: `database/onlineshop.sql`

5. **Configuration**
   - Update database credentials in `config.php` and `db.php` if needed

6. **Access Application**
   - Visit [http://localhost/online-shopping-system](http://localhost/online-shopping-system)

### Default Login Credentials

**Admin Access:**
- Email: `admin@gmail.com`
- Username: `admin`
- Password: `123456789`

**Test User:**
- Email: `test@test.com`
- Password: `Joseph900`

## Usage

### For Customers
1. **Registration** - Create a new account or login with existing credentials
2. **Browse Products** - Explore products by categories or use search functionality
3. **Add to Cart** - Select products and add them to your shopping cart
4. **Checkout** - Complete your purchase with the checkout process
5. **Track Orders** - View your order history and track current orders

### For Administrators
1. **Login** - Access admin panel with admin credentials
2. **Manage Products** - Add new products, update existing ones, manage inventory
3. **Process Orders** - View and process customer orders
4. **User Management** - Manage customer accounts and permissions
5. **Analytics** - View sales reports and store analytics

## Security Features

- **Password Encryption** - User passwords are encrypted using MD5 hashing
- **SQL Injection Prevention** - Input sanitization using `mysqli_real_escape_string()`
- **Session Management** - Secure session handling for user authentication
- **Admin Access Control** - Separate admin authentication system

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Create a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Screenshots

### Homepage
![Homepage](screenshot/homepage.png)

### Product Listing
![Product List](screenshot/productlist.png)

### Shopping Cart
![Cart Page](screenshot/cartpage.png)

### Admin Dashboard
![Admin Dashboard](screenshot/manageuseradmin.png)

### Product Management
![Product Management](screenshot/productlistadmin.png)

### User Management
![User Management](screenshot/manageuser.png)
