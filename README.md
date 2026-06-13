🚀 Kwikkit
A premium zero-commission food delivery platform for the Chandigarh Tricity region.
Kwikkit is a modern, high-performance web application designed to redefine food delivery by removing commission barriers for restaurants while delivering a seamless user experience for customers.
Built with a scalable architecture, responsive UI, and production-grade backend APIs, Kwikkit focuses on performance, clarity, and real-world usability.

🌐 Live Demo
👉 https://kwikkit-lyart.vercel.app/

✨ Key Highlights
 ⚡ Zero-Commission Model for restaurant partners
 🎨 Premium UI with glassmorphism & modern design system
 📱 Fully responsive (mobile-first optimized)
 🔐 Secure backend API handling form submissions
 📝 Dynamic blog system with SEO-friendly routing
 📄 Compliance-ready pages (FSSAI & ISO integration)
 🚀 Production deployment via Vercel

🧠 Core Features
 🎨 Modern UI/UX
     Dark-green & cream premium theme
     Smooth animations & fluid transitions
      Touch-optimized mobile interactions
Consistent design system across all pages
📜 Legal & Compliance System
Sticky sidebar navigation (desktop)
Mobile slide-up navigation drawer
Scroll-aware section tracking
Verified certification badge integration
📝 Blog Engine
Dynamic routing (/blog/[id])
SEO-optimized structure
Static generation for fast performance
Clean typography for readability
✉️ Smart Form System
Unified API: /api/submit-form
Handles:
Customer inquiries
Restaurant onboarding
Career applications
Secure file upload (PDF resumes, max 5MB)
Auto file sanitization & renaming
Development fallback mode (safe testing)
🛠️ Tech Stack
Layer	Technology
Framework	Next.js (App Router)
UI	React
Styling	Tailwind CSS + Custom CSS
Backend	Next.js API Routes
Email Service	Resend SDK
Icons	Lucide React
Deployment	Vercel
⚙️ Getting Started
1️⃣ Clone Repository
git clone https://github.com/chetnasingh31/kwikkit.git
cd kwikkit
2️⃣ Install Dependencies
npm install
3️⃣ Setup Environment Variables

Create a .env.local file:

RESEND_API_KEY=your_resend_api_key_here
NOTIFICATION_RECIPIENT_EMAIL=your_email@example.com
4️⃣ Run Development Server
npm run dev

Visit:

http://localhost:3000
🌍 Routes Overview
Route	Purpose
/	Landing page
/about	Company overview
/blog	Blog listing
/blog/[id]	Dynamic blog pages
/restaurants	Partner onboarding
/careers	Job applications
/contact	Contact system
/terms	Legal compliance
🚀 Deployment (Vercel)

Kwikkit is optimized for instant deployment on Vercel.

Steps:
Push code to GitHub
Import repo into Vercel
Add environment variables:
RESEND_API_KEY
NOTIFICATION_RECIPIENT_EMAIL
Click Deploy
🔧 Troubleshooting
🧹 Clear Cache Issues
rm -rf .next && npm run dev
⚠️ Port Already in Use (Windows)
taskkill /PID <PID> /F
📌 Project Vision

Kwikkit aims to:

Empower local restaurants with zero commission
Provide users a fast, clean ordering experience
Build a scalable food delivery ecosystem
Reduce dependency on traditional aggregator platforms
🌟 Live Project

👉 https://kwikkit-lyart.vercel.app/

👩‍💻 Author

Chetna Singh
GitHub: https://github.com/chetnasingh31
