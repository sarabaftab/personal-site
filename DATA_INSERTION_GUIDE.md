# Data Insertion Guide

This guide explains where and how to insert your personal data into the refactored portfolio template.

## Table of Contents
1. [Hero Section](#hero-section)
2. [Work Experience](#work-experience)
3. [Selected Projects](#selected-projects)
4. [Technical Skills](#technical-skills)
5. [Recommendations (Optional)](#recommendations-optional)
6. [Contact Section](#contact-section)
7. [Footer](#footer)

---

## Hero Section

**Location:** Lines 49-62 in `index.html`

### What to Update:

1. **Profile Image** (Line 51)
   ```html
   <img src="./images/user-image.jpg" alt="Profile Image" />
   ```
   - Replace `./images/user-image.jpg` with your profile photo path
   - Update `alt` text with your name

2. **Name** (Line 54)
   ```html
   <h1>Your Name</h1>
   ```
   - Replace "Your Name" with your actual name

3. **Role/Tagline** (Line 55)
   ```html
   <p>Software Engineer | Location</p>
   ```
   - Examples: "Software Engineer | San Francisco, CA"
   - Or: "Full Stack Developer | Remote"
   - Or: "Backend Engineer | New York, NY"

4. **CTA Button** (Line 56)
   ```html
   <a href="#contact">Available For Work</a>
   ```
   - Update text if needed (e.g., "Open to Opportunities", "Hiring")
   - Link already points to contact section

5. **Header Images** (Lines 58-61)
   - Replace with project screenshots or remove if not needed
   - Currently shows 3 images; adjust quantity as needed

---

## Work Experience

**Location:** Lines 68-108 in `index.html`

### Structure:
Each experience entry follows this pattern:
```html
<article class="p-5 rounded-xl ...">
  <div class="sm:flex gap-5">
    <!-- Company Logo/Icon -->
    <div class="shrink-0 w-10 h-10 ...">
      <!-- SVG or icon here -->
    </div>
    <div>
      <div class="space-y-1.5 mb-3">
        <div>Date Range</div>
        <h3>Role Title at Company Name</h3>
        <div>City, Country</div>
      </div>
      <p>Description of role and achievements</p>
    </div>
  </div>
</article>
```

### What to Update for Each Entry:

1. **Company Logo/Icon** (Lines 75-79)
   - Replace SVG with company logo or use a generic icon
   - You can use company colors in the SVG `fill` attribute

2. **Date Range** (Line 82)
   ```html
   <div>2021 - Present</div>
   ```
   - Format: "YYYY - Present" or "YYYY - YYYY"

3. **Role and Company** (Line 84)
   ```html
   <h3>Role Title at Company Name</h3>
   ```
   - Example: "Senior Software Engineer at Google"
   - Make it a link if company has a website

4. **Location** (Line 86)
   ```html
   <div>City, Country</div>
   ```
   - Example: "San Francisco, CA" or "Remote"

5. **Description** (Line 88)
   ```html
   <p>Brief description of your role, key achievements, and impact.</p>
   ```
   - Focus on:
     - Technical contributions
     - Measurable outcomes (e.g., "Improved performance by 40%")
     - Technologies used
     - Team size or scope of work

### Adding More Entries:
- Copy the entire `<article>` block (lines 73-91)
- Paste after existing entries
- Update all TODO comments within the new entry

---

## Selected Projects

**Location:** Lines 115-178 in `index.html`

### Two Project Card Formats:

#### Format 1: Image-based (Lines 140-150)
Best for projects with screenshots:
```html
<article class="relative aspect-video ...">
  <figure>
    <img src="./images/tutorial-01.jpg" alt="Project Name" />
  </figure>
  <div>
    <h3><a href="#0">Project Name</a></h3>
  </div>
</article>
```

**What to Update:**
- Image path: `./images/tutorial-01.jpg`
- Project name in `<h3>` and `alt` attribute
- Link URL in `<a href="#0">`

#### Format 2: Text-based with Icon (Lines 153-177)
Best for projects without images:
```html
<article class="relative p-5 ...">
  <div class="w-11 h-11 ...">
    <!-- Icon/SVG here -->
  </div>
  <div>
    <h3><a href="#0">Project Name</a></h3>
    <p>Brief description and tech stack.</p>
  </div>
</article>
```

**What to Update:**
- Icon/SVG (lines 160-165)
- Project name
- Description and tech stack
- Link URL

### Project Information to Include:

1. **Project Name**
   - Clear, descriptive title

2. **Description**
   - What problem it solves
   - Key features
   - Technologies used
   - Impact or results (if applicable)

3. **Links**
   - Live demo URL
   - GitHub repository
   - Case study or blog post

4. **Images**
   - Screenshots or mockups
   - Recommended size: 600x338px (aspect ratio 16:9)

### Adding More Projects:
- Copy either format template
- Paste in the grid container
- Update all TODO comments

---

## Technical Skills

**Location:** Lines 185-203 in `index.html`

### Structure:
```html
<div>
  <h3>Category Name</h3>
  <div class="flex flex-wrap gap-2">
    <span class="px-3 py-1.5 ...">Skill Name</span>
    <span class="px-3 py-1.5 ...">Skill Name</span>
  </div>
</div>
```

### Recommended Categories:

1. **Languages**
   - JavaScript, TypeScript, Python, Java, Go, Rust, etc.

2. **Frameworks & Libraries**
   - React, Next.js, Vue, Angular, Express, Django, etc.

3. **Tools & Platforms**
   - Git, Docker, AWS, GCP, Kubernetes, CI/CD, etc.

4. **Databases**
   - PostgreSQL, MongoDB, Redis, MySQL, etc.

5. **Other**
   - Testing (Jest, Cypress), Design Systems, etc.

### What to Update:

1. **Category Name** (Line 191)
   ```html
   <h3>Category Name</h3>
   ```

2. **Skill Tags** (Lines 193-195)
   ```html
   <span>Skill Name</span>
   ```
   - Copy the `<span>` element for each skill
   - Keep skills relevant and current

### Adding More Categories:
- Copy the entire category `<div>` (lines 189-197)
- Paste after existing categories
- Update category name and skills

---

## Recommendations (Optional)

**Location:** Lines 210-290 in `index.html`

### When to Include:
- If you have testimonials from colleagues, managers, or clients
- If you have LinkedIn recommendations you can quote
- If you want to add social proof

### When to Remove:
- If you don't have testimonials yet
- If you prefer a more minimal portfolio

**To Remove:** Delete the entire `<section id="recommendations">` block (lines 210-290)

### Structure:
```html
<article class="shrink-0 w-[66.6667%] ...">
  <div class="flex items-center space-x-3 mb-4">
    <img src="./images/testimonial-01.jpg" alt="Recommender Name" />
    <div>
      <h3><a href="#0">Recommender Name</a></h3>
      <p>Title, Company</p>
    </div>
  </div>
  <p>Testimonial text goes here.</p>
</article>
```

### What to Update:

1. **Recommender Photo** (Line 281)
   - Use their photo or a placeholder
   - Update `alt` text

2. **Recommender Name** (Line 284)
   - Full name
   - Link to their LinkedIn or profile

3. **Title and Company** (Line 286)
   ```html
   <p>Title, Company</p>
   ```
   - Example: "Senior Engineer, Google"

4. **Testimonial Text** (Line 289)
   - Quote their recommendation
   - Keep it concise and impactful

### Adding More Testimonials:
- Copy the `<article>` block (lines 279-290)
- Paste before the closing `</div>` on line 330
- Update all TODO comments

---

## Contact Section

**Location:** Lines 293-318 in `index.html`

### Two Options:

#### Option 1: Email Form (Default)
```html
<form>
  <div class="flex ...">
    <input type="email" placeholder="Enter your email..." />
    <button>Send Message</button>
  </div>
</form>
```

**Note:** This is a frontend-only form. To make it functional:
- Connect to a form service (Formspree, Netlify Forms, etc.)
- Add backend endpoint
- Or replace with Option 2

#### Option 2: Simple Contact Info
Uncomment lines 311-315 and customize:
```html
<div class="text-center space-y-2">
  <p>Feel free to reach out via email or connect on social media.</p>
  <a href="mailto:your.email@example.com">your.email@example.com</a>
</div>
```

### What to Update:

1. **Form Action** (if using Option 1)
   - Add `action` attribute to `<form>` tag
   - Add `method="POST"` if needed

2. **Email Address** (if using Option 2)
   - Replace `your.email@example.com` with your actual email

---

## Footer

**Location:** Lines 325-404 in `index.html`

### What to Update:

1. **Initials Logo** (Lines 330-333)
   - Replace the SVG path with your initials
   - Or use a text-based logo
   - Or remove if not needed

2. **Social Media Links** (Lines 340-375)
   - Update `href` attributes with your profiles
   - Remove social icons you don't use
   - Add more if needed (LinkedIn, Twitter, etc.)

   **Current Icons:**
   - X (Twitter) - Line 340
   - GitHub - Line 350
   - LinkedIn - Line 360 (already added)

3. **Copyright Text** (Line 378)
   ```html
   <p>&copy; Your Name. All rights reserved.</p>
   ```
   - Replace "Your Name" with your actual name
   - Update year if needed: `&copy; 2024 Your Name`

---

## Quick Checklist

Before publishing, ensure you've updated:

- [ ] Page title and meta description
- [ ] Profile image
- [ ] Name and tagline
- [ ] All work experience entries
- [ ] All project entries
- [ ] Technical skills (all categories)
- [ ] Contact information
- [ ] Social media links
- [ ] Copyright text
- [ ] All images (profile, projects, testimonials)
- [ ] All links (projects, companies, social)

---

## File Structure

```
devfolio-html/
├── index.html          # Main portfolio page
├── css/
│   └── style.css       # Compiled Tailwind CSS
├── js/
│   └── main.js         # Dark mode toggle
├── images/
│   ├── user-image.jpg  # Your profile photo
│   ├── header-image-*.jpg  # Project showcase images
│   ├── tutorial-*.jpg  # Project screenshots
│   └── testimonial-*.jpg  # Recommender photos
└── style.css           # Compiled CSS (generated)
```

---

## Tips for Content

### Work Experience:
- Use action verbs (Built, Designed, Led, Improved)
- Include metrics when possible (e.g., "Reduced load time by 50%")
- Focus on technical depth and impact
- Keep descriptions concise (2-3 sentences)

### Projects:
- Choose 3-6 high-impact projects
- Include variety (different technologies, problem domains)
- Show progression (more recent projects should be stronger)
- Provide links to live demos or GitHub repos

### Skills:
- List skills you're confident with
- Organize logically (by category)
- Don't over-list (quality over quantity)
- Update regularly as you learn new technologies

---

## Next Steps

1. **Replace all TODO comments** with your actual content
2. **Test the portfolio** in different browsers
3. **Check all links** work correctly
4. **Optimize images** for web (compress, use WebP if possible)
5. **Test dark mode** toggle functionality
6. **Validate HTML** (use W3C validator)
7. **Deploy** to hosting (Netlify, Vercel, GitHub Pages, etc.)

---

## Support

If you encounter issues:
1. Check browser console for errors
2. Verify all image paths are correct
3. Ensure all links use proper URLs
4. Test dark mode toggle functionality
5. Validate HTML structure

For questions about the template structure, refer to `PORTFOLIO_REFACTORING.md`.


