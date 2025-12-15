# Portfolio Refactoring Audit & Plan

## 1. EXISTING TEMPLATE STRUCTURE AUDIT

### Current Sections Analysis:

1. **Header/Hero Section** (lines 25-63)
   - **Purpose**: Personal introduction with profile image, name, tagline, CTA button, and visual showcase images
   - **Current Content**: "Jordan Walker", "Frontend developer and community builder from NYC", "Available For Work" button, 3 header images
   - **SWE Portfolio Mapping**: ✅ **KEEP** - Essential hero section
   - **Action**: Replace placeholder content with TODO comments

2. **Experience Section** (lines 68-133)
   - **Purpose**: Chronological work history with company logos, dates, locations, and descriptions
   - **Current Content**: 3 work entries (Qonto, Medium, Vimeo) with placeholder descriptions
   - **SWE Portfolio Mapping**: ✅ **KEEP** - Core section for SWE portfolio
   - **Action**: Keep structure, replace with TODO comments, ensure modularity

3. **Tutorials Section** (lines 135-164)
   - **Purpose**: Video/article showcase with image cards
   - **Current Content**: 2 tutorial cards with images and titles
   - **SWE Portfolio Mapping**: 🔄 **CONVERT** → "Selected Projects"
   - **Action**: Rename to "Selected Projects", adapt for project showcase

4. **Articles Section** (lines 166-216)
   - **Purpose**: Blog posts with external links
   - **Current Content**: 3 article entries with publication sources
   - **SWE Portfolio Mapping**: ❌ **REMOVE** - Not essential for SWE portfolio (can add later if needed)
   - **Action**: Remove section entirely

5. **Side Hustles Section** (lines 218-262)
   - **Purpose**: Personal projects with icons and descriptions
   - **Current Content**: 2 project cards (Tail Library, KumoNext)
   - **SWE Portfolio Mapping**: 🔄 **MERGE** → "Selected Projects"
   - **Action**: Merge into Selected Projects section

6. **Recommendations Section** (lines 264-390)
   - **Purpose**: Testimonial carousel with Alpine.js
   - **Current Content**: 4 testimonials with carousel functionality
   - **SWE Portfolio Mapping**: ⚠️ **OPTIONAL** - Keep if user has testimonials, otherwise remove
   - **Action**: Keep structure but make it optional/commentable

7. **Newsletter/Contact Section** (lines 392-403)
   - **Purpose**: Email signup form
   - **Current Content**: Email input with "Join Newsletter" button
   - **SWE Portfolio Mapping**: 🔄 **CONVERT** → "Contact" or "Let's Connect"
   - **Action**: Convert to contact form or simple contact info

8. **Footer Section** (lines 407-443)
   - **Purpose**: Logo, social links, copyright
   - **Current Content**: Initials logo SVG, social icons (X, GitHub, Facebook), copyright
   - **SWE Portfolio Mapping**: ✅ **KEEP** - Essential
   - **Action**: Replace placeholder content with TODO comments

---

## 2. REFACTORED STRUCTURE PLAN

### New Section Order (SWE Portfolio Narrative):

1. **Hero** → First impression, who you are
2. **Work Experience** → Professional credibility
3. **Selected Projects** → Technical demonstration
4. **Technical Skills** → Stack and expertise (NEW)
5. **Contact** → CTA for opportunities
6. **Footer** → Social links and branding

### Section Responsibilities:

- **Hero**: Name, role, location, brief tagline, availability status, visual showcase
- **Work Experience**: Chronological work history with company, role, dates, location, key achievements
- **Selected Projects**: 3-6 high-impact projects with images, descriptions, tech stack, links
- **Technical Skills**: Categorized skills (Languages, Frameworks, Tools, etc.)
- **Contact**: Email form or contact information
- **Footer**: Social links, copyright

---

## 3. DATA STRUCTURE APPROACH

Since this is vanilla HTML (not React/Next.js), we'll use:
- HTML comments to mark data insertion points
- Modular, reusable HTML patterns
- Clear TODO comments for all content
- Consistent structure for easy data replacement

### Example Data Structure (for reference):

```javascript
// Future data structure (if converting to React/Next.js):
const experience = [
  {
    company: "Company Name",
    role: "Role Title",
    dateRange: "2021 - Present",
    location: "City, Country",
    description: "Key achievements and responsibilities",
    logo: "company-logo.svg" // or icon
  }
];

const projects = [
  {
    title: "Project Name",
    description: "Brief description",
    image: "project-image.jpg",
    techStack: ["React", "Node.js"],
    links: {
      live: "https://...",
      github: "https://..."
    }
  }
];

const skills = {
  languages: ["JavaScript", "Python", "TypeScript"],
  frameworks: ["React", "Next.js", "Express"],
  tools: ["Git", "Docker", "AWS"]
};
```

---

## 4. CHANGES SUMMARY

### Sections to Keep:
- ✅ Hero (refactor content)
- ✅ Work Experience (refactor content)
- ✅ Footer (refactor content)

### Sections to Convert:
- 🔄 Tutorials → Selected Projects
- 🔄 Side Hustles → Merge into Selected Projects
- 🔄 Newsletter → Contact

### Sections to Remove:
- ❌ Articles (not essential for SWE portfolio)

### Sections to Add:
- ➕ Technical Skills (new section)

### Sections to Make Optional:
- ⚠️ Recommendations (keep structure, make easy to remove)

---

## 5. CODE QUALITY IMPROVEMENTS

1. **Modularity**: Each section is self-contained with clear boundaries
2. **Reusability**: Experience entries and project cards follow consistent patterns
3. **Accessibility**: Maintain ARIA labels, semantic HTML
4. **SEO**: Proper heading hierarchy, meta tags
5. **Maintainability**: Clear comments, TODO markers for all content

---

## 6. NEXT STEPS FOR USER

After refactoring, you'll need to:

1. **Replace TODO comments** with your actual:
   - Personal information (name, location, tagline)
   - Work experience entries
   - Project details
   - Technical skills
   - Contact information
   - Social media links

2. **Add/Replace Images**:
   - Profile image (`./images/user-image.jpg`)
   - Project images (replace header images or add new ones)
   - Company logos (if using custom logos)

3. **Customize Footer**:
   - Replace initials logo SVG with your initials
   - Update social media links
   - Update copyright text

4. **Optional Customizations**:
   - Add/remove testimonials section
   - Adjust number of projects shown
   - Modify color scheme (if desired, though we're keeping design system)


