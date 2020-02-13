## Installation:

**For Windows User:**

Install Wamp

[Guide to Install Wamp](https://blog.templatetoaster.com/how-to-install-wamp/)

Place your PHP files ( User Management  files ) in the "www" folder located under the "wamp" folder on your C: drive

**For Windows, Mac and Linux:**

Install XAMPP

[Xampp](https://www.apachefriends.org/download.html)

Place your PHP files( User Management  files )in the "HTDocs" folder located under the "XAMMP" folder on your C: drive

## Database Setup:

[Database setup guide for XAMPP](https://blog.templatetoaster.com/xampp-phpmyadmin/)

[Database setup guide for WAMP](https://blog.templatetoaster.com/how-to-install-wamp/)

Create a Database named "weatherappusers"

Run or import the SQL script from User Management which will create a database name userlogin

If you have setup Wamp or Xampp on a different port then change the location of the database in the user management code:

For Ex: $db = mysqli_connect("http://localhost/phpmyadmin/server_databases.php?server=1", "root", "", "weatherappusers");


 

