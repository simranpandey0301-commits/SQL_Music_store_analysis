# 🎵 Music Store SQL Analysis

Analysis of a digital music store's sales data (Chinook-style database) using SQL. The project explores customer behavior, top-performing artists, genre popularity by country, and revenue trends through a series of queries ranging from basic to advanced.

## 📂 Dataset

The queries run against a music store schema with tables including:
`employee`, `customer`, `invoice`, `invoice_line`, `track`, `album`, `artist`, `genre`

## 🛠️ Tools Used
- SQL (PostgreSQL / MySQL syntax)
- Concepts: joins, subqueries, CTEs, window functions (`ROW_NUMBER() OVER (PARTITION BY ...)`), aggregation, recursive CTEs

## 📊 Business Questions Answered

### Easy
| # | Question |
|---|----------|
| 1 | Who is the most senior employee based on job title? |
| 2 | Which countries have the most invoices? |
| 3 | What are the top 3 highest invoice totals? |
| 4 | Which city generated the most revenue (best city for a promo event)? |
| 5 | Who is the best customer by total spend? |

### Moderate
| # | Question |
|---|----------|
| 1 | Who are the Rock music listeners? (email, name, ordered alphabetically) |
| 2 | Which 10 artists have written the most Rock tracks? |
| 3 | Which tracks are longer than the average song length? |

### Advanced
| # | Question |
|---|----------|
| 1 | How much has each customer spent on the best-selling artist? |
| 2 | What is the most popular music genre in each country? |
| 3 | Who is the top-spending customer in each country? |

## 🔑 Key Techniques Demonstrated
- **CTEs** to break complex logic into readable steps
- **Window functions** (`ROW_NUMBER`) to rank customers/genres within groups and handle ties
- **Multi-table joins** across 5+ tables (customer → invoice → invoice_line → track → album → artist/genre)
- **Subqueries** for filtering against aggregate values (e.g., above-average song length)

## 🚀 How to Run
1. Clone this repo
2. Load the Chinook (or equivalent) music store database into your SQL environment
3. Run `music_store_analysis_sql_query.sql` section by section

## 📁 Files
- `music_store_analysis_sql_query.sql` — all queries, organized by difficulty level with inline comments

---
*Feel free to fork this project or suggest additional business questions worth exploring.*
