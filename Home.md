<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🛒 AmarTech – E-Commerce System</h1>
<p><strong>Welcome to the official wiki of AmarTech – a full-featured E-Commerce web application developed for Learnathon 3.0!</strong></p>
<h2>🚀 Project Overview</h2>
<p><strong>AmarTech</strong> is a web-based E-Commerce platform built using <strong>ASP.NET Core MVC</strong> with <strong>Clean Architecture</strong> principles. It enables seamless online shopping experiences for customers and provides an intuitive admin interface for store management. The system includes secure user authentication, product management, order processing, Stripe-based payments, and a dashboard for admins.</p>
<h2>🎯 Key Features</h2>
<p>✅ <strong>User Authentication</strong> – Register, log in, and manage user accounts securely<br>
✅ <strong>Product Management</strong> – Admins can add, edit, delete, and categorize products<br>
✅ <strong>Shopping Cart &amp; Checkout</strong> – Add products to the cart, apply discounts, and place orders<br>
✅ <strong>Order Tracking</strong> – Customers can view their order history and current status<br>
✅ <strong>Secure Payments</strong> – Integrated with <strong>Stripe</strong> for fast and safe transactions<br>
✅ <strong>Admin Dashboard</strong> – View user list, product inventory, and total order count</p>

## 🏗️ Technologies Used

- **ASP.NET Core MVC** – Web application framework.  
- **Entity Framework Core** – ORM for database interaction.  
- **ASP.NET Core Identity** – For authentication, authorization, and user management.  
- **Clean Architecture** – For maintainable and testable code structure.  
- **Bootstrap & CSS** – For responsive and modern UI design.  
- **JavaScript (JS)** – For dynamic client-side interactions.  
- **Stripe API** – Integrated payment gateway for secure transactions.  
- **Facebook OAuth** – (Partially implemented) for optional social login integration.
<h2>👨‍💻 Team Members and Mentor</h2>
<p><strong>Team: binary-brains</strong></p>

| Name                   | Role        | GitHub Profile                                     |
|------------------------|-------------|---------------------------------------------------|
| Md Emran Hossen        | Team Leader | [Md-EmranHossen](https://github.com/Md-EmranHossen) |
| Md Rifatul             | Member      | [md-rifatul](https://github.com/md-rifatul)         |
| FI Pranto              | Member      | [FI-Pranto](https://github.com/FI-Pranto)           |
| Mashrief Bin Zulfiquer | Mentor      | [mashrief](https://github.com/mashrief)             |


## 📁 Repository Structure

```
Src/
└── ECommerceSystem/
    ├── AmarTech.Application/
    │   ├── Contract/
    │   └── Services/
    │
    ├── AmarTech.Domain/
    │   └── Entities/
    │
    ├── AmarTech.Infrastructure/
    │   ├── Data/
    │   ├── DbInitializer/
    │   ├── Migrations/
    │   └── Repository/
    │
    ├── AmarTech.Web/
    │   ├── Areas/
    │   │   ├── Admin/
    │   │   │   ├── Controllers/
    │   │   │   └── Views/
    │   │   ├── Customer/
    │   │   │   ├── Controllers/
    │   │   │   └── Views/
    │   │   └── Identity/
    │   │       └── Pages/
    │   ├── Views/
    │   ├── wwwroot/
    │   └── Properties/
    │
    ├── AmarTech.Test/
    │   ├── ControllerTests/
    │   ├── RepositoryTests/
    │   └── ServiceTests/
    │
    └── ECommerceSystem.sln
```

<h2>📌 How to Get Started</h2>
<p>1️⃣ Clone the repository</p>
<pre><code class="language-bash">git clone https://github.com/Learnathon-By-Geeky-Solutions/binary-brains.git
</code></pre>
<p>2️⃣ Set up the backend (ASP.NET Core MVC)<br>
3️⃣ Configure the SQL Server database<br>
4️⃣ Run the project locally</p>
<p>🔧 For full setup instructions, see the <a href="https://github.com/Learnathon-By-Geeky-Solutions/binary-brains/wiki/installation-guide">Installation Guide</a>.</p>
<h2>📜 Documentation Links</h2>
<p>📖 <a href="https://github.com/Learnathon-By-Geeky-Solutions/binary-brains/wiki/installation-guide">Installation Guide</a><br>
📖 <a href="https://github.com/Learnathon-By-Geeky-Solutions/binary-brains/wiki/api-documentation">API Documentation</a><br>
📖 <a href="https://github.com/Learnathon-By-Geeky-Solutions/binary-brains/wiki/database-design">Database Design</a><br>
📖 <a href="https://github.com/Learnathon-By-Geeky-Solutions/binary-brains/wiki/ui-ux-design">UI/UX Design</a></p></body></html><!--EndFragment-->
</body>
</html>