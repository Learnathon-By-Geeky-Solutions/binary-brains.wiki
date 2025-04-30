
## **Controller Responsibilities – AmarTech System**

#### **1. UserController**
- Validates user registration and profile updates.
- Allows users to update their own profile only.
- Admins can assign roles and delete any user.
- Email and phone number must be validated.

#### **2. OrderController**
- Customers place orders using items from their cart.
- Admins can view and update all order statuses (e.g., confirmed, shipped, delivered).
- Provides order tracking for users.

#### **3. ProductController**
- Only Admin users can add, update, or delete products.
- Validates product data (name, description, price, stock).
- Supports pagination for listing large product sets.

#### **4. CategoryController**
- Only Admins can create, edit, and delete categories.
- Prevents deletion of categories linked to existing products.

#### **5. DashboardController**
- Displays overall statistics (total users, orders, sales, etc.).
- Typically used in the admin dashboard for quick system insights.

#### **6. CompanyController**
- Allows company registration.
- Supports company-specific features such as delayed payment requests and order history viewing.
- Admin can approve/reject company registrations.

#### **7. CartController**
- Users can add, update, or remove items in their cart.
- Validates stock availability before adding items.

#### **8. HomeController**
- Manages homepage and public product browsing.
- Allows access to featured items, categories, and product search.
