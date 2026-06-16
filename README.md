# TapauXpress – Food Ordering Integration System

> A full-stack restaurant ordering platform that integrates web-based customer ordering with a desktop-based restaurant management system through RESTful APIs.

![Java](https://img.shields.io/badge/Java-17-007396?style=flat&logo=java)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.0-6DB33F?style=flat&logo=springboot)
![JavaFX](https://img.shields.io/badge/JavaFX-17-007396?style=flat&logo=java)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?style=flat&logo=postgresql)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat&logo=react)
![Maven](https://img.shields.io/badge/Maven-3.9-C71A36?style=flat&logo=apache-maven)

---

## 📌 Overview

**TapauXpress** is a food ordering platform inspired by GrabFood that enables customers to order food online from nearby restaurants via a web-based application, while restaurant staff manage incoming orders through a dedicated desktop application. The system implements **Enterprise Application Integration (EAI)** to ensure real-time data synchronization between all components.

### Key Features

| Feature | Description |
|---------|-------------|
| 🍽️ **Menu Browsing** | Browse food items dynamically using TheMealDB API |
| 🔍 **Search Filtering** | Search food by name or category |
| 🛒 **Order Placement** | Add items to cart and place orders via REST API |
| 📦 **Order Management** | Restaurant staff view and manage incoming orders (JavaFX desktop) |
| 🔄 **Real-Time Status** | Order status syncs instantly between web and desktop apps |
| 🆔 **Unique Order ID** | Each order gets a unique ID for pickup identification |
| 📊 **Order Tracking** | Customers track order status using their order ID |

---

## 🛠️ Tech Stack

### Backend
- **Spring Boot** – RESTful API development
- **PostgreSQL (Supabase)** – Cloud database
- **Spring Data JPA** – Object-relational mapping

### Frontend – Customer Web App
- **React** – Dynamic user interface
- **HTML/CSS/JavaScript** – Styling and interactivity

### Frontend – Restaurant Desktop App
- **JavaFX** – Rich desktop user interface
- **FXML** – UI layout definition

### API Integration
- **TheMealDB API** – External menu data source
- **Custom REST APIs** – Order CRUD and status management

### Build Tools
- **Maven** – Dependency and build management

---

## 📁 Project Structure

```
TapauXpress/
├── EAI_Assignment/                    # Web Application (Customer Side)
│   ├── src/main/java/
│   │   ├── com/example/eai/
│   │   │   ├── model/
│   │   │   │   ├── Food.java
│   │   │   │   └── Order.java
│   │   │   ├── repository/
│   │   │   │   └── OrderRepository.java
│   │   │   ├── service/
│   │   │   │   ├── FoodService.java
│   │   │   │   └── OrderService.java
│   │   │   ├── controller/
│   │   │   │   ├── FoodController.java
│   │   │   │   └── OrderController.java
│   │   │   └── EaiAssignmentApplication.java
│   └── src/main/resources/
│       └── application.properties
│
├── EAI_Assignment-DA/                # Desktop Application (Restaurant Staff Side)
│   ├── src/main/java/
│   │   ├── com/example/eai/
│   │   │   ├── model/
│   │   │   │   └── Food.java
│   │   │   ├── service/
│   │   │   │   └── OrderApiService.java
│   │   │   ├── controller/
│   │   │   │   ├── HomePageController.java
│   │   │   │   └── OrderDetailPageController.java
│   │   │   ├── StaffDesktopApplication.java
│   │   │   └── SpringContextHolder.java
│   └── src/main/resources/
│       └── application.properties
│
└── README.md
```

---

## 🗄️ Database Schema

**Table: orders**

| Column | Type | Description |
|--------|------|-------------|
| `id` | UUID | Primary key |
| `order_id` | VARCHAR | Unique order number for pickup |
| `customer_name` | VARCHAR | Customer name |
| `customer_phone` | VARCHAR | Customer phone number |
| `food_items` | TEXT | List of ordered items |
| `status` | VARCHAR | Order status (PENDING, ACCEPTED, READY, COMPLETED) |
| `subtotal` | DECIMAL | Subtotal amount |
| `tax` | DECIMAL | Tax amount |
| `total_price` | DECIMAL | Total price |
| `order_time` | TIMESTAMP | Order creation time |
| `estimated_pickup_time` | TIMESTAMP | Estimated pickup time |
| `actual_pickup_time` | TIMESTAMP | Actual pickup time |
| `special_instructions` | TEXT | Special requests |
| `restaurant_name` | VARCHAR | Restaurant name |
| `restaurant_address` | VARCHAR | Restaurant address |
| `payment_method` | VARCHAR | Cash / Card / E-wallet |

---

## ⚙️ Installation & Setup

### Prerequisites
- JDK 17+
- Maven 3.9+
- PostgreSQL (or Supabase account)
- Node.js & npm (for React frontend)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/xting08/Food-Ordering-System.git
   cd Food-Ordering-System
   ```

2. **Set up the database**
   - Create a PostgreSQL database (or use Supabase)
   - Run the SQL script to create the `orders` table

3. **Configure Backend**
   - Update `application.properties` with your database credentials
   ```properties
   spring.datasource.url=jdbc:postgresql://your-db-host:5432/your-db
   spring.datasource.username=your-username
   spring.datasource.password=your-password
   server.port=8080
   ```

4. **Run the Spring Boot Backend**
   ```bash
   cd EAI_Assignment
   mvn spring-boot:run
   ```

5. **Run the Desktop Application**
   ```bash
   cd EAI_Assignment-DA
   mvn javafx:run
   ```

6. **Run the React Frontend** (if applicable)
   ```bash
   cd frontend
   npm install
   npm start
   ```

7. **Access the application**
   - Web app: `http://localhost:3000`
   - Backend API: `http://localhost:8080`
   - Desktop app: JavaFX application window

---

## 📊 API Endpoints

### Food Management

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/food/search?name={query}` | GET | Search food items by name |
| `/api/food/{id}` | GET | Get food details by ID |
| `/api/food/random` | GET | Get random food recommendation |

### Order Management

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/orders` | GET | Get all orders |
| `/api/orders/{id}` | GET | Get order by ID |
| `/api/orders` | POST | Create new order |
| `/api/orders/{id}` | PUT | Update order status |

### Example API Responses

**GET /api/orders**
```json
[
  {
    "id": "abe764d2-af7b-4b91-a8eb-385caa6efcb4",
    "orderId": "TXP-20240618-1023",
    "customerName": "Zach",
    "foodItems": "Mediterranean Pasta Salad, Vegan Lasagna",
    "status": "ORDER_ACCEPTED",
    "totalPrice": 24.50,
    "orderTime": "2025-06-23T15:31:32.621",
    "estimatedPickupTime": "2025-06-23T16:01:32.621"
  }
]
```

**POST /api/orders**
```json
{
  "customerName": "Ahmad",
  "customerPhone": "0123456789",
  "foodItems": "Beef Rendang, Iced Tea",
  "specialInstructions": "Less spicy"
}
```

---

## 🔄 System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        TapauXpress System                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────────────┐          ┌──────────────────────────┐    │
│   │   Web App        │          │   Desktop App            │    │
│   │   (Customer)     │          │   (Restaurant Staff)     │    │
│   │                  │          │                          │    │
│   │  - Browse Menu   │          │  - View Orders           │    │
│   │  - Place Order   │  REST    │  - Update Status         │    │
│   │  - Track Status  │◄────────►│  - Manage Queue          │    │
│   │                  │   APIs   │                          │    │
│   └────────┬─────────┘          └────────────┬─────────────┘    │
│            │                                 │                  │
│            └───────────────┬─────────────────┘                  │
│                            │                                    │
│                    ┌───────▼────────┐                           │
│                    │   Spring Boot  │                           │
│                    │   Backend      │                           │
│                    │   (REST API)   │                           │
│                    └───────┬────────┘                           │
│                            │                                    │
│                    ┌───────▼────────┐                           │
│                    │   PostgreSQL   │                           │
│                    │   (Supabase)   │                           │
│                    └────────────────┘                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🧪 Integration Flow

1. **Place Order** → Customer submits order via web frontend → Backend saves to database
2. **Order Retrieval** → Staff desktop app polls API → New orders displayed in JavaFX UI
3. **Status Update** → Staff updates order status → Backend updates database → Customer sees real-time update

### Data Consistency
- Both applications share the same model structures
- REST APIs ensure consistent data across all platforms
- Real-time synchronization eliminates manual data entry errors

---

## 👤 Author

**Yoon Xiao Ting**  
- Student ID: 1211103617  
- Computer Science – Software Engineering  
- Multimedia University, Cyberjaya  
- GitHub: [@xting08](https://github.com/xting08)

---

## 🙏 Acknowledgements

- **TheMealDB API** – Free meal data API
- **Supabase** – Cloud PostgreSQL hosting

---

## 🚀 Future Enhancements

- [ ] Real-time WebSocket notifications
- [ ] Mobile app support
- [ ] Payment gateway integration
- [ ] Order history for customers
- [ ] Inventory management for restaurants
- [ ] Multi-restaurant support
- [ ] Delivery tracking

---

**Made with ☕ and Java**
