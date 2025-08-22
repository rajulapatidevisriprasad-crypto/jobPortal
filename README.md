# JobPortal - Full-Stack Job Portal Application

A beautiful, modern job portal built with React, TypeScript, and Tailwind CSS. This application connects job seekers with employers through an intuitive interface and powerful features.

## 🌟 Features

### For Job Seekers
- **Beautiful Dashboard** - Track applications, view progress, and manage saved jobs
- **Advanced Job Search** - Filter by location, category, type, and keywords
- **Application Tracking** - Monitor application status with progress indicators
- **Profile Management** - Complete profile setup and resume management
- **Saved Jobs** - Bookmark interesting opportunities for later

### For Employers
- **Employer Dashboard** - Manage job postings and view applicant statistics
- **Job Posting** - Create and edit job listings with detailed requirements
- **Application Management** - Review and manage candidate applications
- **Analytics** - Track job performance with views and application metrics
- **Candidate Communication** - Direct contact with potential hires

### General Features
- **Responsive Design** - Beautiful UI that works on all devices
- **Role-Based Access** - Separate experiences for employers and job seekers
- **Modern UI/UX** - Gradient designs, smooth animations, and elegant shadows
- **Professional Branding** - Consistent design system with beautiful color schemes

## 🚀 Technology Stack

- **Frontend**: React 18, TypeScript, Vite
- **Styling**: Tailwind CSS with custom design system
- **UI Components**: shadcn/ui (Radix UI primitives)
- **Routing**: React Router v6
- **State Management**: React Context API
- **Icons**: Lucide React
- **Backend**: Supabase (Authentication, Database, Real-time)

## 🎨 Design System

This project implements a professional design system with:
- **Color Palette**: Beautiful blue-purple gradients with semantic tokens
- **Typography**: Consistent font scales and weights
- **Shadows**: Elegant shadow system with glow effects
- **Animations**: Smooth transitions and micro-interactions
- **Components**: Highly reusable UI components with variants

## 📁 Project Structure

```
src/
├── components/
│   ├── ui/                 # shadcn/ui components
│   ├── Navigation.tsx      # Main navigation component
│   └── ProtectedRoute.tsx  # Route protection
├── contexts/
│   └── AuthContext.tsx     # Authentication context
├── pages/
│   ├── Home.tsx           # Landing page
│   ├── Jobs.tsx           # Job listings
│   ├── Login.tsx          # Login page
│   ├── Register.tsx       # Registration page
│   ├── EmployerDashboard.tsx    # Employer dashboard
│   ├── JobSeekerDashboard.tsx   # Job seeker dashboard
│   └── NotFound.tsx       # 404 page
├── hooks/
│   └── use-toast.ts       # Toast notifications
├── lib/
│   └── utils.ts           # Utility functions
├── App.tsx                # Main app component
├── index.css              # Global styles & design tokens
└── main.tsx               # App entry point
```

## 🛠️ Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd job-portal
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:8080`

## 🔐 Authentication

The app includes a complete authentication system with:
- User registration (choose between Employer/Job Seeker roles)
- Login with email and password
- Protected routes based on user roles
- Persistent sessions with localStorage

### Demo Accounts
- **Employer**: `employer@demo.com` / `demo123`
- **Job Seeker**: `seeker@demo.com` / `demo123`

## 🎯 Key Pages & Features

### Home Page (`/`)
- Hero section with call-to-action
- Featured job listings
- Statistics and company features
- Professional landing experience

### Jobs Page (`/jobs`)
- Advanced search and filtering
- Job cards with detailed information
- Application tracking
- Responsive grid layout

### Dashboards
- **Employer Dashboard** (`/dashboard/employer`): Job management, applicant tracking, analytics
- **Job Seeker Dashboard** (`/dashboard/seeker`): Application history, saved jobs, profile completion

## 🎨 Customization

### Design System
The design system is defined in `src/index.css` and `tailwind.config.ts`:
- Modify color tokens for different branding
- Adjust gradients and shadows
- Update typography scales
- Customize component variants

### Components
All UI components support theming through CSS variables:
```css
--primary: 260 100% 60%;           /* Main brand color */
--gradient-hero: linear-gradient(...); /* Hero gradients */
--shadow-elegant: 0 10px 30px...;     /* Elegant shadows */
```

## 🔄 Backend Integration

Currently uses mock data and localStorage for demonstration. To integrate with a real backend:

1. **Replace mock data** in components with API calls
2. **Update AuthContext** to use real authentication service
3. **Add API layer** for job management and applications
4. **Implement real-time features** for notifications

### Recommended Backend Options
- **Supabase** (recommended - has Lovable integration)
- **Firebase**
- **Custom Node.js/Express API**
- **Serverless functions**

## 📱 Responsive Design

The application is fully responsive with:
- Mobile-first approach
- Flexible grid layouts
- Touch-friendly interactions
- Progressive enhancement

## 🚀 Deployment

This project is ready for deployment on platforms like:
- **Lovable** (recommended - one-click deployment)
- **Vercel**
- **Netlify** 
- **GitHub Pages**

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🎉 What's Next?

This job portal provides a solid foundation that can be extended with:
- Real-time chat between employers and candidates
- Video interview scheduling
- Skills assessment integration
- Company reviews and ratings
- Advanced analytics and reporting
- Payment integration for premium features
- Mobile app development

---

Built with ❤️ using React, TypeScript, and Tailwind CSS
