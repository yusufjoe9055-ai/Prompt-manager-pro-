# PromptVault PWA - Detailed Visual Mockups & Wireframes

---

## 📐 DESKTOP - DASHBOARD PAGE

```
╔═══════════════════════════════════════════════════════════════════════════╗
║  [≡ PROMPTVAULT]  [🔍 Search templates...]      [🔔] [👤 Admin] [⋮]   ║
║                                                                           ║
║ ═══════════════════════════════════════════════════════════════════════ ║
║                                                                           ║
║ SIDEBAR           │  DASHBOARD                                            ║
║                   │                                                        ║
║ ┌─────────────┐   │  ┌──────────────────────────────────────────────┐   ║
║ │📊Dashboard  │   │  │  QUICK STATISTICS                            │   ║
║ │             │   │  ├──────────────────────────────────────────────┤   ║
║ │📦Templates  │   │  │                                              │   ║
║ │             │   │  │  ┌──────────┐ ┌──────────┐ ┌──────────┐    │   ║
║ │📈Analytics  │   │  │  │ 42       │ │ 7        │ │ 3        │    │   ║
║ │             │   │  │  │ Templates│ │ New This │ │ Drafts   │    │   ║
║ │⚙️ Settings  │   │  │  │          │ │ Week     │ │          │    │   ║
║ │             │   │  │  │ +10 (↑)  │ │ +3 (↑)   │ │ No change│    │   ║
║ │             │   │  │  │ vs week  │ │ vs week  │ │ vs week  │    │   ║
║ │ ─────────── │   │  │  └──────────┘ └──────────┘ └──────────┘    │   ║
║ │             │   │  │                                              │   ║
║ │ 👤 You      │   │  │  ┌──────────┐ ┌──────────┐ ┌──────────┐    │   ║
║ │ Admin       │   │  │  │ 45 min   │ │ 39       │ │ 4.8      │    │   ║
║ │             │   │  │  │ Avg Edit │ │ Published│ │ Avg      │    │   ║
║ │ [⋮ More]    │   │  │  │ Time     │ │ Templates│ │ Rating   │    │   ║
║ │             │   │  │  │ -5 (↓)   │ │ +9 (↑)   │ │ No change│    │   ║
║ │             │   │  │  │ vs week  │ │ vs week  │ │ vs week  │    │   ║
║ │ [🚪 Logout] │   │  │  └──────────┘ └──────────┘ └──────────┘    │   ║
║ │             │   │  └──────────────────────────────────────────────┘   ║
║ │             │   │                                                      ║
║ └─────────────┘   │  ┌──────────────────────────────────────────────┐   ║
║                   │  │  RECENT ACTIVITY                             │   ║
║                   │  ├──────────────────────────────────────────────┤   ║
║                   │  │                                              │   ║
║                   │  │  [Thumb]  SEO Blog Post Outline             │   ║
║                   │  │           By You • Updated 2h ago            │   ║
║                   │  │           Published • Status: Active         │   ║
║                   │  │           [View] [Edit] [Delete]            │   ║
║                   │  │                                              │   ║
║                   │  │  [Thumb]  Content Marketing Templates        │   ║
║                   │  │           By Friend • Updated 4h ago         │   ║
║                   │  │           Published • Status: Active         │   ║
║                   │  │           [View] [Edit] [Delete]            │   ║
║                   │  │                                              │   ║
║                   │  │  [Thumb]  Product Review Writer             │   ║
║                   │  │           By You • Updated 6h ago            │   ║
║                   │  │           Draft • Status: Editing            │   ║
║                   │  │           [View] [Edit] [Delete]            │   ║
║                   │  │                                              │   ║
║                   │  │  [Load More]                                 │   ║
║                   │  └──────────────────────────────────────────────┘   ║
║                   │                                                      ║
║                   │  ┌──────────────────────────────────────────────┐   ║
║                   │  │  WEEKLY PROGRESS                             │   ║
║                   │  ├──────────────────────────────────────────────┤   ║
║                   │  │                                              │   ║
║                   │  │  📊 This Week: 7 new | 14 edited            │   ║
║                   │  │  Progress: ████████░░ 70%                   │   ║
║                   │  │  Target: 10 new per week                    │   ║
║                   │  │                                              │   ║
║                   │  │  ↑ 30% more active than last week           │   ║
║                   │  │                                              │   ║
║                   │  └──────────────────────────────────────────────┘   ║
║                   │                                                      ║
╚═══════════════════════════════════════════════════════════════════════════╝

Legend:
  ✓ Left sidebar: Fixed navigation
  ✓ Right main content: Responsive grid
  ✓ Cards: Hover state lifts card, shadow expands
  ✓ Stats: KPI cards with trend indicators
  ✓ Activity: Timeline feed with thumbnails
  ✓ Animation: Staggered fade-in of cards
```

---

## 📐 DESKTOP - TEMPLATES LIBRARY

```
╔═══════════════════════════════════════════════════════════════════════════╗
║  [≡ PROMPTVAULT]  [🔍 Search templates...]      [🔔] [👤 Admin] [⋮]   ║
║                                                                           ║
║ ═══════════════════════════════════════════════════════════════════════ ║
║                                                                           ║
║ SIDEBAR           │  TEMPLATES LIBRARY                                    ║
║ (Navigation)      │                                                        ║
║                   │  [🔍 Search...]  [Category ▼] [Status ▼] [Sort ▼]   ║
║                   │  [+ Create New Template]                             ║
║                   │                                                        ║
║                   │  ┌──────────────┬──────────────┬──────────────┐      ║
║                   │  │              │              │              │      ║
║                   │  │ ┌──────────┐│ ┌──────────┐│ ┌──────────┐ │      ║
║                   │  │ │[Thumbnail]││ │[Thumbnail]││ │[Thumbnail]│ │      ║
║                   │  │ │   3:2    ││ │   3:2    ││ │   3:2    │ │      ║
║                   │  │ └──────────┘│ └──────────┘│ └──────────┘ │      ║
║                   │  │             │             │             │      ║
║                   │  │ ✓ PUBLISHED │ ○ DRAFT     │ ✓ PUBLISHED │      ║
║                   │  │             │             │             │      ║
║                   │  │ SEO Blog    │ Content     │ Product     │      ║
║                   │  │ Post Outline│ Marketing   │ Description │      ║
║                   │  │             │ Templates   │ AI         │      ║
║                   │  │ #seo        │ #content    │ #product   │      ║
║                   │  │ #content    │ #marketing  │ #ai        │      ║
║                   │  │             │             │             │      ║
║                   │  │ By You      │ By Friend   │ By You     │      ║
║                   │  │ 2h ago      │ 1d ago      │ 3d ago     │      ║
║                   │  │             │             │             │      ║
║                   │  │ [View]      │ [View]      │ [View]     │      ║
║                   │  │ [Edit]      │ [Edit]      │ [Edit]     │      ║
║                   │  │ [Delete]    │ [Delete]    │ [Delete]   │      ║
║                   │  │             │             │             │      ║
║                   │  └──────────────┴──────────────┴──────────────┘      ║
║                   │                                                        ║
║                   │  ┌──────────────┬──────────────┬──────────────┐      ║
║                   │  │              │              │              │      ║
║                   │  │ [Card 4]     │ [Card 5]     │ [Card 6]     │      ║
║                   │  │              │              │              │      ║
║                   │  └──────────────┴──────────────┴──────────────┘      ║
║                   │                                                        ║
║                   │  ┌──────────────┬──────────────┬──────────────┐      ║
║                   │  │              │              │              │      ║
║                   │  │ [Card 7]     │ [Card 8]     │ [Card 9]     │      ║
║                   │  │              │              │              │      ║
║                   │  └──────────────┴──────────────┴──────────────┘      ║
║                   │                                                        ║
║                   │  Pagination: [1] 2 3 ... 6 [Next >]                 ║
║                   │                                                        ║
╚═══════════════════════════════════════════════════════════════════════════╝

Features:
  ✓ 3-column grid (responsive)
  ✓ Search + filter bar at top
  ✓ Status badge on each card
  ✓ Category tags below title
  ✓ Author & time info
  ✓ Hover: card lifts + thumbnail zooms
  ✓ Click: navigate to detail page
```

---

## 📐 TEMPLATE EDITOR - FULL PAGE

```
╔═══════════════════════════════════════════════════════════════════════════╗
║  [← Back] [Save Draft] [Publish] [Delete] [⋮ More]                       ║
║                                                                           ║
║ TEMPLATE EDITOR: "SEO Blog Post Outline Generator"                       ║
║ ═══════════════════════════════════════════════════════════════════════ ║
║                                                                           ║
║  METADATA SECTION                                                         ║
║  ┌────────────────────────────────────────────────────────────────┐     ║
║  │                                                                │     ║
║  │ Title:       [SEO Blog Post Outline Generator          ]      │     ║
║  │ Slug:        [seo-blog-post-outline              ]      │     ║
║  │ Category:    [Content Creation                ▼]      │     ║
║  │ Tags:        [#seo #content #writing      ] [+ Add]    │     ║
║  │ Description: [Generates SEO-optimized blog post        │     ║
║  │              outlines for your target keywords...      │     ║
║  │              ]                                         │     ║
║  │                                                        │     ║
║  │ Thumbnail:                                             │     ║
║  │ ┌──────────────────────────────────────┐              │     ║
║  │ │      [Thumbnail 3:2 Preview]         │              │     ║
║  │ │      Click to replace                │              │     ║
║  │ │      Or drag and drop                │              │     ║
║  │ └──────────────────────────────────────┘              │     ║
║  │                                                        │     ║
║  └────────────────────────────────────────────────────────────────┘     ║
║                                                                           ║
║  TEMPLATE CONTENT                                                         ║
║  ┌────────────────────────────────────────────────────────────────┐     ║
║  │                                                                │     ║
║  │ [SYSTEM] [USER] [CONFIG]                                       │     ║
║  │ ═════════════════════════════════════════════════════════════ │     ║
║  │                                                                │     ║
║  │ SYSTEM PROMPT                             [145 words]         │     ║
║  │ ┌──────────────────────────────────────────────────────────┐ │     ║
║  │ │ You are an expert SEO content strategist with deep      │ │     ║
║  │ │ knowledge of search engine algorithms. Your role is to  │ │     ║
║  │ │ create comprehensive, keyword-optimized blog post       │ │     ║
║  │ │ outlines that rank highly on Google.                    │ │     ║
║  │ │                                                          │ │     ║
║  │ │ Guidelines:                                              │ │     ║
║  │ │ - Include LSI keywords naturally                         │ │     ║
║  │ │ - Structure for featured snippets                       │ │     ║
║  │ │ - Suggest heading hierarchy                             │ │     ║
║  │ │                                                          │ │     ║
║  │ │ [Syntax: Off ▼]                                          │ │     ║
║  │ └──────────────────────────────────────────────────────────┘ │     ║
║  │                                                                │     ║
║  │ USER PROMPT                               [32 words]          │     ║
║  │ ┌──────────────────────────────────────────────────────────┐ │     ║
║  │ │ Create an SEO blog outline for: {{topic}}               │ │     ║
║  │ │ Target audience: {{audience}}                           │ │     ║
║  │ │ Target keywords: {{keywords}}                           │ │     ║
║  │ │ Blog length: {{length}} words                           │ │     ║
║  │ │                                                          │ │     ║
║  │ │ [Available Variables: topic, audience, keywords, length] │ │     ║
║  │ │ [Syntax: Off ▼]                                          │ │     ║
║  │ └──────────────────────────────────────────────────────────┘ │     ║
║  │                                                                │     ║
║  └────────────────────────────────────────────────────────────────┘     ║
║                                                                           ║
║  CONFIGURATION                                                            ║
║  ┌────────────────────────────────────────────────────────────────┐     ║
║  │                                                                │     ║
║  │ Model:            [GPT-4 Turbo                         ▼]     │     ║
║  │                                                                │     ║
║  │ Max Tokens:       ◄─ 500 ──────────● 2000 ──────────► [1500]  │     ║
║  │                                                                │     ║
║  │ Temperature:      ◄─ 0.0 ───────────● 1.5 ──────────► [0.7]   │     ║
║  │                   Cold/Precise           Creative/Varied      │     ║
║  │                                                                │     ║
║  │ Top P:            ◄─ 0.0 ───────────● 1.0 ──────────► [0.9]   │     ║
║  │                                                                │     ║
║  │ Frequency Penalty ◄─ 0.0 ───────────● 2.0 ──────────► [0.0]   │     ║
║  │                                                                │     ║
║  └────────────────────────────────────────────────────────────────┘     ║
║                                                                           ║
║  EXAMPLES (Manage up to 9)                                               ║
║  ┌────────────────────────────────────────────────────────────────┐     ║
║  │                                                                │     ║
║  │ ┌─ EXAMPLE 1: "Tech Blog - AI Trends"                         │     ║
║  │ │ ────────────────────────────────────────────────────────── │     ║
║  │ │                                                             │     ║
║  │ │ Variables:                                                  │     ║
║  │ │  topic:           Latest AI Trends in 2025                 │     ║
║  │ │  audience:        Tech Professionals                       │     ║
║  │ │  keywords:        AI, machine learning, neural networks    │     ║
║  │ │  length:          2000 words                               │     ║
║  │ │                                                             │     ║
║  │ │ Expected Output:                                            │     ║
║  │ │  1. Introduction: Why AI Matters in 2025                   │     ║
║  │ │  2. Large Language Models                                  │     ║
║  │ │  3. Computer Vision Advances                               │     ║
║  │ │  4. Industry Applications                                  │     ║
║  │ │  ...                                                        │     ║
║  │ │                                                             │     ║
║  │ │ [Edit] [Remove]                                            │     ║
║  │ │                                                             │     ║
║  │ └─ EXAMPLE 2: "Finance Blog - Investment Tips"               │     ║
║  │ │ (collapsed)                                                │     ║
║  │ │ [Edit] [Remove]                                            │     ║
║  │ │                                                             │     ║
║  │ ┌─ EXAMPLE 3: "SaaS - Product Launch"                        │     ║
║  │ │ (collapsed)                                                │     ║
║  │ │ [Edit] [Remove]                                            │     ║
║  │ │                                                             │     ║
║  │ [+ Add Example] (3/9 used)                                   │     ║
║  │                                                                │     ║
║  └────────────────────────────────────────────────────────────────┘     ║
║                                                                           ║
║  VERSION HISTORY (Collapse/Expand)                                       ║
║  ┌────────────────────────────────────────────────────────────────┐     ║
║  │                                                                │     ║
║  │ v2.1 - 2h ago - by You                                        │     ║
║  │ "Improved keyword integration logic"                          │     ║
║  │ [Restore] [View Changes]                                      │     ║
║  │                                                                │     ║
║  │ v2.0 - 1d ago - by Friend                                     │     ║
║  │ "Added new finance example"                                   │     ║
║  │ [Restore] [View Changes]                                      │     ║
║  │                                                                │     ║
║  │ v1.9 - 3d ago - by You                                        │     ║
║  │ "Fixed system prompt grammar"                                 │     ║
║  │ [Restore] [View Changes]                                      │     ║
║  │                                                                │     ║
║  └────────────────────────────────────────────────────────────────┘     ║
║                                                                           ║
║  [← Back] [Save Draft] [Publish]                                        ║
║                                                                           ║
╚═══════════════════════════════════════════════════════════════════════════╝

Features:
  ✓ Sticky header with actions
  ✓ Collapsible sections
  ✓ Auto-save indicator
  ✓ Tab system for organization
  ✓ Sliders for numeric config
  ✓ Code syntax highlighting
  ✓ Expandable/collapsible examples
  ✓ Version history tracking
```

---

## 📐 ANALYTICS DASHBOARD

```
╔═══════════════════════════════════════════════════════════════════════════╗
║  [≡ PROMPTVAULT]  [🔍 Search templates...]      [🔔] [👤 Admin] [⋮]   ║
║                                                                           ║
║ ═══════════════════════════════════════════════════════════════════════ ║
║                                                                           ║
║ SIDEBAR           │  ANALYTICS & INSIGHTS                                 ║
║                   │                                                        ║
║                   │  Date Range: [This Week] [Last Week] [Custom Date >]  ║
║                   │                                                        ║
║                   │  ┌──────────────────────────────────────────────┐    ║
║                   │  │  KEY METRICS                                │    ║
║                   │  ├──────────────────────────────────────────────┤    ║
║                   │  │                                              │    ║
║                   │  │  ┌──────────┐ ┌──────────┐ ┌──────────┐    │    ║
║                   │  │  │ 7        │ │ 14       │ │ 42       │    │    ║
║                   │  │  │ New      │ │ Edited   │ │ Total    │    │    ║
║                   │  │  │ Templates│ │ Templates│ │Templates │    │    ║
║                   │  │  │ +3 (↑)   │ │ +8 (↑)   │ │ +10 (↑)  │    │    ║
║                   │  │  │ 43% vs   │ │ 57% vs   │ │ 31% vs   │    │    ║
║                   │  │  │ last wk  │ │ last wk  │ │ last wk  │    │    ║
║                   │  │  └──────────┘ └──────────┘ └──────────┘    │    ║
║                   │  │                                              │    ║
║                   │  │  ┌──────────┐ ┌──────────┐ ┌──────────┐    │    ║
║                   │  │  │ 45 min   │ │ 3        │ │ 39       │    │    ║
║                   │  │  │ Avg Edit │ │ Drafts   │ │ Published│    │    ║
║                   │  │  │ Time     │ │Templates │ │Templates │    │    ║
║                   │  │  │ -5 (↓)   │ │ +1 (↑)   │ │ +9 (↑)   │    │    ║
║                   │  │  │ 10% vs   │ │ 33% vs   │ │ 29% vs   │    │    ║
║                   │  │  │ last wk  │ │ last wk  │ │ last wk  │    │    ║
║                   │  │  └──────────┘ └──────────┘ └──────────┘    │    ║
║                   │  │                                              │    ║
║                   │  └──────────────────────────────────────────────┘    ║
║                   │                                                        ║
║                   │  ┌──────────────────────────────────────────────┐    ║
║                   │  │  WEEKLY COMPARISON CHART                    │    ║
║                   │  │  New Templates Created                      │    ║
║                   │  ├──────────────────────────────────────────────┤    ║
║                   │  │                                              │    ║
║                   │  │  3 │                                         │    ║
║                   │  │    │   ■   ■           ■     ■   ■         │    ║
║                   │  │  2 │   ■ ■ ■ ■         ■ ■       ■         │    ║
║                   │  │    │ ■ ■ ■ ■ ■       ■ ■ ■     ■ ■       │    ║
║                   │  │  1 │ ■ ■ ■ ■ ■       ■ ■ ■     ■ ■       │    ║
║                   │  │    │ ■ ■ ■ ■ ■ ■   ■ ■ ■ ■ ■   ■ ■       │    ║
║                   │  │  0 ├─────────────────────────────────────  │    ║
║                   │  │    │ Mon Tue Wed Thu Fri Sat Sun           │    ║
║                   │  │                                              │    ║
║                   │  │  Legend: [This Week] [Last Week]            │    ║
║                   │  │  This Week: 7 total | Last Week: 4 total   │    ║
║                   │  │  ↑ Trend: 75% increase in uploads          │    ║
║                   │  │                                              │    ║
║                   │  └──────────────────────────────────────────────┘    ║
║                   │                                                        ║
║                   │  ┌──────────────────────────────────────────────┐    ║
║                   │  │  CATEGORY BREAKDOWN                         │    ║
║                   │  ├──────────────────────────────────────────────┤    ║
║                   │  │                                              │    ║
║                   │  │        ╱─────────────╲                      │    ║
║                   │  │      ╱ Content        ╲                    │    ║
║                   │  │     │  Creation    ■  │ ◄─ 43% (18)        │    ║
║                   │  │      ╲ ┌──────────┐  ╱                    │    ║
║                   │  │        ╲╱──────────╲╱                      │    ║
║                   │  │                                              │    ║
║                   │  │  ■ Content Creation: 43% (18 templates)    │    ║
║                   │  │  ■ Code Generation: 29% (12 templates)    │    ║
║                   │  │  ■ SEO Tools: 14% (6 templates)           │    ║
║                   │  │  ■ Other: 14% (6 templates)               │    ║
║                   │  │                                              │    ║
║                   │  └──────────────────────────────────────────────┘    ║
║                   │                                                        ║
║                   │  ┌──────────────────────────────────────────────┐    ║
║                   │  │  ADMIN CONTRIBUTION BREAKDOWN               │    ║
║                   │  ├──────────────────────────────────────────────┤    ║
║                   │  │                                              │    ║
║                   │  │  You:                                        │    ║
║                   │  │  • Uploaded: 24 templates (57%)             │    ║
║                   │  │  • Edited: 18 templates                     │    ║
║                   │  │  • Avg editing time: 48 mins                │    ║
║                   │  │  ████████████████░░ 57%                     │    ║
║                   │  │                                              │    ║
║                   │  │  Friend:                                     │    ║
║                   │  │  • Uploaded: 18 templates (43%)             │    ║
║                   │  │  • Edited: 22 templates                     │    ║
║                   │  │  • Avg editing time: 42 mins                │    ║
║                   │  │  ██████████████░░░░ 43%                     │    ║
║                   │  │                                              │    ║
║                   │  └──────────────────────────────────────────────┘    ║
║                   │                                                        ║
║                   │  [📊 Export to PDF] [📊 Export to CSV]                │
║                   │                                                        ║
╚═══════════════════════════════════════════════════════════════════════════╝

Features:
  ✓ 6 KPI metric cards with trends
  ✓ Bar chart with dual series
  ✓ Pie chart for breakdown
  ✓ Admin contribution bars
  ✓ Date range selector
  ✓ Export options
  ✓ Color-coded insights
```

---

## 📱 MOBILE - TEMPLATES LIBRARY

```
╔═══════════════════════════════════════╗
║ [≡] [Search...]       [🔔]           ║
║                                       ║
║ TEMPLATES                             ║
║ ═══════════════════════════════════  ║
║                                       ║
║ [Search templates...]                 ║
║                                       ║
║ [Category ▼] [Status ▼] [Sort ▼]     ║
║                                       ║
║ [+ Create New Template]               ║
║                                       ║
║ ┌──────────────────────────────────┐ ║
║ │                                  │ ║
║ │ ┌────────────────────────────┐   │ ║
║ │ │   [Thumbnail 3:2]          │   │ ║
║ │ │                            │   │ ║
║ │ │ ✓ PUBLISHED                │   │ ║
║ │ └────────────────────────────┘   │ ║
║ │                                  │ ║
║ │ SEO Blog Post Outline            │ ║
║ │ #seo #content                    │ ║
║ │                                  │ ║
║ │ By You • 2h ago                  │ ║
║ │                                  │ ║
║ │ [View] [Edit] [Delete]           │ ║
║ │                                  │ ║
║ └──────────────────────────────────┘ ║
║                                       ║
║ ┌──────────────────────────────────┐ ║
║ │                                  │ ║
║ │ ┌────────────────────────────┐   │ ║
║ │ │   [Thumbnail 3:2]          │   │ ║
║ │ │                            │   │ ║
║ │ │ ○ DRAFT                    │   │ ║
║ │ └────────────────────────────┘   │ ║
║ │                                  │ ║
║ │ Content Marketing Templates      │ ║
║ │ #content #marketing              │ ║
║ │                                  │ ║
║ │ By Friend • 1d ago               │ ║
║ │                                  │ ║
║ │ [View] [Edit] [Delete]           │ ║
║ │                                  │ ║
║ └──────────────────────────────────┘ ║
║                                       ║
║ ┌──────────────────────────────────┐ ║
║ │                                  │ ║
║ │ [Card 3 similar structure]        │ ║
║ │                                  │ ║
║ └──────────────────────────────────┘ ║
║                                       ║
║ [Load More...]                        ║
║                                       ║
╚═══════════════════════════════════════╝

Mobile Optimizations:
  ✓ Single column layout
  ✓ Full-width cards
  ✓ Hamburger menu sidebar
  ✓ Touch-friendly buttons (48px min)
  ✓ Optimized font sizes
  ✓ Vertical scrolling
  ✓ Bottom-sheet modals
```

---

## 📱 MOBILE - TEMPLATE EDITOR

```
╔═══════════════════════════════════════╗
║ [←] [Save] [Publish] [Delete] [⋮]    ║
║                                       ║
║ EDIT: "SEO Blog Post..."              ║
║ ═══════════════════════════════════  ║
║                                       ║
║ Title:                                ║
║ [SEO Blog Post Outline...    ]        ║
║                                       ║
║ Category:                             ║
║ [Content Creation             ▼]     ║
║                                       ║
║ Tags:                                 ║
║ [#seo #content       ] [+ Add]        ║
║                                       ║
║ Thumbnail:                            ║
║ ┌──────────────────────────────────┐ ║
║ │  [Thumbnail 3:2]                 │ ║
║ │  Click to replace                │ ║
║ └──────────────────────────────────┘ ║
║                                       ║
║ ┌──────────────────────────────────┐ ║
║ │ [SYSTEM] [USER] [CONFIG]         │ ║
║ ├──────────────────────────────────┤ ║
║ │                                  │ ║
║ │ SYSTEM PROMPT                    │ ║
║ │                                  │ ║
║ │ [Large editable textarea]        │ ║
║ │ You are an expert SEO...         │ ║
║ │                                  │ ║
║ │ [145 words]                      │ ║
║ │                                  │ ║
║ └──────────────────────────────────┘ ║
║                                       ║
║ ┌──────────────────────────────────┐ ║
║ │ USER PROMPT                      │ ║
║ │                                  │ ║
║ │ [Large editable textarea]        │ ║
║ │ Create outline for: {{topic}}    │ ║
║ │                                  │ ║
║ │ [32 words]                       │ ║
║ │                                  │ ║
║ └──────────────────────────────────┘ ║
║                                       ║
║ ┌──────────────────────────────────┐ ║
║ │ CONFIG                           │ ║
║ │                                  │ ║
║ │ Model: [GPT-4 Turbo      ▼]     │ ║
║ │                                  │ ║
║ │ Max Tokens:                      │ ║
║ │ [◄─ 500 ──●──── 2000 ──→] 1500   │ ║
║ │                                  │ ║
║ │ Temperature:                     │ ║
║ │ [◄─ 0.0 ──●──── 2.0 ──→] 0.7    │ ║
║ │                                  │ ║
║ └──────────────────────────────────┘ ║
║                                       ║
║ ┌──────────────────────────────────┐ ║
║ │ EXAMPLES                         │ ║
║ │                                  │ ║
║ │ ┌─ Example 1: Tech Blog          │ ║
║ │ │ topic: AI Trends               │ ║
║ │ │ audience: Tech Pros            │ ║
║ │ │ [Edit] [Remove]                │ ║
║ │                                  │ ║
║ │ ┌─ Example 2: Finance            │ ║
║ │ │ (collapsed)                    │ ║
║ │ │ [Edit] [Remove]                │ ║
║ │                                  │ ║
║ │ [+ Add Example] (2/9)            │ ║
║ │                                  │ ║
║ └──────────────────────────────────┘ ║
║                                       ║
║ VERSION HISTORY                       ║
║ ┌──────────────────────────────────┐ ║
║ │ v2.1 - 2h ago - You              │ ║
║ │ "Improved keyword..."            │ ║
║ │ [Restore]                        │ ║
║ │                                  │ ║
║ │ v2.0 - 1d ago - Friend           │ ║
║ │ "Added new example"              │ ║
║ │ [Restore]                        │ ║
║ │                                  │ ║
║ └──────────────────────────────────┘ ║
║                                       ║
║ [Save Draft] [Publish]               ║
║                                       ║
╚═══════════════════════════════════════╝

Mobile Adaptations:
  ✓ Stacked layout
  ✓ Full-width inputs
  ✓ Horizontal scroll for tabs
  ✓ Collapsible sections
  ✓ Bottom action bar
  ✓ Touch-optimized sliders
  ✓ Fullscreen editor
```

---

## 🎬 INTERACTION FLOWS

### Flow 1: Creating & Publishing Template

```
START
  │
  ├─ Click [+ Create New Template]
  │   │
  │   └─ Modal: Title, Category, Description
  │       │
  │       ├─ Fill form
  │       │
  │       └─ Click [Create]
  │           │
  │           ├─ POST /api/templates
  │           │
  │           └─ Redirect to Editor
  │
  ├─ EDITOR PAGE
  │   │
  │   ├─ Fill System Prompt
  │   │   Auto-save every 30s (Draft)
  │   │
  │   ├─ Fill User Prompt with {{variables}}
  │   │   Auto-save every 30s (Draft)
  │   │
  │   ├─ Upload Thumbnail
  │   │   POST /api/templates/{id}/thumbnail
  │   │
  │   ├─ Configure: Model, Temp, Tokens
  │   │   Auto-save every 30s (Draft)
  │   │
  │   ├─ Add Examples (1-9)
  │   │   POST /api/templates/{id}/examples
  │   │
  │   └─ Click [Publish]
  │       │
  │       └─ Modal: Version, Changelog
  │           │
  │           ├─ Auto-increment version
  │           │
  │           └─ Click [Publish]
  │               │
  │               ├─ PUT /api/templates/{id}/publish
  │               │
  │               ├─ Log analytics event
  │               │
  │               ├─ Toast: "✓ Published!"
  │               │
  │               ├─ Update Dashboard
  │               │
  │               └─ Friend gets notification
  │
  END

Timeline: ~45 minutes from start to publish
```

### Flow 2: Editing Existing Template

```
START (Templates Library)
  │
  ├─ Click [Edit] on card
  │   │
  │   └─ GET /api/templates/{id}
  │       │
  │       └─ Load Editor with existing data
  │
  ├─ Editor detects concurrent edit
  │   │
  │   ├─ If Friend is editing:
  │   │   └─ Toast: "Friend editing this"
  │   │       Read-only mode
  │   │
  │   └─ If You are alone:
  │       └─ Full edit access
  │
  ├─ Make changes
  │   │
  │   └─ Auto-save every 30s (Draft)
  │
  ├─ [Save Draft] or [Publish]
  │   │
  │   ├─ If [Save Draft]:
  │   │   │
  │   │   └─ PUT /api/templates/{id}
  │   │       Toast: "Saved as draft"
  │   │
  │   └─ If [Publish]:
  │       │
  │       ├─ Modal: Version, Changelog
  │       │
  │       ├─ PUT /api/templates/{id}/publish
  │       │
  │       ├─ Create version history entry
  │       │
  │       ├─ Toast: "✓ Published!"
  │       │
  │       └─ Friend sees update notification
  │
  END
```

---

## 🎨 STATE VISUALIZATION

### Redux State Tree

```
ROOT STORE
├── auth
│   ├── user: { id, email, name, avatar }
│   ├── isAuthenticated: true
│   ├── isLoading: false
│   └── error: null
│
├── templates
│   ├── items: []
│   ├── currentTemplate: {id, title, ...}
│   ├── isLoading: false
│   ├── filters: {category: 'all', status: 'all', search: ''}
│   ├── pagination: {page: 1, total: 42, pageSize: 12}
│   └── error: null
│
├── editor
│   ├── content: {systemPrompt, userPrompt, config}
│   ├── isDirty: true
│   ├── isSaving: false
│   ├── examples: []
│   ├── history: []
│   └── error: null
│
├── analytics
│   ├── dateRange: {start: Date, end: Date}
│   ├── metrics: {newCount, editCount, totalCount}
│   ├── chartData: {weekly, categories, admins}
│   ├── isLoading: false
│   └── error: null
│
└── ui
    ├── sidebarOpen: true
    ├── notifications: [Toast]
    ├── modals: {type: 'publish', isOpen: true, data: {}}
    ├── theme: 'dark'
    └── isDarkMode: true
```

---

## 🎯 COMPONENT HIERARCHY

```
<App>
├─ <RootLayout>
│   ├─ <Header>
│   │   ├─ <Logo>
│   │   ├─ <SearchBar>
│   │   └─ <UserMenu>
│   │
│   ├─ <Sidebar>
│   │   ├─ <Navigation>
│   │   │   ├─ <NavItem>
│   │   │   ├─ <NavItem>
│   │   │   └─ <NavItem>
│   │   │
│   │   └─ <UserProfile>
│   │
│   └─ <MainContent>
│       │
│       ├─ DASHBOARD
│       │   ├─ <StatsCard> x4
│       │   ├─ <ActivityFeed>
│       │   │   └─ <ActivityCard> x N
│       │   └─ <ProgressCard>
│       │
│       ├─ TEMPLATES LIBRARY
│       │   ├─ <FilterBar>
│       │   │   ├─ <SearchInput>
│       │   │   ├─ <Select>
│       │   │   └─ <SortOptions>
│       │   │
│       │   └─ <TemplateGrid>
│       │       ├─ <TemplateCard> x N
│       │       └─ <Pagination>
│       │
│       ├─ TEMPLATE EDITOR
│       │   ├─ <EditorHeader>
│       │   │   ├─ <Button>Save
│       │   │   ├─ <Button>Publish
│       │   │   └─ <Button>Delete
│       │   │
│       │   ├─ <MetadataSection>
│       │   │   ├─ <Input>Title
│       │   │   ├─ <Select>Category
│       │   │   ├─ <ImageUpload>
│       │   │   └─ <TextArea>Description
│       │   │
│       │   ├─ <TabContainer>
│       │   │   ├─ <PromptEditor>System
│       │   │   ├─ <PromptEditor>User
│       │   │   └─ <ConfigEditor>
│       │   │
│       │   ├─ <ExampleManager>
│       │   │   ├─ <ExampleCard> x N
│       │   │   └─ <Button>Add Example
│       │   │
│       │   └─ <VersionHistory>
│       │
│       └─ ANALYTICS
│           ├─ <DateRangeSelector>
│           ├─ <MetricsGrid>
│           │   ├─ <StatsCard> x 6
│           │   └─ <TrendIndicator>
│           ├─ <WeeklyChart>
│           ├─ <CategoryChart>
│           └─ <ContributorStats>
│
├─ <Modals>
│   ├─ <CreateTemplateModal>
│   ├─ <PublishModal>
│   ├─ <DeleteConfirmModal>
│   └─ <SettingsModal>
│
├─ <NotificationContainer>
│   └─ <Toast> x N
│
└─ <Footer>
```

---

## 📊 DATA FLOW DIAGRAM

```
User Interaction (Click)
        │
        ↓
Event Handler (Redux Action)
        │
        ↓
API Call (Axios)
        │
        ├─ Firebase Auth Token attached
        ├─ Request validation
        └─ Send to backend
        │
        ↓
Backend Processing
        │
        ├─ Auth middleware (verify JWT)
        ├─ Authorization (admin check)
        ├─ Input validation (Zod)
        ├─ Business logic
        └─ Database operation (Firestore)
        │
        ↓
Response
        │
        ├─ Success: Return data
        └─ Error: Return error object
        │
        ↓
Update Redux State
        │
        ├─ Set loading: false
        ├─ Update data slice
        ├─ Clear errors
        └─ Trigger re-render
        │
        ↓
React Re-render
        │
        └─ Component shows new data
        │
        ↓
Toast Notification
        │
        └─ Show success/error message
```

---

END OF VISUAL MOCKUPS & WIREFRAMES

This detailed visual guide helps developers understand:
- Exact layout of each page
- Component relationships
- Data flow
- Mobile responsive design
- User interaction patterns
- State management structure
