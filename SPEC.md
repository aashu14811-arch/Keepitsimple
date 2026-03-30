# Static Ultra-Lightweight Blog - Specification

## Project Overview
- **Project Name**: Minimal Blog
- **Type**: Static blog website with admin panel
- **Core Functionality**: A no-frills, ultra-low-bandwidth blog system using localStorage for data persistence
- **Target Users**: Bloggers who want a simple, fast, self-hosted static blog

## Technology Stack
- Pure HTML/CSS/JavaScript
- marked.js CDN for markdown parsing
- SHA-256 for password hashing (Web Crypto API)
- localStorage for data persistence
- System fonts only

## UI/UX Specification

### Color Palette
- **Background**: #fafafa (light gray)
- **Surface**: #ffffff (white)
- **Primary Text**: #1a1a1a (near black)
- **Secondary Text**: #666666 (medium gray)
- **Accent**: #0066cc (blue)
- **Accent Hover**: #004499 (dark blue)
- **Border**: #e0e0e0 (light border)
- **Error**: #cc0000 (red)
- **Success**: #008800 (green)
- **Ad Placeholder Background**: #f0f0f0

### Typography
- **Font Family**: system-ui, -apple-system, "Segoe UI", Roboto, Helvetica, Arial, sans-serif
- **Heading Font**: Same as body
- **Base Size**: 16px
- **Line Height**: 1.6
- **H1**: 2rem, font-weight: 700
- **H2**: 1.5rem, font-weight: 600
- **Body**: 1rem, font-weight: 400

### Layout
- **Max Width**: 800px (content), 320px (sidebar)
- **Padding**: 1rem (mobile), 2rem (desktop)
- **Spacing**: 1rem between elements

### Responsive Breakpoints
- **Mobile**: < 640px
- **Tablet**: 640px - 1024px
- **Desktop**: > 1024px

## Page Specifications

### 1. index.html (Blog List)
- Header with blog title "Minimal Blog" and "Admin" link
- Blog posts list (10 per page)
- Each post shows: title, date, excerpt (first 150 chars)
- Pagination at bottom (Previous/Next)
- Ads between posts (every 3 posts)
- Footer with copyright

### 2. post.html (Single Post)
- Header with back link and blog title
- Post title, date, full content (markdown rendered)
- "You Might Also Like" section (3 random posts)
- Ads at bottom before related posts
- Footer

### 3. admin.html (Admin Panel)
- Login form (if not authenticated)
- Dashboard (if authenticated): shows post list
- Create new post form
- Edit post form
- Delete post functionality
- Logout button
- Password: "Hithesh14811#" stored as SHA-256

## Components

### Blog Post Card
- Title (link to post.html?id=timestamp)
- Date in "YYYY-MM-DD" format
- Excerpt (plain text, first 150 chars of markdown-stripped content)
- Click to read more

### Pagination
- Previous/Next buttons
- Current page indicator "Page X of Y"
- Disabled state when at bounds

### Ad Placeholder
- Dimensions: 300x250px
- Background: #f0f0f0
- Border: 1px solid #e0e0e0
- Text: "Advertisement" (bold) + "Your Ad Here" (smaller)
- Lazy loaded via Intersection Observer

### Admin Login Form
- Password input (type="password")
- Submit button
- Error message display

### Post Editor
- Title input (text)
- Content textarea (markdown)
- Save button
- Cancel button (for edit mode)

## Functionality Specification

### Data Structure
```javascript
{
  posts: [
    {
      id: "timestamp",
      title: "Post Title",
      content: "Markdown content here",
      date: "2024-01-01",
      slug: "post-title"
    }
  ],
  adminHash: "sha256 hash of password"
}
```

### Core Features

#### Blog List (index.html)
- Load posts from localStorage
- Sort by date (newest first)
- Paginate 10 posts per page
- Display ads every 3 posts
- Show excerpt (strip markdown, truncate 150 chars)

#### Single Post (post.html)
- Load post by ID from URL query param
- Render markdown to HTML via marked.js
- Show "You Might Also Like" (3 random posts excluding current)
- Lazy load ads

#### Admin Panel (admin.html)
- Check authentication via sessionStorage
- Login: hash password with SHA-256, compare with stored hash
- First login: store hash in localStorage
- CRUD operations on posts
- Generate slug from title

### Lazy Loading Ads
- Use Intersection Observer API
- Ad elements have data-ad attribute
- When entering viewport, add "loaded" class
- Initial bandwidth: no external requests

### Security
- Password hashed with SHA-256 (Web Crypto API)
- Session stored in sessionStorage
- Admin page checks session on load
- Redirect to login if no session

## Acceptance Criteria

### Performance
- [ ] Total page size < 50KB (excluding marked.js CDN)
- [ ] No external fonts
- [ ] No images
- [ ] No tracking scripts

### Functionality
- [ ] Blog list shows posts with pagination
- [ ] Single post renders markdown correctly
- [ ] Admin login works with password "Hithesh14811#"
- [ ] Create, edit, delete posts works
- [ ] You Might Also Like shows 3 random posts
- [ ] Ads lazy load on scroll

### Design
- [ ] Responsive on mobile/tablet/desktop
- [ ] System fonts used throughout
- [ ] Clean, readable typography
- [ ] No visual clutter

### SEO
- [ ] Basic meta tags present
- [ ] noindex on admin pages
- [ ] Open Graph tags for social sharing
