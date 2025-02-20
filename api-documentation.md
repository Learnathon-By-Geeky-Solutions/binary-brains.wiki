# API Design


<h1 align="center">API Operations </h1>  

### Product
- **Add Product**: Create a new product  
  - **Endpoint**: `POST /Product/AddProduct`  
  - **Description**: Adds a new product to the database.  

- **Get All Products by Category ID**: Retrieve all products in a specific category  
  - **Endpoint**: `GET /Product/GetAllProductsByCategory/{categoryId}`  
  - **Description**: Fetches all products that belong to a given category.  

- **Get All Products**: Retrieve all products  
  - **Endpoint**: `GET /Product/GetAllProducts`  
  - **Description**: Fetches all products available in the database.  

- **Update Product**: Modify product details  
  - **Endpoint**: `PUT /Product/UpdateProduct/{id}`  
  - **Description**: Updates the details of an existing product.  

- **Delete Product**: Remove a product  
  - **Endpoint**: `DELETE /Product/DeleteProduct/{id}`  
  - **Description**: Deletes a product from the database.  

- **Get Product by ID**: Retrieve details of a specific product  
  - **Endpoint**: `GET /Product/GetProductById/{id}`  
  - **Description**: Fetches details of a product using its unique identifier.  

### User
- **Add User**: Create a new user  
  - **Endpoint**: `POST /User/AddUser`  
  - **Description**: Adds a new user to the platform.  

- **Update User**: Modify user details  
  - **Endpoint**: `PUT /User/UpdateUser/{id}`  
  - **Description**: Updates information about an existing user.  

- **Delete User**: Remove a user  
  - **Endpoint**: `DELETE /User/DeleteUser/{id}`  
  - **Description**: Deletes a user account.  

- **Get User by ID**: Retrieve details of a specific user  
  - **Endpoint**: `GET /User/GetUserById/{id}`  
  - **Description**: Fetches details of a user using their unique identifier.  

- **Get All Users**: Retrieve all users  
  - **Endpoint**: `GET /User/GetAllUsers`  
  - **Description**: Fetches details of all registered users.  

### Address
- **Add Address**: Create a new address for a user  
  - **Endpoint**: `POST /Address/AddAddress`  
  - **Description**: Adds a new address linked to a user.  

- **Update Address**: Modify address details  
  - **Endpoint**: `PUT /Address/UpdateAddress/{id}`  
  - **Description**: Updates information about an existing address.  

- **Delete Address**: Remove an address  
  - **Endpoint**: `DELETE /Address/DeleteAddress/{id}`  
  - **Description**: Deletes an address.  

- **Get All Addresses by User ID**: Retrieve all addresses linked to a user  
  - **Endpoint**: `GET /Address/GetAllAddressesByUserId/{userId}`  
  - **Description**: Fetches all addresses associated with a specific user.  

### Category
- **Add Category**: Create a new category  
  - **Endpoint**: `POST /Category/AddCategory`  
  - **Description**: Adds a new category to the database.  

- **Get All Categories**: Retrieve all categories  
  - **Endpoint**: `GET /Category/GetAllCategories`  
  - **Description**: Fetches all categories available in the database.  

- **Update Category**: Modify category details  
  - **Endpoint**: `PUT /Category/UpdateCategory/{id}`  
  - **Description**: Updates information about an existing category.  

- **Delete Category**: Remove a category  
  - **Endpoint**: `DELETE /Category/DeleteCategory/{id}`  
  - **Description**: Deletes a category.  

### UOM (Unit of Measurement)
- **Add UOM**: Create a new unit of measurement  
  - **Endpoint**: `POST /UOM/AddUOM`  
  - **Description**: Adds a new unit of measurement to the system.  

- **Update UOM**: Modify unit details  
  - **Endpoint**: `PUT /UOM/UpdateUOM/{id}`  
  - **Description**: Updates information about an existing unit.  

- **Delete UOM**: Remove a unit  
  - **Endpoint**: `DELETE /UOM/DeleteUOM/{id}`  
  - **Description**: Deletes a unit of measurement from the system.  

- **Get All UOMs**: Retrieve all units  
  - **Endpoint**: `GET /UOM/GetAllUOMs`  
  - **Description**: Fetches all units of measurement available in the system.  

### Order
- **Add Order**: Create a new order  
  - **Endpoint**: `POST /Order/AddOrder`  
  - **Description**: Creates a new order in the system.  

- **Get Order by User ID**: Retrieve orders linked to a specific user  
  - **Endpoint**: `GET /Order/GetOrdersByUserId/{userId}`  
  - **Description**: Fetches all orders placed by a specific user.  

- **Get All Orders**: Retrieve all orders  
  - **Endpoint**: `GET /Order/GetAllOrders`  
  - **Description**: Fetches all orders available in the database.  

- **Update Order**: Modify order details  
  - **Endpoint**: `PUT /Order/UpdateOrder/{id}`  
  - **Description**: Updates information about an existing order.  

---

<h1 align="center">Business Logic </h1> 

### Product Controller
- Validate input data (e.g., product name, description, price, stock quantity).
- Only Admin users can add, update, and delete products.
- Pagination should be implemented for large sets of products.

### User Controller
- Validate user details (email, phone number, role assignment).
- Admin users manage roles and can delete user accounts.
- Users can only update their own profile information.

### Address Controller
- Users can only add and manage their own addresses.
- Admins can manage addresses for all users.

### Category Controller
- Only Admin users can add, update, and delete categories.
- Categories cannot be deleted if linked to products.

### Order Controller
- Users can place orders based on their cart items.
- Admin users can manage order updates.

---

## Controllers Summary  
- **Product Controller**: Add, Get, Update, Delete Products  
- **User Controller**: Add, Update, Delete, Get Users  
- **Address Controller**: Add, Update, Delete Addresses  
- **Category Controller**: Add, Get, Update, Delete Categories  
- **Order Controller**: Add, Get, Update Orders  
- **Cart Controller**: Add, Update, Delete Cart Items  
- **OrderProduct Controller**: Add, Get, Update, Delete Order Products  
