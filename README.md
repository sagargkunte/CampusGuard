📚 Campus Micro-Disruption Alert & Resolution System

A Smart Platform for Reporting & Resolving Micro-Issues on Campus

🏆 Hackathon Project

This project was designed and developed as part of our 7hr college hackathon, where the challenge was to build a full-stack solution for managing micro-disruptions on campus.
It follows the exact problem statement and judging criteria provided during the event, focusing on automation, usability, and smooth issue-resolution workflows.

🚀 Overview

The Campus Micro-Disruption Alert & Resolution System is a full-stack web application that enables students and staff to easily report minor disruptions on campus—such as broken desks, empty water coolers, slow Wi-Fi, missing markers, and classroom equipment issues.

The system automatically categorizes each issue, assigns it to the appropriate department, and provides dashboards for both staff and students to track issue progress.

🎯 Key Features
📝 1. Issue Reporting Portal

Simple, intuitive form for submitting micro-issues

Supports text descriptions and optional images

Generates unique tracking ID

⚙️ 2. Automatic Categorization

Rule-based keyword categorization

Maps issues to categories like:

IT

Maintenance

Housekeeping

Administration

🧭 3. Auto-Assignment to Departments

Detected category → corresponding department

Ensures issues reach responsible staff immediately

📊 4. Staff Dashboard

View, filter, and manage all issues

Update statuses (Pending → In Progress → Resolved)

Add resolution notes

👨‍🎓 5. Student Tracking

Track submitted issues in real-time

See status updates and resolution notes

🖥️ 6. Clean UI/UX

Clear forms and navigation

Smooth issue flow for all users

🧠 System Workflow

User submits a micro-issue

Categorization logic identifies type

Auto-assignment to relevant department

Staff updates and resolves issue

Student tracks status


🏗️ Tech Stack
Layer	    Technology
Frontend	React.js , TailwindCSS 
Backend	    Node.js , Express.js 
Database	MongoDB 


🔧 Setup Instructions
1. Clone the repository
git clone https://github.com/sagargkunte/CampusGuard.git
cd CampusGuard

2. Install dependencies
npm install

3. Create .env file inside backend
PORT=5000
MONGODB_URI=Your_DB_Link
JWT_SECRET=your_jwt_secret_key_here
NODE_ENV=development

4. Start backend
cd backend
npm run dev

5. Start frontend
cd frontend
npm run dev