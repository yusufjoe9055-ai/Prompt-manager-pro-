# Prompt Template Management PWA - Complete System Design
## Context-Aware System Architecture & Prompt Engineering Framework

---

## 📋 EXECUTIVE OVERVIEW

**Application Name:** PromptVault (Admin Edition)  
**Type:** Progressive Web App (PWA)  
**Access Level:** Admin-Only (Dual Admin Architecture)  
**Primary Use Case:** Internal prompt template management, versioning, and collaborative review before PromptBase deployment  
**Tech Stack Recommendation:** React/Next.js + Firebase/Supabase + Tailwind CSS + Framer Motion

---

## 🎯 SYSTEM DESIGN ARCHITECTURE

### 1. AUTHENTICATION & AUTHORIZATION LAYER

```
┌─────────────────────────────────────────────┐
│         ADMIN AUTHENTICATION GATE            │
├─────────────────────────────────────────────┤
│                                             │
│  ┌──────────────┐      ┌──────────────┐   │
│  │  Admin #1    │      │   Admin #2   │   │
│  │  (Email Auth)│      │  (Email Auth)│   │
│  └──────────────┘      └──────────────┘   │
│                                             │
│  ↓ JWT Token Verification ↓                │
│                                             │
│  Role-Based Access Control (RBAC)          │
│  - Full Edit Rights                        │
│  - Template Publishing Rights              │
│  - Analytics Dashboard Access              │
│                                             │
└─────────────────────────────────────────────┘
```

**Authentication Strategy:**
- Firebase Auth with Email/Password or Google OAuth (for you + friend only)
- JWT tokens stored in secure HttpOnly cookies
- Session validation on every route
- Auto-logout after 30 mins of inactivity
- Option for biometric auth on PWA app

---

## 📐 CORE DATA MODELS & SCHEMA

### Template Model
```json
{
  "id": "tpl_uuid_001",
  "title": "SEO Blog Post Outline Generator",
  "slug": "seo-blog-post-outline",
  "category": "content-creation",
  "status": "published|draft|archived",
  "version": "2.1",
  "versionHistory": [
    {
      "versionNum": "2.1",
      "createdAt": "2025-02-06T10:30:00Z",
      "upditorId": "admin_001",
      "changes": "Improved keyword integration logic"
    }
  ],
  "author": {
    "adminId": "admin_001",
    "name": "You/Friend Name",
    "avatar": "url"
  },
  "description": "Generates SEO-optimized blog post outlines",
  "tags": ["seo", "content", "writing"],
  "thumbnail": {
    "url": "s3://...",
    "uploadedAt": "2025-02-06T09:15:00Z"
  },
  "templateContent": {
    "systemPrompt": "You are an expert SEO content strategist...",
    "userPrompt": "Create an outline for: {{topic}}",
    "constraints": {
      "maxTokens": 1500,
      "temperature": 0.7,
      "model": "gpt-4"
    }
  },
  "examples": [
    {
      "exampleId": "ex_001",
      "title": "Tech Blog - AI Trends",
      "variables": {
        "topic": "Latest AI Trends in 2025",
        "targetAudience": "Tech Professionals"
      },
      "expectedOutput": "1. Introduction\n2. Key AI Trends...",
      "createdAt": "2025-02-06T10:30:00Z"
    }
    // Max 9 examples per template
  ],
  "stats": {
    "viewCount": 145,
    "usageCount": 32,
    "rating": 4.8
  },
  "metadata": {
    "createdAt": "2025-02-01T14:20:00Z",
    "updatedAt": "2025-02-06T10:30:00Z",
    "lastEditedBy": "admin_001",
    "visibility": "admin-only"
  },
  "futureListingData": {
    "promptbaseReadiness": true,
    "monetizationTier": "premium|standard|free",
    "estimatedPrice": 4.99
  }
}
```

### Analytics Event Model
```json
{
  "eventId": "evt_uuid_001",
  "adminId": "admin_001",
  "eventType": "template_created|template_edited|template_viewed",
  "templateId": "tpl_uuid_001",
  "timestamp": "2025-02-06T10:30:00Z",
  "metadata": {
    "duration": 45, // minutes spent editing
    "changesSummary": "Updated examples and constraints"
  }
}
```

---

## 🎨 UI/UX DESIGN SYSTEM

### Color Palette (Dark Mode - Modern Theme)
```
Primary Colors:
- Background: #0f172a (Slate-900)
- Surface: #1e293b (Slate-800)
- Accent: #06b6d4 (Cyan-500) - Primary CTA
- Success: #10b981 (Emerald-500)
- Warning: #f59e0b (Amber-500)
- Danger: #ef4444 (Red-500)

Text:
- Primary: #f1f5f9 (Slate-100)
- Secondary: #cbd5e1 (Slate-400)
- Muted: #94a3b8 (Slate-500)

Accent Gradients:
- Cyan → Purple: linear-gradient(135deg, #06b6d4, #8b5cf6)
- Emerald → Cyan: linear-gradient(135deg, #10b981, #06b6d4)
```

### Typography System
```
Headings:
- H1: 3.5rem (56px) - Bold, Tracking -0.02
- H2: 2.25rem (36px) - Bold, Tracking -0.015
- H3: 1.875rem (30px) - SemiBold, Tracking -0.01
- H4: 1.5rem (24px) - SemiBold

Body:
- Body-Large: 1.125rem (18px) - Regular
- Body-Regular: 1rem (16px) - Regular
- Body-Small: 0.875rem (14px) - Regular
- Caption: 0.75rem (12px) - Regular, Tracking +0.01

Font Stack: 'Inter', 'SF Pro Display', -apple-system, sans-serif
```

### Animation Library
```
Entrance Animations:
- fadeIn: 0.3s ease-out
- slideUp: 0.4s cubic-bezier(0.34, 1.56, 0.64, 1)
- scaleIn: 0.3s cubic-bezier(0.34, 1.56, 0.64, 1)

Interactive Animations:
- hover scale: 1.02 (100ms)
- button press: scale 0.98 (50ms)
- loading pulse: 2s infinite

Transition Animations:
- page transition: 0.3s ease-in-out
- drawer slide: 0.3s cubic-bezier(0.4, 0, 0.2, 1)
- modal fade: 0.2s ease-out

Micro-interactions:
- Ripple effect on button click
- Skeleton loaders while data fetching
- Toast notifications with slide-in
- Smooth scroll on anchor clicks
```

---

## 📱 INFORMATION ARCHITECTURE

```
┌────────────────────────────────────────────────────┐
│                    PROMPTVAULT                      │
├────────────────────────────────────────────────────┤
│                                                    │
│  MAIN NAVIGATION (Left Sidebar)                   │
│  ├─ 📊 Dashboard                                  │
│  ├─ 📦 Templates Library                          │
│  ├─ 📈 Analytics                                  │
│  ├─ ⚙️  Settings & Profile                        │
│  └─ 🚪 Logout                                     │
│                                                    │
│  SECONDARY NAVIGATION (Header)                    │
│  ├─ Search Bar (Global Search)                    │
│  ├─ Notification Bell                             │
│  ├─ User Profile Dropdown                         │
│  └─ PWA Install Button                            │
│                                                    │
└────────────────────────────────────────────────────┘
```

---

## 🖼️ PAGE STRUCTURE & LAYOUTS

### 1. DASHBOARD (Home Page)
```
┌─────────────────────────────────────────┐
│         DASHBOARD OVERVIEW               │
├─────────────────────────────────────────┤
│                                         │
│  ┌─────────────────────────────────┐   │
│  │  Quick Stats Section             │   │
│  │  ┌───────┐  ┌───────┐ ┌───────┐ │   │
│  │  │ Total │  │Recent │ │Drafts │ │   │
│  │  │  42   │  │   5   │ │   3   │ │   │
│  │  └───────┘  └───────┘ └───────┘ │   │
│  └─────────────────────────────────┘   │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │  Recent Activity Feed            │   │
│  │                                  │   │
│  │  [Template Card] [Template Card] │   │
│  │  Last Updated: 2h ago            │   │
│  │  Author: You | Edited: Friend    │   │
│  │                                  │   │
│  │  [Template Card] [Template Card] │   │
│  │  Last Updated: 6h ago            │   │
│  │  Author: Friend | Edited: You    │   │
│  │                                  │   │
│  │  [Load More]                     │   │
│  └─────────────────────────────────┘   │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │  Weekly Upload Preview           │   │
│  │  📊 7 new | 14 edited            │   │
│  │  Progress: ████████░░            │   │
│  │  Target: 10 new per week         │   │
│  └─────────────────────────────────┘   │
│                                         │
└─────────────────────────────────────────┘

COMPONENT BREAKDOWN:
├─ StatsCard (Reusable)
│  ├─ Icon
│  ├─ Value
│  ├─ Label
│  └─ Trend Indicator (+15% vs last week)
│
├─ ActivityFeed
│  ├─ TemplateCard (with thumbnail)
│  ├─ Meta Info (date, author, status)
│  └─ Quick Actions (view, edit, delete)
│
└─ ProgressCard
   ├─ Chart (mini progress bar)
   ├─ Comparison (vs last week)
   └─ Goal Indicator
```

### 2. TEMPLATES LIBRARY (Main Content Area)
```
┌─────────────────────────────────────────┐
│         TEMPLATES LIBRARY                │
├─────────────────────────────────────────┤
│                                         │
│  [Filter & Sort Toolbar]                │
│  ├─ Search Input                        │
│  ├─ Category Filter Dropdown            │
│  ├─ Status Filter (Draft/Published)     │
│  ├─ Sort Options (Recent/Alphabetical)  │
│  └─ [+ Create New Template Button]      │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │  GRID VIEW (3 columns)          │   │
│  │                                 │   │
│  │  ┌─────────┐ ┌─────────┐      │   │
│  │  │Template │ │Template │      │   │
│  │  │Card 1   │ │Card 2   │      │   │
│  │  │         │ │         │      │   │
│  │  │[Thumb]  │ │[Thumb]  │      │   │
│  │  │Title    │ │Title    │      │   │
│  │  │Author   │ │Author   │      │   │
│  │  │Updated  │ │Updated  │      │   │
│  │  │Status   │ │Status   │      │   │
│  │  │[Edit]   │ │[Edit]   │      │   │
│  │  └─────────┘ └─────────┘      │   │
│  │                                 │   │
│  │  ┌─────────┐ ┌─────────┐      │   │
│  │  │Template │ │Template │      │   │
│  │  │Card 3   │ │Card 4   │      │   │
│  │  └─────────┘ └─────────┘      │   │
│  │                                 │   │
│  │  [Load More / Pagination]       │   │
│  └─────────────────────────────────┘   │
│                                         │
└─────────────────────────────────────────┘

TEMPLATE CARD COMPONENT:
┌────────────────────┐
│   [Thumbnail]      │  ← 3:2 aspect ratio, lazy-loaded
│                    │
│ 📌 Status Badge    │  ← "Draft" / "Published" / "Archived"
│ (top-right)        │
│                    │
│ Title              │  ← Truncated @ 2 lines
│ "SEO Blog Post..." │
│                    │
│ Category Tag       │  ← Pills/badges
│ #content #seo      │
│                    │
│ 👤 Author Name     │  ← "by You" or "by Friend"
│ ⏱️ Updated 2h ago  │  ← Relative time
│                    │
│ [Edit] [Delete]    │  ← Action buttons
│ [View Details]     │  ← Primary CTA
└────────────────────┘

INTERACTIONS:
- Hover: Card elevation increases, thumbnail slight zoom
- Click: Navigate to template detail/editor
- Delete: Confirm modal
- Archive: Move to archive section
```

### 3. TEMPLATE EDITOR (Full-Page Modal/Dedicated Route)
```
┌──────────────────────────────────────────────────┐
│         EDIT TEMPLATE: "SEO Blog Post..."         │
├──────────────────────────────────────────────────┤
│                                                  │
│  [← Back] [Save Draft] [Publish] [Delete] [•••] │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │  TEMPLATE METADATA SECTION               │   │
│  │                                          │   │
│  │  Title: [Input Field]                   │   │
│  │  Slug: [Auto-generated / Editable]      │   │
│  │  Category: [Dropdown: Content, Code...] │   │
│  │  Tags: [Multi-select Input]              │   │
│  │  Description: [Textarea]                │   │
│  │                                          │   │
│  │  [Upload Thumbnail] or [Select]         │   │
│  │  ┌──────────────────────────┐           │   │
│  │  │ [Thumbnail Preview 3:2]  │           │   │
│  │  │ Click to replace         │           │   │
│  │  └──────────────────────────┘           │   │
│  └──────────────────────────────────────────┘   │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │  TEMPLATE CONTENT (Tabs)                 │   │
│  │  ┌──────┐ ┌──────┐ ┌──────┐             │   │
│  │  │System│ │User  │ │Config│             │   │
│  │  │Prompt│ │Prompt│ │              │   │
│  │  └──────┘ └──────┘ └──────┘             │   │
│  │                                          │   │
│  │  [System Prompt Editor (Large)]         │   │
│  │  ┌──────────────────────────────────┐   │   │
│  │  │ You are an expert SEO...        │   │   │
│  │  │                                  │   │   │
│  │  │ [Word Count: 145]                │   │   │
│  │  │ [Syntax Highlight ON/OFF]        │   │   │
│  │  └──────────────────────────────────┘   │   │
│  │                                          │   │
│  │  [User Prompt Editor (Large)]           │   │
│  │  ┌──────────────────────────────────┐   │   │
│  │  │ Create outline for: {{topic}}    │   │   │
│  │  │ Target audience: {{audience}}    │   │   │
│  │  │                                  │   │   │
│  │  │ [Word Count: 32]                 │   │   │
│  │  │ [Available Variables: topic,...]  │   │   │
│  │  └──────────────────────────────────┘   │   │
│  │                                          │   │
│  │  [Configuration Tab Content]            │   │
│  │  ├─ Model: [Dropdown: GPT-4, Claude...] │   │
│  │  ├─ Max Tokens: [Slider: 100-4000]      │   │
│  │  ├─ Temperature: [Slider: 0.0-2.0]      │   │
│  │  ├─ Top P: [Slider: 0.0-1.0]            │   │
│  │  └─ System Instructions: [Textarea]     │   │
│  │                                          │   │
│  └──────────────────────────────────────────┘   │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │  EXAMPLES SECTION                        │   │
│  │  "Manage up to 9 usage examples"         │   │
│  │                                          │   │
│  │  ┌─ Example 1: "Tech Blog"               │   │
│  │  │  ┌──────────────────────────────────┐ │   │
│  │  │  │ Variables:                       │ │   │
│  │  │  │ topic: "Latest AI Trends"       │ │   │
│  │  │  │ audience: "Tech Professionals"  │ │   │
│  │  │  │                                  │ │   │
│  │  │  │ Expected Output:                │ │   │
│  │  │  │ 1. Introduction                 │ │   │
│  │  │  │ 2. Key Trends...                │ │   │
│  │  │  │                                  │ │   │
│  │  │  │ [Edit] [Remove]                 │ │   │
│  │  │  └──────────────────────────────────┘ │   │
│  │  │                                        │   │
│  │  ┌─ Example 2: "Finance Blog"           │   │
│  │  │ ...                                    │   │
│  │  │                                        │   │
│  │  │ [+ Add Example] (if < 9)              │   │
│  │  │                                        │   │
│  │  └─────────────────────────────────────   │   │
│  │                                          │   │
│  └──────────────────────────────────────────┘   │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │  VERSION HISTORY                         │   │
│  │  Toggle: Collapse / Expand               │   │
│  │                                          │   │
│  │  v2.1 - 2h ago - by You                 │   │
│  │  "Improved keyword integration"          │   │
│  │  [Restore] [View Changes]                │   │
│  │                                          │   │
│  │  v2.0 - 1d ago - by Friend              │   │
│  │  "Added new example"                     │   │
│  │  [Restore] [View Changes]                │   │
│  │                                          │   │
│  └──────────────────────────────────────────┘   │
│                                                  │
└──────────────────────────────────────────────────┘

EDITOR INTERACTIONS:
- Auto-save draft every 30 seconds (with save indicator)
- Keyboard shortcuts: Ctrl+S (Save), Ctrl+Enter (Publish)
- Code syntax highlighting with language selection
- Character & word count indicators
- Variable autocomplete ({{var_name}})
- Undo/Redo stack management
- Unsaved changes warning
```

### 4. ANALYTICS DASHBOARD
```
┌──────────────────────────────────────────────────┐
│         ANALYTICS & PROGRESS TRACKING             │
├──────────────────────────────────────────────────┤
│                                                  │
│  ┌────────────────────────────────────────────┐  │
│  │  DATE RANGE SELECTOR                       │  │
│  │  [This Week] [Last Week] [This Month] [...]│  │
│  │  [Custom Date Range]                       │  │
│  └────────────────────────────────────────────┘  │
│                                                  │
│  ┌────────────────────────────────────────────┐  │
│  │  KEY METRICS (KPI Cards)                   │  │
│  │                                            │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐   │  │
│  │  │  New     │ │ Edited   │ │  Total   │   │  │
│  │  │ Templates│ │Templates │ │Templates │   │  │
│  │  │    7     │ │   14     │ │   42     │   │  │
│  │  │ +3 (↑)   │ │ +8 (↑)   │ │ +10 (↑)  │   │  │
│  │  │vs last wk│ │vs last wk│ │vs last wk│   │  │
│  │  └──────────┘ └──────────┘ └──────────┘   │  │
│  │                                            │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐   │  │
│  │  │Avg Edit  │ │Drafts    │ │Published │   │  │
│  │  │Time (min)│ │Templates │ │Templates │   │  │
│  │  │   45     │ │    3     │ │   39     │   │  │
│  │  │ -5 (↓)   │ │ +1 (↑)   │ │ +9 (↑)   │   │  │
│  │  │vs last wk│ │vs last wk│ │vs last wk│   │  │
│  │  └──────────┘ └──────────┘ └──────────┘   │  │
│  │                                            │  │
│  └────────────────────────────────────────────┘  │
│                                                  │
│  ┌────────────────────────────────────────────┐  │
│  │  WEEKLY COMPARISON CHART                   │  │
│  │                                            │  │
│  │  New Templates Uploaded (Bar Chart)        │  │
│  │  ┌────────────────────────────────────┐   │  │
│  │  │ 📊 [This Week] vs [Last Week]      │   │  │
│  │  │                                     │   │  │
│  │  │  Mon│ Tue│ Wed│ Thu│ Fri│ Sat│ Sun│   │  │
│  │  │     │ ───────────────────────────  │   │  │
│  │  │ TW: │ 1  │ 2  │ 1  │ 0  │ 1  │ 1  │ 1  │   │  │
│  │  │ LW: │ 1  │ 1  │ 0  │ 2  │ 0  │ 1  │ 0  │   │  │
│  │  │                                     │   │  │
│  │  │ Legend: [This Week] [Last Week]    │   │  │
│  │  └────────────────────────────────────┘   │  │
│  │                                            │  │
│  │  Performance Insights:                    │  │
│  │  • Highest activity: Wednesday (3)        │  │
│  │  • Trend: ↑ 30% increase in uploads      │  │
│  │  • Goal: 10/week | Current: 7/week       │  │
│  │                                            │  │
│  └────────────────────────────────────────────┘  │
│                                                  │
│  ┌────────────────────────────────────────────┐  │
│  │  CATEGORY BREAKDOWN (Pie/Donut Chart)      │  │
│  │                                            │  │
│  │        ╱───────╲                           │  │
│  │      ╱ Content   ╲                         │  │
│  │     │  Creation   │                        │  │
│  │     │   (18 -43%) │                        │  │
│  │      ╲           ╱                         │  │
│  │        ╲─────────╱                         │  │
│  │                                            │  │
│  │  Code Gen (12 - 29%)                      │  │
│  │  SEO Tools (6 - 14%)                      │  │
│  │  Other (6 - 14%)                          │  │
│  │                                            │  │
│  └────────────────────────────────────────────┘  │
│                                                  │
│  ┌────────────────────────────────────────────┐  │
│  │  ADMIN CONTRIBUTION BREAKDOWN              │  │
│  │                                            │  │
│  │  You:                                      │  │
│  │  • Uploaded: 24 templates (57%)            │  │
│  │  • Edited: 18 templates                    │  │
│  │  • Avg editing time: 48 mins               │  │
│  │  ████████████████░░ 57%                    │  │
│  │                                            │  │
│  │  Friend:                                   │  │
│  │  • Uploaded: 18 templates (43%)            │  │
│  │  • Edited: 22 templates                    │  │
│  │  • Avg editing time: 42 mins               │  │
│  │  ██████████████░░░░ 43%                    │  │
│  │                                            │  │
│  └────────────────────────────────────────────┘  │
│                                                  │
│  ┌────────────────────────────────────────────┐  │
│  │  EXPORT OPTIONS                            │  │
│  │  [📊 Export to PDF] [📊 Export to CSV]      │  │
│  │                                            │  │
│  └────────────────────────────────────────────┘  │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

## 🔐 SECURITY & ADMIN CONTROLS

### Authentication Flow
```
USER LOGIN FLOW:
  ↓
[Login Page - Email/Password or OAuth]
  ↓
[Firebase Authentication]
  ↓
Verification: Is user in admin list?
  ├─ YES → Generate JWT → Redirect to Dashboard
  └─ NO → Redirect to 403 Unauthorized
  ↓
[Set HttpOnly Cookie with JWT]
  ↓
Dashboard renders with full access
```

### Route Protection
```javascript
Protected Routes:
  /dashboard           → ProtectedRoute (Admin Check)
  /templates           → ProtectedRoute (Admin Check)
  /templates/[id]      → ProtectedRoute (Admin Check)
  /templates/[id]/edit → ProtectedRoute (Admin Check)
  /analytics           → ProtectedRoute (Admin Check)
  /settings            → ProtectedRoute (Admin Check)

Public Routes (before login):
  /login               → Login page
  /unauthorized        → 403 page
  /404                 → Not found page
```

---

## 🧠 STATE MANAGEMENT ARCHITECTURE

### Redux Store Structure (Recommended)
```
store/
├── slices/
│   ├── authSlice.ts
│   │   ├── user: { id, email, name, avatar }
│   │   ├── isAuthenticated: boolean
│   │   ├── isLoading: boolean
│   │   └── error: string | null
│   │
│   ├── templatesSlice.ts
│   │   ├── items: Template[]
│   │   ├── currentTemplate: Template | null
│   │   ├── isLoading: boolean
│   │   ├── filters: { category, status, search }
│   │   └── pagination: { page, pageSize, total }
│   │
│   ├── editorSlice.ts
│   │   ├── content: { systemPrompt, userPrompt, config }
│   │   ├── isDirty: boolean
│   │   ├── isSaving: boolean
│   │   ├── examples: Example[]
│   │   └── history: VersionHistory[]
│   │
│   ├── analyticsSlice.ts
│   │   ├── dateRange: { start, end }
│   │   ├── metrics: { newCount, editCount, totalCount }
│   │   ├── chartData: any
│   │   └── isLoading: boolean
│   │
│   └── uiSlice.ts
│       ├── sidebarOpen: boolean
│       ├── notifications: Toast[]
│       ├── modals: { type, isOpen, data }
│       └── theme: 'dark' | 'light'
│
└── actions/
    ├── authActions.ts
    ├── templateActions.ts
    ├── editorActions.ts
    └── analyticsActions.ts
```

---

## 🔄 DATA FLOW & INTERACTIONS

### Template Creation Flow
```
User clicks "+ Create New Template"
  ↓
[Template Creation Modal Opens]
  ├─ Title Input
  ├─ Category Select
  └─ Description Textarea
  ↓
[Click "Create"]
  ↓
[New template created with ID]
  ↓
[Auto-redirect to Editor]
  ↓
[User fills in system/user prompts]
  ↓
[Auto-save every 30 seconds]
  ↓
[Add Examples - Up to 9]
  ↓
[Upload Thumbnail]
  ↓
[Click "Publish" or "Save as Draft"]
  ↓
Analytics event logged
  ↓
Redirect to Dashboard / Templates
```

### Template Editing Flow
```
Click [Edit] on Template Card
  ↓
[Editor Page Loads with Template Data]
  ↓
[Make Changes]
  ↓
[Auto-save (Draft) - every 30 sec]
  ↓
[Version History Updated]
  ↓
[Click "Publish" or "Save Draft"]
  ↓
[Publish Modal Confirmation]
  ├─ Changelog Input
  ├─ Version Increment Auto
  └─ [Confirm Publish]
  ↓
[Update timestamp & author info]
  ↓
Analytics logged
  ↓
Toast notification "Published successfully"
```

### Collaborative Edit Scenario
```
Friend opens same template while you're editing
  ↓
[Debounce: 2-second conflict check]
  ↓
[If concurrent edits detected]
  ├─ Friend sees notification:
  │  "You is currently editing this template"
  └─ Read-only mode activated for Friend
  ↓
[Friend can still view but not edit]
  ↓
[You publish changes]
  ↓
[Friend's notification: "Template updated"]
  ↓
[Friend can now edit again or see merged changes]
```

---

## 📡 BACKEND API ENDPOINTS

### Authentication
```
POST   /api/auth/login              (credentials) → JWT
POST   /api/auth/logout             () → clear cookie
POST   /api/auth/refresh            () → new JWT
GET    /api/auth/me                 () → current user
GET    /api/auth/verify             () → token validation
```

### Templates
```
GET    /api/templates               (filters, sort) → paginated list
GET    /api/templates/:id           () → single template
POST   /api/templates               (data) → create
PUT    /api/templates/:id           (data) → update
DELETE /api/templates/:id           () → delete/archive
POST   /api/templates/:id/publish   () → publish draft
GET    /api/templates/:id/history   () → version history
POST   /api/templates/:id/restore   (version) → restore version
```

### Examples
```
POST   /api/templates/:id/examples           (example) → create
PUT    /api/templates/:id/examples/:exId     (example) → update
DELETE /api/templates/:id/examples/:exId     () → delete
```

### Thumbnails
```
POST   /api/templates/:id/thumbnail         (file) → upload to S3
DELETE /api/templates/:id/thumbnail         () → delete
GET    /api/templates/:id/thumbnail         () → get presigned URL
```

### Analytics
```
GET    /api/analytics/metrics         (dateRange) → KPIs
GET    /api/analytics/weekly-chart    (dateRange) → weekly data
GET    /api/analytics/category-breakdown           → pie chart data
GET    /api/analytics/contributor-stats           → admin stats
POST   /api/analytics/events          (event) → log event
```

### Search & Filtering
```
GET    /api/search                  (query) → global search
GET    /api/templates/filter        (category, status) → filtered
GET    /api/templates/tags          () → all available tags
```

---

## 📊 DATABASE SCHEMA (Firebase Firestore or Supabase)

### Collections/Tables

**users/**
```
users/{userId}
├── id: string
├── email: string
├── name: string
├── avatar: string
├── role: 'admin'
├── createdAt: timestamp
└── lastLogin: timestamp
```

**templates/**
```
templates/{templateId}
├── id: string
├── title: string
├── slug: string
├── description: string
├── category: string
├── tags: array
├── status: enum ('draft', 'published', 'archived')
├── version: string
├── authorId: string (ref: users/{userId})
├── thumbnail: {
│   ├── url: string (S3 path)
│   └── uploadedAt: timestamp
├── templateContent: {
│   ├── systemPrompt: string
│   ├── userPrompt: string
│   └── constraints: { model, maxTokens, temperature, topP }
├── examples: array of {
│   ├── exampleId: string
│   ├── title: string
│   ├── variables: object
│   ├── expectedOutput: string
│   └── createdAt: timestamp
├── stats: {
│   ├── viewCount: number
│   ├── usageCount: number
│   └── rating: number (1-5)
├── createdAt: timestamp
├── updatedAt: timestamp
├── lastEditedBy: string (ref: users/{userId})
└── versionHistory: array (subcollection)
```

**templates/{templateId}/versions/**
```
versions/{versionId}
├── versionNum: string
├── templateContent: { ... }
├── changelog: string
├── createdAt: timestamp
├── createdBy: string (ref: users/{userId})
└── examples: array
```

**analytics/**
```
analytics_events/{eventId}
├── eventId: string
├── adminId: string
├── eventType: enum ('template_created', 'template_edited', 'template_viewed')
├── templateId: string
├── timestamp: timestamp
├── metadata: object
└── session: string

analytics_metrics/{date}
├── date: string (YYYY-MM-DD)
├── newTemplatesCount: number
├── editedTemplatesCount: number
├── totalTemplatesCount: number
├── adminContributions: {
│   ├── [adminId]: {
│   │   ├── created: number
│   │   ├── edited: number
│   │   └── avgEditTime: number
│   └── ...
├── categoryBreakdown: object
└── timestamp: timestamp
```

---

## 🎯 KEY FEATURES & FUNCTIONALITY

### 1. Template Management
- ✅ Create/Edit/Delete templates
- ✅ Drag-and-drop file upload (thumbnail)
- ✅ Auto-save drafts every 30 seconds
- ✅ Version history with restore capability
- ✅ Status management (Draft/Published/Archived)
- ✅ Rich text editor for prompts with syntax highlighting
- ✅ Example management (up to 9 per template)
- ✅ Variable validation & autocomplete ({{varName}})

### 2. Dashboard & Overview
- ✅ Real-time activity feed
- ✅ Recent template cards (latest uploaded/edited)
- ✅ Quick stats (total count, draft count, recent updates)
- ✅ Weekly progress indicator
- ✅ Author attribution on every action
- ✅ Timestamps in relative format (2h ago, 1d ago)

### 3. Analytics & Insights
- ✅ Weekly comparison (this week vs last week)
- ✅ Daily breakdown chart
- ✅ Category distribution pie chart
- ✅ Admin contribution breakdown
- ✅ KPI cards with trend indicators
- ✅ Date range selector (this week, last week, month, custom)
- ✅ Export to PDF/CSV

### 4. Collaboration Features
- ✅ Admin presence indicators
- ✅ Concurrent edit conflict detection
- ✅ Activity timestamps showing who edited what & when
- ✅ Shared admin workspace (only 2 users)
- ✅ Simple notification of edits by other admin

### 5. Search & Navigation
- ✅ Global search across all templates
- ✅ Filter by category, status, author
- ✅ Sort by: recent, oldest, alphabetical, most edited
- ✅ Quick tag-based filtering
- ✅ Pagination or infinite scroll

### 6. PWA Features
- ✅ Offline support (service worker)
- ✅ Installable on home screen
- ✅ App manifest.json
- ✅ Fast load times (optimized assets)
- ✅ Works without internet (cached data)
- ✅ Native app-like feel
- ✅ Install prompt on supported browsers

### 7. Settings & Admin Panel
- ✅ Account settings (name, avatar, email)
- ✅ Notification preferences
- ✅ Privacy settings
- ✅ Export all data option
- ✅ Theme toggle (light/dark)
- ✅ Session management
- ✅ Activity log

---

## 🎬 ANIMATION & MICROINTERACTION SPECS

### Page Transitions
```
Fade-in on load: 0.3s ease-out
Modal entrance: Fade + Scale from center (0.25s)
Drawer slide: Slide from left (0.3s cubic-bezier(0.4, 0, 0.2, 1))
List item entrance: Staggered fade-in (0.1s delay between items)
```

### Component Interactions
```
Button hover: Slightly lift & change background (100ms)
Button press: Scale down 0.98 (50ms)
Card hover: Elevation increase + shadow expand (150ms)
Toggle switch: Smooth color transition (200ms)
Dropdown open: Fade + slide down (150ms)
Ripple effect: Spread from click point (600ms)
```

### Notifications
```
Toast appear: Slide in from bottom-right (300ms)
Toast dismiss: Fade out (200ms)
Progress bar: Smooth width animation
Loading spinner: Continuous rotation (2s infinite)
Skeleton loader: Shimmer effect (1.5s infinite)
```

### Data Loading
```
Skeleton screens: Show while loading
Fade in data: When loaded (300ms)
No jarring layout shifts
Graceful degradation for slow networks
```

---

## 📱 RESPONSIVE DESIGN BREAKPOINTS

```
Mobile:     320px - 640px    (flex, single column)
Tablet:     641px - 1024px   (2 columns, adjusted spacing)
Desktop:    1025px - 1600px  (3 columns, full layout)
Ultra-wide: 1601px+          (4 columns, max-width container)

Sidebar behavior:
- Desktop: Always visible (fixed left panel)
- Tablet: Collapsible hamburger menu
- Mobile: Full-screen overlay drawer

Grid adjustments:
- Mobile: 1 column for template cards
- Tablet: 2 columns
- Desktop: 3 columns
- Ultra: 4 columns (max)
```

---

## 🚀 PERFORMANCE OPTIMIZATIONS

```
Image Optimization:
├─ Thumbnails: WebP format with JPEG fallback
├─ Lazy loading: Intersection Observer API
├─ Thumbnail size: 300x200px (S3 optimized)
└─ CDN delivery: CloudFront/Cloudflare

Bundle Size:
├─ Code splitting: Route-based chunks
├─ Dynamic imports for modals/editors
├─ Tree-shaking: Remove unused code
└─ Minification: Gzip compression

Caching Strategy:
├─ Service Worker: Cache-first for assets
├─ API caching: 5-minute cache for templates
├─ Local storage: Unsaved drafts backup
└─ Session storage: Temporary UI state

Database Queries:
├─ Pagination: 12 templates per page
├─ Indexed searches: On title, tags, category
├─ Denormalized data: Minimize joins
└─ Analytics aggregation: Pre-computed daily metrics
```

---

## 🔔 NOTIFICATION SYSTEM

### In-App Notifications
```
Toast Types:
├─ Success: "Template published successfully" (green, 3s)
├─ Error: "Failed to save. Please try again." (red, 5s)
├─ Warning: "You have unsaved changes" (yellow, 3s)
├─ Info: "Friend just edited this template" (blue, 3s)
└─ Loading: "Saving..." (spinner, no timeout)

Notification Position: Top-right corner
Max concurrent: 3 notifications
Queue: Additional notifications wait for dismissal

Push Notifications (Optional PWA Feature):
├─ "New template added by Friend"
├─ "Your template was edited"
└─ "Analytics: Weekly report ready"
```

---

## 📋 PROMPT ENGINEERING BEST PRACTICES EMBEDDED

### For Template Creation:
1. **System Prompt Guidelines:**
   - Start with role definition: "You are an expert in..."
   - Include context constraints
   - Specify output format
   - Mention edge cases

2. **User Prompt Guidelines:**
   - Use clear variable placeholders: {{variableName}}
   - Include examples of good input
   - Specify output format requirements
   - Add success criteria

3. **Configuration Tips:**
   - Temperature: 0.7-0.8 for creative, 0.3-0.5 for precise
   - Max tokens: Set reasonable limits to save costs
   - Model selection: Use latest available model

4. **Example Documentation:**
   - Every template should have ≥1 example
   - Examples should cover different use cases
   - Show actual variable values (not placeholders)
   - Include expected output (not just input)

---

## 🗂️ PROJECT FILE STRUCTURE

```
promptvault-pwa/
├── public/
│   ├── manifest.json              (PWA metadata)
│   ├── service-worker.js          (offline support)
│   ├── icons/
│   │   ├── icon-192.png
│   │   ├── icon-512.png
│   │   └── favicon.ico
│   └── images/
│       └── logos/
│
├── src/
│   ├── app/
│   │   ├── layout.tsx             (root layout)
│   │   ├── page.tsx               (redirects to /dashboard)
│   │   ├── login/
│   │   │   ├── page.tsx
│   │   │   └── layout.tsx
│   │   ├── dashboard/
│   │   │   ├── page.tsx
│   │   │   └── layout.tsx
│   │   ├── templates/
│   │   │   ├── page.tsx           (library/grid view)
│   │   │   ├── layout.tsx
│   │   │   ├── [id]/
│   │   │   │   ├── page.tsx       (detail view)
│   │   │   │   ├── edit/
│   │   │   │   │   └── page.tsx   (editor)
│   │   │   │   └── layout.tsx
│   │   │   └── new/
│   │   │       └── page.tsx       (create new)
│   │   ├── analytics/
│   │   │   ├── page.tsx
│   │   │   └── layout.tsx
│   │   ├── settings/
│   │   │   ├── page.tsx
│   │   │   └── layout.tsx
│   │   └── unauthorized/
│   │       └── page.tsx
│   │
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Sidebar.tsx
│   │   │   ├── Header.tsx
│   │   │   ├── Footer.tsx
│   │   │   └── Navigation.tsx
│   │   ├── cards/
│   │   │   ├── TemplateCard.tsx
│   │   │   ├── StatsCard.tsx
│   │   │   ├── ActivityCard.tsx
│   │   │   └── ExampleCard.tsx
│   │   ├── modals/
│   │   │   ├── CreateTemplateModal.tsx
│   │   │   ├── DeleteConfirmModal.tsx
│   │   │   └── PublishModal.tsx
│   │   ├── editors/
│   │   │   ├── TemplateEditor.tsx
│   │   │   ├── PromptEditor.tsx
│   │   │   ├── ExampleEditor.tsx
│   │   │   └── ConfigEditor.tsx
│   │   ├── dashboard/
│   │   │   ├── QuickStats.tsx
│   │   │   ├── ActivityFeed.tsx
│   │   │   ├── RecentTemplates.tsx
│   │   │   └── ProgressCard.tsx
│   │   ├── analytics/
│   │   │   ├── MetricsGrid.tsx
│   │   │   ├── WeeklyChart.tsx
│   │   │   ├── CategoryChart.tsx
│   │   │   ├── ContributorStats.tsx
│   │   │   └── DateRangeSelector.tsx
│   │   ├── common/
│   │   │   ├── Button.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Textarea.tsx
│   │   │   ├── Select.tsx
│   │   │   ├── Modal.tsx
│   │   │   ├── Toast.tsx
│   │   │   ├── Loader.tsx
│   │   │   ├── Badge.tsx
│   │   │   ├── Skeleton.tsx
│   │   │   └── Tooltip.tsx
│   │   └── search/
│   │       ├── SearchBar.tsx
│   │       ├── FilterPanel.tsx
│   │       └── SortOptions.tsx
│   │
│   ├── store/
│   │   ├── store.ts               (Redux configuration)
│   │   ├── slices/
│   │   │   ├── authSlice.ts
│   │   │   ├── templatesSlice.ts
│   │   │   ├── editorSlice.ts
│   │   │   ├── analyticsSlice.ts
│   │   │   └── uiSlice.ts
│   │   └── actions/
│   │       ├── authActions.ts
│   │       ├── templateActions.ts
│   │       ├── editorActions.ts
│   │       └── analyticsActions.ts
│   │
│   ├── lib/
│   │   ├── api/
│   │   │   ├── client.ts          (HTTP client config)
│   │   │   ├── templates.ts       (template API calls)
│   │   │   ├── auth.ts            (auth API calls)
│   │   │   ├── analytics.ts       (analytics API calls)
│   │   │   └── upload.ts          (S3 upload handling)
│   │   ├── firebase/
│   │   │   ├── config.ts
│   │   │   ├── auth.ts
│   │   │   └── db.ts
│   │   ├── hooks/
│   │   │   ├── useAuth.ts
│   │   │   ├── useTemplates.ts
│   │   │   ├── useEditor.ts
│   │   │   ├── useAnalytics.ts
│   │   │   ├── useNotification.ts
│   │   │   └── useLocalStorage.ts
│   │   ├── utils/
│   │   │   ├── validators.ts      (prompt validation)
│   │   │   ├── formatters.ts      (date, text formatting)
│   │   │   ├── storage.ts         (localStorage helpers)
│   │   │   ├── debounce.ts
│   │   │   └── constants.ts
│   │   └── types/
│   │       ├── index.ts           (all TypeScript types)
│   │       ├── template.ts
│   │       ├── user.ts
│   │       ├── analytics.ts
│   │       └── api.ts
│   │
│   ├── styles/
│   │   ├── globals.css            (Tailwind + custom)
│   │   ├── animations.css         (animation definitions)
│   │   └── variables.css          (CSS variables)
│   │
│   ├── middleware.ts              (auth middleware for routes)
│   └── env.local                  (environment variables)
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── docs/
│   ├── API.md
│   ├── ARCHITECTURE.md
│   ├── DEPLOYMENT.md
│   └── CONTRIBUTING.md
│
├── .env.local                     (local secrets - NOT in git)
├── .env.example                   (template for env vars)
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
├── package.json
└── README.md
```

---

## 🛠️ TECH STACK RECOMMENDATIONS

```
Frontend:
├─ Framework: Next.js 14+ (React 19)
├─ State Management: Redux Toolkit
├─ Styling: Tailwind CSS + CSS Modules
├─ Animations: Framer Motion
├─ UI Components: Radix UI / Headless UI
├─ Forms: React Hook Form + Zod validation
├─ HTTP Client: Axios / Fetch API
└─ Utilities: day.js, lodash-es

Backend:
├─ Runtime: Node.js (Express/Fastify)
├─ Database: Firebase Firestore OR Supabase (PostgreSQL)
├─ Auth: Firebase Authentication
├─ File Storage: AWS S3 / Cloudinary
├─ Analytics: Custom logging + Firebase Analytics
├─ Real-time: Firebase Realtime DB (concurrent edits)
└─ Queuing: Bull/BullMQ (background jobs)

Infrastructure:
├─ Hosting: Vercel / Netlify / AWS Amplify
├─ CDN: CloudFront / Cloudflare
├─ Monitoring: Sentry (errors)
├─ Analytics: Mixpanel (user behavior)
└─ Testing: Jest, Vitest, Playwright

PWA Tools:
├─ Workbox (service worker)
├─ Web Manifest
├─ PWA Install Prompt
└─ Lighthouse CI (performance monitoring)
```

---

## 🚀 DEPLOYMENT CHECKLIST

```
Pre-Launch:
☑ All authentication routes protected
☑ Admin list hardcoded/env-verified
☑ Sensitive API keys in environment variables
☑ Database security rules configured
☑ S3 bucket access restricted to app
☑ CORS properly configured
☑ Rate limiting on API endpoints
☑ Input validation on all forms
☑ XSS protection enabled
☑ CSRF tokens implemented

Testing:
☑ Auth flow tested (login/logout)
☑ Template CRUD tested
☑ File upload tested
☑ Concurrent edit conflicts tested
☑ Analytics logging verified
☑ PWA offline mode tested
☑ Performance benchmarks met
☑ Mobile responsiveness tested
☑ Accessibility (WCAG 2.1 AA) tested
☑ Cross-browser tested (Chrome, Firefox, Safari, Edge)

Post-Launch:
☑ Monitor error rates (Sentry)
☑ Track performance metrics
☑ Set up automated backups
☑ Enable HTTPS/SSL
☑ Configure analytics dashboard
☑ Set up support/feedback channel
☑ Document for future reference
└ Celebrate! 🎉
```

---

## 📝 EXAMPLE WORKFLOW

### User Story: Creating a New Template

**As an admin, I want to create and publish a new prompt template so that my team can use it and eventually list it on PromptBase.**

```
STEPS:
1. User clicks "+ Create New Template" button
2. Modal appears with:
   - Title input
   - Category dropdown
   - Description textarea
3. User fills form and clicks "Create"
4. New template created in DRAFT status
5. Editor page loads
6. User fills in:
   - System Prompt (e.g., "You are an expert SEO...")
   - User Prompt with variables (e.g., "Create outline for: {{topic}}")
   - Configuration (model, temp, tokens)
7. User uploads thumbnail
8. User adds 3 examples:
   - Example 1: Tech blog topic
   - Example 2: Business topic
   - Example 3: SaaS topic
9. Every 30 seconds auto-save occurs
10. User clicks "Publish"
11. Publish modal shows:
    - Version number (auto-incremented)
    - Changelog input
    - [Confirm Publish] button
12. Template published
13. Toast: "Template published successfully"
14. Activity logged to analytics
15. Friend receives notification: "[Name] published new template: [Title]"
16. Redirect to dashboard
17. New template appears in Activity Feed
18. Analytics metrics updated
```

---

## 🎓 USAGE FOR PROMPTBASE LISTING

**How templates flow from PromptVault to PromptBase:**

```
PromptVault (Admin Tool):
┌─ Create template
├─ Add examples
├─ Add thumbnail
├─ Test iterations
├─ Version control
├─ Publish to PromptVault
└─ Mark as "PromptBase Ready"
    │
    ↓
PromptBase (Marketplace):
┌─ Export template
├─ Set pricing tier
├─ Write description for marketplace
├─ Add tags/categories
├─ Publish to marketplace
└─ Start earning ✨
```

**Data exported to PromptBase:**
- Template content (system + user prompts)
- Configuration parameters
- Thumbnail image
- Examples (up to 9)
- Tags & category
- Description
- Version history (for updates)

---

## 📚 ADDITIONAL RESOURCES & DOCUMENTATION

```
For Future Development:
├─ README.md - Setup and installation
├─ API.md - Endpoint documentation
├─ ARCHITECTURE.md - System design details
├─ DEPLOYMENT.md - Deploy to production
├─ CONTRIBUTING.md - Guidelines for updates
├─ PROMPT_GUIDELINES.md - Template creation best practices
└─ TROUBLESHOOTING.md - Common issues & fixes
```

---

## 🎯 SUCCESS METRICS

```
User Engagement:
✓ Average session duration > 30 mins
✓ Daily active user: 2 (both admins)
✓ Templates created per week: > 5
✓ Example coverage: 100% (all templates)
✓ Publish rate: 90%+ of templates published

Quality Metrics:
✓ Template version control: <10% errors on restore
✓ File upload success: 99%+
✓ Page load time: <2s on 4G
✓ Lighthouse score: >90
✓ Zero 404 errors (protected routes)

PromptBase Success:
✓ All published templates ready for listing
✓ >50 templates accumulated in 6 months
✓ >$10K revenue from PromptBase sales (goal)
✓ 4.5+ average rating on PromptBase
```

---

END OF SYSTEM DESIGN DOCUMENT
```