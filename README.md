# Kwikkit

Kwikkit is a premium, high-performance web platform designed for a zero-commission food delivery network serving the Chandigarh Tricity region. It features a fully responsive design, dynamic blog modules, automated compliance views, and interactive forms powered by a secure email routing backend.

---

## ✨ Features

### 🎨 Modern & Premium User Experience
* **Design System**: A sleek, dark-green and cream color palette utilizing glassmorphism, fluid layouts, and smooth transition animations.
* **Fully Responsive**: Optimized for desktop, tablet, and mobile screens, ensuring high-contrast readability across all subpages (Blog, Onboarding, Careers, and Terms).
* **Touch-Friendly Controls**: Hover effects are disabled on touch screens to ensure tap interactions feel native and predictable on mobile devices.

### 📜 Interactive Compliance & Terms of Service
* **Desktop Navigation**: Sticky side menu with real-time scrolling position tracking for rapid document navigation.
* **Mobile Drawer**: A floating bottom navigation trigger that reveals a slide-up menu with scroll-locking and precise anchor offsets.
* **Official Badges**: Interactive, FSSAI-licensed and ISO-certified badges linking directly to verification documents.

### 📝 Dynamic Blog System
* **SEO-Optimized Articles**: Structured markdown content served via dynamic routes (`/blog/[id]`) with lightning-fast static builds.
* **Rich Layouts**: Display typography and readability styling optimized for long-form content.

### ✉️ Interactive Form Submissions & File Handling
* **Unified API Router (`/api/submit-form`)**: A single secure endpoint that processes customer contact requests, restaurant partnerships, and careers applications.
* **Drag-and-Drop Resume Upload**: Secure validation for CVs (up to 5MB PDFs) with automatic sanitization and renaming (`[Name]_[Role]_Resume.pdf`) before transmission.
* **Local Sandbox Mode**: Falls back to console simulation if a Resend API key isn't set, ensuring local developers can test form submissions easily.

---

## 🛠️ Technology Stack

* **Frontend Framework**: Next.js 16 (App Router) & React 19
* **Styling**: Tailwind CSS & Vanilla CSS
* **Email Delivery**: Resend SDK
* **Icons**: Lucide React

---

## 💻 Local Setup & Development

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables
Create a `.env.local` file in the root directory:
```env
# Resend API Key (get one from https://resend.com)
RESEND_API_KEY=your_resend_api_key_here

# Destination email for form submissions
NOTIFICATION_RECIPIENT_EMAIL=your_email@domain.com
```

### 3. Run the Development Server
```bash
npm run dev
```
Access the application at [http://localhost:3000](http://localhost:3000).

---

## 🔗 Short-links & Redirects
Pre-configured redirects for marketing campaigns can be managed in `next.config.mjs`:

| Route | Destination | Description |
| :--- | :--- | :--- |
| `/zero-commission` | `/restaurants#zero-commission` | Partner pricing overview |
| `/easy-onboarding` | `/restaurants#onboarding` | Partner registration |
| `/savings-calculator` | `/restaurants#calculator` | Commission calculator |
| `/story` | `/about` | About the company |
| `/mission` | `/about` | Mission statements |
| `/why-kwikkit` | `/#why` | Landing page details |
| `/download` | `/#download` | Mobile app links |

---

## 🌐 Production Deployment (Vercel)

The easiest way to deploy this Next.js app is using the [Vercel Platform](https://vercel.com/new), which is optimized for the Next.js App Router:

1. **Push your code** to a Git provider (GitHub, GitLab, or Bitbucket).
2. **Import the repository** into Vercel.
3. **Configure Environment Variables** in the Vercel project settings:
   * `RESEND_API_KEY`: Your live Resend API key.
   * `NOTIFICATION_RECIPIENT_EMAIL`: The recipient email address for form submissions.
4. **Click Deploy**. Vercel will automatically build the site and spin up the backend API router.

---

## 🔍 Troubleshooting

### 1. Turbopack Cache Error
If Next.js crashes due to a Turbopack database/task-ID panic:
* **Fix**: Delete the cache and rebuild.
  * **Windows (PowerShell)**: `Remove-Item -Recurse -Force .next; npm run dev`
  * **macOS / Linux**: `rm -rf .next && npm run dev`

### 2. Port Conflict (3000 Already in Use)
If another server instance is occupying the default port:
* **Fix**: Terminate the existing process.
  * **Windows**: Run `taskkill /PID <PID> /F` (replace `<PID>` with the process ID in the crash log).
  * **macOS / Linux**: Run `kill -9 $(lsof -t -i:3000)`.
