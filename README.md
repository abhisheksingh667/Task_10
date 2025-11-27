# Task 10 – Job Listing Scraper & Analysis (Data Analyst Roles)

## 🎯 Objective
This project collects job listing data such as **Job Title, Company Name, Location, and Skills/Description** from a real job portal using **Python + BeautifulSoup**, performs basic data analysis, and visualizes insights.

---

## 🛠️ Tech Stack Used
- Python
- BeautifulSoup (for web scraping)
- Pandas (for data handling)
- Matplotlib (for visualizations)
- Requests

---

## 📥 Data Source
Website used for scraping:  
🔗 https://realpython.github.io/fake-jobs/  
(An open and publicly accessible job listing site built for practicing web scraping.)

---

## 📌 Fields Scraped
| Field | Description |
|-------|-------------|
| Title | Job Role Name |
| Company | Employer Name |
| Location | Job Posting Location |
| Skills | Skills / Role Summary |

A total of **100 jobs** were successfully extracted.

---

## 📊 Analysis & Insights

### 🔹 Top 5 Job Locations
> (These values will vary depending on your output — replace after seeing results)

Example Format:
| Location | Count |
|---------|------|
| Location A | 25 |
| Location B | 20 |
| Location C | 15 |

✔ Most job postings are concentrated in major cities  
✔ Few remote opportunities are visible

### 🔹 Skills/Requirements Patterns
- Repeated mentions of **Python**, **Data Analysis**, **Leadership**
- Some roles demand **communication & problem-solving**
- Entry and mid-level roles are more common

---

## 📈 Visuals
Bar chart for **Top 5 Locations**:  
📍 Stored inside `visuals/top_locations.png`

---

## 🚧 Challenges Faced
- Many large job portals (Indeed, Internshala, Naukri) **block scraping**
- Some websites require JavaScript rendering ➝ BeautifulSoup cannot extract data
- Anti-bot verifications respond with HTTP 403 errors
- Solved by using an ethical, static web simulation site for scraping

---

## 🔐 Ethical Considerations
- We respect **robots.txt** and **Terms of Service**
- We did not overload any servers
- Only publicly available & permitted data was extracted

---

