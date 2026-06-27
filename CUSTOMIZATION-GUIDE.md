# 🎨 Complete Customization Guide

## Color Scheme Customization

### Changing Brand Colors

**File:** `styles.css` (Lines 8-14)

```css
:root {
    --color-brown: #8B4513;           /* Main brand color */
    --color-brown-light: #A0522D;     /* Lighter variant for gradients */
    --color-brown-dark: #654321;      /* Darker variant for hover effects */
    --color-pacifico: #20B2AA;        /* Accent color */
    --color-pacifico-light: #48D1CC;  /* Light accent */
    --color-pacifico-dark: #008B8B;   /* Dark accent for hover */
}
```

**Example Color Schemes:**

**Blue & Orange (Modern Tech):**
```css
--color-brown: #FF6B35;           /* Orange */
--color-brown-light: #FF8C61;     
--color-brown-dark: #E05028;      
--color-pacifico: #004E89;        /* Blue */
--color-pacifico-light: #1A659E;  
--color-pacifico-dark: #003A67;   
```

**Green & Navy (Eco-Friendly):**
```css
--color-brown: #2D6A4F;           /* Green */
--color-brown-light: #40916C;     
--color-brown-dark: #1B4332;      
--color-pacifico: #14213D;        /* Navy */
--color-pacifico-light: #1F3A5F;  
--color-pacifico-dark: #0D1821;   
```

**Purple & Gold (Premium):**
```css
--color-brown: #5A189A;           /* Purple */
--color-brown-light: #7B2CBF;     
--color-brown-dark: #3C096C;      
--color-pacifico: #FFD60A;        /* Gold */
--color-pacifico-light: #FFE66D;  
--color-pacifico-dark: #FFC300;   
```

---

## Typography Customization

### Changing Fonts

**File:** `index.html` (Line 11)

**Current fonts:**
```html
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Playfair+Display:wght@700&display=swap" rel="stylesheet">
```

**Alternative font combinations:**

**Modern Sans-Serif:**
```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Space+Grotesk:wght@700&display=swap" rel="stylesheet">
```
Then in `styles.css`:
```css
--font-primary: 'Inter', sans-serif;
--font-display: 'Space Grotesk', sans-serif;
```

**Classic Professional:**
```html
<link href="https://fonts.googleapis.com/css2?family=Open+Sans:wght@300;400;600;700&family=Merriweather:wght@700&display=swap" rel="stylesheet">
```
Then in `styles.css`:
```css
--font-primary: 'Open Sans', sans-serif;
--font-display: 'Merriweather', serif;
```

**Bold & Modern:**
```html
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;600;700&family=Bebas+Neue&display=swap" rel="stylesheet">
```
Then in `styles.css`:
```css
--font-primary: 'Montserrat', sans-serif;
--font-display: 'Bebas Neue', sans-serif;
```

### Adjusting Font Sizes

**File:** `styles.css`

**Base font size (affects entire site):**
```css
html {
    font-size: 16px;  /* Change to 14px for smaller, 18px for larger */
}
```

**Specific element sizes:**
```css
.hero-title {
    font-size: 3.5rem;  /* Headline size */
}

.section-title {
    font-size: 2.5rem;  /* Section headers */
}

.section-description {
    font-size: 1.125rem;  /* Body text under headers */
}
```

---

## Content Customization

### Hero Section

**File:** `index.html` (Lines 48-61)

```html
<h1 class="hero-title animate-fade-in">
    Power Your Future with <span class="text-gradient">Clean Solar Energy</span>
</h1>
<p class="hero-subtitle animate-fade-in-delay">
    Your subtitle text here
</p>
```

**Tips:**
- Keep headline under 10 words
- Make it benefit-focused
- Use power words: "Transform", "Discover", "Revolutionize"

### Statistics/Counters

**File:** `index.html` (Lines 95-118)

```html
<div class="stat-number" data-target="15">0</div>
<div class="stat-label">Years Experience</div>
```

**Change:**
- `data-target` value to your actual number
- Label text to match your metric

### Product Cards

**File:** `index.html` (Lines 155-295)

**Structure:**
```html
<div class="product-card">
    <div class="product-image">
        <img src="images/your-image.jpg" alt="Description">
        <div class="product-badge">Popular</div>  <!-- Optional -->
    </div>
    <div class="product-content">
        <h3 class="product-title">Product Name</h3>
        <p class="product-description">Description text</p>
        <div class="product-features">
            <span><i class="fas fa-check"></i> Feature 1</span>
            <span><i class="fas fa-check"></i> Feature 2</span>
            <span><i class="fas fa-check"></i> Feature 3</span>
        </div>
        <div class="product-footer">
            <div class="product-price">Starting at $X,XXX</div>
            <a href="#contact" class="btn btn--primary">Learn More</a>
        </div>
    </div>
</div>
```

**Adding a new product:**
1. Copy entire `product-card` div
2. Paste after last product
3. Update image, title, description, features, price
4. Grid will automatically adjust!

### Testimonials

**File:** `index.html` (Lines 370-450)

```html
<div class="testimonial-card">
    <div class="testimonial-stars">
        <i class="fas fa-star"></i>  <!-- Repeat 5 times for 5 stars -->
    </div>
    <p class="testimonial-text">"Your testimonial quote here"</p>
    <div class="testimonial-author">
        <img src="images/customer-1.jpg" alt="Customer Name">
        <div class="author-info">
            <h4 class="author-name">Customer Name</h4>
            <p class="author-location">City, State</p>
        </div>
    </div>
</div>
```

**Adding more testimonials:**
1. Copy a `testimonial-card` div
2. Paste inside `testimonial-track`
3. Update quote, name, location, image
4. Dots will be generated automatically

### Contact Information

**File:** `index.html` (Lines 470-510)

**Address:**
```html
<p>123 Solar Avenue<br>Suite 400<br>San Francisco, CA 94102</p>
```

**Phone:**
```html
<p><a href="tel:+18005551234">(800) 555-1234</a></p>
```

**Email:**
```html
<p><a href="mailto:info@solarbright.com">info@solarbright.com</a></p>
```

**Business Hours:**
```html
<p>Monday - Friday: 8am - 6pm<br>Saturday: 9am - 4pm<br>Sunday: Closed</p>
```

---

## Layout Customization

### Changing Section Order

Sections are independent blocks. To reorder:
1. Find the `<section>` tags in `index.html`
2. Cut entire section (from opening to closing tag)
3. Paste in desired location
4. Update navigation links to match new order

### Removing Sections

To hide a section:
1. Find the section in `index.html`
2. Add `style="display: none;"` to the section tag
3. Or delete the entire section

Example:
```html
<section class="testimonials" id="testimonials" style="display: none;">
```

### Adding a New Section

Template:
```html
<section class="your-section-name" id="your-id">
    <div class="container">
        <div class="section-header">
            <span class="section-badge">Badge Text</span>
            <h2 class="section-title">Section Title</h2>
            <p class="section-description">
                Description text here
            </p>
        </div>
        <!-- Your content here -->
    </div>
</section>
```

---

## Animation Customization

### Speed Adjustments

**File:** `styles.css` (Lines 32-34)

```css
:root {
    --transition-fast: 150ms ease-in-out;   /* Quick hover effects */
    --transition-base: 300ms ease-in-out;   /* Standard transitions */
    --transition-slow: 500ms ease-in-out;   /* Slow, dramatic effects */
}
```

### Disabling Animations

**For entire site:**
Add to `styles.css`:
```css
* {
    animation: none !important;
    transition: none !important;
}
```

**For specific elements:**
```css
.hero-title {
    animation: none;
}
```

### Counter Animation Speed

**File:** `script.js` (Line 93)

```javascript
const duration = 2000;  // milliseconds (2000 = 2 seconds)
```

### Testimonial Auto-Rotation

**File:** `script.js` (Line 171)

```javascript
setInterval(nextSlide, 5000);  // milliseconds (5000 = 5 seconds)
```

To disable auto-rotation, comment out this line:
```javascript
// setInterval(nextSlide, 5000);
```

---

## Button Customization

### Button Styles

**File:** `styles.css` (Lines 76-110)

**Primary Button:**
```css
.btn--primary {
    background: linear-gradient(135deg, var(--color-brown), var(--color-brown-light));
    color: var(--color-white);
}
```

**Change to solid color:**
```css
.btn--primary {
    background: var(--color-brown);  /* Remove gradient */
    color: var(--color-white);
}
```

**Rounded vs Square Buttons:**
```css
.btn {
    border-radius: var(--radius-md);  /* Change to 0 for square, --radius-full for pill shape */
}
```

### Button Sizes

Already defined:
- `.btn` - Default size
- `.btn--large` - Larger padding
- Add custom sizes:

```css
.btn--small {
    padding: 0.5rem 1rem;
    font-size: 0.875rem;
}

.btn--xlarge {
    padding: 1.5rem 3rem;
    font-size: 1.25rem;
}
```

---

## Form Customization

### Changing Form Fields

**File:** `index.html` (Lines 520-570)

**Add a new field:**
```html
<div class="form-group">
    <label for="company">Company Name</label>
    <input type="text" id="company" name="company">
    <span class="form-error" id="companyError"></span>
</div>
```

**Add to validation (script.js):**
```javascript
const company = document.getElementById('company').value.trim();
if (company.length < 2) {
    showError('companyError', 'Please enter company name');
    isValid = false;
}
```

### Form Submission

Currently, form shows success message only. To actually send emails:

**Option 1: FormSpree (Easy, Free)**
```html
<form action="https://formspree.io/f/YOUR-FORM-ID" method="POST">
```

**Option 2: Netlify Forms**
Add `data-netlify="true"` to form tag:
```html
<form class="contact-form" id="contactForm" data-netlify="true">
```

**Option 3: EmailJS (JavaScript)**
Sign up at emailjs.com and add their script

---

## Chat Widget Customization

### Chat Responses

**File:** `script.js` (Lines 620-650)

Modify the responses array:
```javascript
const responses = [
    "Your custom response 1",
    "Your custom response 2",
    "Your custom response 3"
];
```

### Quick Reply Buttons

**File:** `index.html` (Lines 615-618)

```html
<button class="quick-reply-btn" data-message="Your message text">Button Label</button>
```

Add custom responses in `script.js`:
```javascript
if (message.includes('your keyword')) {
    response = "Your custom response for this keyword";
}
```

### Chat Position

**File:** `styles.css`

```css
.chat-widget {
    bottom: 100px;  /* Distance from bottom */
    right: 30px;    /* Distance from right */
}
```

Change to left side:
```css
.chat-widget {
    left: 30px;     /* Instead of right */
    right: auto;
}
```

---

## Mobile Responsiveness

### Adjusting Breakpoints

**File:** `styles.css` (Lines 1050-1150)

Current breakpoints:
- Tablet: 768px
- Mobile: 480px

To adjust:
```css
@media (max-width: 992px) {  /* Your custom breakpoint */
    /* Tablet styles */
}

@media (max-width: 576px) {  /* Your custom mobile breakpoint */
    /* Mobile styles */
}
```

### Mobile-Specific Styling

```css
@media (max-width: 768px) {
    .hero-title {
        font-size: 2rem;  /* Smaller on mobile */
    }
    
    .products-grid {
        grid-template-columns: 1fr;  /* Single column */
    }
}
```

---

## Advanced Customizations

### Adding a Video Background

Replace hero section background:

**File:** `index.html`
```html
<section class="hero" id="home">
    <video autoplay muted loop class="hero-video">
        <source src="videos/solar-panels.mp4" type="video/mp4">
    </video>
    <!-- Rest of hero content -->
</section>
```

**File:** `styles.css`
```css
.hero-video {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    z-index: 1;
}
```

### Adding a Blog Section

```html
<section class="blog" id="blog">
    <div class="container">
        <div class="section-header">
            <span class="section-badge">Our Blog</span>
            <h2 class="section-title">Latest Solar News</h2>
        </div>
        <div class="blog-grid">
            <article class="blog-card">
                <img src="images/blog-1.jpg" alt="Blog post">
                <div class="blog-content">
                    <span class="blog-date">January 15, 2024</span>
                    <h3>Blog Post Title</h3>
                    <p>Blog post excerpt...</p>
                    <a href="#" class="btn btn--primary">Read More</a>
                </div>
            </article>
            <!-- More blog cards -->
        </div>
    </div>
</section>
```

Style it similar to products grid!

### Adding Social Proof Badges

```html
<div class="trust-badges">
    <img src="images/badge-1.png" alt="Certified Installer">
    <img src="images/badge-2.png" alt="Industry Award">
    <img src="images/badge-3.png" alt="Best Rated">
</div>
```

---

## Performance Optimization

### Image Optimization

1. Resize images to exact display size
2. Compress with TinyPNG.com
3. Use WebP format:
```html
<picture>
    <source srcset="images/hero.webp" type="image/webp">
    <img src="images/hero.jpg" alt="Hero">
</picture>
```

### Lazy Loading

Add to images:
```html
<img src="image.jpg" loading="lazy" alt="Description">
```

### Minify Files (Production)

Use online tools:
- CSS: cssminifier.com
- JavaScript: jscompress.com
- HTML: htmlcompressor.com

---

## SEO Optimization

### Meta Tags

**File:** `index.html` (Add in `<head>`)

```html
<meta name="description" content="Your 160-character description">
<meta name="keywords" content="solar, energy, panels, installation">
<meta name="author" content="Your Company Name">

<!-- Open Graph (Facebook) -->
<meta property="og:title" content="SolarBright Energy">
<meta property="og:description" content="Your description">
<meta property="og:image" content="https://yoursite.com/images/og-image.jpg">

<!-- Twitter Card -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="SolarBright Energy">
<meta name="twitter:description" content="Your description">
```

### Structured Data

Add before closing `</body>`:
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "SolarBright Energy",
  "image": "https://yoursite.com/images/logo.jpg",
  "telephone": "+1-800-555-1234",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "123 Solar Avenue",
    "addressLocality": "San Francisco",
    "addressRegion": "CA",
    "postalCode": "94102"
  }
}
</script>
```

---

## Final Tips

1. **Always test after changes** - Preview in browser
2. **Keep backups** - Save original files before major edits
3. **Use browser DevTools** - Press F12 to inspect and debug
4. **Validate your code** - Use W3C validators
5. **Test on real devices** - Not just browser resize
6. **Ask for feedback** - Fresh eyes catch issues

---

**Need more help?** Check the README.md file for additional resources!
