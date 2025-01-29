<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here’s a well-structured format for adding your database schema to your GitHub Wiki page:</p>
<hr>
<h1>Database Schema</h1>
<p>This document provides an overview of the database schema for the system, including tables, fields, and relationships.</p>
<h2>Tables and Fields</h2>
<h3>1. <strong>User</strong></h3>
<p>Stores user details, including roles and statuses.</p>

Field | Type | Description
-- | -- | --
id | INT (PK) | Unique identifier for the user
name | VARCHAR | Full name of the user
email | VARCHAR | Email address
phone | VARCHAR | Contact number
gender | ENUM | Gender of the user
role | ENUM | Role type (e.g., Admin, Customer)
isActive | BOOLEAN | Status of the user
CreatedBy | INT (FK) | ID of the creator
CreatedDate | TIMESTAMP | Timestamp of creation
updatedBy | INT (FK) | ID of the last updater
updatedDate | TIMESTAMP | Timestamp of last update


<hr>
<h2>Entity-Relationship Diagram</h2>
<p>(Upload an image of your ER diagram and link it here)<br>
<code inline="">![ER Diagram](https://github.com/your-repo/wiki/er-diagram.png)</code></p>
<hr>
<p>This structured format will make your GitHub Wiki page well-organized and easy to navigate. Let me know if you need further refinements! 🚀</p></body></html><!--EndFragment-->
</body>
</html>