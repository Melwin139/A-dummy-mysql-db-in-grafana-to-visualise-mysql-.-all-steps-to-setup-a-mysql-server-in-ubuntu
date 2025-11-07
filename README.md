
A dummy mysql db in grafana to visualise mysql . all steps to setup a mysql server in ubuntu


1. MySQL Server Setup (Ubuntu) 🐧
These steps assume you have a basic Ubuntu server or desktop environment.
1.1. Install MySQL Server

1.	Update package lists:
Bash
sudo apt update



## Screenshots 1

![App Screenshot](https://i.postimg.cc/0Q9DDNTS/Screenshot-2025-11-07-104424.png)


## Step 2

2.	Install the MySQL server package:
Bash
sudo apt install mysql-server
During installation, you may be prompted to set a root password.

## Screenshots 2

![App Screenshot](https://i.postimg.cc/ZqX6yPrr/Screenshot-2025-11-07-104607.png)
## Step 3

1.2. Secure Installation (Recommended)
Run the security script to improve the default security:
Bash
sudo mysql_secure_installation
Follow the prompts. It's safe to answer 'Y' to most questions.

## Screenshot 3

![App Screenshot](https://i.postimg.cc/bY5fSsMQ/Screenshot-2025-11-07-104959.png)


![App Screenshot](https://i.postimg.cc/5Nc1kX3N/Screenshot-2025-11-07-105119.png)
## Step 4

1.3. Create a Dummy Database and Table
1.	Log in to the MySQL client as root:
Bash
sudo mysql -u root -p

Enter the root password you set earlier

## Screenshot 3

![App Screenshot](https://i.postimg.cc/bY5fSsMQ/Screenshot-2025-11-07-104959.png)


![App Screenshot](https://i.postimg.cc/5Nc1kX3N/Screenshot-2025-11-07-105119.png)
## Screenshot 3

![App Screenshot](https://i.postimg.cc/bY5fSsMQ/Screenshot-2025-11-07-104959.png)


![App Screenshot](https://i.postimg.cc/5Nc1kX3N/Screenshot-2025-11-07-105119.png)
## Screenshot 3

![App Screenshot](https://i.postimg.cc/bY5fSsMQ/Screenshot-2025-11-07-104959.png)


![App Screenshot](https://i.postimg.cc/5Nc1kX3N/Screenshot-2025-11-07-105119.png)
## Screenshot 4

![App Screenshot](https://i.postimg.cc/wT3JFb0G/Screenshot-2025-11-07-105244.png)
## Step 5

2.	Create a database for Grafana:
SQL
CREATE DATABASE grafana_dummy_db;

## Screenshots 5

![App Screenshot](https://i.postimg.cc/W3h8rbFm/Screenshot-2025-11-07-105717.png)
## Step 6

3.	Use the new database and create a sample table:
SQL
USE grafana_dummy_db;

## Screenshot 6

![App Screenshot](https://i.postimg.cc/W3TjbCdR/Screenshot-2025-11-07-105556.png)



## Next step

CREATE TABLE hourly_metrics 

(

    id INT AUTO_INCREMENT PRIMARY KEY,
    time_sec INT NOT NULL,
    metric_value DECIMAL(10, 2) NOT NULL,
    server_name VARCHAR(50) NOT NULL
);

Note: Grafana's time-series visualizations often expect a column in seconds or milliseconds since the Unix epoch for time-based data

## Screenshot 6

![App Screenshot](https://i.postimg.cc/P5SF8739/Screenshot-2025-11-07-105910.png)

## Step7

SQL
INSERT INTO hourly_metrics (time_sec, metric_value, server_name) VALUES
(UNIX_TIMESTAMP() - 3600*3, 45.2, 'ServerA'),
(UNIX_TIMESTAMP() - 3600*3, 30.5, 'ServerB'),
(UNIX_TIMESTAMP() - 3600*2, 55.8, 'ServerA'),
(UNIX_TIMESTAMP() - 3600*2, 40.1, 'ServerB'),
(UNIX_TIMESTAMP() - 3600*1, 60.9, 'ServerA'),
(UNIX_TIMESTAMP() - 3600*1, 45.0, 'ServerB'),
(UNIX_TIMESTAMP(), 70.0, 'ServerA'),
(UNIX_TIMESTAMP(), 50.0, 'ServerB');

## SQL INSERT Image

![App Screenshot](https://i.postimg.cc/1trWsYq7/Screenshot-2025-11-07-110117.png)

## step 8

1.4. Create a Dedicated Grafana User
It's crucial to use a dedicated read-only user for Grafana for security.

1.	Create a user and grant only SELECT privileges:
SQL

CREATE USER 'grafana_user'@'localhost' IDENTIFIED BY 'YourSecurePassword';

## Screenshot 7

![App Screenshot](https://i.postimg.cc/13tRhLL6/Screenshot-2025-11-07-110442.png)


GRANT SELECT ON grafana_dummy_db.* TO 

'grafana_user'@'localhost';

FLUSH PRIVILEGES;

## GRANT SELECT ON Image

![App Screenshot](https://i.postimg.cc/L5MG91h2/Screenshot-2025-11-07-110608.png)

Replace YourSecurePassword with a strong password.

If Grafana is on a different machine, replace 'localhost' with the Grafana server's IP address 

(e.g., 'grafana_user'@'192.168.1.10').


## Step 9

2.	Exit the MySQL client:

SQL
EXIT;

## Next Step 2. Grafana Data Source Setup

2. Grafana Data Source Setup
These steps assume Grafana is already installed and running (default access is usually http://localhost:3000, user/pass: admin/admin on first login).

2.1. Add MySQL Data Source

1.	Log in to Grafana.

2.	Navigate to Connections (plug icon) $\rightarrow$ Data sources.

3.	Click Add new data source.

4.	Select MySQL.

5.	Configure the settings:
o	Name: MySQL Dummy DB (or similar)
o	Host: localhost:3306 (or the IP of the MySQL server)

o	Database: grafana_dummy_db
o	User: grafana_user
o	Password: Domain#123 (the one you created in step 1.4)

6.	Click Save & test. You should see a green box confirming the "Database Connection OK".

## Screenshot 9

![App Screenshot](https://i.postimg.cc/QCmhK3Bd/Screenshot-2025-11-07-111559.png)


## Screenshot 10

![App Screenshot](https://i.postimg.cc/P5mKW5X4/Screenshot-2025-11-07-111353.png)
## Screenshot 11

![App Screenshot](https://i.postimg.cc/cJkDH54y/Screenshot-2025-11-07-111501.png)
## Screenshot 12

![App Screenshot](https://i.postimg.cc/8zjfGy3T/Screenshot-2025-11-07-111906.png))
## Next 3. Create a Dashboard for Visualization

3.1. Create the Dashboard

1.	In the left-hand menu, click Dashboards $\rightarrow$ New Dashboard.

2.	Click Add visualization.

3.	In the Query editor, select your new MySQL Dummy DB data source.

## Screenshot 13

![App Screenshot](https://i.postimg.cc/8zjfGy3T/Screenshot-2025-11-07-111906.png)
## Screenshot 14


![App Screenshot](https://i.postimg.cc/PJ1s1kPD/Screenshot-2025-11-07-112116.png)

## Next Step 3.2. Add a Visualization Panel (Time-Series)

Use a query that aggregates the data over time for a time-series graph.

1.	Panel Query: Paste the following SQL query. This groups the data by the hour (since your data is hourly) and calculates the average metric_value.
SQL
SELECT

    $__timeGroupAlias(FROM_UNIXTIME(time_sec),$__interval),
    AVG(metric_value) AS "Avg Metric Value",
    server_name
FROM
    hourly_metrics
WHERE
    $__timeFilter(FROM_UNIXTIME(time_sec))


GROUP BY 1, 3

ORDER BY 1

2.	Query Options (below the query editor):

o	Format: Select Time series (this is usually the default and correct format).

3.	Visualization Settings (right sidebar):
o	Change the Visualization to Time series.

o	In the Legend section, ensure you see the two series: ServerA and ServerB.

o	In the Panel Options section, change the Title to Average Metric Value by Server.

4.	Click Apply to save the panel.

5.	Click the Save Dashboard icon (floppy disk) at the top and name it 'MySQL Dummy Metrics'.

## Screenshot 15

![App Screenshot](https://i.postimg.cc/VNwStYvD/Screenshot-2025-11-07-114415.png)
## Screenshot 16

![App Screenshot](https://i.postimg.cc/5y8yyTJ7/Whats-App-Image-2025-11-07-at-12-07-39-05bcec04.jpg)




                   