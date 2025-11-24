# Online Job Management System

## Overview
The **Online Job Management System** is a comprehensive full-stack web application built on the **Django** framework. It creates a centralized platform that bridges the gap between **Employees (Job Seekers)** and **Employers (Job Providers)**. The system automates job posting and job application workflows with secure, role-based features for each user type.

---

## Features
  
  ### For Employees (Job Seekers)
  - **Authentication:** Secure registration and login.
  - **Job Search & Browsing:** Browse all job listings with advanced filters (title, location, category, job type — Full-time / Part-time / Internship).
  - **Application Management:** Apply for jobs, view application history, and track real-time status updates.
  - **Profile Management:** Create and update a professional profile with skills and experience.
  
  ### For Employers (Job Providers)
  - **Authentication:** Secure registration and login with company information.
  - **Job Management:** Create, edit, and delete job postings, specify job type, and set deadlines.
  - **Applicant Tracking:** View all applications for posted jobs and access applicant profiles; update application status.
  - **Company Profile:** Maintain and display company branding, website, and descriptions.

---

## Technology Stack
  The system utilizes the Django Model-View-Template (MVT) architecture for a robust and scalable solution.
  
  <img width="716" height="331" alt="image" src="https://github.com/user-attachments/assets/d43c7f9e-00e3-439e-87d2-029324e0465c" />

---

## System Architecture
  Built using Django’s **Model-View-Template (MVT)** architectural pattern for scalability and separation of concerns.
  
  ### Key Models
  
   <img width="716" height="331" alt="image" src="https://github.com/user-attachments/assets/ea30969b-d1de-43b0-9e82-a82d7a7b13e9" />

---

## Deployment & Setup

  ### Prerequisites
  - Python **3.7+**
  - Git
  
  ### Deployment Strategy
  Configured for seamless deployment on **Heroku** using:
  1. **Gunicorn** as the WSGI HTTP server  
  2. **WhiteNoise** for static file handling  
  3. **Environment variables** for secure production configuration  

---

## Testing Approach

  ### Unit Testing
  - **Model Tests:** Validate model creation, data validation, relation integrity (e.g., detect duplicate applications).
  - **View Tests:** Ensure correct HTTP responses and context for both authenticated and unauthenticated users.
  
  ### Integration Testing
  - **Authentication Flow:** Registration → Login → Logout.
  - **Job Management Flow:** Employer posts job → Employee searches → Employee applies → Employer reviews applicants.

---

## Future Enhancements
Planned improvements:
  1. **Advanced Search & Filtering:** Elasticsearch for full-text search + salary/skill filters.
  2. **Messaging System:** Direct communication + interview scheduling.
  3. **Analytics & Reporting:** Insights & performance metrics for employers.
  4. **API Development:** RESTful / GraphQL API for mobile integration.

---

