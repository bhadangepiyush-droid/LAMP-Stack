# LAMP Stack Student App on AWS EC2

A dynamic web application hosted on an **AWS EC2** instance using the **LAMP stack** (Linux, Apache, MySQL/MariaDB, PHP). The app has a web form that saves student names to a database and displays them live on the page.

![Architecture](screenshots/architecture.png)

## Table of Contents

- [What is the LAMP Stack?](#what-is-the-lamp-stack)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Setup Guide](#setup-guide)
- [Screenshots](#screenshots)
- [Security Notes](#security-notes)
- [Future Improvements](#future-improvements)
- [Author](#author)

## What is the LAMP Stack?

LAMP is an open-source software bundle used to build, host and run dynamic websites and web applications.

| Component | Role |
| --- | --- |
| **Linux** | Operating system that forms the base layer of the server |
| **Apache** | HTTP web server that receives browser requests and serves web files |
| **MySQL / MariaDB** | Relational database that stores and retrieves application data |
| **PHP** | Server-side language that runs logic, queries the database and generates HTML |

## Features

- Deployed on **two operating systems**, Ubuntu and Amazon Linux 2023, to compare `apt` and `dnf` workflows
- PHP to database connection (connect, query, print)
- Web form that inserts records into MySQL and shows them in real time
- **Prepared statements** to prevent SQL injection
- **Output escaping** with `htmlspecialchars()` to prevent XSS
- Dedicated database user with limited privileges instead of `root`
- Security group limited to ports **22 (SSH)** and **80 (HTTP)**

## Tech Stack

- AWS EC2 and Security Groups
- Ubuntu / Amazon Linux 2023
- Apache HTTP Server
- MariaDB / MySQL
- PHP

## Architecture

```
Browser  -->  Apache (web server)  -->  PHP (logic)  -->  MySQL / MariaDB (database)
              \_______________ all on one EC2 instance, on Linux _______________/
```

How a request flows:

1. The user's browser sends an HTTP request to the server.
2. **Apache** receives the request on **Linux** and passes `.php` files to **PHP**.
3. **PHP** runs the code, reads or writes data in **MySQL**, and builds the HTML response.
4. **Apache** sends the finished page back to the browser.

## Prerequisites

- An AWS account
- Basic comfort with the Linux terminal and SSH
- An EC2 key pair (`.pem` file)

## Setup Guide

### Step 1: Launch the EC2 instances

Launch **two** instances: one **Ubuntu** and one **Amazon Linux 2023**. Follow the guide on both.

- Security group: open **22 (SSH)** and **80 (HTTP)**
- Login user differs: `ubuntu` on Ubuntu, `ec2-user` on Amazon Linux
- Connect over SSH and confirm that `sudo` works

```bash
ssh -i your-key.pem ubuntu@<public-ip>      # Ubuntu
ssh -i your-key.pem ec2-user@<public-ip>    # Amazon Linux
```

### Step 2: Install LAMP

The steps are identical on both systems. Only the package names differ.

| | Ubuntu | Amazon Linux 2023 |
| --- | --- | --- |
| Update | `sudo apt update` | `sudo dnf update -y` |
| Apache | `sudo apt install -y apache2` | `sudo dnf install -y httpd` |
| PHP | `sudo apt install -y php libapache2-mod-php php-mysql` | `sudo dnf install -y php php-mysqlnd` |
| Database | `sudo apt install -y mysql-server` | `sudo dnf install -y mariadb105-server` |
| Start services | `sudo systemctl enable --now apache2 mysql` | `sudo systemctl enable --now httpd mariadb` |

### Step 3: Verify Apache

Open `http://<public-ip>/` in your browser. You should see the default Apache page.

### Step 4: Test PHP

```bash
echo "<?php phpinfo(); ?>" | sudo tee /var/www/html/info.php
```

Open `http://<public-ip>/info.php`. Apache saw a `.php` file, handed it to PHP, and PHP returned HTML.

Then **delete it**, because it exposes server details:

```bash
sudo rm /var/www/html/info.php
```

### Step 5: Create the database

Enter the database shell with `sudo mysql`, then run:

```sql
CREATE DATABASE demo;
USE demo;
CREATE TABLE students (id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(50));
INSERT INTO students (name) VALUES ('Rahul'), ('Priya');
SELECT * FROM students;
```

Think of it like a spreadsheet: database = file, table = sheet, row = a record.

Create a dedicated user for PHP (replace the password with your own strong one):

```sql
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'YOUR_STRONG_PASSWORD';
GRANT ALL ON demo.* TO 'appuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### Step 6: Connect PHP to the database

Create `/var/www/html/index.php`:

```bash
sudo nano /var/www/html/index.php
```

```php
<?php
$conn = new mysqli("localhost", "appuser", "YOUR_STRONG_PASSWORD", "demo");
if ($conn->connect_error) { die("Connection failed"); }

$result = $conn->query("SELECT name FROM students");
while ($row = $result->fetch_assoc()) {
    echo $row['name'] . "<br>";
}
?>
```

The page does three things: **connect, query, print**. Open `http://<public-ip>/` and you should see **Rahul** and **Priya**.

Try inserting a new row in MySQL and refreshing the page. It appears right away.

### Step 7: Web page with a form (GUI)

Create `/var/www/html/form.php`:

```bash
sudo nano /var/www/html/form.php
```

```php
<?php
$conn = new mysqli("localhost", "appuser", "YOUR_STRONG_PASSWORD", "demo");
if ($conn->connect_error) { die("Connection failed"); }

$message = "";
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $name = trim($_POST["name"]);
    if ($name != "") {
        $stmt = $conn->prepare("INSERT INTO students (name) VALUES (?)");
        $stmt->bind_param("s", $name);
        $stmt->execute();
        $message = "Saved: " . htmlspecialchars($name);
    } else {
        $message = "Please enter a name.";
    }
}
?>
<!DOCTYPE html>
<html>
<head><title>Student Form</title></head>
<body>
    <h2>Add a Student</h2>
    <form method="POST" action="form.php">
        <input type="text" name="name" placeholder="Enter name">
        <button type="submit">Submit</button>
    </form>
    <p><?php echo $message; ?></p>

    <h3>All Students</h3>
    <?php
    $result = $conn->query("SELECT id, name FROM students");
    while ($row = $result->fetch_assoc()) {
        echo $row["id"] . " - " . htmlspecialchars($row["name"]) . "<br>";
    }
    ?>
</body>
</html>
```

Open `http://<public-ip>/form.php`, type a name and submit. It appears in the list right away.

### Step 8: Verify in the database

```bash
sudo mysql -e "SELECT * FROM demo.students;"
```

This confirms the front end and the database are connected.

## Screenshots

| Add a Student form (`form.php`) | Data from the database (`index.php`) |
| --- | --- |
| ![Form](screenshots/form.png) | ![Index](screenshots/index.png) |

## Security Notes

- Never leave `info.php` (`phpinfo()`) on a public server.
- Never commit real database passwords to GitHub. Use placeholders or a config file listed in `.gitignore`.
- `GRANT ALL` on one database is fine for a demo. In production, grant only the privileges needed (for example `SELECT, INSERT`).
- This demo uses plain HTTP. Do not enter sensitive data without HTTPS.
- Stop or terminate the EC2 instance when you are done to avoid charges and exposure.

## Future Improvements

- Enable HTTPS with a free SSL certificate (Let's Encrypt)
- Move the database to **Amazon RDS**
- Attach an **Elastic IP** and a custom domain with Route 53
- Add edit and delete operations (full CRUD)
- Automate the setup with a user-data script or Terraform

## Author

**Piyush Bhadange**
- GitHub: [bhadangepiyush-droid](https://github.com/bhadangepiyush-droid)
- LinkedIn: [piyush-bhadange](https://www.linkedin.com/in/piyush-bhadange-a8a01328b)