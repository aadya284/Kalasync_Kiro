# KalaSync - Design Document

## System Architecture

### High-Level Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Backend       │    │   External      │
│   (Next.js)     │◄──►│   (API Layer)   │◄──►│   Services      │
│                 │    │                 │    │                 │
│ • React 19      │    │ • Authentication│    │ • Social APIs   │
│ • Tailwind CSS  │    │ • Business Logic│    │ • Payment       │
│ • Shadcn UI     │    │ • Data Layer    │    │ • AI Services   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### Technology Stack

#### Frontend
- **Framework**: Next.js 15 with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS 4
- **UI Components**: Radix UI + Shadcn UI patterns
- **Icons**: Lucide React, Tabler Icons
- **Animations**: Framer Motion
- **State Management**: React Hooks + Context API
- **Theme**: next-themes for dark/light mode

#### Backend (Future Implementation)
- **Runtime**: Node.js with TypeScript
- **Framework**: Express.js or Fastify
- **Database**: PostgreSQL with Drizzle ORM
- **Authentication**: Better Auth
- **Payment**: Stripe integration
- **File Storage**: AWS S3 or Cloudinary
- **Caching**: Redis

#### External Integrations
- **Social Media**: Instagram Basic Display API, YouTube Data API
- **AI Services**: OpenAI GPT-4, custom content analysis
- **Analytics**: Google Analytics, Mixpanel
- **Monitoring**: Sentry for error tracking

## Database Design

### Core Entities

#### Users Table
```sql
users {
  id: UUID (PK)
  email: VARCHAR(255) UNIQUE
  password_hash: VARCHAR(255)
  role: ENUM('creator', 'brand')
  created_at: TIMESTAMP
  updated_at: TIMESTAMP
  email_verified: BOOLEAN
  status: ENUM('active', 'suspended', 'pending')
}
```

#### Creator Profiles
```sql
creator_profiles {
  id: UUID (PK)
  user_id: UUID (FK -> users.id)
  display_name: VARCHAR(100)
  bio: TEXT
  niche: VARCHAR(50)
  location: VARCHAR(100)
  primary_platform: VARCHAR(50)
  follower_count: INTEGER
  engagement_rate: DECIMAL(5,2)
  avg_views: INTEGER
  created_at: TIMESTAMP
  updated_at: TIMESTAMP
}
```

#### Brand Profiles
```sql
brand_profiles {
  id: UUID (PK)
  user_id: UUID (FK -> users.id)
  company_name: VARCHAR(100)
  website: VARCHAR(255)
  industry: VARCHAR(50)
  company_size: VARCHAR(50)
  description: TEXT
  logo_url: VARCHAR(255)
  created_at: TIMESTAMP
  updated_at: TIMESTAMP
}
```

#### Campaigns
```sql
campaigns {
  id: UUID (PK)
  brand_id: UUID (FK -> brand_profiles.id)
  title: VARCHAR(200)
  description: TEXT
  requirements: TEXT
  budget_min: INTEGER
  budget_max: INTEGER
  platform: VARCHAR(50)
  niche: VARCHAR(50)
  location_preference: VARCHAR(100)
  status: ENUM('draft', 'active', 'paused', 'completed')
  deadline: DATE
  created_at: TIMESTAMP
  updated_at: TIMESTAMP
}
```

#### Campaign Applications
```sql
campaign_applications {
  id: UUID (PK)
  campaign_id: UUID (FK -> campaigns.id)
  creator_id: UUID (FK -> creator_profiles.id)
  proposal: TEXT
  proposed_rate: INTEGER
  status: ENUM('pending', 'accepted', 'rejected', 'completed')
  applied_at: TIMESTAMP
  updated_at: TIMESTAMP
}
```

#### Social Media Accounts
```sql
social_accounts {
  id: UUID (PK)
  creator_id: UUID (FK -> creator_profiles.id)
  platform: VARCHAR(50)
  username: VARCHAR(100)
  follower_count: INTEGER
  engagement_rate: DECIMAL(5,2)
  verified: BOOLEAN
  last_synced: TIMESTAMP
  created_at: TIMESTAMP
}
```

## API Design

### Authentication Endpoints
```
POST /api/auth/register
POST /api/auth/login
POST /api/auth/logout
POST /api/auth/refresh
GET  /api/auth/me
```

### Creator Endpoints
```
GET    /api/creators/profile
PUT    /api/creators/profile
GET    /api/creators/campaigns
GET    /api/creators/applications
POST   /api/creators/applications
GET    /api/creators/analytics
GET    /api/creators/earnings
```

### Brand Endpoints
```
GET    /api/brands/profile
PUT    /api/brands/profile
GET    /api/brands/campaigns
POST   /api/brands/campaigns
PUT    /api/brands/campaigns/:id
GET    /api/brands/applications
PUT    /api/brands/applications/:id
GET    /api/brands/analytics
```

### AI Strategy Endpoints
```
POST   /api/ai/generate-script
GET    /api/ai/trending-audio
GET    /api/ai/optimal-times
POST   /api/ai/content-analysis
GET    /api/ai/recommendations
```

### Marketplace Endpoints
```
GET    /api/marketplace/campaigns
GET    /api/marketplace/campaigns/:id
GET    /api/marketplace/creators
POST   /api/marketplace/search
```

## Component Architecture

### Page Structure
```
src/app/
├── page.tsx                 # Landing page
├── layout.tsx              # Root layout
├── globals.css             # Global styles
├── join/
│   ├── page.tsx           # Role selection
│   ├── creator/page.tsx   # Creator onboarding
│   └── brand/page.tsx     # Brand onboarding
├── signin/page.tsx         # Authentication
├── dashboard/
│   ├── creator/page.tsx   # Creator dashboard
│   └── brand/page.tsx     # Brand dashboard
├── marketplace/
│   ├── page.tsx           # Campaign listings
│   └── campaign/[id]/page.tsx # Campaign details
└── strategy/page.tsx       # AI strategy tools
```

### Component Hierarchy
```
src/components/
├── ui/                     # Base UI components (Shadcn)
│   ├── button.tsx
│   ├── input.tsx
│   ├── card.tsx
│   └── ...
├── navbar.tsx              # Navigation component
├── ThemeProvider.tsx       # Theme management
└── ErrorReporter.tsx       # Error handling
```

### Custom Hooks
```
src/hooks/
├── use-mobile.ts          # Mobile detection
├── use-auth.ts            # Authentication state
├── use-campaigns.ts       # Campaign data
└── use-analytics.ts       # Analytics data
```

## User Interface Design

### Design System

#### Color Palette
```css
:root {
  --primary: 120 100% 50%;      /* Bright green */
  --background: 0 0% 100%;      /* White */
  --foreground: 0 0% 3.9%;      /* Near black */
  --muted: 0 0% 96.1%;          /* Light gray */
  --border: 0 0% 89.8%;         /* Border gray */
}

[data-theme="dark"] {
  --background: 0 0% 3.9%;      /* Dark background */
  --foreground: 0 0% 98%;       /* Light text */
  --muted: 0 0% 14.9%;          /* Dark gray */
  --border: 0 0% 14.9%;         /* Dark border */
}
```

#### Typography
```css
/* Font Stack */
font-family: 'Geist', -apple-system, BlinkMacSystemFont, sans-serif;

/* Font Weights */
.font-black { font-weight: 900; }    /* Headers */
.font-bold { font-weight: 700; }     /* Emphasis */
.font-medium { font-weight: 500; }   /* Body text */

/* Font Styles */
.italic { font-style: italic; }      /* Brand elements */
.uppercase { text-transform: uppercase; } /* Labels */
```

#### Spacing & Layout
```css
/* Border Radius */
.rounded-full { border-radius: 9999px; }
.rounded-3xl { border-radius: 1.5rem; }
.rounded-2xl { border-radius: 1rem; }

/* Shadows */
.shadow-xl { box-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.1); }
.shadow-2xl { box-shadow: 0 25px 50px -12px rgb(0 0 0 / 0.25); }
```

### Component Patterns

#### Card Component
```tsx
interface CardProps {
  title: string;
  description?: string;
  children: React.ReactNode;
  variant?: 'default' | 'dark' | 'primary';
}

const Card = ({ title, description, children, variant = 'default' }) => {
  const variants = {
    default: 'bg-white dark:bg-zinc-900 border-zinc-100 dark:border-zinc-800',
    dark: 'bg-black text-white',
    primary: 'bg-primary text-black'
  };

  return (
    <div className={`rounded-[2.5rem] p-8 border-2 ${variants[variant]}`}>
      <h3 className="text-2xl font-black uppercase italic">{title}</h3>
      {description && <p className="text-zinc-500 mt-2">{description}</p>}
      <div className="mt-6">{children}</div>
    </div>
  );
};
```

#### Button Variants
```tsx
const buttonVariants = {
  default: 'bg-primary text-black hover:bg-primary/90',
  outline: 'border-2 border-zinc-200 hover:bg-zinc-50',
  ghost: 'hover:bg-zinc-100',
  destructive: 'bg-red-500 text-white hover:bg-red-600'
};

const sizeVariants = {
  sm: 'h-8 px-3 text-sm',
  default: 'h-10 px-4',
  lg: 'h-12 px-8 text-lg',
  xl: 'h-16 px-10 text-xl'
};
```

## User Experience Flow

### Creator Onboarding Flow
```
1. Landing Page → "I'm a Creator"
2. Role Selection → Creator Path
3. Step 1: Basic Info (Name, Email)
4. Step 2: Platform Selection (Instagram, YouTube, etc.)
5. Step 3: Niche & Handle
6. Dashboard Redirect
```

### Brand Onboarding Flow
```
1. Landing Page → "I'm a Brand"
2. Role Selection → Brand Path
3. Step 1: Company Info (Name, Website)
4. Step 2: Campaign Goals Selection
5. Step 3: Industry Details
6. Dashboard Redirect
```

### Campaign Discovery Flow
```
1. Creator Dashboard → "Explore Campaigns"
2. Marketplace → Filter/Search
3. Campaign Details → "Apply"
4. Application Form → Submit
5. Status Tracking → Completion
```

## Performance Optimization

### Frontend Optimization
- **Code Splitting**: Automatic with Next.js App Router
- **Image Optimization**: Next.js Image component with WebP
- **Bundle Analysis**: @next/bundle-analyzer
- **Lazy Loading**: React.lazy for heavy components
- **Caching**: SWR for data fetching and caching

### SEO Optimization
```tsx
// Metadata API usage
export const metadata: Metadata = {
  title: 'KalaSync - AI Creator Marketplace',
  description: 'Connect with top Indian creators and brands',
  keywords: 'creator, influencer, marketing, AI, India',
  openGraph: {
    title: 'KalaSync',
    description: 'The #1 AI Creator Marketplace',
    images: ['/og-image.jpg']
  }
};
```

### Accessibility Features
- **Keyboard Navigation**: Full keyboard support
- **Screen Reader**: ARIA labels and semantic HTML
- **Color Contrast**: WCAG AA compliance
- **Focus Management**: Visible focus indicators
- **Alternative Text**: Comprehensive image descriptions

## Security Considerations

### Authentication Security
- **Password Hashing**: bcrypt with salt rounds
- **JWT Tokens**: Short-lived access tokens + refresh tokens
- **Rate Limiting**: API endpoint protection
- **CSRF Protection**: Built-in Next.js protection

### Data Protection
- **Input Validation**: Zod schema validation
- **SQL Injection**: Parameterized queries with Drizzle
- **XSS Prevention**: React's built-in protection
- **HTTPS Only**: Force SSL in production

### Privacy Compliance
- **Data Minimization**: Collect only necessary data
- **User Consent**: Clear privacy policy and consent flows
- **Data Retention**: Automated cleanup policies
- **Export/Delete**: User data portability and deletion

## Deployment Architecture

### Production Environment
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   CDN           │    │   Load Balancer │    │   App Servers   │
│   (Cloudflare)  │◄──►│   (AWS ALB)     │◄──►│   (Next.js)     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                                        │
                       ┌─────────────────┐             │
                       │   Database      │◄────────────┘
                       │   (PostgreSQL)  │
                       └─────────────────┘
```

### CI/CD Pipeline
```yaml
# GitHub Actions workflow
name: Deploy to Production
on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install dependencies
        run: npm ci
      - name: Run tests
        run: npm test
      - name: Build application
        run: npm run build
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v20
```

## Monitoring & Analytics

### Application Monitoring
- **Error Tracking**: Sentry for error monitoring
- **Performance**: Web Vitals tracking
- **Uptime**: Pingdom or similar service
- **Logs**: Structured logging with Winston

### Business Analytics
- **User Behavior**: Google Analytics 4
- **Custom Events**: Mixpanel for detailed tracking
- **A/B Testing**: Vercel Edge Config for feature flags
- **Conversion Tracking**: Campaign success metrics

### Key Metrics Dashboard
```
Creator Metrics:
- Registration conversion rate
- Profile completion rate
- Campaign application rate
- Earnings per creator

Brand Metrics:
- Campaign creation rate
- Creator response rate
- Campaign completion rate
- ROI per campaign

Platform Metrics:
- Daily/Monthly active users
- Session duration
- Page load times
- Error rates
```

This design document provides a comprehensive technical blueprint for implementing the KalaSync platform, ensuring scalability, maintainability, and excellent user experience.