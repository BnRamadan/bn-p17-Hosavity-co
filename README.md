#  Hosavity - Enterprise Cloud Hosting Platform

<div align="center">

<img src="https://res.cloudinary.com/dpvj7mybl/image/upload/v1767799831/logodark_ix0fsr.png" alt="Hosavity Logo" width="120" height="120" />

**Stability Like Gravity | Enterprise-Grade Cloud Infrastructure**

[![MERN Stack](https://img.shields.io/badge/MERN-Full_Stack-FF6B6B?style=for-the-badge&logo=mongodb)](https://www.mongodb.com)
[![React](https://img.shields.io/badge/React-18.3.1-61DAFB?style=for-the-badge&logo=react)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6.3-3178C6?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org)
[![Node.js](https://img.shields.io/badge/Node.js-20.x-339933?style=for-the-badge&logo=node.js)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-4.21.2-000000?style=for-the-badge&logo=express)](https://expressjs.com)
[![MongoDB](https://img.shields.io/badge/MongoDB-8.9.3-47A248?style=for-the-badge&logo=mongodb)](https://www.mongodb.com)
[![Vite](https://img.shields.io/badge/Vite-5.4.20-646CFF?style=for-the-badge&logo=vite)](https://vitejs.dev)

[ Live ](https://hosavity.com) | [ Mobile Optimized](https://hosavity.com) |

</div>

---

##  Project Overview

**Hosavity** is a modern, enterprise-grade cloud hosting platform that provides VPS hosting, domain registration, and web hosting services. Built with cutting-edge web technologies, it offers a seamless experience for both customers and administrators with bilingual support (Arabic/English) and a comprehensive management system.

### Full-Stack MERN Architecture

This is a **complete full-stack application** built from the ground up using the **MERN stack** (MongoDB, Express.js, React, Node.js) with modern TypeScript implementation:

- **Frontend**: React 18.3.1 + TypeScript + Vite for lightning-fast development
- **Backend**: Node.js + Express.js RESTful API with comprehensive middleware
- **Database**: MongoDB with Mongoose ODM for robust data management
- **Authentication**: Complete JWT-based auth system with email verification
- **Email System**: Automated email notifications with Nodemailer
- **Task Scheduling**: Node-Cron for automated subscription management
- **Modern UI**: 50+ custom components with Radix UI and Tailwind CSS

###  Mission Statement

*"Providing stability like gravity"* - Hosavity delivers reliable, high-performance cloud infrastructure solutions with 99.9% uptime guarantee, enterprise-grade security, and 24/7 expert support.

###  Target Audience

- **Developers** seeking reliable VPS hosting
- **Businesses** requiring scalable cloud infrastructure
- **Startups** needing cost-effective hosting solutions
- **Enterprises** demanding high-performance servers

---

##  Key Features

###  Core Services

#### **VPS Hosting (Gaming/Development Servers)**
- **Ho 23**: 2 Cores, 4GB RAM, 40GB SSD - $6.99/month
- **Ho 33**: 4 Cores, 8GB RAM, 80GB SSD - $10.99/month ⭐ *Popular*
- **Ho 43**: 8 Cores, 16GB RAM, 160GB SSD - $16.99/month
- **Ho 53**: 16 Cores, 32GB RAM, 320GB SSD - $29.99/month

#### **Domain Services**
- Domain registration with competitive pricing
- Custom subdomains with SSL certificates
- Free DNS management and email forwarding
- Domain privacy protection included

#### **Web Hosting** *(Coming Soon)*
- Shared hosting plans for websites
- Unlimited bandwidth and storage options
- cPanel access and daily backups
- 99.9% uptime SLA guarantee

###  Platform Features

- **Bilingual Support**: Full Arabic and English localization with RTL layout
- **User Management**: Complete authentication system with email verification
- **Admin Dashboard**: Comprehensive subscription and user management
- **Automated Emails**: Smart notification system for subscriptions and reminders
- **Responsive Design**: Mobile-first approach with modern UI/UX
- **Enterprise Security**: JWT authentication, rate limiting, and data encryption
- **High Performance**: Optimized for speed with lazy loading and caching
- **Modern UI**: Beautiful animations with Framer Motion and custom effects

---

##  Technology Stack

###  **Complete MERN Stack Implementation**

This project showcases a **production-ready full-stack application** with enterprise-level architecture:

### **Frontend Architecture**
| Technology | Version | Purpose |
|------------|---------|---------|
| **React** | 18.3.1 | UI Framework with hooks and context |
| **TypeScript** | 5.6.3 | Type-safe development |
| **Vite** | 5.4.20 | Build tool and dev server |
| **Tailwind CSS** | 3.4.17 | Utility-first CSS framework |
| **Framer Motion** | 11.13.1 | Advanced animations and transitions |
| **Radix UI** | Latest | Accessible component primitives |
| **Wouter** | 3.3.5 | Lightweight routing solution |

### **Backend Architecture**
| Technology | Version | Purpose |
|------------|---------|---------|
| **Node.js** | 20.x | Runtime environment |
| **Express** | 4.21.2 | Web application framework |
| **MongoDB** | 8.9.3 | NoSQL database with Mongoose ODM |
| **JWT** | 9.0.3 | Authentication and authorization |
| **Nodemailer** | 7.0.11 | Email service integration |
| **Bcrypt** | 6.0.0 | Password hashing and security |
| **Helmet** | 8.1.0 | Security middleware |

### **Development & Build Tools**
- **ESBuild** - Fast JavaScript bundler
- **PostCSS** - CSS processing and optimization
- **Zod** - TypeScript-first schema validation
- **Node-Cron** - Automated task scheduling
- **Express Rate Limit** - API rate limiting



### **System Architecture**

```mermaid
graph TB
    A[Client Browser] --> B[Vite Dev Server / Static Files]
    B --> C[Express.js Server]
    C --> D[Authentication Middleware]
    C --> E[API Routes]
    E --> F[MongoDB Database]
    C --> G[Email Service]
    C --> H[Scheduler Service]

    subgraph "Frontend"
        I[React Components]
        J[Context Providers]
        K[Custom Hooks]
        L[UI Components]
    end

    subgraph "Backend Services"
        M[User Management]
        N[Subscription System]
        O[Admin Panel]
        P[Email Notifications]
    end
```





---

##  Project Structure

```
hosavity/
├── 📁 client/                    # Frontend React Application
│   ├── 📁 public/               # Static assets
│   │   ├── logodark.png         # Dark theme logo
│   │   ├── logolight.png        # Light theme logo
│   │   ├── manifest.json        # PWA manifest
│   │   ├── robots.txt           # SEO robots file
│   │   └── sitemap.xml          # SEO sitemap
│   └── 📁 src/
│       ├── 📁 components/       # React components
│       │   ├── 📁 ui/           # Reusable UI components (50+ components)
│       │   ├── AuthModal.tsx    # Authentication modal
│       │   ├── GooeyNav.jsx     # Animated navigation
│       │   ├── LaserFlow.jsx    # Background animation effect
│       │   ├── Navbar.tsx       # Main navigation component
│       │   └── ThemeToggle.tsx  # Dark/light theme switcher
│       ├── 📁 context/          # React context providers
│       │   ├── AuthContext.tsx  # Authentication state management
│       │   └── LanguageContext.tsx # Internationalization context
│       ├── 📁 hooks/            # Custom React hooks
│       │   ├── use-mobile.tsx   # Mobile detection hook
│       │   └── use-toast.ts     # Toast notification hook
│       ├── 📁 lib/              # Utility libraries
│       │   ├── i18n.ts          # Internationalization setup
│       │   ├── queryClient.ts   # React Query configuration
│       │   └── utils.ts         # Helper functions
│       └── 📁 pages/            # Application pages
│           ├── AdminDashboard.tsx # Admin management interface
│           ├── AdminLogin.tsx   # Admin authentication
│           ├── Dashboard.tsx    # User dashboard
│           ├── Landing.tsx      # Homepage with services
│           ├── not-found.tsx    # 404 error page
│           └── VerifyEmail.tsx  # Email verification page
├── 📁 server/                   # Backend Node.js Application
│   ├── db.ts                    # MongoDB connection and models
│   ├── email.ts                 # Email service configuration
│   ├── index.ts                 # Main server entry point
│   ├── routes.ts                # API routes definition
│   ├── scheduler.ts             # Automated task scheduler
│   ├── static.ts                # Static file serving
│   ├── storage.ts               # File storage utilities
│   └── vite.ts                  # Vite integration for development
├── 📁 shared/                   # Shared TypeScript definitions
│   └── schema.ts                # Zod schemas and type definitions
├── 📁 script/                   # Build and utility scripts
│   ├── build.ts                 # Production build script
│   ├── create-admin.ts          # Admin account creation
│   └── update-admin-password.ts # Admin password management
├── .env                         # Environment variables
├── .env.example                 # Environment template
├── ADMIN_SETUP.md              # Admin system documentation
├── components.json              # Shadcn/ui configuration
├── design_guidelines.md         # Design system documentation
├── package.json                 # Dependencies and scripts
├── tailwind.config.ts          # Tailwind CSS configuration
├── tsconfig.json               # TypeScript configuration
├── vercel.json                 # Deployment configuration
└── vite.config.ts              # Vite build configuration
```


---

##  Admin System

### **Admin Features**

- **Dashboard Overview**: Real-time statistics and metrics
- **User Management**: View and manage user accounts
- **Subscription Management**: Create, update, and monitor subscriptions
- **Email Notifications**: Automated email system for users
- **Analytics**: Subscription trends and revenue tracking
- **System Settings**: Platform configuration and maintenance


### **Automated Features**

- **Daily Scheduler**: Runs at 9:00 AM to check expiring subscriptions
- **Email Reminders**: Sent at 15, 7, 3, and 1 days before expiration
- **Status Updates**: Automatic status changes for expired subscriptions
- **Usage Tracking**: Monitor system performance and user activity

---

##  Internationalization

### **Supported Languages**

- **Arabic (ar)**: Full RTL support with cultural adaptations
- **English (en)**: Default language with comprehensive translations

### **Language Features**

- **Dynamic Switching**: Real-time language toggle without page reload
- **RTL Layout**: Proper right-to-left text direction for Arabic
- **Cultural Design**: Language-specific typography and spacing
- **Bilingual Emails**: Email templates in both languages
- **SEO Optimization**: Language-specific meta tags and content


---

##  Responsive Design

### **Mobile-First Approach**

- **Breakpoints**: sm (640px), md (768px), lg (1024px), xl (1280px)
- **Touch-Friendly**: Large tap targets and gesture support
- **Performance**: Optimized for mobile networks and devices
- **Adaptive UI**: Components that scale beautifully across devices

### **Device Optimization**

- **Mobile**: Streamlined navigation and touch interactions
- **Tablet**: Balanced layout with enhanced touch targets
- **Desktop**: Full-featured experience with hover effects
- **Large Screens**: Expanded layouts for professional displays

### **Performance Features**

- **Lazy Loading**: Images and components loaded on demand
- **Code Splitting**: Route-based and component-based splitting
- **Compression**: Optimized assets and bundle sizes
- **Fast Loading**: Optimized critical rendering path

---

## Security Features

### **Authentication & Authorization**

- **JWT Tokens**: Secure authentication with refresh tokens
- **Password Hashing**: Bcrypt with salt rounds for security
- **mail Verification**: Required email verification for new accounts
- **Session Management**: Secure session handling and expiration
- **Rate Limiting**: Protection against brute force attacks

### **Data Protection**

- **Input Validation**: Zod schema validation for all inputs
- **XSS Protection**: Helmet middleware for security headers
- **CORS Configuration**: Proper cross-origin resource sharing
- **Audit Logging**: Comprehensive logging for security monitoring
- **Environment Security**: Secure environment variable handling

---

##  Performance

### **Core Web Vitals**

- **LCP (Largest Contentful Paint)**: < 2.5s
- **FID (First Input Delay)**: < 100ms
- **CLS (Cumulative Layout Shift)**: < 0.1
- **TTFB (Time to First Byte)**: < 800ms

### **Optimization Strategies**

- **Bundle Optimization**: Tree shaking and code splitting
- **Image Optimization**: WebP format with lazy loading
- **Compression**: Gzip/Brotli compression for assets
- **Mobile Performance**: Optimized for mobile networks
- **Caching**: Strategic caching for static assets

### **Monitoring & Analytics**

- **Performance Metrics**: Real-time performance monitoring
- **Error Tracking**: Comprehensive error logging and reporting
- **User Analytics**: User behavior and engagement tracking
- **Conversion Tracking**: Business metrics and KPI monitoring

---

## UI/UX Design

### **Design System**

#### **Color Palette**
```css
:root {
  /* Primary Colors */
  --primary: 262 83% 58%;        /* Purple primary */
  --primary-foreground: 210 40% 98%;

  /* Secondary Colors */
  --secondary: 210 40% 96%;
  --secondary-foreground: 222.2 84% 4.9%;

  /* Accent Colors */
  --accent: 210 40% 94%;
  --accent-foreground: 222.2 84% 4.9%;

  /* Semantic Colors */
  --destructive: 0 84% 60%;
  --success: 142 76% 36%;
  --warning: 38 92% 50%;
}
```

#### **Typography**
- **Headings**: Custom heading font with multiple weights
- **Body Text**: System font stack for optimal readability
- **Arabic Support**: Proper Arabic typography with RTL layout
- **Responsive Scale**: Fluid typography that scales with screen size

#### **Animation System**
- **Framer Motion**: Advanced animations and page transitions
- **Custom Effects**: LaserFlow background and GooeyNav animations
- **Micro-interactions**: Hover effects and button animations
- **Performance**: Hardware-accelerated animations with 60fps

### **Component Library**

- **50+ UI Components**: Complete Radix UI component library
- **Consistent Design**: Unified design language across all components
- **Accessibility**: WCAG 2.1 AA compliant components
- **Customizable**: Theme-aware components with variant support

---

##  Email System

### **Email Features**

- **Automated Notifications**: Welcome emails and subscription confirmations
- **Reminder System**: Smart expiration reminders (15, 7, 3, 1 days)
- **Bilingual Templates**: Arabic and English email templates
- **Responsive Design**: Mobile-optimized email layouts
- **Branded Templates**: Professional design with company branding


---

### **Performance Optimization**

- **Asset Compression**: Gzip/Brotli compression enabled
- **Bundle Optimization**: Minified and optimized JavaScript/CSS
- **Image Optimization**: WebP format with proper caching headers
- **CDN Integration**: Static asset delivery via CDN
- **Monitoring**: Performance monitoring and error tracking

---

##  License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

### **MIT License Summary**

- **Commercial Use**: Use for commercial projects
- **Modification**: Modify and adapt the code
- **Distribution**: Distribute copies of the software
- **Private Use**: Use for private projects
- **Liability**: No warranty or liability
- **Attribution**: Include original license and copyright

---

##  Contact & Support

###  Business Contact

- **Website**: [Hosavity](https://hosavity.com)
- **Email**: [hosavity@gmail.com](mailto:hosavity@gmail.com)
- **WhatsApp**: [WhatsApp](https://wa.me/201040264618)

###  Technical Support

For technical questions or development inquiries:
- **Developer**: [BnRamadan](https://bnramadan.com)
- **Email**: [contact@bnramadan.com](mailto:contact@bnramadan.com)
---


<div align="center">

###  Built with passion for reliable cloud infrastructure

**Hosavity** - *Stability Like Gravity*

*"Deploy your applications on enterprise-grade infrastructure with lightning-fast performance, 99.9% uptime, and 24/7 expert support."*

---

</div>
