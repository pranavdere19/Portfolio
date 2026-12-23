 Pranav Dere

### Entry-Level from pathlib import Path
import zipfile

root = Path("/mnt/data/Portfolio-Aurora-Final/Portfolio-main")
readme = """<div align="center">

# ✨ Pranav Dere

### Entry-Level Software Developer · MCA Student · Problem Solver

Building practical, database-driven applications with **Java, Python, SQL and web technologies**.

[🌐 Visit Live Portfolio](https://pranavdere19.github.io/Portfolio/) ·
[💻 GitHub](https://github.com/pranavdere19) ·
[🔗 LinkedIn](https://www.linkedin.com/in/pranavdere)

<br/>

![Portfolio](https://img.shields.io/badge/Portfolio-Live-8B5CF6?style=for-the-badge&logo=githubpages&logoColor=white)
![Java](https://img.shields.io/badge/Java-Developer-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-Learning-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Database-0EA5E9?style=for-the-badge&logo=mysql&logoColor=white)

</div>

---

## 👨‍💻 About Me

I'm an **MCA student at JSPM University, Pune**, focused on becoming a software developer. I enjoy building useful applications, solving programming problems and continuously improving my development skills through hands-on projects.

- 🎓 **MCA:** JSPM University, Pune — 2025–Present | CGPA: **8.56**
- 🎓 **B.Sc. Computer Science:** Savitribai Phule Pune University — 2022–2025 | CGPA: **9.10**
- 💡 Interested in Java development, backend engineering, databases and practical AI/ML applications.
- 🚀 Currently strengthening Java, data structures, SQL and software engineering fundamentals.
- 📍 Pune, Maharashtra, India

## 🧰 Technical Skills

| Area | Skills |
|---|---|
| Programming | Java, C++, Python (Core) |
| Core concepts | OOP, Data Structures, Problem Solving |
| Web development | JSP, Servlets, JDBC, HTML, CSS |
| Databases | SQL, MySQL, SQLite, DBMS, CRUD, Joins |
| Python tools | Pandas, Requests, Streamlit, Tkinter, PDFPlumber |
| Other | REST API integration, JSON, File Handling, Debugging |
| Development tools | Eclipse IDE, VS Code, MySQL Workbench, Apache Tomcat |

## 🚀 Featured Projects

### 1. Smart Inventory System
A Java web application for maintaining inventory records and product information, with user registration/login, CRUD operations and expiry-date tracking.

**Tech:** Java · JSP · Servlets · JDBC · MySQL

[View source code on GitHub →](https://github.com/pranavdere19/SmartInventoryApp)

### 2. Travel Budget Tracker
A web application to record trips and manage travel expenses, including destination, trip duration, hotel, food, travel and additional costs, with total budget calculation.

**Tech:** Java · JSP · Servlets · MySQL

[View source code on GitHub →](https://github.com/pranavdere19/Travel-Budget-Tracker)

## 🏅 Certifications & Experience

- **HackerRank — Java (Basic) Skill Certification**  
  [View certificate and verify credential →](https://www.hackerrank.com/certificates/d1c8b5d33cb5)

- **Hewlett Packard Enterprise — Software Engineering Job Simulation (Forage)**  
  Built a Java Spring Boot employee REST API and developed and ran JUnit 5 tests.  
  [View certificate PDF](assets/hpe-software-engineering-job-simulation.pdf)

## 🎓 Relevant Coursework

Object-Oriented Programming (Java) · Data Structures & Algorithms · Database Management Systems & SQL · Relational Database Design · Software Engineering Fundamentals · Web Application Development

## 📄 Resume

[**View / Download My Resume (PDF) →**](assets/Pranav-Dere-Resume.pdf)

## 🤝 Connect With Me

I'm interested in entry-level software development opportunities, internships and opportunities to collaborate on meaningful projects.

- 🌐 **Portfolio:** https://pranavdere19.github.io/Portfolio/
- 💻 **GitHub:** https://github.com/pranavdere19
- 🔗 **LinkedIn:** https://www.linkedin.com/in/pranavdere
- ✉️ **Email:** Pranavdere219@gmail.com

---

<div align="center">

**Thanks for visiting my profile!** ⭐

*Learn continuously. Build consistently. Improve every day.*

</div>
"""
(root / "README.md").write_text(readme, encoding="utf-8")

zip_path = Path("/mnt/data/Portfolio-Aurora-Final.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in root.rglob("*"):
        if p.is_file():
            z.write(p, p.relative_to(root))

print("README updated and ZIP rebuilt:", zip_path, zip_path.stat().st_size)
Software Developer · MCA Student · Problem Solver

Building practical, database-driven applications with **Java, Python, SQL and web technologies**.

[🌐 Visit Live Portfolio](https://pranavdere19.github.io/Portfolio/) ·
[💻 GitHub](https://github.com/pranavdere19) ·
[🔗 LinkedIn](https://www.linkedin.com/in/pranavdere)

<br/>

![Portfolio](https://img.shields.io/badge/Portfolio-Live-8B5CF6?style=for-the-badge&logo=githubpages&logoColor=white)
![Java](https://img.shields.io/badge/Java-Developer-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-Learning-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Database-0EA5E9?style=for-the-badge&logo=mysql&logoColor=white)

</div>

---

## 👨‍💻 About Me

I'm an **MCA student at JSPM University, Pune**, focused on becoming a software developer. I enjoy building useful applications, solving programming problems and continuously improving my development skills through hands-on projects.

- 🎓 **MCA:** JSPM University, Pune — 2025–Present | CGPA: **8.56**
- 🎓 **B.Sc. Computer Science:** Savitribai Phule Pune University — 2022–2025 | CGPA: **9.10**
- 💡 Interested in Java development, backend engineering, databases and practical AI/ML applications.
- 🚀 Currently strengthening Java, data structures, SQL and software engineering fundamentals.
- 📍 Pune, Maharashtra, India

## 🧰 Technical Skills

| Area | Skills |
|---|---|
| Programming | Java, C++, Python (Core) |
| Core concepts | OOP, Data Structures, Problem Solving |
| Web development | JSP, Servlets, JDBC, HTML, CSS |
| Databases | SQL, MySQL, SQLite, DBMS, CRUD, Joins |
| Python tools | Pandas, Requests, Streamlit, Tkinter, PDFPlumber |
| Other | REST API integration, JSON, File Handling, Debugging |
| Development tools | Eclipse IDE, VS Code, MySQL Workbench, Apache Tomcat |

## 🚀 Featured Projects

### 1. Smart Inventory System
A Java web application for maintaining inventory records and product information, with user registration/login, CRUD operations and expiry-date tracking.

**Tech:** Java · JSP · Servlets · JDBC · MySQL

[View source code on GitHub →](https://github.com/pranavdere19/SmartInventoryApp)

### 2. Travel Budget Tracker
A web application to record trips and manage travel expenses, including destination, trip duration, hotel, food, travel and additional costs, with total budget calculation.

**Tech:** Java · JSP · Servlets · MySQL

[View source code on GitHub →](https://github.com/pranavdere19/Travel-Budget-Tracker)

## 🏅 Certifications & Experience

- **HackerRank — Java (Basic) Skill Certification**  
  [View certificate and verify credential →](https://www.hackerrank.com/certificates/d1c8b5d33cb5)

- **Hewlett Packard Enterprise — Software Engineering Job Simulation (Forage)**  
  Built a Java Spring Boot employee REST API and developed and ran JUnit 5 tests.  
  [View certificate PDF](assets/hpe-software-engineering-job-simulation.pdf)

## 🎓 Relevant Coursework

Object-Oriented Programming (Java) · Data Structures & Algorithms · Database Management Systems & SQL · Relational Database Design · Software Engineering Fundamentals · Web Application Development

## 📄 Resume

[**View / Download My Resume (PDF) →**](assets/Pranav-Dere-Resume.pdf)

## 🤝 Connect With Me

I'm interested in entry-level software development opportunities, internships and opportunities to collaborate on meaningful projects.

- 🌐 **Portfolio:** https://pranavdere19.github.io/Portfolio/
- 💻 **GitHub:** https://github.com/pranavdere19
- 🔗 **LinkedIn:** https://www.linkedin.com/in/pranavdere
- ✉️ **Email:** Pranavdere219@gmail.com

---

<div align="center">

**Thanks for visiting my profile!** ⭐

*Learn continuously. Build consistently. Improve every day.*

</div>
"""
(root / "README.md").write_text(readme, encoding="utf-8")

zip_path = Path("/mnt/data/Portfolio-Aurora-Final.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in root.rglob("*"):
        if p.is_file():
            z.write(p, p.relative_to(root))

print("README updated and ZIP rebuilt:", zip_path, zip_path.stat().st_size)
