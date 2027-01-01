# Chinook Music Store Analysis - IT Hunar Internship Week 3

**Intern:** Laraib Fatima  |  **Tools:** SQLite, sqliteonline.com

---

## Part 1: Summary & Business Insights (README.md)

### Business Questions and Answers
| # | Question | Answer (top rows) |
|---|---|---|
| 1 | Top countries by revenue | USA (523.06), Canada (303.96), France (195.10), Brazil (190.10), Germany (156.48), UK (112.86) |
| 2 | Top customers | Helena Holý - Czech Republic (49.62), Richard Cunningham - USA (47.62), Luis Rojas - Chile (46.62), Ladislav Kovács - Hungary (45.62), Hugh O'Reilly - Ireland (45.62) |
| 3 | Revenue by genre | Rock (826.65), Latin (382.14), Metal (261.36), Alternative & Punk (241.56), TV Shows (93.53) |
| 4 | Top artists | Iron Maiden (140), U2 (107), Metallica (91), Led Zeppelin (87), Os Paralamas Do Sucesso (45), Deep Purple (44) |
| 5 | Monthly trend | Started at 35.64 (2021-01) and held steady at 37.62 (2021-02 to 2021-06) |
| 6 | Sales by support agent | Jane Peacock (833.04), Margaret Park (775.40), Steve Johnson (720.16) |
| 7 | Customers with no Rock purchase | None (0 rows — every customer has bought at least one Rock track) |
| 8 | Top genre per country | Rock leads in most countries: Australia (21.78), Austria (14.85), Belgium (20.79), Brazil (80.19); Argentina is tied between Rock and Alternative & Punk (8.91) |

### 3 Key Insights
1. **Rock Dominates the Catalog:** Rock is by far the top genre at **826.65** (more than double Latin at **382.14**), leads in most countries, and **100% of customers** have purchased at least one Rock track.
2. **Top Revenue Markets & Artists:** USA (**523.06**) and Canada (**303.96**) generate the highest revenue, while Iron Maiden (**140** tracks), U2 (**107**), and Metallica (**91**) lead artist sales.
3. **Balanced Support Team:** Sales across the three support agents are closely distributed, with Jane Peacock leading at **833.04**, followed by Margaret Park (**775.40**) and Steve Johnson (**720.16**).

---

## Part 2: Main 8 SQL Queries (`chinook_analysis.sql`)

```sql
-- ============================================
-- Chinook Music Store Analysis
-- IT Hunar Internship - Week 3
-- Intern: Laraib Fatima
-- Tool: SQLite (sqliteonline.com)
-- ============================================

-- Q1. Top 10 countries by total revenue
SELECT 
    BillingCountry AS Country,
    ROUND(SUM(Total), 2) AS TotalRevenue
FROM Invoice
GROUP BY BillingCountry
ORDER BY TotalRevenue DESC
LIMIT 10;

-- Q2. Top 5 customers by lifetime spend
SELECT 
    c.CustomerId,
    c.FirstName || ' ' || c.LastName AS CustomerName,
    c.Country,
    ROUND(SUM(i.Total), 2) AS LifetimeSpend
FROM Customer c
JOIN Invoice i ON c.CustomerId = i.CustomerId
GROUP BY c.CustomerId, c.FirstName, c.LastName, c.Country
ORDER BY LifetimeSpend DESC
LIMIT 5;

-- Q3. Revenue by genre, highest first
SELECT 
    g.Name AS Genre,
    ROUND(SUM(il.UnitPrice * il.Quantity), 2) AS TotalRevenue
FROM InvoiceLine il
JOIN Track t ON il.TrackId = t.TrackId
JOIN Genre g ON t.GenreId = g.GenreId
GROUP BY g.GenreId, g.Name
ORDER BY TotalRevenue DESC;

-- Q4. Top 10 artists by number of tracks sold
SELECT 
    ar.Name AS Artist,
    SUM(il.Quantity) AS TracksSold
FROM InvoiceLine il
JOIN Track t ON il.TrackId = t.TrackId
JOIN Album al ON t.AlbumId = al.AlbumId
JOIN Artist ar ON al.ArtistId = ar.ArtistId
GROUP BY ar.ArtistId, ar.Name
ORDER BY TracksSold DESC
LIMIT 10;

-- Q5. Monthly revenue trend (year-month, total)
SELECT 
    strftime('%Y-%m', InvoiceDate) AS YearMonth,
    ROUND(SUM(Total), 2) AS MonthlyRevenue
FROM Invoice
GROUP BY YearMonth
ORDER BY YearMonth ASC;

-- Q6. Each sales support agent's total sales from their customers
SELECT 
    e.EmployeeId,
    e.FirstName || ' ' || e.LastName AS SupportAgent,
    ROUND(SUM(i.Total), 2) AS TotalSales
FROM Employee e
JOIN Customer c ON e.EmployeeId = c.SupportRepId
JOIN Invoice i ON c.CustomerId = i.CustomerId
GROUP BY e.EmployeeId, e.FirstName, e.LastName
ORDER BY TotalSales DESC;

-- Q7. Customers who have never bought a Rock track
SELECT 
    c.CustomerId,
    c.FirstName || ' ' || c.LastName AS CustomerName,
    c.Country,
    c.Email
FROM Customer c
WHERE NOT EXISTS (
    SELECT 1
    FROM Invoice i
    JOIN InvoiceLine il ON i.InvoiceId = il.InvoiceId
    JOIN Track t ON il.TrackId = t.TrackId
    JOIN Genre g ON t.GenreId = g.GenreId
    WHERE i.CustomerId = c.CustomerId
      AND g.Name = 'Rock'
)
ORDER BY c.CustomerId;

-- Q8. For each country, the top genre by revenue (CTE + RANK() OVER)
WITH CountryGenreRevenue AS (
    SELECT 
        i.BillingCountry AS Country,
        g.Name AS Genre,
        ROUND(SUM(il.UnitPrice * il.Quantity), 2) AS Revenue,
        RANK() OVER (
            PARTITION BY i.BillingCountry 
            ORDER BY SUM(il.UnitPrice * il.Quantity) DESC
        ) AS rnk
    FROM Invoice i
    JOIN InvoiceLine il ON i.InvoiceId = il.InvoiceId
    JOIN Track t ON il.TrackId = t.TrackId
    JOIN Genre g ON t.GenreId = g.GenreId
    GROUP BY i.BillingCountry, g.GenreId, g.Name
)
SELECT 
    Country,
    Genre AS TopGenre,
    Revenue
FROM CountryGenreRevenue
WHERE rnk = 1
ORDER BY Country ASC, Revenue DESC;
```

---

## Part 3: 15 SQL Drills (`da-w3-sql-drills.sql`)

```sql
-- IT Hunar Data Analyst Internship - Week 3 Assignment: 15 SQL drills on Chinook
-- Intern: Laraib Fatima
-- Write one query under each comment.

-- 1. All albums by AC/DC
SELECT al.AlbumId, al.Title
FROM Album al
JOIN Artist ar ON al.ArtistId = ar.ArtistId
WHERE ar.Name = 'AC/DC';

-- 2. Number of tracks per media type
SELECT m.Name AS MediaType, COUNT(t.TrackId) AS TrackCount
FROM MediaType m
LEFT JOIN Track t ON m.MediaTypeId = t.MediaTypeId
GROUP BY m.MediaTypeId, m.Name
ORDER BY TrackCount DESC;

-- 3. Longest 5 tracks in minutes (Milliseconds / 60000.0)
SELECT Name, ROUND(Milliseconds / 60000.0, 2) AS DurationMinutes
FROM Track
ORDER BY Milliseconds DESC
LIMIT 5;

-- 4. Each employee and the name of their manager (self-join on ReportsTo)
SELECT 
    e.FirstName || ' ' || e.LastName AS EmployeeName,
    COALESCE(m.FirstName || ' ' || m.LastName, 'None') AS ManagerName
FROM Employee e
LEFT JOIN Employee m ON e.ReportsTo = m.EmployeeId;

-- 5. Invoices with Total over 15
SELECT InvoiceId, CustomerId, InvoiceDate, BillingCountry, Total
FROM Invoice
WHERE Total > 15
ORDER BY Total DESC;

-- 6. Average track price per genre
SELECT g.Name AS Genre, ROUND(AVG(t.UnitPrice), 2) AS AvgPrice
FROM Genre g
JOIN Track t ON g.GenreId = t.GenreId
GROUP BY g.GenreId, g.Name
ORDER BY AvgPrice DESC;

-- 7. Customers with no company (Company IS NULL)
SELECT CustomerId, FirstName || ' ' || LastName AS CustomerName, Country, Email
FROM Customer
WHERE Company IS NULL;

-- 8. Tracks that appear in more than 3 playlists
SELECT t.TrackId, t.Name, COUNT(pt.PlaylistId) AS PlaylistCount
FROM Track t
JOIN PlaylistTrack pt ON t.TrackId = pt.TrackId
GROUP BY t.TrackId, t.Name
HAVING COUNT(pt.PlaylistId) > 3
ORDER BY PlaylistCount DESC;

-- 9. First and last invoice date
SELECT MIN(InvoiceDate) AS FirstInvoiceDate, MAX(InvoiceDate) AS LastInvoiceDate
FROM Invoice;

-- 10. Number of invoices per year
SELECT strftime('%Y', InvoiceDate) AS Year, COUNT(InvoiceId) AS InvoiceCount
FROM Invoice
GROUP BY Year
ORDER BY Year ASC;

-- 11. Number of customers per support rep
SELECT 
    e.FirstName || ' ' || e.LastName AS SupportRep,
    COUNT(c.CustomerId) AS CustomerCount
FROM Employee e
LEFT JOIN Customer c ON e.EmployeeId = c.SupportRepId
WHERE e.Title = 'Sales Support Agent'
GROUP BY e.EmployeeId, e.FirstName, e.LastName
ORDER BY CustomerCount DESC;

-- 12. Tracks with no composer
SELECT TrackId, Name
FROM Track
WHERE Composer IS NULL;

-- 13. Artists with more than 5 albums
SELECT ar.Name AS Artist, COUNT(al.AlbumId) AS AlbumCount
FROM Artist ar
JOIN Album al ON ar.ArtistId = al.ArtistId
GROUP BY ar.ArtistId, ar.Name
HAVING COUNT(al.AlbumId) > 5
ORDER BY AlbumCount DESC;

-- 14. Average invoice total by billing country
SELECT BillingCountry AS Country, ROUND(AVG(Total), 2) AS AvgInvoiceTotal
FROM Invoice
GROUP BY BillingCountry
ORDER BY AvgInvoiceTotal DESC;

-- 15. The 3 most common billing cities
SELECT BillingCity AS City, COUNT(InvoiceId) AS InvoiceCount
FROM Invoice
GROUP BY BillingCity
ORDER BY InvoiceCount DESC
LIMIT 3;
```