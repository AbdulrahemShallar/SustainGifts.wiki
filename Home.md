### **Project Overview:**
This project is a full-stack application using Spring Boot on the backend. The system is designed to handle various entities like products, users, orders, deliveries, and vendors. Key features include:

> * RESTful API using Spring MVC
> * JWT Authentication for secured endpoints
> * Entity-DTO Conversion using custom converters
> * CRUD Operations for managing entities (Categories, Products, Orders, Users, etc.)
> * Exception Handling via Global Exception Handler


### **Techniques and Technologies Used:**
1. **Spring Boot Framework:** The application is built using Spring Boot, which simplifies Java development with features like auto-configuration, dependency injection, and a built-in web server.

2. **Spring MVC:** This was used to develop REST APIs. Each controller, such as ProductController, OrderController, etc., maps HTTP requests (GET, POST, PUT, DELETE) to methods.

3. **JWT (JSON Web Token) Authentication:**

> * **Custom JWT Handling:** The app includes a JwtAuthenticationFilter to handle JWT authentication and a JwtIssuer to issue JWT tokens. It ensures that users accessing secured routes are authenticated using their tokens.
> * **Security Configuration:** WebSecurityConfig defines security filters and grants access control based on user roles like ADMIN and USER.

4. **DTO (Data Transfer Object) Pattern:**
> * The project utilizes DTOs to decouple the domain model from API requests and responses. For example, ProductDTO, UserDTO, and OrderDTO are used in place of entities when returning data to the client.
> * Converters: Custom converters like ProductConverter and CategoryConverter handle the transformation between entities and DTOs.

5. **Exception Handling:** The application uses GlobalExceptionHandler to handle various exceptions like ResourceNotFoundException and illegal argument exceptions. This ensures that meaningful error messages are sent to the client.

6. **Repository Layer:** The repository interfaces, such as ProductRepository, UserRepository, and OrderRepository, extend JpaRepository to perform database operations. Spring Data JPA simplifies CRUD operations without the need to write boilerplate SQL queries.

7. **Role-Based Access Control (RBAC):**
> * The system uses Spring Security to restrict access to certain API endpoints. For instance, only users with the ADMIN role can access certain endpoints.
> * User roles are handled using an enumeration, Role, which implements GrantedAuthority.




***
### **Endpoints List:**
Here’s a summary of all the API endpoints:

**AuthController:**
* **POST** /auth/login
> * Description: Authenticates a user and returns a JWT token.

**CategoryController:**
* **GET** /api/categories
> * Description: Get all categories.
* **GET** /api/categories/{id}
> * Description: Get category by ID.
* **POST** /api/categories
> * Description: Create a new category.
* **PUT** /api/categories/{id}
> * Description: Update a category.
* **DELETE** /api/categories/{id}
> * Description: Delete a category.

**DeliveryController:**
* **GET** /api/delivery/{orderId}
> * Description: Get delivery by order ID.
* **POST** /api/delivery
> * Description: Create or update delivery info.
* **PATCH** /api/delivery/{orderId}/status
> * Description: Update delivery status.
* **DELETE** /api/delivery/{orderId}
> * Description: Delete delivery by order ID.

**OrderBasketController:**
* **GET** /api/order-baskets
> * Description: Get all order baskets.
* **GET** /api/order-baskets/{id}
> * Description: Get order basket by ID.
* **POST** /api/order-baskets
> * Description: Create a new order basket.
* **PUT** /api/order-baskets/{id}
> * Description: Update an order basket.
* **DELETE** /api/order-baskets/{id}
> * Description: Delete an order basket by ID.

**OrderController:**
* **GET** /api/orders
> * Description: Get all orders.
* **GET** /api/orders/{id}
> * Description: Get order by ID.
* **POST** /api/orders
> * Description: Create a new order.
* **PUT** /api/orders/{id}
> * Description: Update an order.
* **DELETE** /api/orders/{id}
> * Description: Delete an order by ID.

**ProductController:**
* **GET** /api/products
> * Description: Get all products.
* **GET** /api/products/{id}
> * Description: Get product by ID.
* **POST** /api/products
> * Description: Create a new product.
* **PUT** /api/products/{id}
> * Description: Update a product.
* **DELETE** /api/products/{id}
> * Description: Delete a product by ID.

**UserController:**
* **GET** /api/users
> * Description: Get all users.
* **GET** /api/users/{id}
> * Description: Get user by ID.
* **GET** /api/users/email/{email}
> * Description: Get user by email.
* **POST** /api/users
> * Description: Create a new user.
* **PUT** /api/users/{id}
> * Description: Update user by ID.
* **DELETE** /api/users/{id}
> * Description: Delete user by ID.

**UserInfoController:**
* **GET** /api/user-info/{userId}
> * Description: Get user info by user ID.
* **POST** /api/user-info
> * Description: Create or update user info.
* **DELETE** /api/user-info/{userId}
> * Description: Delete user info by user ID.

**VendorController:**
* **GET** /api/vendors
> * Description: Get all vendors.
* **GET** /api/vendors/{id}
> * Description: Get vendor by ID.
* **POST** /api/vendors
> * Description: Create a new vendor.
* **PUT** /api/vendors/{id}
> * Description: Update a vendor.
* **DELETE** /api/vendors/{id}
> * Description: Delete vendor by ID.### 