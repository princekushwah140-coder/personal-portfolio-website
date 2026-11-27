# Personal Portfolio Website

My personal portfolio website — built by me, Prince Kushwaha, to present who I am, what I can do, and the projects I have built.

## Who I am

**Prince Kushwaha**
- B.Tech — Electronics and Communication Engineering
- Oriental Institute of Science & Technology (OIST), Bhopal
- Rajiv Gandhi Proudyogiki Vishwavidyalaya (RGPV)
- Expected graduation: 2029
- Email: princekushwah140@gmail.com
- Focus: backend development and AI automation — building REST APIs with Java and Spring Boot, connecting applications through APIs, and developing AI-powered workflows using n8n.

## About

This is my personal professional portfolio website. It showcases my skills and tech stack, the projects I have built, my background, interests, and goals, and a clear way for people to contact me.

## Features

- Professional homepage introducing who I am
- About / resume section with Education, Skills, and Experience
- Interactive resume with tabs for Education / My Projects / Problem Solving
- Filterable Skills section
- Filterable Projects section
- Contact form — messages are addressed to princekushwah140@gmail.com (fixed recipient, visitors cannot change it)
- Download Resume button
- Responsive design — works on mobile and desktop
- Dark / light mode
- SEO-friendly structure — meta description, Open Graph, JSON-LD, semantic HTML

## Projects featured

1. **Student Management REST API** — Java | Spring Boot | MySQL
   REST API for managing student records using CRUD operations. Fields include name, age, email, roll number, and subject. Connected to a MySQL database.
2. **AI-Powered Quiz Automation Agent** — n8n | AI APIs | Browser Automation | REST APIs
   Accepts a quiz link and automates question processing and AI-assisted answer generation.
3. **Social Media Growth Analyst** — n8n | AI | Meta Graph API | Email Reporting
   Collects social media performance data, generates AI-assisted growth insights, and automates report preparation and email delivery.
4. **AI Caption Generator & Cross-Service Automation** — n8n | Google Sheets | Gemini API | REST APIs
   AI-assisted caption generation in casual, professional, and short, punchy styles, with integrations across Google Drive, Gmail, and Google Sheets.
5. **Personal Portfolio Website (this site)** — HTML / CSS / JavaScript
   This portfolio — my profile, education, skills and projects, an interactive resume, and a contact form.
6. **Client Lead Management System (Mini CRM)** — HTML / CSS / JavaScript + Node.js / Express
   My own Mini CRM for tracking client leads — name, email, source and status (new / contacted / converted), with notes, follow-ups and secure admin access. Its repository is `mini-crm`.

## Problem solving

Practicing Data Structures and Algorithms using C++, including heaps, priority queues, trees, and graph algorithms.

## Technical skills

- **Programming:** C++, Java, SQL
- **Backend Development:** Spring Boot, Spring Framework, REST APIs, MySQL
- **AI & Automation:** n8n, Gemini API, Google Sheets, API Integration, Workflow Automation
- **Tools:** Git, Postman, DBeaver

## Tech stack

- HTML / CSS / JavaScript
- Responsive, single-page portfolio
- No build step required for the exported site

## Project structure

```
personal-portfolio-website/
├── index.html          # Portfolio website (exported, self-contained)
├── README.md           # This file
```

The exported `index.html` is a self-contained build of the portfolio, with its assets inlined.

## Setup & run locally

1. Clone this repository:
   ```bash
   git clone https://github.com/princekushwah140-coder/personal-portfolio-website.git
   cd personal-portfolio-website
   ```
2. Open `index.html` in a browser, or serve it locally:
   ```bash
   python3 -m http.server 8000
   # then open http://localhost:8000
   ```

No environment variables, database, or backend server are required for this portfolio.

## Deployment

Deploy the contents of this repository as a static site on any static host (for example GitHub Pages, Netlify, or Vercel), or open `index.html` directly.

For GitHub Pages:
1. Go to Settings → Pages in this repository
2. Choose Deploy from a branch, branch `main`, folder `/ (root)`
3. Save — your site will be live at `https://princekushwah140-coder.github.io/personal-portfolio-website/`

## Contact

- Email: princekushwah140@gmail.com
