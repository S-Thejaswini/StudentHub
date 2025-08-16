<div style="text-align: center;">
  <img src="https://capsule-render.vercel.app/api?type=cylinder&height=100&color=1A5276&text=Welcome%20to%20StudentHub&reversal=false&textBg=false&fontSize=52&fontAlign=50&fontAlignY=50&animation=twinkling&fontColor=EAF2F8&stroke=BB8FCE&descSize=51&section=header" />
</div>

<div style="text-align: center;">
  <img src="https://capsule-render.vercel.app/api?type=transparent&height=100&color=141489&text=%20StudentHub&reversal=false&textBg=false&fontSize=27&fontAlign=50&fontAlignY=50&animation=scaleIn&fontColor=28BAB1&stroke=FEDBFF&descSize=51&section=header" />
</div>

# *****StudentHub: All-in-One Student Career & Academic Portal 🎓🚀*****

<p align="center">
  <img src="https://github.com/S-Thejaswini/StudentHub/blob/main/images/logo.png?raw=true" alt="Logo">
</p>


## 📝 Project Description  

**StudentHub** is a full-stack web application built for students to manage **academic, professional, and career growth essentials** — all in one place.  

It enables users to **upload and categorize certificates** (academic, sports, cultural, others), unlock **badges** based on uploads, and maintain a digital record. Students can also **upload resumes** to get **ATS scores**, receive **skill gap analysis**, and **download reports** for improvements.  

With **career guidance via an AI chatbot (Groq API)** and **real-time opportunities** (scholarships, internships, jobs, hackathons) powered by **web scraping**, StudentHub eliminates the need for multiple apps, creating a **single hub for students’ growth.**  



## 🌟 Features  

✅ **Certificate Management** – Upload, save, categorize, and view certificates with badge rewards.  
✅ **Resume ATS Analyzer** – Get ATS scores, improvement tips, and downloadable reports.  
✅ **Skill Gap Analysis** – Identify missing skills and receive personalized roadmaps.  
✅ **AI Career Assistant** – Chatbot powered by Groq API for career guidance.  
✅ **Opportunities Hub** – Web scraping integration for jobs, internships, scholarships & competitions.  
✅ **Student-Centric Dashboard** – Clean, intuitive, and mobile-friendly design.  



## 🚀 Demo  

(Upload demo video)



## ✍️ Authors  

- [S Thejaswini](https://github.com/S-Thejaswini)  
- [Anjithkrishnan K](https://github.com/AnjithKrishnan-946)  
- [Arjun Sajith](https://github.com/ArjunSajith)



## 🚀 Badges  

[![Project Status](https://img.shields.io/badge/Status-Active-brightgreen)](#)  
[![Tech Stack](https://img.shields.io/badge/Tech-Flask%20%7C%20Python%20%7C%20SQLAlchemy-blue)](#)  
[![Made for Students](https://img.shields.io/badge/Focus-Student%20Career-orange)](#)  
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)  
[![Contributors](https://img.shields.io/github/contributors/S-Thejaswini/StudentHub.svg)](https://github.com/S-Thejaswini/StudentHub/graphs/contributors)  
[![Repo Size](https://img.shields.io/github/repo-size/S-Thejaswini/StudentHub.svg)](https://github.com/S-Thejaswini/StudentHub)  
[![Stars](https://img.shields.io/github/stars/S-Thejaswini/StudentHub.svg)](https://github.com/S-Thejaswini/StudentHub/stargazers)  
[![Last Commit](https://img.shields.io/github/last-commit/S-Thejaswini/StudentHub.svg)](https://github.com/S-Thejaswini/StudentHub/commits/main)  



## 🛠️ Tech Stack  

This project is a **Python + Flask-based full-stack web app** with a student-focused feature set.  

### 🔹 Backend  
- **Flask** – Core backend framework  
- **Flask-SQLAlchemy** – ORM for database interactions  
- **Werkzeug** – WSGI utility library for Flask  
- **python-dotenv** – Environment variable management  
- **Requests** – For API/web requests (AI & scraping integrations)  

### 🔹 Database  
- **SQLite** – Lightweight relational database (`studenthub.db`)  
- **SQL Scripts** – Initialization with `scripts/init_database.sql`  

### 🔹 File & Data Handling  
- **Pillow** – Certificate image uploads and processing  
- **PyPDF2** – Handling PDF resumes & certificates  
- **python-dateutil** – Date/time parsing for certificates & events  

### 🔹 Frontend  
- **HTML5, CSS3, JavaScript** – UI structure & interactivity  
- **Jinja2** – Flask’s templating engine  
- **Tailwind CSS (optional future upgrade)** – For responsive design  

### 🔹 AI & External Integrations  
- **Groq API** – AI career chatbot (Llama3 model)  
- **Web Scraping (Requests/BeautifulSoup)** – Fetching jobs, scholarships, competitions  



## 📂 Project Structure  

```text
StudentHub/
  backend/
    app.py
    database.py
    ai_career_assistant.py
    services/
      external_apis.py
      scraping.py
  frontend/
    templates/
      index.html
      dashboard.html
      certificates.html
      resume.html
      chatbot.html
    static/
      css/
      js/
      uploads/
  instance/
    studenthub.db
  scripts/
    init_database.sql
  README.md
  requirements.txt

