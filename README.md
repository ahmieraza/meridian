# 📰 Meridian - Modern Blog & Publishing Platform

<div align="center">

![Meridian Logo](https://img.shields.io/badge/Meridian-Blog%20Platform-c8933a?style=for-the-badge&logo=read-the-docs&logoColor=white)

**A beautiful, modern blog and publishing platform with secure email & phone authentication**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)](https://nodejs.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[✨ Features](#-features) • [🚀 Quick Start](#-quick-start) • [📸 Screenshots](#-screenshots) • [🔧 Installation](#-installation) • [📚 Documentation](#-documentation)

</div>

---

## 📖 About

**Meridian** is a sophisticated blog and publishing platform featuring a warm, editorial design inspired by premium publications. Built with modern web technologies and focusing on user experience, security, and content presentation.

### 🎯 Key Highlights

- 🔐 **Dual Authentication** - Email & Phone verification system
- 📱 **Fully Responsive** - Works seamlessly on all devices
- 🎨 **Premium Design** - Warm, editorial aesthetic with custom color palette
- 🌙 **Dark Mode** - Built-in dark theme support
- ⚡ **Fast & Lightweight** - Pure HTML/CSS/JS, no heavy frameworks
- 🔒 **Secure** - JWT authentication, bcrypt password hashing

---

## ✨ Features

### 🖥️ Frontend Features

#### 📄 Pages
- **Home** - Featured articles, trending posts, category navigation
- **Article** - Full article view with rich formatting
- **Archive** - Browse all posts by date/category
- **Authors** - Author profiles and their articles
- **Topics** - Browse content by topics
- **Category** - Filtered content views
- **Search** - Full-text search functionality
- **About** - About page
- **Contact** - Contact form with validation
- **Authentication** - Sign up & verification pages

#### 🎨 Design Elements
- Custom typography system (Playfair Display, Lora, DM Sans)
- Smooth animations and transitions
- Card-based layouts
- Sticky navigation
- Progress bar
- Back to top button
- Modal system
- Toast notifications
- Breadcrumb navigation
- Pagination
- Tag clouds
- Newsletter subscription widget
- Social sharing buttons

### 🔐 Authentication System

#### Email Authentication
- User enters email address
- 6-digit verification code sent via email
- Professional HTML email template
- Code expires in 5 minutes
- Resend code option

#### Phone Authentication
- User enters phone number
- 6-digit verification code sent via SMS
- Support for international numbers
- Code expires in 5 minutes
- Resend code option

#### Security Features
- ✅ Password hashing with bcrypt
- ✅ JWT token authentication
- ✅ Session management
- ✅ Code expiry validation
- ✅ Rate limiting ready
- ✅ Input sanitization
- ✅ Secure storage

---

## 🚀 Quick Start

### Option 1: Frontend Only (Demo)

```bash
# Clone the repository
git clone https://github.com/yourusername/meridian.git

# Navigate to directory
cd meridian

# Open in browser
start index.html
```

**Demo Credentials:**
- Verification Code: `123456` (for testing)

### Option 2: Full Stack Setup

```bash
# Clone the repository
git clone https://github.com/yourusername/meridian.git
cd meridian

# Install dependencies
npm install

# Setup environment variables
cp .env.example .env
# Edit .env with your credentials

# Start the server
npm start
```

Visit `http://localhost:3000`

---

## 📸 Screenshots

### Home Page
![Home Page](screenshots/home.png)
*Beautiful editorial-style home page with featured articles*

### Authentication
![Sign Up](screenshots/signup.png)
*Dual authentication with email/phone options*

### Verification
![Verification](screenshots/verify.png)
*Secure 6-digit code verification*

### Article View
![Article](screenshots/article.png)
*Rich article reading experience*

---

## 🔧 Installation

### Prerequisites

- Node.js 14+ (for backend)
- npm or yarn
- Email service account (Gmail, SendGrid, or AWS SES)
- SMS service account (Twilio or AWS SNS)

### Backend Setup

1. **Install Dependencies**
```bash
npm install express nodemailer twilio bcrypt jsonwebtoken
npm install --save-dev nodemon
```

2. **Environment Configuration**

Create a `.env` file:

```env
# Server
PORT=3000
NODE_ENV=development

# Email Service (Gmail Example)
EMAIL_SERVICE=gmail
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-password

# SMS Service (Twilio)
TWILIO_ACCOUNT_SID=your-twilio-sid
TWILIO_AUTH_TOKEN=your-twilio-token
TWILIO_PHONE=+1234567890

# Security
JWT_SECRET=your-super-secret-jwt-key
BCRYPT_ROUNDS=12

# Code Expiry (in minutes)
CODE_EXPIRY=5
```

3. **Database Setup (Optional)**

For production, use a proper database:

**MongoDB:**
```bash
npm install mongoose
```

**PostgreSQL:**
```bash
npm install pg sequelize
```

4. **Start Server**
```bash
# Development
npm run dev

# Production
npm start
```

---

## 📚 Documentation

### Project Structure

```
meridian/
├── 📄 index.html              # Home page
├── 📄 signup.html             # Sign up page
├── 📄 verify.html             # Verification page
├── 📄 article.html            # Article template
├── 📄 about.html              # About page
├── 📄 contact.html            # Contact page
├── 📄 archive.html            # Archive page
├── 📄 authors.html            # Authors page
├── 📄 topics.html             # Topics page
├── 📄 category.html           # Category page
├── 📄 search.html             # Search page
├── 📄 meridian-lms.html       # LMS page
├── 🔧 server-example.js       # Backend server
├── 📖 README.md               # This file
├── 📖 README-AUTH.md          # Authentication guide
└── 📦 package.json            # Dependencies
```

### API Endpoints

#### Authentication APIs

```http
POST /api/auth/signup/email
POST /api/auth/signup/phone
POST /api/auth/verify
POST /api/auth/resend
POST /api/auth/login
```

**Detailed documentation:** [README-AUTH.md](README-AUTH.md)

---

## 🎨 Customization

### Color Palette

```css
--cream: #faf8f3;        /* Background */
--gold: #c8933a;         /* Primary accent */
--rust: #a84a2a;         /* Secondary accent */
--ink: #1a1208;          /* Text */
--forest: #2d5016;       /* Success */
```

### Typography

- **Display:** Playfair Display (headings)
- **Body:** Lora (article text)
- **UI:** DM Sans (interface elements)

### Adding Custom Pages

1. Copy any existing HTML file
2. Update the content section
3. Maintain the navigation structure
4. Keep the footer consistent

---

## 🔐 Security Best Practices

### Implemented
- ✅ Password hashing with bcrypt
- ✅ JWT token authentication
- ✅ Code expiry (5 minutes)
- ✅ Input validation
- ✅ XSS protection
- ✅ CSRF tokens ready

### Recommended (Production)
- 🔒 Rate limiting
- 🔒 HTTPS only
- 🔒 CORS configuration
- 🔒 SQL injection prevention
- 🔒 Error logging (Winston, Sentry)
- 🔒 Regular security audits

---

## 📱 Email Service Setup

### Option 1: Gmail (Development)

1. Enable 2-Step Verification
2. Generate App Password
3. Use in `.env` file

### Option 2: SendGrid (Production)

```bash
npm install @sendgrid/mail
```

Get API key from [SendGrid](https://sendgrid.com/)

### Option 3: AWS SES (Production)

```bash
npm install @aws-sdk/client-ses
```

Configure AWS credentials

**Full guide:** [README-AUTH.md](README-AUTH.md#-backend-integration)

---

## 💬 SMS Service Setup

### Twilio Setup

1. Create account: [Twilio](https://www.twilio.com/)
2. Get Account SID & Auth Token
3. Get a phone number
4. Add to `.env` file

### Alternative: AWS SNS

```bash
npm install @aws-sdk/client-sns
```

Configure AWS credentials

---

## 🗄️ Database Integration

### MongoDB Example

```javascript
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  name: String,
  email: { type: String, unique: true },
  phone: { type: String, unique: true },
  password: String,
  verified: { type: Boolean, default: false }
});

const User = mongoose.model('User', userSchema);
```

### PostgreSQL Example

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) UNIQUE,
  phone VARCHAR(20) UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  verified BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW()
);
```

---

## 🧪 Testing

### Frontend Testing
```bash
# Open in browser
start signup.html

# Use demo code: 123456
```

### Backend Testing with Postman

Import the API collection:

```json
{
  "info": { "name": "Meridian Auth API" },
  "item": [
    {
      "name": "Email Signup",
      "request": {
        "method": "POST",
        "url": "http://localhost:3000/api/auth/signup/email",
        "body": {
          "name": "Test User",
          "email": "test@example.com",
          "password": "secure123"
        }
      }
    }
  ]
}
```

---

## 🚀 Deployment

### Frontend (Static)

**Netlify / Vercel:**
```bash
# Build command: none
# Publish directory: .
```

**GitHub Pages:**
```bash
git add .
git commit -m "Deploy to GitHub Pages"
git push origin main
```

### Backend (Node.js)

**Heroku:**
```bash
heroku create meridian-app
git push heroku main
```

**AWS / DigitalOcean:**
- Setup PM2 for process management
- Configure Nginx as reverse proxy
- Enable HTTPS with Let's Encrypt

---

## 🛠️ Tech Stack

### Frontend
- HTML5
- CSS3 (Custom Variables, Grid, Flexbox)
- Vanilla JavaScript (ES6+)
- No frameworks/libraries

### Backend
- Node.js
- Express.js
- Nodemailer (Email)
- Twilio (SMS)
- bcrypt (Password hashing)
- JWT (Authentication)

### Optional
- MongoDB / PostgreSQL (Database)
- Redis (Session storage)
- PM2 (Process management)
- Nginx (Reverse proxy)

---

## 📦 npm Scripts

```json
{
  "scripts": {
    "start": "node server-example.js",
    "dev": "nodemon server-example.js",
    "test": "echo \"No tests yet\"",
    "lint": "eslint ."
  }
}
```

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Code Style
- Use 2 spaces for indentation
- Follow existing naming conventions
- Comment complex logic
- Test before submitting

---

## 🐛 Bug Reports

Found a bug? Please open an issue with:
- Description of the bug
- Steps to reproduce
- Expected behavior
- Screenshots (if applicable)
- Browser/OS information

---

## 💡 Feature Requests

Have an idea? Open an issue with:
- Feature description
- Use case
- Mockups/examples (if applicable)

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2024 Meridian

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...
```

---

## 👨‍💻 Authors

**Ahmad** - *Initial work*

---

## 🙏 Acknowledgments

- Design inspiration from premium editorial publications
- Font families from Google Fonts
- Icons from Unicode emoji set
- Community feedback and contributions

---

## 📞 Contact & Support

- **Email:** support@meridian.com
- **GitHub Issues:** [Report a bug](https://github.com/yourusername/meridian/issues)
- **Documentation:** [Full docs](https://github.com/yourusername/meridian/wiki)

---

## 🗺️ Roadmap

### Version 1.1 (Planned)
- [ ] User dashboard
- [ ] Article editor (WYSIWYG)
- [ ] Comments system
- [ ] Social login (Google, Facebook)
- [ ] Email notifications
- [ ] User profiles

### Version 1.2 (Planned)
- [ ] Admin panel
- [ ] Content moderation
- [ ] Analytics dashboard
- [ ] SEO optimization
- [ ] Multi-language support
- [ ] PWA support

### Version 2.0 (Future)
- [ ] Native mobile apps
- [ ] Real-time collaboration
- [ ] AI content suggestions
- [ ] Advanced search
- [ ] Subscription system
- [ ] Payment integration

---

## 📊 Stats

![GitHub Stars](https://img.shields.io/github/stars/yourusername/meridian?style=social)
![GitHub Forks](https://img.shields.io/github/forks/yourusername/meridian?style=social)
![GitHub Issues](https://img.shields.io/github/issues/yourusername/meridian)
![GitHub Pull Requests](https://img.shields.io/github/issues-pr/yourusername/meridian)

---

## 🌟 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=yourusername/meridian&type=Date)](https://star-history.com/#yourusername/meridian&Date)

---

<div align="center">

### ⭐ Star this repo if you find it helpful!

**Made with ❤️ by Ahmad**

[Back to Top ↑](#-meridian---modern-blog--publishing-platform)

</div>
