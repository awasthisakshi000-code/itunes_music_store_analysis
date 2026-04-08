# 🎵 iTunes Music Store Analysis

![SQL](https://img.shields.io/badge/SQL-MySQL-orange) 
![PowerBI](https://img.shields.io/badge/Dashboard-PowerBI-yellow) 
![Database](https://img.shields.io/badge/Database-Chinook-purple) ![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

------------------------------------------------------------------------

## 📌 Project Overview

This project performs a comprehensive analysis of the **Chinook Database** — a widely used sample database representing a digital music store similar to iTunes.

Using **15 SQL queries** and an interactive **Power BI dashboard**, the project uncovers key business insights around customer behavior, revenue trends, artist popularity, genre preferences, and employee performance across multiple countries.

------------------------------------------------------------------------

## 🎯 Objectives

-   Identify the best customers and top spending countries
-   Analyze revenue trends across years and regions
-   Discover the most popular artists, songs, and genres
-   Understand music preferences by country
-   Evaluate employee performance by customer sales

------------------------------------------------------------------------

## 📂 Dataset

This project uses the **Chinook Database** — a widely used sample database that represents a digital music store similar to iTunes.

The database contains information about: - Artists, Albums, and Tracks - Customers and Employees - Invoices and Purchase History - Music Genres, Media Types and Playlists

📥 Dataset source: [dataset](dataset) [Chinook Database](https://github.com/lerocha/chinook-database)

------------------------------------------------------------------------

## 📊 Dashboard Overview

### iTunes Music Store Dashboard

![Dashboard](dashboard/bi_dashboard.png)

**Key KPIs:**

| **Metric**        | **Value** |
|-------------------|-----------|
| 🎵 Total Songs    | 4K        |
| ▶️ Total Plays    | 2K        |
| 💰 Total Revenue  | \$2.33K   |
| 💿 Total Albums   | 347       |
| 💲Avg. Unit Price | \$1.04    |

------------------------------------------------------------------------

**\### 📌 Dashboard Highlights**

-   🌍 **Top Countries by Revenue** — USA leads with **523 invoices**
-   👨‍💼 **Top Employees by Customer Sales** — Jane is **#1**
-   🎸 **Top 10 Artists by Number of Tracks** — Iron Maiden leads with **213 tracks**
-   📈 **Revenue Over Years** — Covers **2021 to 2025**
-   🎵 **Revenue Share by Genre** — Rock dominates at **46.16%**

## - 🎧 **Most Popular Playlists** — Music playlist is **#1**❓ Business Questions, Queries & Results

### Q1. Who is the best customer?

*The customer who has spent the most money*

``` sql
SELECT 
    c.CustomerId,
    CONCAT(c.FirstName, ' ', c.LastName) AS customer_name,
    ROUND(SUM(i.Total), 2) AS total_spent
FROM customer c
JOIN invoice i 
    ON c.CustomerId = i.CustomerId
GROUP BY c.CustomerId
ORDER BY total_spent DESC
LIMIT 1;
```

**Result:**

| Customer Id | Customer Name | Total Spent |
|-------------|---------------|-------------|
| 6           | Helena Holý   | \$49.62     |

> 💡 **Helena Holý** is the best customer with a total spend of **\$49.62**

------------------------------------------------------------------------

### Q2. Which city has the best customers?

*Best city for a promotional Music Festival*

``` sql
SELECT 
    BillingCity,
    ROUND(SUM(Total), 2) AS Total_Revenue
FROM invoice
GROUP BY BillingCity
ORDER BY Total_Revenue DESC
LIMIT 1;
```

**Result:**

| **Billing City** | **Total Revenue** |
|------------------|-------------------|
| Prague           | \$90.24           |

> 💡 **Prague** is the best city to host a Music Festival with the highest total revenue of **\$90.24**

------------------------------------------------------------------------

### Q3. What are the top 3 values of total invoice?

``` sql
SELECT 
    InvoiceId,
    Total
FROM invoice
ORDER BY Total DESC
LIMIT 3;
```

> 💡 Run this query in MySQL Workbench to see the top 3 invoice values

------------------------------------------------------------------------

### Q4. Which countries have the most invoices?

``` sql
SELECT 
    BillingCountry,
    COUNT(InvoiceId) AS Total_Invoices
FROM invoice
GROUP BY BillingCountry
ORDER BY Total_Invoices DESC;
```

> 💡 Run this query to see invoice counts by country

------------------------------------------------------------------------

### Q5. Who is the senior most employee based on job title?

``` sql
SELECT 
    EmployeeID,
    CONCAT(FirstName, ' ', LastName) AS Employee_Name,
    Title, BirthDate
FROM employee
ORDER BY Birthdate DESC
LIMIT 1;
```

> 💡 Run this query to find the most senior employee

------------------------------------------------------------------------

### Q6. Most popular countries for music purchases

``` sql
SELECT 
    BillingCountry,
    COUNT(InvoiceId) AS TotalInvoices,
    SUM(Total) AS TotalRevenue
FROM Invoice
GROUP BY BillingCountry
ORDER BY TotalRevenue DESC;
```

**Result:**

| **Country**    | **Total Invoices** | **Total Revenue** |
|----------------|--------------------|-------------------|
| USA            | 91                 | \$523.06          |
| Canada         | 56                 | \$303.96          |
| France         | 35                 | \$195.10          |
| Brazil         | 35                 | \$190.10          |
| Germany        | 28                 | \$156.48          |
| United Kingdom | 21                 | \$112.86          |
| Czech Republic | 14                 | \$90.24           |
| Portugal       | 14                 | \$77.24           |
| India          | 13                 | \$75.26           |
| Chile          | 7                  | \$46.62           |

> 💡 **USA dominates** with 91 invoices and \$523.06 in revenue — more than double of second-placed Canada

------------------------------------------------------------------------

### Q7. What are the average prices of different types of music?

``` sql
SELECT 
    MT.Name AS MediaType,
    ROUND(AVG(T.UnitPrice), 2) AS AvgPrice
FROM Track T
JOIN MediaType MT ON T.MediaTypeId = MT.MediaTypeId
GROUP BY MT.MediaTypeId
ORDER BY AvgPrice DESC;
```

> 💡 Run this query to see average prices by media type

------------------------------------------------------------------------

### Q8. Which is the most popular song?

``` sql
SELECT 
    T.Name AS SongName,
    SUM(IL.Quantity) AS TotalSold
FROM InvoiceLine IL
JOIN Track T ON IL.TrackId = T.TrackId
GROUP BY T.TrackId
ORDER BY TotalSold DESC
LIMIT 1;
```

**Result:**

| **Song Name**     | **Total Sold** |
|-------------------|----------------|
| Balls to the Wall | 2              |

> 💡 **"Balls to the Wall"** is the most purchased track in the store

------------------------------------------------------------------------

### Q9. Who are the most popular artists?

``` sql
SELECT 
    AR.Name AS ArtistName,
    SUM(IL.Quantity) AS TotalTracksSold
FROM InvoiceLine IL
JOIN Track T ON IL.TrackId = T.TrackId
JOIN Album AL ON T.AlbumId = AL.AlbumId
JOIN Artist AR ON AL.ArtistId = AR.ArtistId
GROUP BY AR.ArtistId
ORDER BY TotalTracksSold DESC;
```

**Result:**

| **Artist Name**              | **Total Tracks Sold** |
|------------------------------|-----------------------|
| Iron Maiden                  | 140                   |
| U2                           | 107                   |
| Metallica                    | 91                    |
| Led Zeppelin                 | 87                    |
| Os Paralamas Do Sucesso      | 45                    |
| Deep Purple                  | 44                    |
| Faith No More                | 42                    |
| Lost                         | 41                    |
| Eric Clapton                 | 40                    |
| R.E.M.                       | 39                    |
| Queen                        | 37                    |
| Creedence Clearwater Revival | 37                    |
| Guns N' Roses                | 36                    |
| Titãs                        | 34                    |
| Green Day                    | 33                    |
| Pearl Jam                    | 32                    |
| Kiss                         | 31                    |
|                              | Various Artists       |

> 💡 **Iron Maiden** leads with 140 tracks sold, followed by **U2** (107) and **Metallica** (91)

------------------------------------------------------------------------

### Q10. Top customer by spending in each country

``` sql
WITH CustomerCountrySpend AS (
    SELECT 
        I.BillingCountry,
        C.CustomerId,
        CONCAT(C.FirstName, ' ', C.LastName) AS CustomerName,
        SUM(I.Total) AS TotalSpent
    FROM Invoice I
    JOIN Customer C ON I.CustomerId = C.CustomerId
    GROUP BY I.BillingCountry, C.CustomerId
),
MaxSpend AS (
    SELECT 
        BillingCountry,
        MAX(TotalSpent) AS MaxSpent
    FROM CustomerCountrySpend
    GROUP BY BillingCountry
)
SELECT 
    CCS.BillingCountry,
    CCS.CustomerName,
    CCS.TotalSpent
FROM CustomerCountrySpend CCS
JOIN MaxSpend MS
    ON CCS.BillingCountry = MS.BillingCountry
    AND CCS.TotalSpent = MS.MaxSpent
ORDER BY CCS.BillingCountry;
```

**Result:**

| **Country**    | **Customer Name**  | **Total Spent** |
|----------------|--------------------|-----------------|
| Argentina      | Diego Gutiérrez    | \$37.62         |
| Australia      | Mark Taylor        | \$37.62         |
| Austria        | Astrid Gruber      | \$42.62         |
| Belgium        | Daan Peeters       | \$37.62         |
| Brazil         | Luís Gonçalves     | \$39.62         |
| Canada         | François Tremblay  | \$39.62         |
| Chile          | Luis Rojas         | \$46.62         |
| Czech Republic | Helena Holý        | \$49.62         |
| Denmark        | Kara Nielsen       | \$37.62         |
| Finland        | Terhi Hämäläinen   | \$41.62         |
| France         | Isabelle Mercier   | \$40.62         |
| Germany        | Fynn Zimmermann    | \$43.62         |
| Hungary        | Ladislav Kovács    | \$45.62         |
| India          | Manoj Pareek       | \$38.62         |
| Ireland        | Hugh O'Reilly      | \$45.62         |
| Italy          | Lucas Mancini      | \$37.62         |
| Netherlands    | Johannes Van de... | \$40.62         |
| Norway         | Bjørn Hansen       | \$39.62         |

> 💡 **Helena Holý** (Czech Republic) is the highest spending customer globally at **\$49.62**

------------------------------------------------------------------------

### Q11. Most popular music genre for each country

``` sql
WITH GenreSales AS (
    SELECT 
        I.BillingCountry,
        G.Name AS GenreName,
        SUM(IL.Quantity) AS TotalPurchases
    FROM Invoice I
    JOIN InvoiceLine IL ON I.InvoiceId = IL.InvoiceId
    JOIN Track T ON IL.TrackId = T.TrackId
    JOIN Genre G ON T.GenreId = G.GenreId
    GROUP BY I.BillingCountry, G.GenreId
),
MaxSales AS (
    SELECT 
        BillingCountry,
        MAX(TotalPurchases) AS MaxPurchases
    FROM GenreSales
    GROUP BY BillingCountry
)
SELECT 
    GS.BillingCountry,
    GS.GenreName,
    GS.TotalPurchases
FROM GenreSales GS
JOIN MaxSales MS
    ON GS.BillingCountry = MS.BillingCountry
    AND GS.TotalPurchases = MS.MaxPurchases
ORDER BY GS.BillingCountry;
```

**Result:**

| **Country**    | **Top Genre**             | **Total Purchases** |
|----------------|---------------------------|---------------------|
| Argentina      | Rock / Alternative & Punk | 9 (tie)             |
| Australia      | Rock                      | 22                  |
| Austria        | Rock                      | 15                  |
| Belgium        | Rock                      | 21                  |
| Brazil         | Rock                      | 81                  |
| Canada         | Rock                      | 107                 |
| Chile          | Rock                      | 9                   |
| Czech Republic | Rock                      | 25                  |
| Denmark        | Rock                      | 21                  |
| Finland        | Rock                      | 18                  |
| France         | Rock                      | 65                  |
| Germany        | Rock                      | 62                  |
| Hungary        | Rock                      | 11                  |
| India          | Rock                      | 25                  |
| Ireland        | Rock                      | 12                  |
| Italy          | Rock                      | 18                  |
| Netherlands    | Rock                      | 18                  |

> 💡 **Rock is the globally dominant genre** — #1 in almost every country. Canada leads Rock purchases with 107, followed by Brazil (81)

------------------------------------------------------------------------

### Q12. Amount spent by each customer on each artist

``` sql
SELECT 
    CONCAT(C.FirstName, ' ', C.LastName) AS CustomerName,
    AR.Name AS ArtistName,
    ROUND(SUM(IL.UnitPrice * IL.Quantity), 2) AS TotalSpent
FROM Customer C
JOIN Invoice I ON C.CustomerId = I.CustomerId
JOIN InvoiceLine IL ON I.InvoiceId = IL.InvoiceId
JOIN Track T ON IL.TrackId = T.TrackId
JOIN Album AL ON T.AlbumId = AL.AlbumId
JOIN Artist AR ON AL.ArtistId = AR.ArtistId
GROUP BY C.CustomerId, AR.ArtistId
ORDER BY TotalSpent DESC;
```

> 💡 Run this query to see full customer-artist spending breakdown

------------------------------------------------------------------------

### Q13. Tracks longer than average song length

``` sql
SELECT 
    Name,
    Milliseconds
FROM Track
WHERE Milliseconds > (
    SELECT AVG(Milliseconds) FROM Track
)
ORDER BY Milliseconds DESC;
```

> 💡 Run this query to see all tracks longer than the average song length, ordered from longest to shortest

------------------------------------------------------------------------

### Q14. Top 10 Rock Bands by track count

``` sql
SELECT 
    AR.Name AS ArtistName, 
    COUNT(T.TrackId) AS TotalRockTracks
FROM Artist AR
JOIN Album AL ON AR.ArtistId = AL.ArtistId
JOIN Track T ON AL.AlbumId = T.AlbumId
JOIN Genre G ON T.GenreId = G.GenreId
WHERE G.Name = 'Rock'
GROUP BY AR.ArtistId
ORDER BY TotalRockTracks DESC
LIMIT 10;
```

**Result:**

| **Artist Name**              | **Total Rock Tracks** |
|------------------------------|-----------------------|
| Led Zeppelin                 | 114                   |
| U2                           | 112                   |
| Deep Purple                  | 92                    |
| Iron Maiden                  | 81                    |
| Pearl Jam                    | 54                    |
| Van Halen                    | 52                    |
| Queen                        | 45                    |
| The Rolling Stones           | 41                    |
| Creedence Clearwater Revival | 40                    |
| Kiss                         | 35                    |

> 💡 **Led Zeppelin** leads with 114 rock tracks, closely followed by **U2** (112) and **Deep Purple** (92)

------------------------------------------------------------------------

### Q15. Rock Music listeners email list

``` sql
SELECT DISTINCT
    C.Email,
    C.FirstName,
    C.LastName,
    G.Name AS Genre
FROM Customer C
JOIN Invoice I ON C.CustomerId = I.CustomerId
JOIN InvoiceLine IL ON I.InvoiceId = IL.InvoiceId
JOIN Track T ON IL.TrackId = T.TrackId
JOIN Genre G ON T.GenreId = G.GenreId
WHERE G.Name = 'Rock'
ORDER BY C.Email ASC;
```

> 💡 Run this query to get the complete alphabetical list of all Rock music listeners with their contact details

------------------------------------------------------------------------

## 🔍 Overall Key Insights

-   🇺🇸 **USA** is the #1 market with \$523.06 revenue and 91 invoices
-   🏙️ **Prague** is the best city for a Music Festival promotion
-   🎸 **Rock** is the globally dominant genre across almost all countries
-   🎤 **Iron Maiden** is the most popular artist by tracks sold (140)
-   🎵 **Led Zeppelin** has the most Rock tracks in the database (114)
-   👤 **Helena Holý** from Czech Republic is the best overall customer
-   🎧 **"Balls to the Wall"** is the single most purchased track
-   💰 **Jane** is the top performing employee by customer sales

------------------------------------------------------------------------

## 🛠 Tools & Technologies

| Tool             | Purpose                               |
|------------------|---------------------------------------|
| SQL (MySQL)      | Data extraction & 15 business queries |
| Power BI         | Interactive dashboard & visualization |
| Chinook Database | Digital music store dataset           |

------------------------------------------------------------------------

## 📦 Requirements

> 💻 **MySQL** — to run the SQL queries Download from [mysql.com](https:%20/www.mysql.com)

> 📊 **Power BI Desktop** — to open the `.pbix` file Download from [Microsoft Power BI](https://powerbi.microsoft.com/desktop)

------------------------------------------------------------------------

## 📁 Project Structure

```         
itunes-music-store-analysis/
│
├── 📂 Dataset/
│   └── album.csv
│   └── artist.csv
│   └── customer.csv
│   └── employee.csv
│   └── genre.csv
│   └── invoice.csv
│   └── invoice_line.csv
│   └── media_type.csv
│   └── playlist.csv
│   └── playlist_track.csv
│   └── track.csv
│
├── 📂 dashboard/
│   └── bi_dashboard.png
|   └──dashboard.pbix
│
├── 🗄sql_queries.sql
│
└── README.md
```

------------------------------------------------------------------------

## ▶ How to Run

### SQL Queries

``` bash
# Step 1 — Import Chinook dataset or import .csv files into MySQL Workbench
# Step 2 — Open sql_queries.sql in MySQL Workbench
# Step 3 — Run queries one by one or all at once
```

### Power BI Dashboard

``` bash
# Step 1 — Open dashboard.pbix in Power BI Desktop
# Step 2 — Refresh data source if needed
# Step 3 — Explore the interactive dashboard
```

------------------------------------------------------------------------

## 🙋‍♀️ About Me

**Sakshi Awasthi** — Data Analyst Intern at Labmentrix

Passionate about turning raw data into meaningful business insights.

📧 Connect with me on [LinkedIn](https://www.linkedin.com/in/sakshiawasthi000/) \| [Email](awasthi.sakshi000@gmail.com)

------------------------------------------------------------------------

## ⭐ If you found this project useful, give it a star!
