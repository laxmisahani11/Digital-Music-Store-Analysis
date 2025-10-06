#🎵 Digital-Music-Store-Analysis

📖 Overview
The **Digital Music Store Analysis** project models a digital music store using SQL.  
It includes SQL scripts for database creation, analytical queries, and schema diagrams to visualize relationships between tables.

This project helps in learning and practicing key SQL concepts such as **joins**, **aggregations**, **subqueries**, and **data analysis** for business insights.

🗂️ Project Structure

📦 Digital_Music_Store_Analysis
├── sql/
│   ├── Music_Store_database.sql
│   ├── Music_Store_Query.sql
│   └── Create_Tables_Query.txt
│
├── documents/     
│   └── Music Store Analysis-Questions.pdf
│
└── diagrams/      
├── MusicDatabaseSchema.png
└── schema_diagram.png

 🧩 Database Schema
The database consists of the following main tables:
- **Artist**
- **Album**
- **Genre**
- **Media_Type**
- **Track**
- **Playlist**
- **Playlist_Track**
- **Customer**
- **Employee**
- **Invoice**
- **Invoice_Line**

 🧱 How to Use

 1️⃣ Create the Database
Run the `Music_Store_database.sql` script to create and populate the database with all tables and relationships.

 2️⃣ Run Queries
Use the `Music_Store_Query.sql` file to execute pre-written SQL queries that answer business-related questions, such as:
- Top-selling artists  
- Most popular genres  
- Highest-spending customers  
- Sales by country  

 3️⃣ Explore the Schema
Check the `/diagrams` folder to view `schema_diagram.png` or `MusicDatabaseSchema.png` for understanding table relationships and foreign keys.

🧰 Tools Used
SQLite / MySQL / PostgreSQL (any SQL database)
 DB Browser for SQLite or MySQL Workbench
 Draw.io / Lucidchart for ER diagram creation
 VS Code for SQL script editing


 📊 Example Query
```sql
-- Find top 5 customers by total spending
SELECT c.FirstName, c.LastName, SUM(i.Total) AS TotalSpent
FROM customer c
JOIN invoice i ON c.CustomerId = i.CustomerId
GROUP BY c.CustomerId
ORDER BY TotalSpent DESC
LIMIT 5;

🧠 Learning Outcomes

* Understanding relational database design
* Writing and optimizing SQL queries
* Using joins, group functions, and subqueries
* Performing analytical queries to extract insights

👩‍💻 Author

Lakshmi Sahani
📍 Mumbai, Maharashtra
📧 [sahanilaksmi2004@gmail.com](mailto:sahanilaksmi2004@gmail.com)
🔗 [GitHub](https://github.com/laxmisahani11) | [LinkedIn](https://linkedin.com/in/lakshmisahani11)

